# Configure a CI pipeline to store a primary backup of data

This runbook should be performed by the DevSecOps Engineer.

The CI pipeline runs on a scheduled job and will backup all your Bookmarks to this repository using the API method.

1. Open your web browser and navigate to your remote repository > Settings > Secrets and variables > Actions.

2. Click on New repository secret for each of these keys:
  - `API_BASE_URL`: `https://api.pinboard.in`
  - `API_ENDPOINT`: `v1/posts/all`
  - `API_TOKEN`: API_TOKEN

3. Create a new file `.github/workflows/main.yml` with the following code:

```yaml
# This workflow will install store a primary backup of all Bookmarks in this repo for disaster recovery.

name: main

# Controls when the action will run. Triggers the workflow on push or pull request
# events but only for the master branch
# * * * * *  UTC (Convert to Singapore: +0800)
# ┬ ┬ ┬ ┬ ┬
# │ │ │ │ └───── day of week (0 - 7) (0 to 6 are Sunday to Saturday, or use names; 7 is Sunday, the same as 0)
# │ │ │ └────────── month (1 - 12)
# │ │ └─────────────── day of month (1 - 31)
# │ └──────────────────── hour (0 - 23)
# └───────────────────────── min (0 - 59)
on:
  push:
  workflow_dispatch:
  schedule:
    - cron:  '1 0 * * *'

jobs:
  backup:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      # Get all bookmarks
      - name: Backup all Bookmarks
        run: |
          curl --version && jq --version
          response_api=$( curl -X GET "${{ secrets.API_BASE_URL }}/${{ secrets.API_ENDPOINT }}?auth_token=${{ secrets.API_TOKEN }}&format=json" || echo "" )
          if ! [[ -z "${response_api}" ]]; then
            mkdir -p api
            echo "${response_api}" | jq > api/bookmarks.json
          fi

      # Update git repository
      - name: Commit and push if changed
        run: |
          git --version
          git config --global user.email 'github-action-bot@example.com'
          git config --global user.name 'GitHub Action Bot'
          if ! [[ -z $(git status --porcelain) ]]; then
            git add .
            git commit -m "Updated bookmarks"
            git push
          else
            echo "No changes to commit"
          fi
```

4. Enable write permissions in your remote repository > Settings > Actions > General > Workflow permissions > Select **Read and write permissions**.

5. Click Save. The CI pipeline is configured to run on a daily schedule, or a push to the `main` branch.

<details>
<summary>
There are two methods to export all Bookmarks automatically: (1) RSS, and (2) API.
</summary>

### RSS method

The RSS feed URL requires a secret token, which you can obtain by Log in to your account > Click Private menu > Click RSS button. You can format the feed as JSON by replacing `rss` with `json`, for example:

`https://feeds.pinboard.in/json/secret:SECRET_TOKEN/u:USERNAME/`

```json
[{
    "u": "https:\/\/github.com\/dlt-hub\/dlt",
    "d": "GitHub - dlt-hub\/dlt: data load tool (dlt) is an open source Python library that makes data loading easy 🛠️",
    "n": "",
    "dt": "2023-10-27T15:38:40Z",
    "a": "dennislwm",
    "t": [
        "github",
        "python",
        "mlops"
    ]
},{
    "u": "https:\/\/vikunja.io\/",
    "d": "The open-source, self-hostable to-do app | Vikunja",
    "n": "",
    "dt": "2023-10-27T10:42:14Z",
    "a": "dennislwm",
    "t": [
        "github",
        "kanban",
        "selfhosted"
    ]
}]
```

### API method

The [API](https://pinboard.in/api) endpoint `v1/posts/all` requires an authentication token. You can format the response as JSON using the `format` parameter, for example:

`curl -X GET "https://api.pinboard.in/v1/posts/all?auth_token=API_TOKEN&format=json`

```json
[
  {
    "href": "https://github.com/dlt-hub/dlt",
    "description": "GitHub - dlt-hub/dlt: data load tool (dlt) is an open source Python library that makes data loading easy 🛠️",
    "extended": "",
    "meta": "1803a37c8234a7358d123fa07757de6d",
    "hash": "e65e8ed7ea527d65cb2664968fb68606",
    "time": "2023-10-27T15:38:40Z",
    "shared": "no",
    "toread": "no",
    "tags": "github python mlops"
  },
  {
    "href": "https://vikunja.io/",
    "description": "The open-source, self-hostable to-do app | Vikunja",
    "extended": "",
    "meta": "4bb1d6d4a8e7dbabbde237124389131d",
    "hash": "aa129cbf485568e9781eb72975a6028d",
    "time": "2023-10-27T10:42:14Z",
    "shared": "no",
    "toread": "no",
    "tags": "github kanban selfhosted"
  }
]
```
</summary>
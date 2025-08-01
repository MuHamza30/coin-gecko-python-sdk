
# Developer Data

coin developer data

## Structure

`DeveloperData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `forks` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository forks |
| `stars` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository stars |
| `subscribers` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository subscribers |
| `total_issues` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository total issues |
| `closed_issues` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository closed issues |
| `pull_requests_merged` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository pull requests merged |
| `pull_request_contributors` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository pull request contributors |
| `code_additions_deletions_4_weeks` | [`CodeAdditionsDeletions4Weeks`](../../doc/models/code-additions-deletions-4-weeks.md) | Optional | coin code additions and deletions in 4 weeks |
| `commit_count_4_weeks` | [`float`](../../doc/models/precision-enum.md) | Optional | coin repository commit count in 4 weeks |
| `last_4_weeks_commit_activity_series` | [`List[float]`](../../doc/models/precision-enum.md) | Optional | coin repository last 4 weeks commit activity series |

## Example (as JSON)

```json
{
  "forks": 255.02,
  "stars": 197.48,
  "subscribers": 238.54,
  "total_issues": 133.7,
  "closed_issues": 184.74
}
```


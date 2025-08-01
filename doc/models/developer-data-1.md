
# Developer Data 1

coin developer data

## Structure

`DeveloperData1`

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
| `code_additions_deletions_4_weeks` | [`CodeAdditionsDeletions4Weeks1`](../../doc/models/code-additions-deletions-4-weeks-1.md) | Optional | coin code additions deletions 4 weeks |
| `commit_count_4_weeks` | [`float`](../../doc/models/precision-enum.md) | Optional | coin commit count 4 weeks |

## Example (as JSON)

```json
{
  "forks": 21.78,
  "stars": 218.28,
  "subscribers": 3.34,
  "total_issues": 154.5,
  "closed_issues": 205.54
}
```


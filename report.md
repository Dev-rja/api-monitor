# API Reliability Monitor — SLA Report

> Last updated: **2027-01-02 20:15 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **75.9%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 73.44% | 2787.4 | 10420.1 | 1000ms | 796/2997 |
| ❌ | `public_apis_list` | 0.0% | 99.4% | 142.6 | 5075.4 | 1500ms | 18/2997 |
| ❌ | `ipapi_check` | 42.88% | 99.97% | 143.9 | 4507.0 | 2500ms | 1/2997 |
| ❌ | `nasa_apod` | 73.87% | 57.22% | 2900.7 | 11152.5 | 2000ms | 1282/2997 |
| ⚠️ | `dog_ceo_random` | 97.43% | 97.96% | 475.8 | 10509.6 | 2500ms | 61/2997 |
| ⚠️ | `open_meteo_weather` | 98.67% | 98.06% | 669.4 | 14877.1 | 2000ms | 58/2997 |
| ✅ | `useless_fact` | 99.07% | 99.57% | 667.8 | 10229.6 | 2500ms | 13/2997 |
| ✅ | `rest_countries` | 99.5% | 99.23% | 266.2 | 10221.5 | 2500ms | 23/2997 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 95.8 | 4328.4 | 1500ms | 2/2997 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 266.6 | 10080.2 | 3000ms | 14/2997 |
| ✅ | `agify_name` | 99.93% | 99.43% | 405.8 | 16112.2 | 2000ms | 17/2997 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 178.5 | 10927.2 | 2000ms | 5/2997 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4273.8 | 42.19% |
| `nasa_apod` | 02:00 | 3462.8 | 45.0% |
| `nasa_apod` | 18:00 | 3430.6 | 48.05% |
| `nasa_apod` | 03:00 | 3376.1 | 50.0% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `nasa_apod` | 01:00 | 3239.3 | 44.04% |
| `numbers_trivia` | 10:00 | 3194.6 | 30.25% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `numbers_trivia` | 14:00 | 3152.3 | 30.3% |
| `nasa_apod` | 09:00 | 3151.9 | 44.8% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

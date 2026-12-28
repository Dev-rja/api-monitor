# API Reliability Monitor — SLA Report

> Last updated: **2026-12-28 12:06 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **75.9%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 73.91% | 2741.0 | 10420.1 | 1000ms | 777/2978 |
| ❌ | `public_apis_list` | 0.0% | 99.4% | 143.1 | 5075.4 | 1500ms | 18/2978 |
| ❌ | `ipapi_check` | 42.68% | 99.97% | 144.1 | 4507.0 | 2500ms | 1/2978 |
| ❌ | `nasa_apod` | 74.35% | 57.59% | 2864.1 | 11152.5 | 2000ms | 1263/2978 |
| ⚠️ | `dog_ceo_random` | 97.41% | 97.95% | 476.3 | 10509.6 | 2500ms | 61/2978 |
| ⚠️ | `open_meteo_weather` | 98.66% | 98.05% | 672.8 | 14877.1 | 2000ms | 58/2978 |
| ✅ | `useless_fact` | 99.06% | 99.56% | 668.0 | 10229.6 | 2500ms | 13/2978 |
| ✅ | `rest_countries` | 99.5% | 99.23% | 266.8 | 10221.5 | 2500ms | 23/2978 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.1 | 4328.4 | 1500ms | 2/2978 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.2 | 10080.2 | 3000ms | 14/2978 |
| ✅ | `agify_name` | 99.93% | 99.43% | 406.3 | 16112.2 | 2000ms | 17/2978 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 179.0 | 10927.2 | 2000ms | 5/2978 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4182.0 | 41.27% |
| `nasa_apod` | 18:00 | 3428.7 | 47.71% |
| `nasa_apod` | 03:00 | 3297.2 | 49.21% |
| `nasa_apod` | 02:00 | 3288.8 | 43.59% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `numbers_trivia` | 14:00 | 3152.3 | 30.3% |
| `nasa_apod` | 09:00 | 3151.9 | 44.8% |
| `numbers_trivia` | 10:00 | 3136.5 | 29.66% |
| `nasa_apod` | 17:00 | 3122.1 | 40.0% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

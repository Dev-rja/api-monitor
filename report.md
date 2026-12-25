# API Reliability Monitor — SLA Report

> Last updated: **2026-12-25 15:53 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **75.9%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.23% | 2709.0 | 10420.1 | 1000ms | 764/2965 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 143.4 | 5075.4 | 1500ms | 18/2965 |
| ❌ | `ipapi_check` | 42.66% | 99.97% | 144.2 | 4507.0 | 2500ms | 1/2965 |
| ❌ | `nasa_apod` | 74.67% | 57.84% | 2834.3 | 11152.5 | 2000ms | 1250/2965 |
| ⚠️ | `dog_ceo_random` | 97.4% | 97.94% | 476.2 | 10509.6 | 2500ms | 61/2965 |
| ⚠️ | `open_meteo_weather` | 98.65% | 98.04% | 675.3 | 14877.1 | 2000ms | 58/2965 |
| ✅ | `useless_fact` | 99.06% | 99.56% | 668.5 | 10229.6 | 2500ms | 13/2965 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 267.3 | 10221.5 | 2500ms | 23/2965 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.2 | 4328.4 | 1500ms | 2/2965 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.3 | 10080.2 | 3000ms | 14/2965 |
| ✅ | `agify_name` | 99.93% | 99.43% | 406.7 | 16112.2 | 2000ms | 17/2965 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 179.4 | 10927.2 | 2000ms | 5/2965 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4087.2 | 40.32% |
| `nasa_apod` | 18:00 | 3384.8 | 47.37% |
| `nasa_apod` | 02:00 | 3288.8 | 43.59% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `nasa_apod` | 03:00 | 3182.3 | 48.39% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `nasa_apod` | 09:00 | 3151.9 | 44.8% |
| `numbers_trivia` | 10:00 | 3136.5 | 29.66% |
| `nasa_apod` | 17:00 | 3122.1 | 40.0% |
| `numbers_trivia` | 14:00 | 3099.4 | 29.77% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

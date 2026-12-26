# API Reliability Monitor — SLA Report

> Last updated: **2026-12-26 18:57 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **75.9%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.11% | 2721.3 | 10420.1 | 1000ms | 769/2970 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 143.3 | 5075.4 | 1500ms | 18/2970 |
| ❌ | `ipapi_check` | 42.69% | 99.97% | 144.2 | 4507.0 | 2500ms | 1/2970 |
| ❌ | `nasa_apod` | 74.55% | 57.74% | 2846.7 | 11152.5 | 2000ms | 1255/2970 |
| ⚠️ | `dog_ceo_random` | 97.41% | 97.95% | 475.9 | 10509.6 | 2500ms | 61/2970 |
| ⚠️ | `open_meteo_weather` | 98.65% | 98.05% | 674.3 | 14877.1 | 2000ms | 58/2970 |
| ✅ | `useless_fact` | 99.06% | 99.56% | 668.3 | 10229.6 | 2500ms | 13/2970 |
| ✅ | `rest_countries` | 99.49% | 99.23% | 267.1 | 10221.5 | 2500ms | 23/2970 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.1 | 4328.4 | 1500ms | 2/2970 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.1 | 10080.2 | 3000ms | 14/2970 |
| ✅ | `agify_name` | 99.93% | 99.43% | 406.6 | 16112.2 | 2000ms | 17/2970 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 179.2 | 10927.2 | 2000ms | 5/2970 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4087.2 | 40.32% |
| `nasa_apod` | 18:00 | 3428.7 | 47.71% |
| `nasa_apod` | 02:00 | 3288.8 | 43.59% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `nasa_apod` | 03:00 | 3182.3 | 48.39% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `numbers_trivia` | 14:00 | 3152.3 | 30.3% |
| `nasa_apod` | 09:00 | 3151.9 | 44.8% |
| `numbers_trivia` | 10:00 | 3136.5 | 29.66% |
| `nasa_apod` | 17:00 | 3122.1 | 40.0% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

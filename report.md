# API Reliability Monitor — SLA Report

> Last updated: **2026-12-23 10:39 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.46% | 2686.6 | 10420.1 | 1000ms | 755/2956 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 143.7 | 5075.4 | 1500ms | 18/2956 |
| ❌ | `ipapi_check` | 42.76% | 99.97% | 144.4 | 4507.0 | 2500ms | 1/2956 |
| ❌ | `nasa_apod` | 74.9% | 58.02% | 2818.5 | 11152.5 | 2000ms | 1241/2956 |
| ⚠️ | `dog_ceo_random` | 97.4% | 97.94% | 476.4 | 10509.6 | 2500ms | 61/2956 |
| ⚠️ | `open_meteo_weather` | 98.65% | 98.04% | 676.8 | 14877.1 | 2000ms | 58/2956 |
| ✅ | `useless_fact` | 99.05% | 99.56% | 668.6 | 10229.6 | 2500ms | 13/2956 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 267.5 | 10221.5 | 2500ms | 23/2956 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.3 | 4328.4 | 1500ms | 2/2956 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.0 | 10080.2 | 3000ms | 14/2956 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.6 | 16112.2 | 2000ms | 17/2956 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 179.7 | 10927.2 | 2000ms | 5/2956 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4087.2 | 40.32% |
| `nasa_apod` | 18:00 | 3384.8 | 47.37% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `nasa_apod` | 03:00 | 3182.3 | 48.39% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `numbers_trivia` | 10:00 | 3136.5 | 29.66% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3111.4 | 42.11% |
| `numbers_trivia` | 14:00 | 3099.4 | 29.77% |
| `nasa_apod` | 17:00 | 3075.0 | 39.6% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

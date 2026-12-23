# API Reliability Monitor — SLA Report

> Last updated: **2026-12-23 17:35 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.43% | 2689.1 | 10420.1 | 1000ms | 756/2957 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 143.7 | 5075.4 | 1500ms | 18/2957 |
| ❌ | `ipapi_check` | 42.75% | 99.97% | 144.4 | 4507.0 | 2500ms | 1/2957 |
| ❌ | `nasa_apod` | 74.87% | 58.0% | 2821.0 | 11152.5 | 2000ms | 1242/2957 |
| ⚠️ | `dog_ceo_random` | 97.4% | 97.94% | 476.4 | 10509.6 | 2500ms | 61/2957 |
| ⚠️ | `open_meteo_weather` | 98.65% | 98.04% | 676.7 | 14877.1 | 2000ms | 58/2957 |
| ✅ | `useless_fact` | 99.05% | 99.56% | 668.6 | 10229.6 | 2500ms | 13/2957 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 267.6 | 10221.5 | 2500ms | 23/2957 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.3 | 4328.4 | 1500ms | 2/2957 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.1 | 10080.2 | 3000ms | 14/2957 |
| ✅ | `agify_name` | 99.93% | 99.43% | 406.6 | 16112.2 | 2000ms | 17/2957 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 179.7 | 10927.2 | 2000ms | 5/2957 |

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
| `nasa_apod` | 17:00 | 3122.1 | 40.0% |
| `nasa_apod` | 02:00 | 3111.4 | 42.11% |
| `numbers_trivia` | 14:00 | 3099.4 | 29.77% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

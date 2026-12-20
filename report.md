# API Reliability Monitor — SLA Report

> Last updated: **2026-12-20 08:17 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.79% | 2653.9 | 10420.1 | 1000ms | 742/2943 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 144.0 | 5075.4 | 1500ms | 18/2943 |
| ❌ | `ipapi_check` | 42.78% | 99.97% | 144.5 | 4507.0 | 2500ms | 1/2943 |
| ❌ | `nasa_apod` | 75.23% | 58.24% | 2798.7 | 11152.5 | 2000ms | 1229/2943 |
| ⚠️ | `dog_ceo_random` | 97.38% | 97.93% | 477.0 | 10509.6 | 2500ms | 61/2943 |
| ⚠️ | `open_meteo_weather` | 98.64% | 98.06% | 677.5 | 14877.1 | 2000ms | 57/2943 |
| ✅ | `useless_fact` | 99.05% | 99.56% | 668.9 | 10229.6 | 2500ms | 13/2943 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 267.9 | 10221.5 | 2500ms | 23/2943 |
| ✅ | `coingecko_bitcoin` | 99.69% | 99.93% | 96.4 | 4328.4 | 1500ms | 2/2943 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.0 | 10080.2 | 3000ms | 14/2943 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.7 | 16112.2 | 2000ms | 17/2943 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 180.1 | 10927.2 | 2000ms | 5/2943 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 18:00 | 3327.5 | 46.67% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3111.4 | 42.11% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 17:00 | 3075.0 | 39.6% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |
| `nasa_apod` | 05:00 | 3049.1 | 44.68% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

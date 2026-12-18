# API Reliability Monitor — SLA Report

> Last updated: **2026-12-18 22:31 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.99% | 2633.7 | 10420.1 | 1000ms | 734/2935 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 144.3 | 5075.4 | 1500ms | 18/2935 |
| ❌ | `ipapi_check` | 42.79% | 99.97% | 144.6 | 4507.0 | 2500ms | 1/2935 |
| ❌ | `nasa_apod` | 75.43% | 58.36% | 2789.5 | 11152.5 | 2000ms | 1222/2935 |
| ⚠️ | `dog_ceo_random` | 97.38% | 97.92% | 477.2 | 10509.6 | 2500ms | 61/2935 |
| ⚠️ | `open_meteo_weather` | 98.64% | 98.06% | 678.9 | 14877.1 | 2000ms | 57/2935 |
| ✅ | `useless_fact` | 99.05% | 99.56% | 669.1 | 10229.6 | 2500ms | 13/2935 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 268.2 | 10221.5 | 2500ms | 23/2935 |
| ✅ | `coingecko_bitcoin` | 99.69% | 99.93% | 96.5 | 4328.4 | 1500ms | 2/2935 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.0 | 10080.2 | 3000ms | 14/2935 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.7 | 16112.2 | 2000ms | 17/2935 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 179.4 | 10927.2 | 2000ms | 4/2935 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 18:00 | 3327.5 | 46.67% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3127.4 | 40.54% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 17:00 | 3070.8 | 39.19% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |
| `nasa_apod` | 05:00 | 3049.1 | 44.68% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

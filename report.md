# API Reliability Monitor — SLA Report

> Last updated: **2026-12-17 00:24 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 75.02% | 2631.4 | 10420.1 | 1000ms | 731/2926 |
| ❌ | `public_apis_list` | 0.0% | 99.38% | 144.5 | 5075.4 | 1500ms | 18/2926 |
| ❌ | `ipapi_check` | 42.72% | 99.97% | 144.8 | 4507.0 | 2500ms | 1/2926 |
| ❌ | `nasa_apod` | 75.67% | 58.54% | 2770.2 | 11152.5 | 2000ms | 1213/2926 |
| ⚠️ | `dog_ceo_random` | 97.37% | 97.92% | 477.5 | 10509.6 | 2500ms | 61/2926 |
| ⚠️ | `open_meteo_weather` | 98.63% | 98.05% | 680.1 | 14877.1 | 2000ms | 57/2926 |
| ✅ | `useless_fact` | 99.04% | 99.56% | 669.1 | 10229.6 | 2500ms | 13/2926 |
| ✅ | `rest_countries` | 99.49% | 99.21% | 268.6 | 10221.5 | 2500ms | 23/2926 |
| ✅ | `coingecko_bitcoin` | 99.69% | 99.93% | 96.5 | 4328.4 | 1500ms | 2/2926 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.0 | 10080.2 | 3000ms | 14/2926 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.6 | 16112.2 | 2000ms | 17/2926 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 179.7 | 10927.2 | 2000ms | 4/2926 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 18:00 | 3234.7 | 45.95% |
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

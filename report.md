# API Reliability Monitor — SLA Report

> Last updated: **2026-12-10 08:08 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.1%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.99% | 2634.1 | 10420.1 | 1000ms | 729/2915 |
| ❌ | `public_apis_list` | 0.0% | 99.38% | 144.7 | 5075.4 | 1500ms | 18/2915 |
| ❌ | `ipapi_check` | 42.71% | 99.97% | 144.7 | 4507.0 | 2500ms | 1/2915 |
| ❌ | `nasa_apod` | 75.95% | 58.73% | 2750.8 | 11152.5 | 2000ms | 1203/2915 |
| ⚠️ | `dog_ceo_random` | 97.36% | 97.91% | 478.1 | 10509.6 | 2500ms | 61/2915 |
| ⚠️ | `open_meteo_weather` | 98.63% | 98.04% | 682.2 | 14877.1 | 2000ms | 57/2915 |
| ✅ | `useless_fact` | 99.04% | 99.55% | 669.3 | 10229.6 | 2500ms | 13/2915 |
| ✅ | `rest_countries` | 99.49% | 99.21% | 268.7 | 10221.5 | 2500ms | 23/2915 |
| ✅ | `coingecko_bitcoin` | 99.73% | 99.93% | 96.6 | 4328.4 | 1500ms | 2/2915 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.0 | 10080.2 | 3000ms | 14/2915 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.9 | 16112.2 | 2000ms | 17/2915 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 179.9 | 10927.2 | 2000ms | 4/2915 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 18:00 | 3186.2 | 45.58% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3127.4 | 40.54% |
| `nasa_apod` | 00:00 | 3108.8 | 40.63% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |
| `nasa_apod` | 05:00 | 3049.1 | 44.68% |
| `nasa_apod` | 17:00 | 3043.0 | 38.78% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

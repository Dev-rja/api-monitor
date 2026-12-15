# API Reliability Monitor — SLA Report

> Last updated: **2026-12-15 15:47 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.99% | 2634.0 | 10420.1 | 1000ms | 731/2923 |
| ❌ | `public_apis_list` | 0.0% | 99.38% | 144.5 | 5075.4 | 1500ms | 18/2923 |
| ❌ | `ipapi_check` | 42.73% | 99.97% | 144.8 | 4507.0 | 2500ms | 1/2923 |
| ❌ | `nasa_apod` | 75.74% | 58.6% | 2764.5 | 11152.5 | 2000ms | 1210/2923 |
| ⚠️ | `dog_ceo_random` | 97.37% | 97.91% | 477.6 | 10509.6 | 2500ms | 61/2923 |
| ⚠️ | `open_meteo_weather` | 98.63% | 98.05% | 680.7 | 14877.1 | 2000ms | 57/2923 |
| ✅ | `useless_fact` | 99.04% | 99.56% | 669.2 | 10229.6 | 2500ms | 13/2923 |
| ✅ | `rest_countries` | 99.49% | 99.21% | 268.6 | 10221.5 | 2500ms | 23/2923 |
| ✅ | `coingecko_bitcoin` | 99.69% | 99.93% | 96.5 | 4328.4 | 1500ms | 2/2923 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.1 | 10080.2 | 3000ms | 14/2923 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.6 | 16112.2 | 2000ms | 17/2923 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 179.7 | 10927.2 | 2000ms | 4/2923 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 18:00 | 3186.2 | 45.58% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3127.4 | 40.54% |
| `nasa_apod` | 00:00 | 3101.1 | 41.24% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 17:00 | 3070.8 | 39.19% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |
| `nasa_apod` | 05:00 | 3049.1 | 44.68% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

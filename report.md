# API Reliability Monitor — SLA Report

> Last updated: **2026-12-06 18:55 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.1%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.92% | 2641.0 | 10420.1 | 1000ms | 729/2907 |
| ❌ | `public_apis_list` | 0.0% | 99.38% | 144.7 | 5075.4 | 1500ms | 18/2907 |
| ❌ | `ipapi_check` | 42.66% | 99.97% | 144.8 | 4507.0 | 2500ms | 1/2907 |
| ❌ | `nasa_apod` | 76.16% | 58.89% | 2737.4 | 11152.5 | 2000ms | 1195/2907 |
| ⚠️ | `dog_ceo_random` | 97.35% | 97.9% | 478.4 | 10509.6 | 2500ms | 61/2907 |
| ⚠️ | `open_meteo_weather` | 98.62% | 98.04% | 683.8 | 14877.1 | 2000ms | 57/2907 |
| ✅ | `useless_fact` | 99.04% | 99.55% | 669.5 | 10229.6 | 2500ms | 13/2907 |
| ✅ | `rest_countries` | 99.48% | 99.21% | 268.9 | 10221.5 | 2500ms | 23/2907 |
| ✅ | `coingecko_bitcoin` | 99.72% | 99.93% | 96.7 | 4328.4 | 1500ms | 2/2907 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.1 | 10080.2 | 3000ms | 14/2907 |
| ✅ | `agify_name` | 99.93% | 99.42% | 407.1 | 16112.2 | 2000ms | 17/2907 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 180.2 | 10927.2 | 2000ms | 4/2907 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 18:00 | 3138.5 | 45.21% |
| `nasa_apod` | 09:00 | 3135.9 | 43.9% |
| `nasa_apod` | 02:00 | 3127.4 | 40.54% |
| `nasa_apod` | 00:00 | 3108.8 | 40.63% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |
| `nasa_apod` | 17:00 | 3043.0 | 38.78% |
| `nasa_apod` | 05:00 | 3012.8 | 44.09% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

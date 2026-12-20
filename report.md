# API Reliability Monitor — SLA Report

> Last updated: **2026-12-20 18:53 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.0%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.74% | 2659.0 | 10420.1 | 1000ms | 744/2945 |
| ❌ | `public_apis_list` | 0.0% | 99.39% | 144.0 | 5075.4 | 1500ms | 18/2945 |
| ❌ | `ipapi_check` | 42.78% | 99.97% | 144.5 | 4507.0 | 2500ms | 1/2945 |
| ❌ | `nasa_apod` | 75.18% | 58.2% | 2799.4 | 11152.5 | 2000ms | 1231/2945 |
| ⚠️ | `dog_ceo_random` | 97.39% | 97.93% | 476.9 | 10509.6 | 2500ms | 61/2945 |
| ⚠️ | `open_meteo_weather` | 98.64% | 98.06% | 677.1 | 14877.1 | 2000ms | 57/2945 |
| ✅ | `useless_fact` | 99.05% | 99.56% | 668.8 | 10229.6 | 2500ms | 13/2945 |
| ✅ | `rest_countries` | 99.49% | 99.22% | 267.9 | 10221.5 | 2500ms | 23/2945 |
| ✅ | `coingecko_bitcoin` | 99.69% | 99.93% | 96.4 | 4328.4 | 1500ms | 2/2945 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 266.9 | 10080.2 | 3000ms | 14/2945 |
| ✅ | `agify_name` | 99.93% | 99.42% | 406.7 | 16112.2 | 2000ms | 17/2945 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 180.0 | 10927.2 | 2000ms | 5/2945 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 3989.0 | 39.34% |
| `nasa_apod` | 18:00 | 3338.8 | 47.02% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `nasa_apod` | 09:00 | 3130.8 | 44.35% |
| `nasa_apod` | 02:00 | 3111.4 | 42.11% |
| `numbers_trivia` | 14:00 | 3099.4 | 29.77% |
| `numbers_trivia` | 10:00 | 3077.3 | 29.06% |
| `nasa_apod` | 17:00 | 3075.0 | 39.6% |
| `nasa_apod` | 03:00 | 3067.7 | 47.54% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

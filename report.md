# API Reliability Monitor — SLA Report

> Last updated: **2026-11-30 07:45 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **76.1%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 74.81% | 2652.3 | 10420.1 | 1000ms | 729/2894 |
| ❌ | `public_apis_list` | 0.0% | 99.38% | 144.9 | 5075.4 | 1500ms | 18/2894 |
| ❌ | `ipapi_check` | 42.47% | 99.97% | 144.7 | 4507.0 | 2500ms | 1/2894 |
| ❌ | `nasa_apod` | 76.43% | 59.09% | 2717.9 | 11152.5 | 2000ms | 1184/2894 |
| ⚠️ | `dog_ceo_random` | 97.34% | 97.89% | 479.1 | 10509.6 | 2500ms | 61/2894 |
| ⚠️ | `open_meteo_weather` | 98.69% | 98.06% | 682.9 | 14877.1 | 2000ms | 56/2894 |
| ✅ | `useless_fact` | 99.03% | 99.55% | 669.9 | 10229.6 | 2500ms | 13/2894 |
| ✅ | `rest_countries` | 99.48% | 99.21% | 269.3 | 10221.5 | 2500ms | 23/2894 |
| ✅ | `coingecko_bitcoin` | 99.72% | 99.93% | 96.8 | 4328.4 | 1500ms | 2/2894 |
| ✅ | `catfact_random` | 99.83% | 99.52% | 267.0 | 10080.2 | 3000ms | 14/2894 |
| ✅ | `agify_name` | 99.93% | 99.41% | 407.3 | 16112.2 | 2000ms | 17/2894 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.86% | 180.6 | 10927.2 | 2000ms | 4/2894 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4053.3 | 40.0% |
| `nasa_apod` | 11:00 | 3199.1 | 43.66% |
| `nasa_apod` | 00:00 | 3108.8 | 40.63% |
| `numbers_trivia` | 10:00 | 3102.6 | 29.31% |
| `nasa_apod` | 09:00 | 3095.6 | 43.8% |
| `nasa_apod` | 18:00 | 3089.8 | 44.83% |
| `nasa_apod` | 03:00 | 3063.8 | 46.67% |
| `nasa_apod` | 17:00 | 3043.0 | 38.78% |
| `nasa_apod` | 02:00 | 3027.2 | 38.89% |
| `nasa_apod` | 05:00 | 3012.8 | 44.09% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

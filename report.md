# API Reliability Monitor — SLA Report

> Last updated: **2026-12-31 18:01 UTC** &nbsp;|&nbsp; APIs monitored: **12** &nbsp;|&nbsp; Healthy: **6/12** &nbsp;|&nbsp; Avg uptime: **75.9%**

## SLA summary

| Status | API | Uptime | SLA compliance | Avg (ms) | Max (ms) | SLA threshold | Breaches |
|--------|-----|-------:|---------------:|---------:|---------:|--------------:|---------:|
| ❌ | `numbers_trivia` | 0.0% | 73.64% | 2768.0 | 10420.1 | 1000ms | 788/2989 |
| ❌ | `public_apis_list` | 0.0% | 99.4% | 142.8 | 5075.4 | 1500ms | 18/2989 |
| ❌ | `ipapi_check` | 42.76% | 99.97% | 144.0 | 4507.0 | 2500ms | 1/2989 |
| ❌ | `nasa_apod` | 74.07% | 57.38% | 2885.2 | 11152.5 | 2000ms | 1274/2989 |
| ⚠️ | `dog_ceo_random` | 97.42% | 97.96% | 475.9 | 10509.6 | 2500ms | 61/2989 |
| ⚠️ | `open_meteo_weather` | 98.66% | 98.06% | 670.9 | 14877.1 | 2000ms | 58/2989 |
| ✅ | `useless_fact` | 99.06% | 99.57% | 668.0 | 10229.6 | 2500ms | 13/2989 |
| ✅ | `rest_countries` | 99.5% | 99.23% | 266.6 | 10221.5 | 2500ms | 23/2989 |
| ✅ | `coingecko_bitcoin` | 99.7% | 99.93% | 96.0 | 4328.4 | 1500ms | 2/2989 |
| ✅ | `catfact_random` | 99.83% | 99.53% | 267.0 | 10080.2 | 3000ms | 14/2989 |
| ✅ | `agify_name` | 99.93% | 99.43% | 406.2 | 16112.2 | 2000ms | 17/2989 |
| ✅ | `jsonplaceholder_posts` | 99.97% | 99.83% | 178.7 | 10927.2 | 2000ms | 5/2989 |

## Consistently slow windows

These APIs exceeded their SLA threshold on average during these hours:

| API | Hour (UTC) | Avg (ms) | SLA breach rate |
|-----|-----------|----------:|----------------:|
| `numbers_trivia` | 03:00 | 4182.0 | 41.27% |
| `nasa_apod` | 02:00 | 3462.8 | 45.0% |
| `nasa_apod` | 18:00 | 3430.6 | 48.05% |
| `nasa_apod` | 03:00 | 3297.2 | 49.21% |
| `nasa_apod` | 11:00 | 3248.6 | 44.06% |
| `numbers_trivia` | 10:00 | 3194.6 | 30.25% |
| `nasa_apod` | 00:00 | 3174.3 | 41.84% |
| `nasa_apod` | 01:00 | 3174.1 | 43.52% |
| `numbers_trivia` | 14:00 | 3152.3 | 30.3% |
| `nasa_apod` | 09:00 | 3151.9 | 44.8% |

---
_Generated automatically by [api-monitor](https://github.com/Dev-rja/api-monitor) via GitHub Actions + dbt._

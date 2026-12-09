# Load Testing for Invoice

Load testing of the [Invoice API / Invoice module] to check how it performs under heavy traffic, using [JMeter / k6 / Locust].

## Objective
- Measure response time and throughput under load
- Find bottlenecks and error rates
- Check how many concurrent users the system can handle

## Tech Stack
- Tool: [JMeter / k6 / Locust]
- Target: [Invoice REST API / web app]
- Language: [Java / Python / JavaScript]

## What Was Tested
| Scenario | Description |
|---|---|
| Create invoice | [POST /api/invoices] |
| Get invoice | [GET /api/invoices/{id}] |
| List invoices | [GET /api/invoices] |

## Test Configuration
- Users: [100]
- Ramp-up time: [60 seconds]
- Duration: [5 minutes]

## Project Structure
```
load-testing-for-invoice/
  [test-plan.jmx]
  [data.csv]
  [results/]
  README.md
```

## How to Run
```bash
# example for JMeter
jmeter -n -t test-plan.jmx -l results/result.jtl -e -o results/report
```

## Results
| Metric | Value |
|---|---|
| Average response time | [ ] ms |
| 95th percentile | [ ] ms |
| Throughput | [ ] requests/sec |
| Error rate | [ ] % |

## Key Findings
- [What you found, for example "API stayed stable up to 200 users"]
- [Any slow endpoint or error you noticed]

## Author
Yasaswini Tungala

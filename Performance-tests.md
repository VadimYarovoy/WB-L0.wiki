# Command
```
wrk -t12 -c400 -d10s http://127.0.0.1:3000/api/orders/get/1
```

# Results
Without cache
```
Running 10s test @ http://127.0.0.1:3000/api/orders/get/1
  12 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    57.13ms   53.41ms 196.82ms   78.99%
    Req/Sec   741.15    405.80     2.11k    63.14%
  88084 requests in 10.08s, 79.30MB read
Requests/sec:   8741.40
Transfer/sec:      7.87MB
```
With cache
```
Running 10s test @ http://127.0.0.1:3000/api/orders/get/1
  12 threads and 400 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    50.88ms   46.43ms 184.60ms   78.58%
    Req/Sec   803.06    434.79     2.14k    59.89%
  95111 requests in 10.07s, 85.63MB read
Requests/sec:   9445.84
Transfer/sec:      8.50MB
```

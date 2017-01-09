Welcome to the cookbook wiki!

Apache Bench (ab) to POST JSON to an API

```
ab -p postdata.txt -T application/json -H "Content-Type: application/json" -H "Accept: application/json" -c 10 -n 200 http://localhost:8080/tasks
```
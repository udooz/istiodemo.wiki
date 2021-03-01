$ curl -v http://52.249.57.251:80/cart
* Uses proxy env variable no_proxy == '.docker.internal'
*   Trying 52.249.57.251:80...
* TCP_NODELAY set
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0* Connected to 52.249.57.251 (52.249.57.251) port 80 (#0)
> GET /cart HTTP/1.1
> Host: 52.249.57.251
> User-Agent: curl/7.65.3
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 403 Forbidden
< content-length: 19
< content-type: text/plain
< date: Mon, 01 Mar 2021 04:16:18 GMT
< server: istio-envoy
<
{ [19 bytes data]
100    19  100    19    0     0     31      0 --:--:-- --:--:-- --:--:--    31RBAC: access denied
* Connection #0 to host 52.249.57.251 left intact

$ curl -v -sS -H "Authorization: Bearer $VALID_TOKEN" --write-out "%{http_code}" -o /dev/null "http://52.249.57.251:80/cart"
302* Uses proxy env variable no_proxy == '.docker.internal'
*   Trying 52.249.57.251:80...
* TCP_NODELAY set
* Connected to 52.249.57.251 (52.249.57.251) port 80 (#0)
> GET /cart HTTP/1.1
> Host: 52.249.57.251
> User-Agent: curl/7.65.3
> Accept: */*
> Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IkRIRmJwb0lVcXJZOHQyenBBMnFYZkNtcjVWTzVaRXI0UnpIVV8tZW52dlEiLCJ0eXAiOiJKV1QifQ.eyJhdWQiOiJib3V0aXF1ZXN0b3JlLmNvbSIsImV4cCI6MTkxNDM2NTM2NSwiaWF0IjoxNTk5MDA1MzY1LCJpc3MiOiJ0ZXN0aW5nQHNlY3VyZS5pc3Rpby5pbyIsInN1YiI6InVzZXIxQHh5ei5jb20ifQ.pZHGJgEP0qsJ1pSBPU6nwpMETf3MqlWx-T0PED0BLb5aTnbXWklIzHV4JHgMk6Td4thI4cC4_mCvrFlgm1uqzO2U_DEdNOReNMGNnDSQ87hWEtOQxn50c83dVq3-w4FUrKBjS1lYhiabKWVfr3BC_Bmwefl1TVhgP_iNuQGsWsj_Tcl4TWP93yS93DazphAl0uIOw3WvmJSfhnaZ7cEIk0PzGmsLq96FLbGatZX1DL8OKhv2Hz-iN0V6KG_5GjjEdD7LVSprw4oedtwbahDVVuxh0due1DImXLhH9oH1_RkntrD98JlKYoNzG1-7apSV0xw5mlE8L2HXDo3TKE33WA
>
* Mark bundle as not supporting multiuse
* HTTP 1.0, assume close after body
< HTTP/1.0 302 Moved Temporarily
< Location: http://52.249.57.251:6080/php/urlblock.php?args=AAAAfAAAABAp~0l~3A1COd4weOAAhUZOAAAAEAwr2fXKF8trIpx9k4S9zFkAAABMAAAATImWPusCHuDpCaV9aSBKBFNWQFK1kAs6FC5GftgA18W~VKETu3zI5fNiIuVNflqXt5mnjEg7O_fuU8nyJRrbJkqtc0F6QRk_yXz43QM=&url=http://52.249.57.251%2fcart
< Content-Length: 0
< Pragma: no-cache
< Cache-Control: no-cache
<
* Closing connection 0
curl: (23) Failed writing received data to disk/application

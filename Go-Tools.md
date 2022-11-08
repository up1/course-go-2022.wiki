## Documentation
```
$go install golang.org/x/tools/cmd/godoc@latest
$godoc -http :8000
```

## Testing and coverage
```
$go test
$go test ./... -v -cover
``` 

Generate coverage report
```
$go test -coverprofile=coverage.out

$go tool cover -func=coverage.out
$go tool cover -html=coverage.out
```



## Reference Websites
* https://www.somkiat.cc/go-test-coverage/
* https://www.somkiat.cc/golang-go-tool-and-command-line/
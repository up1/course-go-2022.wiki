## Run and build
```
$go run main.go

$go build -o output main.go
```

## Formatting code
```
$go fmt
```

## Module and Workspace
Create a module
```
$mkdir module_a
$cd module_a
$go mod init module_a
$go mod tidy
```

Create a workspace with module
```
$go work init ./module_a
```
Add other module
```
$go work use ./module_a
```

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

Benchmark
```
$go test -bench=.
```

## Struct :: [field alignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment)
```
$go install golang.org/x/tools/go/analysis/passes/fieldalignment/cmd/fieldalignment@latest
$fieldalignment -fix <package or filename>
```



## Reference Websites
* https://www.somkiat.cc/go-test-coverage/
* https://www.somkiat.cc/golang-go-tool-and-command-line/
* https://www.somkiat.cc/update-go-workspace-in-go-1-18/
* https://www.somkiat.cc/go-struct-field-alignment/
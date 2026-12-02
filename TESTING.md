# Test report

Tested by **Chaitanya Dhamdhere** on 2026-12-02, from this repository's own code.

| | |
|---|---|
| Machine | macOS 27.2.1, Apple Silicon (arm64) |
| Toolchain | Node v24.14.0, Go go1.26.10, Python 3.12 (uv), npm 11.9.0 |
| Overall | **All tests passed** |

## Results

| Step | Result | Time | Command |
|---|---|---|---|
| go-test | PASS | 53s | `go build ./... && go test ./... 2>&1 \| tail -20` |

## What this means

`go build ./...` and `go test ./...` pass: all 10 Go test packages (validate, trust, traffic, server and the rest) report ok.

## Output

<details><summary>go-test — PASS</summary>

```text
?   	github.com/a2aproject/a2a-inspector/e2e	[no test files]
ok  	github.com/a2aproject/a2a-inspector/inspector	1.907s
ok  	github.com/a2aproject/a2a-inspector/internal/agents	0.517s
ok  	github.com/a2aproject/a2a-inspector/internal/catalog	0.497s
ok  	github.com/a2aproject/a2a-inspector/internal/egress	0.447s
ok  	github.com/a2aproject/a2a-inspector/internal/hostagent	0.486s
ok  	github.com/a2aproject/a2a-inspector/internal/serve	1.527s
?   	github.com/a2aproject/a2a-inspector/internal/serve/servetest	[no test files]
ok  	github.com/a2aproject/a2a-inspector/internal/server	1.717s
ok  	github.com/a2aproject/a2a-inspector/internal/traffic	0.468s
ok  	github.com/a2aproject/a2a-inspector/internal/trust	0.485s
?   	github.com/a2aproject/a2a-inspector/internal/v03spec	[no test files]
ok  	github.com/a2aproject/a2a-inspector/internal/validate	0.512s
?   	github.com/a2aproject/a2a-inspector/ui	[no test files]
```

</details>


## Agent Stack guide check

The Docker image `ghcr.io/a2aproject/a2a-inspector` exists and the `go install` path matches the README.

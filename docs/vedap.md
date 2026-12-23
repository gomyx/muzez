# vedap

vedap checks Kubernetes Ingress objects for backends pointing at a Service port that the Service does not define.

## Why
An Ingress with the wrong service port name returns 503s for that path. The controller logs the problem, but few people read those logs. Matching ports offline makes the mistake obvious.

## Install
```sh
go install codeberg.org/vedap/vedap@latest
```

## Usage
```sh
vedap k8s/
vedap rendered.yaml
```
```go
findings, err := vedap.IngressPorts("k8s")
if err != nil {
	log.Fatal(err)
}
for _, f := range findings {
	fmt.Println(f.Pos, f.Message)
}
```
vedap returns 1 whenever it detects problems, so shell pipelines can stop on its findings. Every rule has a short ID, so a single check can be silenced without turning the whole tool off.

## Example
Running `vedap k8s/` on a tree with this mistake prints a line like:
```
ingress.yaml:23  path /api routes to service api port "http-web"; service defines "http"
```

## Options
| Flag | What it does |
|---|---|
| `--gateway` | also check Gateway API HTTPRoutes |
| `--json` | output findings as JSON |
| `--namespace NS` | limit to one namespace |

## In CI
Most teams run vedap as a pre-commit hook and again in CI, since catching the mistake before review saves a round trip. vedap is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
vedap:
  stage: test
  script:
    - vedap k8s/
```

## Configuration
Defaults can live in a `.vedap.toml` file at the repository root, which vedap reads before parsing flags.
```toml
gateway = true
json = true
```

## Limits
It does not contact the cluster. Services defined elsewhere are reported as missing.

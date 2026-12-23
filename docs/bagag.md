# bagag

bagag is a linter that checks PHP code for `==` comparisons between strings and numbers.

## Why
Loose comparison rules changed in PHP 8, so code that worked on 7.4 now behaves differently. `"abc" == 0` was true and is now false. The check lists comparisons whose result changed between versions.

## Install
```sh
composer require --dev bagag/bagag
```

## Usage
```sh
bagag src/
bagag --target 8.2 app/
```
```php
$report = \Bagag\Checker::loose_compare("src");
foreach ($report->findings() as $f) {
    echo $f->line(), " ", $f->message(), PHP_EOL;
}
```
A non-zero exit from bagag means it detected at least one problem, so a CI step fails without extra glue. Paths in the report are relative to the working directory, which keeps CI logs short.

## Example
A run of `bagag src/` that catches the mistake shows:
```
src/Auth/Token.php:31  $input == 0 compares string to int; result differs between PHP 7 and 8
```

## Options
| Flag | What it does |
|---|---|
| `--target VERSION` | PHP version you run |
| `--json` | output findings as JSON |
| `--all` | flag every loose comparison |

## In CI
Running bagag in a pull request job keeps these problems out of the main branch without anyone having to remember the rule. bagag is quick enough to run on every push, and it only reads files, so it never changes what it audits.
```yaml
bagag:
  stage: test
  script:
    - bagag src/
```

## Configuration
Defaults can live in a `.bagag.toml` file at the repository root, which bagag reads before parsing flags.
```toml
target = "8.2"
json = true
all = true
```

## Limits
Types are inferred from docblocks and literals only.

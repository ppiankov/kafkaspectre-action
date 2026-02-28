# KafkaSpectre Action

GitHub Action for [KafkaSpectre](https://github.com/ppiankov/kafkaspectre) — audit Kafka clusters for unused topics, consumer group drift, and configuration issues.

## What it does

- Downloads KafkaSpectre binary (auto-detects latest version)
- Audits Kafka clusters for unused topics and configuration issues
- Supports SASL authentication and TLS
- Optionally uploads SARIF results to GitHub Security tab
- Propagates normalized exit codes for CI/CD visibility

## What it does NOT do

- Does not delete topics or mutate Kafka cluster state
- Does not manage brokers, ACLs, or consumer groups
- Does not replace Kafka monitoring or lag alerting systems

## Usage

### Basic audit

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9092
```

### With SASL auth

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9092
    auth-mechanism: SCRAM-SHA-256
    username: ${{ secrets.KAFKA_USERNAME }}
    password: ${{ secrets.KAFKA_PASSWORD }}
```

### With TLS

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9093
    tls: 'true'
    tls-ca: /etc/ssl/certs/kafka-ca.pem
```

### SARIF upload to GitHub Security tab

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9092
    format: sarif
    upload-sarif: 'true'
```

### Exclude internal topics

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9092
    exclude-internal: 'true'
    exclude-topics: _confluent-*,tmp-*
```

### Pin to specific version

```yaml
- uses: ppiankov/kafkaspectre-action@v1
  with:
    bootstrap-server: kafka:9092
    version: '0.2.0'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `bootstrap-server` | Yes | — | Kafka bootstrap server(s), host:port (comma-separated for multiple) |
| `auth-mechanism` | No | — | SASL mechanism: `PLAIN`, `SCRAM-SHA-256`, `SCRAM-SHA-512` |
| `username` | No | — | SASL username |
| `password` | No | — | SASL password |
| `tls` | No | `false` | Enable TLS |
| `tls-ca` | No | — | Path to TLS CA certificate |
| `format` | No | `text` | Output format: `text`, `json`, `sarif`, or `spectrehub` |
| `exclude-internal` | No | `false` | Exclude internal topics such as `__consumer_offsets` |
| `exclude-topics` | No | — | Topic names/globs to exclude (comma-separated) |
| `timeout` | No | `10s` | Kafka query timeout |
| `version` | No | `latest` | KafkaSpectre version (e.g., `0.2.0`) |
| `args` | No | — | Additional arguments passed to `kafkaspectre audit` |
| `upload-sarif` | No | `false` | Upload SARIF to GitHub Security tab (requires `format: sarif`) |

## Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Normalized action exit code (`0`=ok, `1`=findings, `2`=error) |
| `report-path` | Path to generated report file (`json`, `sarif`, or `spectrehub` formats) |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Audit completed with no findings |
| 1 | Findings detected; action emits a warning and continues |
| 2 | Configuration, connection, or execution error; action fails |

## License

MIT

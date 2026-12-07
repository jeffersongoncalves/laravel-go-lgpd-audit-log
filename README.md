![Laravel Go LGPD Audit Log](banners/laravel-go-lgpd-audit-log.png)

# Laravel Go LGPD Audit Log

[![Release](https://img.shields.io/github/v/release/jeffersongoncalves/laravel-go-lgpd-audit-log?style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-audit-log/releases)
[![Tests](https://img.shields.io/github/actions/workflow/status/jeffersongoncalves/laravel-go-lgpd-audit-log/tests.yml?branch=main&label=tests&style=flat-square)](https://github.com/jeffersongoncalves/laravel-go-lgpd-audit-log/actions/workflows/tests.yml)
[![License](https://img.shields.io/github/license/jeffersongoncalves/laravel-go-lgpd-audit-log?style=flat-square)](LICENSE.md)

LGPD audit trail (art. 37, art. 6 X) for [Laravel for Go](https://go.laravel.com): who viewed, changed, deleted or anonymized personal data. Column names only, never values; append-only and hash-chained in the [laravel-go-privacy](https://github.com/jeffersongoncalves/laravel-go-privacy) engine's `privacy_audit_logs`, so `lgpd:audit-verify` finds an entry altered, removed from the middle or inserted.

Go port of [jeffersongoncalves/laravel-lgpd-audit-log](https://github.com/jeffersongoncalves/laravel-lgpd-audit-log).

> Laravel for Go is in beta (0.x). This module follows it and may break with it until 1.0.

## Installation

```bash
go get github.com/jeffersongoncalves/laravel-go-lgpd-audit-log
```

```go
laravel.Options{
	Packages: []laravel.Package{
		lgpd.New(func(cfg *privacy.Config) { cfg.Models = ... }), // the declared personal data
		lgpdauditlog.New(),                                      // lgpd:audit-verify
	},
}
```

The chain is keyed with `LGPD_HASH_KEY` (then `PRIVACY_HASH_KEY`, then `APP_KEY`).

## Usage

Anonymizations (DSAR erasure, retention) are logged by the engine on its own. Log the rest where it happens:

```go
ana := privacy.NewSubject("Customer", customer.ID)

entry, err := lgpdauditlog.Viewed(r, ana, "Support ticket #42") // every declared column
entry.Actor = &staff
lgpdauditlog.Record(r, entry.Request(r))                        // + IP and user agent

if entry, ok, err := lgpdauditlog.Updated(r, ana, "email", "updated_at"); ok { // only "email" counts
	lgpdauditlog.Record(r, entry)
}
lgpdauditlog.Record(r, lgpdauditlog.Deleted(ana))
lgpdauditlog.Record(r, privacy.Entry{Action: "shared", Subject: &ana, Purpose: "payment processor"})

lgpdauditlog.Verify(r) // id of the first broken entry, 0 when intact
```

```bash
your-app lgpd:audit-verify
```

Errors come back as `error` (undeclared model, no hash key, query errors). Differences from the PHP package: no model trait or observers (call the helpers), and the log lives in the engine's table.

## Testing

```bash
go test ./...
```

## License

The MIT License (MIT). See [LICENSE](LICENSE.md).

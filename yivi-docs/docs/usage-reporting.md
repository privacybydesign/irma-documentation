---
title: Usage reporting
toc_max_heading_level: 4
---

Verifiers report how many sessions they handle to the [Yivi Portal](https://portal.yivi.app). The Portal then shows your organization how many successful verifications it performed, per day or per month. A report holds counts only, never attribute values or other personal data.

How you set this up depends on the protocol your verifier uses:

* **[IRMA](#usage-reporting-for-irma)**: your [IRMA server](irma-server.md) counts its sessions and sends the reports for you. You only give it a key and register that key in the Portal.
* **[OpenID4VP](#usage-reporting-for-openid4vp)**: your verifier backend counts its sessions and sends the reports to the Portal's usage API itself.

Both sign their reports with an account key that you register with your organization in the Portal, and both show up on the same Usage page. If you use both protocols, set up both.

## Usage reporting for IRMA

Your [IRMA server](irma-server.md) can report how many disclosure and signing sessions it handles. This replaces the old way the IRMA server reported on itself, which sent the admin email address (`--email`) and a version ping.

To set it up, you do three things:

1. Give the server an **account key** that it keeps across restarts.
2. **Register** the public part of that key with your organization in the Yivi Portal.
3. Restart the server and **check the logs**.

You don't need a database or Redis for this. You also don't need to change your session requests or your frontend.

### What is reported

The server counts every IRMA session that reaches a final status. The counts are grouped by:

| Field | Values |
|---|---|
| Day | The UTC date the session ended |
| Requestor | The name of the [authenticated requestor](irma-server.md#requestor-authentication) that started the session |
| Action | `disclosing` or `signing` (and `issuing`, see [counting issuance](#counting-issuance)) |
| Outcome | `done`, `cancelled`, `failed` or `timeout` |
| Credential type | For `done`: the credential types that were actually disclosed. For the other outcomes: the credential types the request asked for. |

Every 5 minutes the server puts the counts of that interval into a report. It signs the report with its account key and sends it to the Portal. Each report also holds the irmago version, a name for the server instance, and a run ID and sequence number. With the run ID and sequence number, the Portal can tell when a report is missing.

The server **never** sends attribute values, session tokens, IP addresses or other personal data. A report only tells the Portal that, for example, requestor `webshop` completed 42 disclosures of `pbdf.sidn-pbdf.email` on a given day.

The IRMA server does not count OpenID4VP sessions. Report those from your verifier backend, see [Usage reporting for OpenID4VP](#usage-reporting-for-openid4vp).

### Before you start

* Your organization must be **verified** in the Yivi Portal. You can only register usage keys for a verified organization. If your organization is not verified yet, the Usage page in the Portal says so instead of showing the keys and the chart.
* You must be able to manage your organization in the Portal.
* Your server must run an irmago version that supports usage reporting. Run `yivi irma server -h` and look for the `--usage-reporting-*` flags.
* The server must be able to make outgoing HTTPS requests to `https://api.yivi.app`. If it uses an [outgoing HTTP proxy](irma-server.md#outgoing-http-proxies), set `HTTPS_PROXY`. The reporter uses it, and it respects `NO_PROXY`.
* On irmago 1.5.0, also set `--usage-reporting-portal-url https://api.yivi.app/usage/v1/directory`. The default of that version points to the wrong address, so its reports never arrive.

### Step 1: create the account key

Each server signs its reports with an ES256 (P-256) account key. The key must survive restarts, because the Portal knows your server by it. You can store the key in one of two ways.

**Option A: a state directory (recommended for a single server).** The server creates the key in this directory the first time it needs one. It also writes reports that it could not send yet to the directory, so they survive a restart.

```shell
yivi irma server usage keygen --usage-reporting-state-dir /var/lib/irma/usage
```

**Option B: a key file you manage yourself**, for example a Kubernetes secret or a file from your secrets manager. The key must be a PEM-encoded P-256 private key in SEC 1 (`EC PRIVATE KEY`) format, as `openssl ecparam` creates it:

```shell
openssl ecparam -name prime256v1 -genkey -noout -out usage-account.key
yivi irma server usage keygen --usage-reporting-account-key-file usage-account.key
```

Either way, `usage keygen` prints the public key and its JWK thumbprint:

```text
-----BEGIN PUBLIC KEY-----
MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAE...
-----END PUBLIC KEY-----
JWK thumbprint: 3q2-7wK1h1nZ...
```

Keep this output. You paste it into the Portal in the next step. You can run `usage keygen` again at any time: it loads the existing key and prints the same output.

:::warning
The private key (`account.key` in the state directory, or your key file) is what proves to the Portal that reports come from your organization. Treat it like any other secret. Don't commit it to version control and don't bake it into a container image.
:::

### Step 2: register the key in the Yivi Portal

1. Log in to the [Yivi Portal](https://portal.yivi.app).
2. Click your profile and pick your organization.
3. Select **Usage**.
4. Click **Register key**.
5. Paste the **full output** of `yivi irma server usage keygen` into the **Public key** field. The thumbprint line is fine to include.
6. Optionally, add a **Label** such as `production` or `acceptance`, so you can tell your keys apart later.
7. Click **Register**.

The key now shows up in the list as **Active**, with its thumbprint and the date you registered it. Check that the thumbprint matches the one `usage keygen` printed.

### Step 3: configure and start the server

Start the server with the same key setting you used for `usage keygen`:

```shell
yivi irma server --production \
  --usage-reporting-state-dir /var/lib/irma/usage \
  ...
```

In [production mode](irma-server.md#production-mode), setting a state directory or key file is enough to turn reporting on. The server then sends its reports to the Yivi Portal by default.

Like every other option, these can also be set as environment variables or in a configuration file:

```shell
IRMASERVER_USAGE_REPORTING_STATE_DIR=/var/lib/irma/usage
```

```json
{
  "production": true,
  "usage_reporting_state_dir": "/var/lib/irma/usage"
}
```

#### Check that it works

At startup the server checks with the Portal that its key is registered. If it is, the server logs:

```text
Usage reporting account key is registered in the Yivi Portal  thumbprint=3q2-7wK1h1nZ...
```

After the first interval (5 minutes by default) you will see `Sent usage report to the Yivi Portal` in the log. The first verifications then appear in the **Successful verifications** chart on the Usage page.

If you start the server before you register the key, it logs an error with the public key and thumbprint to register. The server **keeps running**. It checks again every hour, holds on to the counts, and sends them once you have registered the key.

### Configuration reference

| Flag | Environment variable | Default | Description |
|---|---|---|---|
| `--usage-reporting-state-dir` | `IRMASERVER_USAGE_REPORTING_STATE_DIR` | | Directory for the account key (`account.key`) and for reports that have not been sent yet. |
| `--usage-reporting-account-key-file` | `IRMASERVER_USAGE_REPORTING_ACCOUNT_KEY_FILE` | `account.key` in the state dir | PEM file with the P-256 account key. If set, this file is used and must exist. |
| `--usage-reporting-server-instance` | `IRMASERVER_USAGE_REPORTING_SERVER_INSTANCE` | hostname | Name of this server instance in the reports. Useful to tell replicas apart. |
| `--usage-reporting-interval` | `IRMASERVER_USAGE_REPORTING_INTERVAL` | `5m` | How often the counts are put into a report. Must be between `1m` and `6h`. |
| `--usage-reporting-count-issuance` | `IRMASERVER_USAGE_REPORTING_COUNT_ISSUANCE` | `false` | Also count issuance sessions. |
| `--usage-reporting-portal-url` | `IRMASERVER_USAGE_REPORTING_PORTAL_URL` | `https://api.yivi.app/usage/v1/directory` in production mode | Usage directory URL of the Portal. Outside production mode, setting this turns reporting on. |
| `--usage-reporting-disabled` | `IRMASERVER_USAGE_REPORTING_DISABLED` | `false` | Turn usage reporting off, also in production mode. Only meant for Yivi's own internal services. |

#### When is reporting on?

| Mode | Configuration | Result |
|---|---|---|
| Production | State dir or key file set | Reports to the Yivi Portal |
| Production | Nothing set | No reporting, with a warning at startup |
| Production | `--usage-reporting-disabled` | No reporting, with a warning at startup |
| Development | Nothing set | No reporting |
| Development | `--usage-reporting-portal-url` set | Reports to that URL (needs a state dir or key file too) |

:::note
For now, a production server without usage reporting still starts and only logs a warning:
`Usage reporting to the Yivi Portal is not configured. ... this will become required in a future version.`
A future major version will require it, so set it up now.
:::

### Deployment notes

#### Docker

Mount the state directory as a volume, so the key and the unsent reports survive when the container is recreated. The `ghcr.io/privacybydesign/yivi` image runs as user `irma` (UID 1000), so first make the new volume writable for that user. Then run `usage keygen` against the same volume:

```shell
docker volume create yivi-usage
docker run --rm -v yivi-usage:/usage alpine chown 1000:1000 /usage

docker run --rm -v yivi-usage:/usage ghcr.io/privacybydesign/yivi:latest \
  irma server usage keygen --usage-reporting-state-dir /usage

docker run -d -v yivi-usage:/usage -p 8088:8088 ghcr.io/privacybydesign/yivi:latest \
  irma server --production --usage-reporting-state-dir /usage ...
```

#### Kubernetes and multiple replicas

If you run several replicas of the same server, you can either:

* **share one key**: store it in a secret, mount it in every pod and set `--usage-reporting-account-key-file`. Register that one key in the Portal. Each replica reports under its own server instance name (the pod hostname by default) and run ID, so their counts are added up, not overwritten. Or
* **give each server its own key** and register each one. This is useful when you want to deactivate one server without affecting the others, for example to keep acceptance and production apart.

With only a key file and no state directory, reports that haven't been sent yet are kept **in memory**. A restart while the Portal is unreachable loses those counts. If that matters to you, also give each pod a persistent `--usage-reporting-state-dir`.

#### Redis (stateless mode)

Usage reporting also works in [stateless mode](irma-server.md#stateless-mode). Completed sessions (`done`) are counted exactly. Timeouts are counted on a best-effort basis: if Redis lets a session expire before anyone reads it, that timeout is not counted.

#### Graceful shutdown

On a clean stop (`SIGTERM`/`SIGINT`) the server seals the open counts into a final report and tries to send it within 10 seconds. If the server is killed or crashes, the Portal sees a gap in that run's sequence numbers. The Usage page then notes that the numbers may be incomplete.

### Resilience

Usage reporting never stops your server from handling sessions:

* **Portal down or unreachable**: reports wait in an outbox and are retried with exponential backoff, from 30 seconds up to 1 hour. Every report has a unique ID, so a retry is never counted twice.
* **Key not registered, or deactivated**: the server logs this, keeps counting and checks again every hour.
* **Long outage**: the outbox holds up to one week of reports at the default interval. When it is full, counts keep adding up in the current interval instead of being dropped.

### Counting issuance

By default only disclosure and signing sessions are counted. If you also want issuance sessions in your reports, add `--usage-reporting-count-issuance`. The credential types counted for a completed issuance session are the ones that were issued, plus any that were disclosed during it.

### Managing keys in the Portal

The **Usage keys** list on the Usage page shows every key with its label, thumbprint, registration date and status.

* **Rotating a key**: create a new key (a new state dir or key file), register it, switch the server over, and then deactivate the old key.
* **Deactivating a key**: click **Deactivate** next to it. The Portal no longer accepts reports signed with that key. Reports it already received are kept, so your history stays intact.

### Using the Go library

If you embed the server with the [`irmaserver` library](irma-server-lib.md), configure reporting through `UsageReporting` on `server.Configuration`:

```go
import (
	"github.com/privacybydesign/irmago/irma/server"
	"github.com/privacybydesign/irmago/irma/server/usage"
)

conf := &server.Configuration{
	Production: true,
	UsageReporting: &usage.Settings{
		StateDir: "/var/lib/irma/usage",
	},
	// ...
}
```

The same rules apply as for the `irma server` command. Call `Stop()` on the `irmaserver.Server` when you shut down, so the final report is sent. To create or inspect the key, use `usage.LoadOrCreateKey`, `usage.PublicKeyPEM` and `usage.Thumbprint`, or run `yivi irma server usage keygen` with the same state dir.

## Usage reporting for OpenID4VP

An [OpenID4VP verifier](openid4vp-verifier-integration.md) is your own backend, not the IRMA server, so nothing counts its sessions for you. Your verifier backend, or a program next to it, does what the IRMA server does: it keeps an account key, counts sessions, and posts signed reports to the Portal's usage API.

As for IRMA, your organization must be **verified** in the Yivi Portal, and your backend must be able to make outgoing HTTPS requests to `https://api.yivi.app`.

### Create and register the key

Create a P-256 key and print its public key:

```shell
openssl ecparam -name prime256v1 -genkey -noout -out usage-account.key
openssl ec -in usage-account.key -pubout
```

Register the public key (`-----BEGIN PUBLIC KEY-----`) on the Usage page of the Portal, in the same way as [for an IRMA server](#step-2-register-the-key-in-the-yivi-portal). [Managing keys in the Portal](#managing-keys-in-the-portal) works the same too. Treat the private key like any other secret.

### What to count

Count every OpenID4VP session that reaches a final status, grouped by:

| Field | Value for an OpenID4VP session |
|---|---|
| Day | The UTC date the session ended |
| Requestor | A name you choose for the application that started the session |
| Host | The hostname of your verifier backend that the Yivi app connects to, as in the `request_uri` |
| Action | `disclosing` |
| Outcome | `done`: you received and verified the `vp_token`. `cancelled`: the Yivi app answered with an error, for example because the user refused. `failed`: the response did not verify. `timeout`: the session expired without a response. |
| Credential type | For `done`: the credentials that were presented. For the other outcomes: the credentials your DCQL query asked for. Use the `vct` of an SD-JWT VC or the docType of an mdoc, for example `pbdf.sidn-pbdf.email`. |

### The usage API

The API is shaped like ACME ([RFC 8555](https://www.rfc-editor.org/rfc/rfc8555)). You start at the directory, `https://api.yivi.app/usage/v1/directory`, and take the other URLs from the responses. Do not hard-code them.

| Step | Request | Response |
|---|---|---|
| 1. Directory | `GET` the directory URL | JSON with the `newNonce` and `newAccount` URLs |
| 2. Nonce | `HEAD` the `newNonce` URL | A nonce in the `Replay-Nonce` header |
| 3. Account | `POST` to the `newAccount` URL, signed with `jwk`, with payload `{"onlyReturnExisting": true}` | `200`, with your account URL in the `Location` header |
| 4. Report | `POST` to the account URL followed by `/reports`, signed with `kid`, with a report as payload | `201` when the report was stored, `200` when the Portal already had it |

You do steps 1 to 3 once per process. After that, you only repeat step 4.

Every `POST` body is a flattened JWS ([RFC 7515](https://www.rfc-editor.org/rfc/rfc7515)): a JSON object with the base64url-encoded (unpadded) members `protected`, `payload` and `signature`. The protected header holds:

| Member | Value |
|---|---|
| `alg` | `ES256`. The signature is the 32-byte `r` followed by the 32-byte `s`, not ASN.1 DER. |
| `nonce` | A nonce you have not used before. Every response of the API, also an error, has a new one in its `Replay-Nonce` header, so you only need step 2 for your first request. A nonce is valid for one hour. |
| `url` | The URL you post to. |
| `jwk` | Only in step 3: your public key as a JWK (`kty`, `crv`, `x`, `y`). The Portal finds your key by it. A key is never registered through the API. |
| `kid` | Only in step 4: your account URL. |

Errors are problem documents ([RFC 7807](https://www.rfc-editor.org/rfc/rfc7807)) with a `type` and a `detail`:

| Type | Meaning |
|---|---|
| `urn:yivi:usage:error:badNonce` | The nonce is unknown, used or expired. Sign the request again with the nonce of this response. |
| `urn:yivi:usage:error:keyNotRegistered` | The key is not registered in the Portal, or it was deactivated. |
| `urn:yivi:usage:error:unauthorized` | The signature, `url` or `kid` is wrong, or the key was deactivated. |
| `urn:yivi:usage:error:malformed` | The request is not a valid JWS, or the report is invalid. The `detail` says what is wrong. |
| `urn:yivi:usage:error:badSignatureAlgorithm` | The key or `alg` is not ES256 (P-256). |

:::note
These reporting endpoints are not listed in the [Portal API reference](https://api.yivi.app/redoc/). That reference lists the endpoints the Usage page of the Portal itself uses, as a logged-in maintainer of your organization: to [list](https://api.yivi.app/redoc/#operation/v1_organizations_usage-keys_list), [register](https://api.yivi.app/redoc/#operation/v1_organizations_usage-keys_create) and [deactivate](https://api.yivi.app/redoc/#operation/v1_organizations_usage-keys_delete) keys, and to read back the usage [per day](https://api.yivi.app/redoc/#operation/v1_organizations_usage_list) or [per month](https://api.yivi.app/redoc/#operation/v1_organizations_usage_monthly_list).
:::

### The report

```json
{
  "schema": 1,
  "report_id": "9c1f0e5a7b2d4c6e8f3a1b5d7e9c2a4f",
  "server_instance": "verifier-1",
  "run_id": "4b8e2d6a1c9f3e7b5a0d8c2f6e4b1a9d",
  "sequence": 1,
  "final": false,
  "irmago_version": "my-verifier/0.1",
  "heartbeat_seconds": 3600,
  "period": { "from": "2026-10-29T14:05:00Z", "to": "2026-10-29T14:10:00Z" },
  "sessions": [
    { "day": "2026-10-29", "requestor": "webshop", "host": "verifier.example.com",
      "action": "disclosing", "outcome": "done", "count": 12 }
  ],
  "disclosures": [
    { "day": "2026-10-29", "requestor": "webshop", "host": "verifier.example.com",
      "action": "disclosing", "credential_type": "pbdf.sidn-pbdf.email",
      "outcome": "done", "count": 12 }
  ]
}
```

| Field | Description |
|---|---|
| `schema` | Always `1`. |
| `report_id` | A random ID for this report, at most 64 characters. When you send a report again, keep its ID: the Portal stores a report once per ID. |
| `server_instance` | A name for the reporting instance, to tell replicas apart. |
| `run_id` | A random ID that you pick when your process starts and use until it stops. |
| `sequence` | The number of the report within its run: `1`, `2`, `3`, and so on. The Portal treats a skipped number as a missing report. |
| `final` | `true` on the last report of a run, when your process stops cleanly. A run that ends without a final report counts as interrupted. |
| `irmago_version` | The name and version of your software, at most 50 characters. |
| `heartbeat_seconds` | The longest time between two reports of this run, at most one week. Optional, but see below. |
| `period` | The interval the counts are from, as timestamps with a time zone. |
| `sessions` | One row per day, requestor, host, action and outcome, with the number of sessions. Count every session in exactly one row. |
| `disclosures` | The same, per credential type: the sessions that disclosed that type (outcome `done`) or asked for it (other outcomes). A session with three credential types is in three rows. |

The values of `day`, `requestor`, `host`, `action`, `outcome` and `credential_type` are those of [What to count](#what-to-count). `host` is optional, but the Portal uses it to see which of your hostnames report.

A few rules keep your numbers complete:

* **Send a report at least once per `heartbeat_seconds`**, with empty `sessions` and `disclosures` when there was nothing to count. If you leave `heartbeat_seconds` out, the Portal cannot tell a quiet period from an outage, and the Usage page notes that the numbers may be incomplete.
* **Keep a report until the Portal answers `200` or `201`**, and retry it with the same `report_id` and `sequence`. Store unsent reports on disk if they must survive a restart.
* **Report counts, never personal data.** Do not send attribute values, session tokens or IP addresses.

### Example in Go

This program uses only the Go standard library. `keygen` creates a key and prints the public key to register. `report` looks up the account and sends one sample report.

```shell
go run . keygen usage-account.key
YIVI_USAGE_DIRECTORY=https://api.yivi.app/usage/v1/directory go run . report usage-account.key
```

```go title="main.go"
// Reports the usage of an OpenID4VP verifier to the Yivi Portal.
//
// The usage API is ACME-shaped (RFC 8555): every POST is a flattened JWS, signed with an
// ES256 key, carrying a single-use nonce and the request URL in its protected header.
//
//	go run . keygen usage-account.key        # once; register the printed public key in the Portal
//	go run . report usage-account.key        # send one sample report
//
// Standard library only.
package main

import (
	"bytes"
	"crypto/ecdsa"
	"crypto/elliptic"
	"crypto/rand"
	"crypto/sha256"
	"crypto/x509"
	"encoding/base64"
	"encoding/hex"
	"encoding/json"
	"encoding/pem"
	"errors"
	"fmt"
	"io"
	"log"
	"net/http"
	"os"
	"time"
)

// ---- The report (schema 1) -------------------------------------------------------------

type Period struct {
	From time.Time `json:"from"`
	To   time.Time `json:"to"`
}

// SessionCount: how many sessions ended with this outcome. Every session is counted once.
type SessionCount struct {
	Day       string `json:"day"`            // YYYY-MM-DD (UTC) the session ended
	Requestor string `json:"requestor"`      // your own name for the application, max 255
	Host      string `json:"host,omitempty"` // hostname of the verifier backend the Yivi app connected to
	Action    string `json:"action"`         // disclosing
	Outcome   string `json:"outcome"`        // done | cancelled | failed | timeout
	Count     int64  `json:"count"`
}

// DisclosureCount: how many of those sessions disclosed (done) or asked for (other outcomes)
// one credential type. A session with three credential types is in three of these rows.
type DisclosureCount struct {
	Day            string `json:"day"`
	Requestor      string `json:"requestor"`
	Host           string `json:"host,omitempty"`
	Action         string `json:"action"`
	CredentialType string `json:"credential_type"` // vct or doctype, e.g. pbdf.sidn-pbdf.email
	Outcome        string `json:"outcome"`
	Count          int64  `json:"count"`
}

type Report struct {
	Schema         int    `json:"schema"`          // always 1
	ReportID       string `json:"report_id"`       // random per report; a re-send is deduplicated on it
	ServerInstance string `json:"server_instance"` // stable name of this reporter
	RunID          string `json:"run_id"`          // random per process start
	Sequence       int64  `json:"sequence"`        // 1, 2, 3, ... within a run, without holes
	Final          bool   `json:"final"`           // true on the last report of a clean shutdown
	// The Portal's name for the reporter's software version (max 50 characters).
	IrmagoVersion string `json:"irmago_version"`
	// The longest you stay silent, also without sessions. Leave it out and the Portal cannot
	// tell a quiet period from an outage, and marks the month incomplete (no_heartbeat).
	HeartbeatSeconds int               `json:"heartbeat_seconds,omitempty"`
	Period           Period            `json:"period"`
	Disclosures      []DisclosureCount `json:"disclosures"`
	Sessions         []SessionCount    `json:"sessions"`
}

// ---- The client ------------------------------------------------------------------------

type Client struct {
	Directory string // e.g. https://portal.yivi.app/usage/v1/directory
	Key       *ecdsa.PrivateKey
	HTTP      *http.Client

	newNonceURL, newAccountURL string
	accountURL                 string // the "kid": identifies the registered key
	nonce                      string // from the last response, good for one request
}

type Problem struct {
	Status int
	Type   string `json:"type"`
	Detail string `json:"detail"`
}

func (p *Problem) Error() string { return fmt.Sprintf("%d %s: %s", p.Status, p.Type, p.Detail) }

func b64(b []byte) string { return base64.RawURLEncoding.EncodeToString(b) }

// jwk returns the public key as a JWK. x and y are always 32 bytes, left-padded.
func (c *Client) jwk() (map[string]string, error) {
	pub, err := c.Key.PublicKey.ECDH()
	if err != nil {
		return nil, err
	}
	point := pub.Bytes() // 0x04 || X (32) || Y (32)
	return map[string]string{"kty": "EC", "crv": "P-256", "x": b64(point[1:33]), "y": b64(point[33:65])}, nil
}

// discover reads the directory and looks up the account of the registered key.
func (c *Client) discover() error {
	resp, err := c.HTTP.Get(c.Directory)
	if err != nil {
		return err
	}
	defer resp.Body.Close()
	var dir struct{ NewNonce, NewAccount string }
	if resp.StatusCode != http.StatusOK {
		return fmt.Errorf("directory: %s", resp.Status)
	}
	if err := json.NewDecoder(resp.Body).Decode(&dir); err != nil {
		return err
	}
	c.newNonceURL, c.newAccountURL = dir.NewNonce, dir.NewAccount

	// Keys are registered in the Portal, never by the client: only onlyReturnExisting works.
	resp, err = c.post(c.newAccountURL, map[string]bool{"onlyReturnExisting": true}, true)
	if err != nil {
		return fmt.Errorf("account lookup: %w", err) // keyNotRegistered: register the key first
	}
	resp.Body.Close()
	c.accountURL = resp.Header.Get("Location")
	if c.accountURL == "" {
		return errors.New("account lookup: no Location header")
	}
	return nil
}

// Send posts a report. 201 = stored, 200 = the Portal already had this report_id.
// On an error the report must be kept and sent again later, with the same report_id.
func (c *Client) Send(r Report) (stored bool, err error) {
	if c.accountURL == "" {
		if err := c.discover(); err != nil {
			return false, err
		}
	}
	resp, err := c.post(c.accountURL+"/reports", r, false)
	if err != nil {
		return false, err
	}
	resp.Body.Close()
	return resp.StatusCode == http.StatusCreated, nil
}

// post signs the payload and sends it, once more with a fresh nonce if the nonce was refused.
func (c *Client) post(url string, payload any, withJWK bool) (*http.Response, error) {
	for attempt := 0; ; attempt++ {
		resp, err := c.postOnce(url, payload, withJWK)
		var problem *Problem
		if attempt == 0 && errors.As(err, &problem) && problem.Type == "urn:yivi:usage:error:badNonce" {
			continue
		}
		return resp, err
	}
}

func (c *Client) postOnce(url string, payload any, withJWK bool) (*http.Response, error) {
	if c.nonce == "" {
		resp, err := c.HTTP.Head(c.newNonceURL)
		if err != nil {
			return nil, err
		}
		resp.Body.Close()
		c.nonce = resp.Header.Get("Replay-Nonce")
	}
	// The first request carries the public key (jwk); all later ones the account URL (kid).
	protected := map[string]any{"alg": "ES256", "nonce": c.nonce, "url": url}
	c.nonce = ""
	if withJWK {
		jwk, err := c.jwk()
		if err != nil {
			return nil, err
		}
		protected["jwk"] = jwk
	} else {
		protected["kid"] = c.accountURL
	}
	protectedJSON, err := json.Marshal(protected)
	if err != nil {
		return nil, err
	}
	payloadJSON, err := json.Marshal(payload)
	if err != nil {
		return nil, err
	}
	protected64, payload64 := b64(protectedJSON), b64(payloadJSON)

	// ES256 in JWS is r || s, each 32 bytes big-endian: not the ASN.1 DER Go's SignASN1 gives.
	digest := sha256.Sum256([]byte(protected64 + "." + payload64))
	r, s, err := ecdsa.Sign(rand.Reader, c.Key, digest[:])
	if err != nil {
		return nil, err
	}
	signature := make([]byte, 64)
	r.FillBytes(signature[:32])
	s.FillBytes(signature[32:])

	body, _ := json.Marshal(map[string]string{
		"protected": protected64, "payload": payload64, "signature": b64(signature),
	})
	resp, err := c.HTTP.Post(url, "application/jose+json", bytes.NewReader(body))
	if err != nil {
		return nil, err
	}
	c.nonce = resp.Header.Get("Replay-Nonce") // every response hands out the next nonce
	if resp.StatusCode >= 300 {
		defer resp.Body.Close()
		problem := &Problem{Status: resp.StatusCode}
		raw, _ := io.ReadAll(io.LimitReader(resp.Body, 1<<16))
		if json.Unmarshal(raw, problem) != nil {
			problem.Detail = string(raw)
		}
		return nil, problem
	}
	return resp, nil
}

// ---- Keys ------------------------------------------------------------------------------

func keygen(path string) error {
	key, err := ecdsa.GenerateKey(elliptic.P256(), rand.Reader)
	if err != nil {
		return err
	}
	der, err := x509.MarshalECPrivateKey(key)
	if err != nil {
		return err
	}
	private := pem.EncodeToMemory(&pem.Block{Type: "EC PRIVATE KEY", Bytes: der})
	// O_EXCL: never overwrite a key that may already be registered.
	f, err := os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_EXCL, 0o600)
	if err != nil {
		return err
	}
	if _, err := f.Write(private); err != nil {
		return err
	}
	if err := f.Close(); err != nil {
		return err
	}
	public, err := x509.MarshalPKIXPublicKey(&key.PublicKey)
	if err != nil {
		return err
	}
	fmt.Println("Register this public key with your organization in the Yivi Portal:")
	fmt.Print(string(pem.EncodeToMemory(&pem.Block{Type: "PUBLIC KEY", Bytes: public})))
	return nil
}

func loadKey(path string) (*ecdsa.PrivateKey, error) {
	raw, err := os.ReadFile(path)
	if err != nil {
		return nil, err
	}
	block, _ := pem.Decode(raw)
	if block == nil {
		return nil, errors.New("not a PEM file")
	}
	return x509.ParseECPrivateKey(block.Bytes)
}

func randomID() string {
	b := make([]byte, 16)
	rand.Read(b)
	return hex.EncodeToString(b)
}

// ---- Example ---------------------------------------------------------------------------

func main() {
	if len(os.Args) != 3 {
		log.Fatal("usage: usage-reporter keygen|report <key.pem>")
	}
	if os.Args[1] == "keygen" {
		if err := keygen(os.Args[2]); err != nil {
			log.Fatal(err)
		}
		return
	}

	key, err := loadKey(os.Args[2])
	if err != nil {
		log.Fatal(err)
	}
	directory := os.Getenv("YIVI_USAGE_DIRECTORY")
	if directory == "" {
		log.Fatal("set YIVI_USAGE_DIRECTORY, e.g. https://<portal>/usage/v1/directory")
	}
	client := &Client{Directory: directory, Key: key, HTTP: &http.Client{Timeout: 30 * time.Second}}

	// In a real integration: count sessions in memory (or in your database) as they end, and
	// every few minutes seal the counts of that interval into one report.
	now := time.Now().UTC()
	day := now.Format(time.DateOnly)
	report := Report{
		Schema:           1,
		ReportID:         randomID(),
		ServerInstance:   "verifier-1",
		RunID:            randomID(), // keep it for as long as the process runs
		Sequence:         1,          // +1 for every next report of this run
		Final:            true,       // this sample sends one report and stops
		IrmagoVersion:    "my-verifier/0.1",
		HeartbeatSeconds: 3600,
		Period:           Period{From: now.Add(-5 * time.Minute), To: now},
		Sessions: []SessionCount{
			{Day: day, Requestor: "webshop", Host: "verifier.example.com", Action: "disclosing", Outcome: "done", Count: 12},
			{Day: day, Requestor: "webshop", Host: "verifier.example.com", Action: "disclosing", Outcome: "cancelled", Count: 2},
		},
		Disclosures: []DisclosureCount{
			{Day: day, Requestor: "webshop", Host: "verifier.example.com", Action: "disclosing",
				CredentialType: "pbdf.sidn-pbdf.email", Outcome: "done", Count: 12},
			{Day: day, Requestor: "webshop", Host: "verifier.example.com", Action: "disclosing",
				CredentialType: "pbdf.sidn-pbdf.email", Outcome: "cancelled", Count: 2},
		},
	}

	stored, err := client.Send(report)
	if err != nil {
		log.Fatalf("report not accepted, keep it and send it again: %v", err)
	}
	fmt.Printf("report %s accepted (new: %v)\n", report.ReportID, stored)
}
```

In your verifier backend, add up the counts as sessions end, and put them into a report on a timer, as the IRMA server does every 5 minutes. Keep `run_id` for as long as the process runs, raise `sequence` by one for every report, and send a report with `final` set to `true` when you shut down.

Version `2.2.0` introduces support for self-signed certificates and optional certificate validation skipping.

#### Configuration Options

| Key                  | Type    | Description                                                                 |
|----------------------|---------|-----------------------------------------------------------------------------|
| `ignoreHttpsCertErrors` | `boolean` | If `true`, HTTPS requests will skip certificate validation (use with caution). |
| `trustedCert`        | `string` | Inline PEM certificate content for trusted HTTPS connections.              |

#### Example

```json
{
  "urlStatus": "https://my.local.device/status",
  "ignoreHttpsCertErrors": false,
  "trustedCert": "-----BEGIN CERTIFICATE-----\\nMIIBIjANBgkqh...\\n-----END CERTIFICATE-----"
}
```
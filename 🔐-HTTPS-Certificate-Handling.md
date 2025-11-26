Version `2.2.0` introduces support for self-signed certificates and optional **certificate validation skipping**.  
This feature is useful when connecting to local devices or APIs that don’t use certificates signed by a trusted authority.

#### ⚙️ Configuration Options

| Key                  | Type    | Description                                                                 |
|----------------------|---------|-----------------------------------------------------------------------------|
| `ignoreHttpsCertErrors` | `boolean` | If `true`, HTTPS requests will skip certificate validation (use with caution). |
| `trustedCert`        | `string` | Inline PEM certificate content for trusted HTTPS connections.              |

#### 📌 Rules & Behavior
- ignoreHttpsCertErrors
- Default: false
- If set to true, the plugin will ignore all certificate validation errors.
- **⚠️ Warning:** This disables HTTPS security checks. Use only in controlled environments (e.g., local network testing).
- `trustedCert`
  - Accepts a PEM‑formatted certificate string.
  - Allows you to **trust a specific self‑signed certificate** without disabling validation globally.
  - Recommended for production setups where devices expose HTTPS with self‑signed certs.

<br>

#### ⚙️ Config Example
```json
{
  "urlStatus": "https://my.local.device/status",
  "ignoreHttpsCertErrors": false,
  "trustedCert": "-----BEGIN CERTIFICATE-----\\nMIIBIjANBgkqh...\\n-----END CERTIFICATE-----"
}
```

#### ✅ Best Practices
- Prefer using `trustedCert` instead of `ignoreHttpsCertErrors` for better security.
- Only use `ignoreHttpsCertErrors`: true if you fully trust the device and network.
- Certificates must be provided in PEM format with proper line breaks (`\\n` escaped in JSON).
- If both options are set:
  - `trustedCert` takes precedence for validation.
  - `ignoreHttpsCertErrors: true` will still bypass validation if the certificate cannot be matched.



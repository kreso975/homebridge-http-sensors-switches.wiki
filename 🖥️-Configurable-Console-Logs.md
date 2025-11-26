Version 1.4.0 introduces a configuration option to control console logging for each accessory individually.
This provides better control over log verbosity and can improve performance by reducing unnecessary log entries.

### ⚙️ Configuration Option

| Key             | Type     | Default | Description                                                                 |
|-----------------|----------|---------|-----------------------------------------------------------------------------|
| `enableLogging` | `boolean` | `true`  | Controls console output for the accessory. If `true`, logs all events. If `false`, only warnings and errors are shown. |

### 📌 Behavior

- `"enableLogging": true` → logs **everything** (status updates, actions, and errors).  
- `"enableLogging": false` → logs **only warnings and errors**.  
- This option is **per accessory**, allowing fine‑grained control of logging.  
- Disabling logs does not affect functionality — it only reduces console output.  

🛠️ Example Config
```json
{
  "deviceType": "Outlet",
  "deviceName": "Living Room Lamp",
  "urlON": "http://IP/POWER?state=ON",
  "urlOFF": "http://IP/POWER?state=OFF",
  "enableLogging": false,
  "sharedPolling": true,
  "sharedPollingId": "nestedOutlet",
  "urlStatus": "http://IP/test/nestedJson.json",
  "stateName": "switches.switch1",
  "sharedPollingInterval": 5000
}
```

### ✅ Best Practices
- Keep `enableLogging: true` during setup and debugging to see full activity logs.  
- Switch to `enableLogging: false` for stable devices to reduce noise and improve performance.  
- Use per‑accessory configuration to fine‑tune logging — disable logs for quiet devices, keep enabled for critical ones.  
- Remember: disabling logs does not affect functionality, only console output.  
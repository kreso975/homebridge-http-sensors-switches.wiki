## <img src="https://github.com/kreso975/homebridge-http-sensors-switches/blob/latest/img/share.svg?raw=true" alt="Shared Polling" height=26 width=26 /> Shared Polling
> [!NOTE]  
> Multiple accessories can use same data source http://url/source.json  
> Enable Shared Polling under HTTP. Set Group name, Data Source URL and Update Interval for each.  
>  
> Supported Nested JSON data structure: 'switches.switch2'
  
<summary>⚙️ Parameters</summary>

```json
{
    "sharedPolling": true,
    "sharedPollingId": "Switches",
    "sharedPollingInterval": 5000, // Miliseconds - 5sec
    "urlStatus": "THIS MUST BE INSERTED FOR ALL IN SHARED POLL",
}
```  
<summary>JSON Example</summary>
  
```json
{
    "switches": {
        "switch1": 1,
        "switch2": 0
        },
    "temperature1": 12.23,
    "temperature2": 24.43
}
```  
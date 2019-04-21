```lua
node.restart()
print(node.info())
wifi.setmode(wifi.STATION) -- wait 2s
station_cfg={}
station_cfg.ssid="ssid"     -- Enter SSID here
station_cfg.pwd="password"  --Enter password here
wifi.sta.config(station_cfg)-- set ssid&pwd to config
wifi.sta.connect()          -- connect to router
print(wifi.sta.getip())
print(wifi.sta.status())
function send_http(url)
    http.get(server_link,'',function(code, data)
        if(code~=200) then
            print("HTTP request failed")
        else
            print(code, data)
        end
    end)
end
send_http("http://checkip.amazonaws.com")
```
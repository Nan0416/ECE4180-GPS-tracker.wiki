How to use the GPS tracker:

Procedure:
1. Click button-1 to start a new trip. Internally, the device sends an HTTP GET request `http://{domain}/home/startnewtrip/{deviceId}` to acquire a TripId.

2. After acquiring the TripId, the device sends its GPS location along with TripId to the server with HTTP POST request
`http://{domain}/realtime/uploadposition` with body e.g. `{lat_v: 34.23432, long_v: -62.0234, tripId: 1}`. 

(HTTP GET is also acceptable with url `http://{domain}/realtime/uploadposition/{tripId}/{lat_v}/{long_v}`)

3. When the user want to terminate this trip, the user should press the button-1 again. Internally, the device sends an HTTP GET request `http://{domain}/home/endtrip/{tripId}`
# Where?
Status indicators are # LEDs mounted inside the head. They show real time analysis data and a preview of the current led mode.

# How?
|LED index|Function|Indication explenation|
|---------|--------|-----------|
|0        |Real time beat analysis status|This LED lights up whenever the EPS sends a beat signal. See [Beat Trigger](IMU-Data-Analysis) for more info. It stays a dark red when beat detection is off|
|1        |Wifi status|Shows the status of the wifi connection. static red = connection failed, pulsing blue = connecting, static yellow = ap open, static green = connected|
|2        |        |           |
|3        |        |           |
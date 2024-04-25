# IMU
The IMU is built into the belt box of the suit which houses the electronics. It can measure gyroscopic and acceleration data. However currently only the acceleration data is used. And from that only the magnitude. It's pretty primitive atm and may be improved up on.

## In Air Detection
The ESP considers itself in the air when the magnitude of the acceleration is less than 0.7G. During a Jump ideally you'd measure 0G of acceleration. However with my measurement data this isn't the case.

### Categories
|Name|Trigger|Explenation|
|----|-------|-----------|
|In Air Start trigger|ESP detects itself as in the air 2 times in a row at least|The start time of the in air will be recorded as the first time in air was detected. Meaning if you have 2 measurements for in air the esp will know that you have already been in the air during the first measurement. However it does not consider you in air during the first measurement to correct for measurement errors|
|In Air End trigger|ESP detects itself as not in the air 2 times in a row at least|The end time of the in air will be recorded as the first time not in air was detected. Meaning if you have 2 measurements for not in air the esp will know that you have already stopped being in the air during the first measurement. However it does not consider you out of air during the first measurement to correct for measurement errors|
|In Air middle trigger|Time based|The ESP fires this trigger based on the air start trigger time and the in air duration. Meaning: `start_time + in_air_duration / 2 = in_air_middle_trigger_time`|
|Beat trigger|Time based|The ESP fires this trigger based on the in air trigger time, in air duration and time between jumps. time between jumps being the difference between in air start trigger time of the current and last detection. This time is averaged across the last 3 jumps times: `in_air_signal_time + in_air_duration / 2 + avg_jump_duration / 2 = beat_trigger_time`|
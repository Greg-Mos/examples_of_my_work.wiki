Must be run in Pythonista for iOS

```python
# Instantiate the app object
app = RunningApp()
# Monitor run. 
# Pythonista will disable screen sleep while this process is running and the device should remain unlocked for notifications to come through. 
# A verbal notification will be issued every 2 km. 
app.monitor_run(notification_distance_km=2)
```
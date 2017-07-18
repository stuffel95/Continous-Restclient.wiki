Sometimes you might have issues using the client. In that case there is a Debug mode implemented which prints out debug log messages for every action taken with the rest client. 

To use this mode simply call the following method:

```javascript
client.enableDebugMode();
```

And this to disable it:
```javascript
client.disableDebugMode();
```

The debug messages will be printed in the debug console. To see this open the console inside your browser and enable the "verbose" log level (in Chrome) or something similar to this because you won't see something on a regular loglevel.

[[Go back|getting started]] | [[Continue reading|get method]]
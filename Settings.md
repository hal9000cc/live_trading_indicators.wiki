# live_trading_indicators library settings
The settings can be obtained as dict using *config()*:
```python
import live_trading_indicators as lti
print(lti.config())
```
Result:
```
{'cache_folder': '/home/hal/.lti/data/timeframe_data', 'sources_folder': '/home/hal/.lti/data/sources', 'log_folder': '/home/hal/.lti/logs', 'endpoints_required': True, 'max_empty_bars_fraction': 0.0, 'max_empty_bars_consecutive': 0, 'restore_empty_bars': True, 'print_log': True, 'log_level': 'INFO', 'request_timeout': 10}
```
*config()* is also used to change the settings:
```python
import live_trading_indicators as lti
lti.config(request_timeout=15)
```

When creating Indicators, you can specify the settings that will be used instead of the saved ones:
```python
    indicators = lti.Indicators(test_source, time_begin, time_end, timeout=20)
```
## Settings
### cache_folder
': path.join(home_folder, 'data', 'timeframe_data'),
### sources_folder
: path.join(home_folder, 'data', 'sources'),
### log_folder
': path.join(home_folder, 'logs'),
### endpoints_required
': True,
### max_empty_bars_fraction
': 0.0,
### max_empty_bars_consecutive
': 0,
### restore_empty_bars
': True,
### print_log
': True,
### log_level
': 'INFO',
### request_timeout
': 10

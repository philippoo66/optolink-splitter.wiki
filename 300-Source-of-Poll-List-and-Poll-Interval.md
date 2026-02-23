## Poll List

The list of poll items is retreived the following way:

1. the `poll_list.items` list is initialized as an empty list.
2. IF `poll_list.py` is found THEN the `poll_items` are taken from there (if exitss).
3. ELSE_IF `homeassistant_poll_list.py` is found THEN `poll_items` are taken from there.
4. ELSE `poll_items` from `settings_ini.py` are taken (if exists).

## Poll Interval

The base poll interval [seconds] is set the following way:

1. the `poll_interval` is initialized with a value of 30.
2. IF `poll_interval` found in `settings_ini.py` THEN it gets overwritten from there.
3. IF `poll_interval` found in the listmodule (`poll_list.py` or `homeassistant_poll_list.py` (or settings_ini.py...)) THEN it gets overwritten from there.  


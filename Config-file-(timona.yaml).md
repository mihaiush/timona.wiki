
|Section<img width=500/> |Description|Default|Mandatory|
|:-----------------------|:----------|-------|---------|
|`#+FILE`|Include another file in place before yaml de-serialization. If name starts with `http(s)://` it is pulled from a remote server. Useful if you want to define yaml anchors in one file and use them in another one.|-|N| 
|`include:`|Include data from another yaml file. Included data is deep-merged.|-|N|
|`  - FILE`|local|
|`  - https://SERVER/FILE`|remote|
|`config:`|Configuration|-|Y|
|`  tmp: PATH`|Temporary data folder|-|Y|
|`  template:`|Templating engine|-|Y|
|`    regex: PYTHON-REGEX`|Regex used by the engine to identify variables(e.g.: `\.Env\.[a-zA-Z_][a-zA-Z0-9_]*` for gomplate).|-|N|
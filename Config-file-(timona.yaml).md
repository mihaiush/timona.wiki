# Reference

|Section<img width=500/> |Description|Default|Mandatory|
|:-----------------------|:----------|-------|---------|
|`#+FILE`|Include another file in place before yaml de-serialization. If name starts with `http(s)://` it is pulled from a remote server. Useful if you want to define yaml anchors in one file and use them in another one.|-|N| 
|`include:`|Include data from another yaml file. Included data is deep-merged.|-|N|
|`  - FILE`|local|
|`  - https://SERVER/FILE`|remote|
|`config:`|Configuration|-|Y|
|`  tmp: PATH`|Temporary data folder|-|Y|
|`  template:`|Templating engine|-|Y|
|`    regex: PYTHON-REGEX`|Regex used by the engine to identify variables(`\.Env\.[a-zA-Z_][a-zA-Z0-9_]*` for gomplate).|-|N|
|`    command:`|Shell commands|-|Y|
|`      render: RENDER-SHELL-CMD`|Render command. I should read the template from stdin, use environment variables and put result on stdout (`gomplate`)|-|Y|
|`      version: VER-SHELL-CMD`|Version command. It should output the version of the templating engine(`gomplate -v`)|-|Y|
|`      stderr: VAL`|What to do if the render command returns data on stderr but exit code is 0. If `VAL` unset ignore, if `print` print on stderr and if `error` raise exception|-|N|
|`  helm:`|Helm configuration|-|Y|
|`    command: HELM-BIN`|Helm binary (`helm`)|-|Y|
|`    flags: HELM-FLAGS`|Helm global flags(`--kube-context {{ .Env.CLUSTER }} --namespace {{ .Env.NAMESPACE }}`). It can contain envvars.|-|Y|
|`    wait: BOOLEAN`|Should helm update/uninstall wait ?|`false`|N|
|`    timeout: TIMEOUT`|Wait timeout (`5m`)|-|N|
|`values: PATH`|Template file, it will be render and pass with `-f` to helm|-|Y|
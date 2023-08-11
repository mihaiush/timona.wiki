# Reference

|Section<br><br><img width=600>|Description<br>:triangular_flag_on_post: `required`<br>:heavy_dollar_sign: `can contain envvars`|
|:--|:--|
|`#+FILE`|Include another file in place before yaml de-serialization. If name starts with `http(s)://` it is pulled from a remote server. Useful if you want to define yaml anchors in one file style="color:blue;"and use them in another one.|
|`include:`|Include data from another yaml file. Included data is deep-merged.|
|`  - FILE`|local|
|`  - https://SERVER/FILE`|remote|
|`config:`|Configuration|
|`  tmp: PATH`|Temporary data folder<br>:triangular_flag_on_post:|
|`  template:`|Templating engine|
|`    module: PYTHON-MODULE`|Use a python module for templating. It can be the name of an internal module (only option is `jinja2`) or the name of a local or remote (`http(s)://`) file ending with `.py`.|
|`    command:`|Shell commands. If `module` is defined this section is ignored.|
|`      render: RENDER-SHELL-CMD`|Render command. It should read the template from stdin, use environment variables to render and put result on stdout. Also it should return an error if the template contains an unknown variable.<br>e.g.:`gomplate`<br>:triangular_flag_on_post:|
|`      version: VER-SHELL-CMD`|Version command. It should output the version of the templating engine<br>e.g.:`gomplate -v`<br>:triangular_flag_on_post:|
|`      regex: PYTHON-REGEX`|Regex used by the engine to identify variables.<br>e.g.:`\.Env\.[a-zA-Z_][a-zA-Z0-9_]*`|
|`      stderr: VAL`|What to do if the render command returns data on stderr but exit code is 0. If `VAL` unset ignore, if `print` print on stderr and if `error` raise exception|
|`  helm:`|Helm configuration|
|`    command: HELM-BIN`|Helm binary.<br>e.g.:`helm`<br>:triangular_flag_on_post:|
|`    flags: HELM-FLAGS`|Helm global flags.<br>e.g.:`--kube-context {{ .Env.CLUSTER }} --namespace {{ .Env.NAMESPACE }}`<br>:triangular_flag_on_post: :heavy_dollar_sign:|
|`    wait: BOOLEAN`|Should helm update/uninstall wait ? Default `false`|
|`    timeout: TIMEOUT`|Wait timeout<br>e.g.:`5m`|
|`values: PATH`|Template file, it will be render and pass with `-f` to helm.<br>:triangular_flag_on_post: :heavy_dollar_sign:|
|`variables:`|Global variables.|
|`  VAR_NAME: VAR_VALUE`|`VAR_VALUE`:<br>&nbsp;&nbsp;:heavy_dollar_sign:<br>&nbsp;&nbsp;if `null`, the variable is deleted from environment|
|`releases:`|Releases|
|`  RELEASE_NAME:`|:triangular_flag_on_post: :heavy_dollar_sign:|
|`    variables:`|Local variables.|
|`      VAR_NAME: VAR_VALUE`|`VAR_VALUE` :heavy_dollar_sign:|
|`    matrix:`|Matrix variables. Generate all the possible combinations for all the matrix items|
|`      - VAR_NAME_1: [VAR_VALUE_11, VAR_VALUE_12]`|`VAR_VALUE` :heavy_dollar_sign:|
|`        VAR_NAME_2: VAR_VALUE_2`||

# Sample
## common.yaml
```
config:
  tmp: /tmp
  template:
    command:
      render: gomplate
      version: gomplate -v
      regex: '\.Env\.[a-zA-Z_][a-zA-Z0-9_]*'
      stderr: error
  helm:
    command: helm 
    flags: '--kube-context {{ .Env.CLUSTER }} --namespace {{ .Env.NAMESPACE }}'
    wait: true
    timeout: 10m

values: 't_values_{{ .Env.STAGE }}.yaml'

variables:
    NAMESPACE: '{{ .Env.PRODUCT }}'
    CLUSTER: 'k8s-{{ .Env.LOCATION }}-{{ .Env.STAGE }}' 
```
## timona.yaml
```
include: [common.yaml]
releases:
  '{{ .Env.PRODUCT }}-{{ .Env.LOCATION }}-{{ .Env.STAGE }}-{{ .Env.COLOR }}':
    variables:
      PRODUCT: foo
    matrix:
      - STAGE: [live, qa]
        LOCATION: [paris, berlin]
        COLOR: [red, green, blue]
```
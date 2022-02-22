# Proxy

Oh i hate this topic. Yes a proxy is something nice, but it sometimes can be annoying.

## Configuration

The configuration is done in the ```.env``` file.
The default value for HTTPS_PROXY will be taken from HTTP_PROXY if not specified. In the following our proxy server domain is ```<OUR_HTTP_PROXY>```. You can also set NO_PROXY (```<OUR_NO_PROXY>```) addresses like  the following ```"127.0.0.1,localhost"```.

```
HTTP_PROXY="<OUR_HTTP_PROXY>"
HTTPS_PROXY="<OUR_HTTP_PROXY>"
NO_PROXY="127.0.0.1,localhost"
```
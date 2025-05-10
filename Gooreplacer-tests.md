# Default rules

```bash
||ajax.googleapis.com/,wildcard,redirect
transform:host=ajax.loli.net

||fonts.googleapis.com/,wildcard,redirect
transform:host=fonts.loli.net

||fonts.gstatic.com/,wildcard,redirect
transform:host=gstatic.loli.net

||secure.gravatar.com/,wildcard,redirect
transform:host=gravatar.loli.net

||www.google.com/recaptcha/,wildcard,redirect
transform:host=recaptcha.net
```

在浏览器地址栏中输入以下链接，如果能转到 loli.net 相应的资源即说明替换成功。

- https://ajax.googleapis.com/ajax/libs/jquery/1.8.1/jquery.min.js
- https://storage.googleapis.com/io13/gcs_import/index.html
- https://gerrit.googlesource.com
- https://www.gravatar.com
- https://apis.google.com/js/api.js
- https://apis.google.com/js/plusone.js
- https://platform.twitter.com/widgets.js
- https://fonts.googleapis.com/css?family=Open+Sans
- http://fonts.googleapis.com/css?family=Open+Sans
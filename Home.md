Welcome to the node-weixin-jssdk wiki!

jssdk已经更新，不再需要传入auth模板

```js
var router = require('node-weixin-router');
var settings = require('node-weixin-settings');

module.exports = {
  config: function (req, res) {
    var id = router.getId(req);
    var app = settings.get(id, 'app');
    weixin.jssdk.prepare(app, url, function() {
    });
  }
};
```
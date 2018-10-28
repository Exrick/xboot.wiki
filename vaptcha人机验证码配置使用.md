- [官网免费注册使用](https://www.vaptcha.com/)
- 创建验证 本地开发测试域名填`localhost`即可，域名不匹配控制台会报错`domain不匹配`

    ![QQ截图20180826212252.png](https://i.loli.net/2018/08/26/5b82a9b8ea17a.png)
- 将vid和key填入 系统配置 相应处，后端验证逻辑见`RelateController`
- 前端使用
```html
<div id="vaptchaContainer"></div>
```
```javascript
let token;
vaptcha({
    //配置参数
    vid: "5b7d5ee2fc65", // 验证单元id
    type: "click", // 展现类型 点击式
    container: "#vaptchaContainer"
}).then(function(vaptchaObj) {
    vaptchaObj.render(); // 加载验证按钮
    vaptchaObj.listen("pass", function() {
        // 验证成功
        token = vaptchaObj.getToken();
    });
});
```
> 现vid已移至/api/index.js中统一配置
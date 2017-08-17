# 登录页面使用的相关技术及开发思路
## jquery事件回调函数有一个参数：事件对象e
+ e.preventDefault();阻止事件的默认行为
+ e.stropPropagation();阻止事件冒泡

## 一、登录功能相关知识点
```javascript
1. bootstrap进行页面布局(使用bootstrap的表单样式，简单快速的进行页面布局)
2. 要进行表单提交-->异步提交
    注意点：使用ajax的异步提交需要处理submit的默认样式
    1. 阻止页面跳转-->通过给form标签绑定submit事件，并且return false阻止默认行为就可以实现阻止页面跳转
    2. 自己通过ajax的方式把数据提交到服务器中验证？
        + 要进行ajax，就必须要有接口地址、接口类型，接口请求参数这三个条件
            - 接口地址，接口类型通过接口文档：http://doc.botue.com得知
            - 请求参数（要提交的数据）：
                - 基本原理：$("form").serialize();获取表单的序列化数据
                    - 要获取的表单数据，该表单必须要有name属性，name属性应该通过接口文档查看参数说明，一一对应的编写
```
## 二、登陆功能代码实现
```javascript

 $('form').on('submit', function () {
        //将表单数据进行序列化
        var formData = $(this).serialize();//要想获取序列化的数据，该表单数据一定要有那么属性
        // alert(formData);
        $.ajax({
            url: '/api/login',
            type: 'post',
            data: formData,
            //请求成功的回调函数
            success: function (res) {
                if (res.code == 200) {
                    location.href = 'index.html';//当res.code的指为200说明用户名和密码正确，用户登陆成功
                }
            },
            //请求失败的回调函数
            error: function (res) {
                if (res.code == 401) {
                    //未授权
                } else if (res.code == 403) {
                    //没有权限
                } else if (res.code == 500) {
                    //服务器内部错误
                }
            }
        });
        //阻止submit事件的默认行为
        return false;
    })
```
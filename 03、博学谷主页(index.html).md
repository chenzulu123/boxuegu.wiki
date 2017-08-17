# 1、博学谷主页面开发简介
#### ①页面布局使用bootstrap快速搭建
#### ②博学谷功能实现
#### ③入口文件的相关配置：
```javascript
     require.config({
         baseUrl: "js",
         paths: {
         jquery: "./lib/jquery-2.1.4",
         bootstrap: '../assets/bootstrap/js/bootstrap'
        },
     //这里的设置是为了让bootstrap等待jQuery加载完成之后才使用jQuery模块
        shim: {
        bootstrap: {
            deps: ['jquery'],
         }
       },
     });
```
##### ④左边菜单栏的实现方案：
       通过jquery的事件委托，为每个菜单来添加点击事件，通过jquery的hasClass方法判断当前点击的菜单栏是否包含某个类名。如果包含则右边切
       换到相应的功能面板上



博学谷主页面的项目开发思路及使用到的知识点
先占位
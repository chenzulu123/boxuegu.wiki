# 教师列表页面使用的相关技术以及注意问题
## 页面布局使用的技术：
#### 1、使用动态模板，把需要的模板作为一个HTML页面，通过art-template模板引擎进行动态加载
teacherList.html模板页面的内容
```html
<!--教师列表模板页面-->
<ol class="breadcrumb">
    <li><a href="#" style="text-decoration: none;">讲师管理</a></li>
    <li class="active">讲师列表</li>
</ol>
<div class="row">
    <div class="col-md-1 col-md-offset-10">
        <button class="btn btn-success">添加讲师</button>
    </div>
</div>
<!-- 通过为table添加不同的类名,提供不同的样式风格 -->
<!-- 
1、table-hover为每行表格添加hover事件，提升用户体验
2、table-bordered为表格添加边框
 -->
<table class="table table-bordered table-hover">
    <thead>
        <tr>
            <th class="text-center">用户名</th>
            <th class="text-center">花名</th>
            <th class="text-center">性别</th>
            <th class="text-center">手机</th>
            <th class="text-center">邮箱</th>
            <th class="text-center">账户状态</th>
            <th class="text-center">出生日期</th>
            <th class="text-center">入职日期</th>
            <th class="text-center">操作</th>
        </tr>
        <tbody>
            {{each result}} {{if($index%2==1)}}
            <tr class="info text-center">
                <td>{{$value.tc_name}}</td>
                <td>{{$value.tc_roster}}</td>
                <td>{{$value.tc_gender==0?'男':'女'}}</td>
                <td>{{$value.tc_cellphone}}</td>
                <td>{{$value.tc_email}}</td>
                <td>{{$value.tc_states==0?'启用':'注销'}}</td>
                <td>{{$value.tc_birthday}}</td>
                <td>{{$value.tc_join_date}}</td>
                <td>
                    <button class="btn btn-success">查看</button>
                    <button class="btn btn-primary">编辑</button>
                    <button class="btn btn-info">启用</button>
                </td>
            </tr>
            {{else}}
            <tr class="text-center">
                <td>{{$value.tc_name}}</td>
                <td>{{$value.tc_roster}}</td>
                <td>{{$value.tc_gender==0?'男':'女'}}</td>
                <td>{{$value.tc_cellphone}}</td>
                <td>{{$value.tc_email}}</td>
                <td>{{$value.tc_states==0?'启用':'注销'}}</td>
                <td>{{$value.tc_birthday}}</td>
                <td>{{$value.tc_join_date}}</td>
                <td>
                    <button class="btn btn-success">查看</button>
                    <button class="btn btn-primary">编辑</button>
                    <button class="btn btn-info">启用</button>
                </td>
            </tr>
            {{/if}} 
            {{/each}}
        </tbody>
    </thead>
</table>
```
#### 2、动态加载使用到requirejs中的text插件和art-template模板引擎
```javascript
请求教师列表数据和页面的动态渲染
//定义讲师列表模块
// 依赖text插件
define(['jquery', 'text!tpls/teacherList.html','template'], function ($, teacherListTpl,template) {
    //正常情况下、能够读取该模板，那么同样的可以通过依赖注入(形参)
    return function () {
        //发送ajax请求
        $.ajax({
            url: 'api/teacher',
            type: 'get',
            success: function (res) {
            //把数据放在表格中-->模板引擎
                // console.log(res.result);
                //把存有真实数据的表格放到页面中
                var html = template.render(teacherListTpl,res);
                $('.panel-content .panel-body').html(html);
            }
        });
    }
});
```
#### 3、使用art-template模板引擎和text插件需要注意的问题
```javascript
      1)使用text插件的固定格式：text!tpls/teacherList.html
      text表示的是text模块，!号是固定的写法，tpls/teacherList.html表示的是需要通过text插件加载的HTML页面所在的路径。
```
### v0.2.0

+ 【+】 添加平面地图模式，见示例[微博签到数据](http://echarts.baidu.com/x/doc/example/map3d_weibo.html)。
+ 【+】 添加环境图设置，见示例[map3d_sun](http://echarts.baidu.com/x/doc/example/map3d_sun.html)。
+ 【+】 添加日照设置，见示例[map3d_sun](http://echarts.baidu.com/x/doc/example/map3d_sun.html)。
+ [^] MarkPoint 优化，支持鼠标事件。
+ [^] Hover 判断性能优化。
+ [^] 支持 `clickable`, `hoverable` 配置。
+ [^] 鼠标漫游优化，使用单独的 `roam` 配置项
    + 加入 `zoom`, `minZoom`, `maxZoom` 配置项支持缩放配置
    + 加入 `autoRotateAfterStill` 配置项。
    + 加入 `focus` 配置默认聚焦的国家（省）。
+ [^] 加入 selectedMode 配置，支持单选多选。见示例[map3d_sun](http://echarts.baidu.com/x/doc/example/map3d_mix.html)。
+ [#] Firefox hover 的 bug 修复
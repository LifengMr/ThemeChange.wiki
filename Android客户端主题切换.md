&emsp;&emsp;Android客户端主题切换主要通过更改图片、颜色值等来改变UI效果，典型场景就是夜间模式的使用。本文也将以夜间模式为切入点，分析目前主要的几种实现方式。Support Lib 23.2.0提供了Theme.AppCompat.DayNight主题，但只适配API14及以上系统，这里不做过多介绍。

  | 实现方式  | 应用app | Demo
----|------------- | -------------|-----
1 | 设置主题style      | 内涵段子 |  demo1
2 | 设置res-night资源  | XX      | demo2
3 | themeloader库(LayoutInflater.Factory)  | 暂无      | demo4
4 | java代码手动切换资源  | 今日头条      | demo3

#####一、设置主题style
1、创建Day和Night两种主题style，分别对应日间和夜间样式
```
<style name="DayNightTheme" parent="AppTheme" >
    <item name="s0">@color/s0</item>
    <item name="s1">@color/s1</item>
    <item name="s2">@color/s2</item>
    <item name="s3">@color/s3</item>
    <item name="s4">@color/s4</item>

    <item name="mainBackground">@color/s0</item>
    <item name="btnBackground">@drawable/bg_btn</item>
    <item name="image">@mipmap/image</item>
    <item name="btnStr">@string/btn_text</item>
</style>

<style name="DayNightTheme.Night">
    <item name="s1">@color/s1_night</item>
    <item name="s2">@color/s2_night</item>
    <item name="s3">@color/s3_night</item>
    <item name="s4">@color/s4_night</item>

    <item name="mainBackground">@color/s0_night</item>
    <item name="btnBackground">@drawable/bg_btn_night</item>
    <item name="image">@mipmap/image_night</item>
    <item name="btnStr">@string/btn_text_night</item>
</style>
```
2、java代码设置theme切换夜间模式
```
public void apply(Context context) {
    if (mIsNight) {
        context.setTheme(R.style.DayNightTheme_Night);
    } else{
        context.setTheme(R.style.DayNightTheme);
    }
}
```

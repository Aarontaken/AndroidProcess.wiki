#Welcome to the AndroidProcess wiki!
###使用小结
方法三结合方法二使用起来还是比较方便的，虽然每次onStop都要执行那个判断前后台的方法，但在真机上测试耗时小于2ms，可以接受。
后来因为我的需求比较特殊，还可以更简单，这里记录下。

需求是应用切到后台后过了1小时又重新切回前台，这时弹出广告页面，用上面的方法当然是可行的。后来review代码时就和同事讨论找到了可以更简单的方式完成这个需求。

> A跳转B界面流程：A:onPause->B:onStart->onCreate->onResume->A:onStop
> B返回A：B:onPause->A:onRestart->onStart->onResume->B:onStop->onDestory

思路：在onPause方法中记录时间start，在onResume中记录时间end，两者差值大于1h就可以判断应用是刚从后台切回来且需要展示广告，当然这里也使用了方法三的生命周期回调。这里只能判断后台切回前台，Activity之间的跳转时间一般极短，这里时间改成500ms我就得就足以判断应用从后台切回前台了,为啥说500ms呢，因为500ms大于（正常情况）onPause和onResume之间的时间间隔，小于前后台切换的“手速”。

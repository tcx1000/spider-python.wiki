## Referer的作用
    简单来说，Referer是HTTP协议中的一个请求报头，用于告知服务器用户的来源页面。/
比如说你从Google搜索结果中点击进入了某个页面，那么该次HTTP请求中的Referer就是Google搜索结果页面的地址。/
如果你的某篇博客中引用了其他地方的一张图片，那么对该图片的HTTP请求中的Referer就是你那篇博客的地址。
    如果从百度点击进入的页面，那么referer就应该是
    > www.baidu.com
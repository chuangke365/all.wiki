# 如何做个人字体

微信字体如何实现

1.  用户登录,输入用户名,字体名,给用户一个字库
1.  字库+字体=返回用户图片
1.  用户发送图片
1.  系统先把图转化为黑白,返回用户
1.  然后矢量自动识别,使用C写的工具 http://potrace.sourceforge.net/, 可以参考图片转化为svg的 http://delineate.sourceforge.net/
1.  然后自动生成字体,这个暂时使用 http://www.adobe.com/devnet/opentype/afdko.html  中的ttx 可以处理
1.  然后

# 参考
## 设计师必备网站
设计素材网站,好多素材. http://www.5tu.cn/  

## 字体相关网站 	
* 自己做字体blog http://blog.sina.com.cn/s/blog_597820650101kckw.html 
* 在线字体生成 http://www.diyiziti.com/
* 二维码生成  http://www.liantu.com/
* 字体传奇    http://www.ziticq.com/
* 搜字        http://www.sozi.cn/
* 人人小站字体 http://zhan.renren.com/zitisheji
* 如何设计海报字体 http://www.woshipm.com/ucd/63514.html
* 如何做字体介绍  http://wenku.baidu.com/view/e7d4360f6c85ec3a87c2c5ed.html
* 一体化工具 使用工具http://fontforge.github.io/
  
 
 
 
 ttf格式,使用C实现   http://www.codeproject.com/Articles/2293/Retrieving-font-name-from-TTF-file
 微软格式说明  http://www.microsoft.com/typography/otspec/otff.htm
 微软关于ttf所有资料  http://www.microsoft.com/typography/otspec/default.htm
 
 实现原则,尽量不依赖于java.awt.Font类,方便部署.
http://bbs.chinaunix.net/thread-2041402-1-1.html
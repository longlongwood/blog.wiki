Selenium对IE的操作

Selenium用来自动对网页进行操作，有几点好处：
1、不需要研究分析提交了什么返回了什么，有些网页提交返回的东西太多太复杂了，例如使用了DWR的网页，看起来简直头大；

2、对一些IE Only的网页，用不了Chrome的开发者工具，很难分析提交的内容和网页的结构，IE自己带的开发者工具太不好用了。

于是，对于某些较为复杂又是IE Only的网页来说，使用Selenium成了唯一选择。

Selenium操作IE需要下载IEDriverServer，最新版是3.14.0，可以从Selenium的官网找到下载地址，可惜的是那个下载地址使用了Google的短网址服务，下载不下来，其他网站有较老版本的，3.6.0版，试了一下，也是可以用的。

把IEDriverServer放在PATH里，试了一下，对于WIN7 64位系统，放在WINDOWS\SYSTEM32目录下是不行的，放在WINDOWS下可以。

使用起来跟ChromeDriver差不多，但是IE的开发者工具太弱，没有审查元素功能，有时候要找到一个元素的源代码，需要使用WebDriver的page_source，然后自己在里面找，因为IE那个开发者工具看不到脚本渲染的HTML。

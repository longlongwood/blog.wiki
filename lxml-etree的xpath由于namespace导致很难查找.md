如果是规则的xml，可以指定namespace，但是html里面怎么指定namespace的名字？貌似没有啊，如果不指定，它会报错：

empty namespace prefix is not supported in XPath

然后你用nsmap属性得到的prefix就是None，这不坑爹吗？
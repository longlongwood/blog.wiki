如果是规则的xml，可以指定namespace，但是html里面怎么指定namespace的名字？貌似没有啊，如果不指定，它会报错：

empty namespace prefix is not supported in XPath

然后你用nsmap属性得到的prefix就是None，这不坑爹吗？

根据[这里](https://stackoverflow.com/questions/2524804/how-do-i-use-xpath-with-a-default-namespace-with-no-prefix)

的回答，可以通过以下方式使用：

`/configuration/*[local-name()='MyNode']`
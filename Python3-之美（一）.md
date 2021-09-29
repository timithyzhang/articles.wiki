
一、字典有序了：

`# Dictionaries maintain their order and use 20 - 25% less memory`

`my_dict = {'one': 1, 'two': 2, 'three': 3, 'four': 4,`
           `'five': 5, 'six': 6, 'seven': 7, 'eight': 8,`
           `'nine': 9, 'ten': 10}`

`print(my_dict)`
`# {'one': 1, 'two': 2, 'three': 3, 'four': 4,`
`# 'five': 5, 'six': 6, 'seven': 7, 'eight': 8,`
`# 'nine': 9, 'ten': 10}`

`from sys import getsizeof`
`print(getsizeof(my_dict)) # 368`

`# in python2 the order is not preserved and the memory footprint is greater`
`# https://repl.it/KruM/0`

`print(my_dict)`
`# {'four': 4, 'seven': 7, 'five': 5, 'three': 3,`
`# 'ten': 10, 'eight': 8, 'nine': 9, 'six': 6,`
`# 'two': 2, 'one': 1}`

`print(getsizeof(my_dict)) # 664`
这个代码片段主要核心有两点：

Python3字典有序。
有序的字典竟然比Python2中的字典更节省内存。
对于第一点，我们很惊喜。对于第二点，我们很意外。

当年刚学Python2的时候，“字典中的键值对是无序的“是硬背下来的。

但这个无序特性在很多时候挺不方便的，比如要转json时。所以标准库的collections中有一个OrderedDict作为补足。

这个特性，Python 3.6 以前是CPython的实现特性。从Python 3.7开始成为语言特性（即Jython, IronPython等Python的3.7版本也会保证）：https://mail.python.org/pipermail/python-dev/2017-December/151283.html 

对于第二点，大家的第一反应可能和我一样：怎么办到的？

专业的解释看这个问题的高赞回答： https://stackoverflow.com/questions/39980323/are-dictionaries-ordered-in-python-3-6

我试着用大白话解释一下：

字典的基本原理，是把每一个键经过一系列计算，对应到一个array的某个位置 i 上。

由于这个计算和键的数量没有关系，并且array的最大优点就是访问任意一个位置也与它的长度没有关系。所以，字典不管有多少个键值对，对其中任意一个键值对的增删改查，速度是与空字典一样快的。用数据结构里面的说法，复杂度为O(1)。

理想很丰满，但是......

前面提到的这个计算，会出现一种情况：两个不同的键，经过计算后，得到的 i 相同。乍整？

这个问题，叫作“碰撞”。

碰撞问题，有很多前人已经给出了不同的解决方案。这些方案分两个流派，比较常见的这个流派中，为了效率，要求总的键值对数量不能超过array长度的一定比例。这个比例，在Python2中，是2/3左右。

Python3字典的内存效率，就是从这1/3 buffer 省出来的。

如下图所示：



Python3的字典中，有了两个array，indices只存一个索引值，用这个索引在entries中可以找到实际的键值对。

Python2中的1/3 buffer得留在entries中，而Python3中的1/3 buffer留在indices中。indices中的元素只是一个整数，所以整体上内存使用会小很多。

解释到这里，容我赞叹一句：真是巧夺天工啊。

One more thing: 看着上图，能想明白Python3的字典是怎么记住键值对的插入顺序吗？



二、字典合并语法：

`# Given these three dictionaries, create one combined dict:`

`get = {'referrer': 'https://talkpython.fm', 'sort': 'newest'}`
`post = {'first': 'Tom', 'last': 'Jones', 'sort': 'popular'}`
`routes = {'action': 'snippets'}`

`all_inputs = {**get, **post, **routes}`

`import json`
`output = json.dumps(all_inputs, indent=True)`
`print(f'The merged dictionary is {output}.')`

`# Prints:`
`# The merged dictionary is {`
`#  "referrer": "https://talkpython.fm",`
`#  "sort": "popular",`
`#  "first": "Tom",`
`#  "last": "Jones",`
`#  "action": "snippets"`
`# }.`
这个代码片段里面，展示了两个Python3的新语法：

字典合并语法：{**get, **post, **routes}
f string：f'The merged dictionary is {output}.'
这里重点是1:

在Python2中，要实现同样的功能，我们得新建一个字典对象，然后将三个字典都update到这个新字典中。

行数多就算了，还容易出现错误：  dict1.update(dict2) 本身的返回值是None, 合并的结果是dict1。稍不注意，就把None拿走了。

这里还可以注意一下：最终生成的字典，它的键的顺序，是保持了合并语法里面的子字典和它们的键值对的先后顺序的。

而如果没有2，我们得在字符串的format方法中，将前面的变量名至少再写一遍（非关键字参数方式得写一遍，关键字参数方式得写两遍）。一个字符串中的变量比较多的时候，这种重复真得很不优雅，还容易出错，改起来也麻烦。

这里的两个语法技巧，都充分体现了Zen of Python中的那句：

Beautiful is better than ugly.

<待续>
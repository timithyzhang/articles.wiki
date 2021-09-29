七、通过IP地址来聊聊对象

# built-in ipaddress module that helps you easily deal with IP addresses
# check type, compare, check against subnets and more with both IPv4 and IPv6

from ipaddress import ip_address, ip_network

ip4 = ip_address('192.168.0.1')
print('packed', ip4.packed)
print('is private', ip4.is_private)

ip6 = ip_address('2001:db8::')
print('exploded', ip6.exploded)
print('is multicast', ip6.is_multicast)

net = ip_network('192.168.0.0/24')
print(f'{ip4} in {net} =', ip4 in net)
print(f'{ip6} in {net} =', ip6 in net)
我们常说，在Python里，一切皆是对象。

ipaddress这个新增的标准库就是一个很好的体现。

面向对象可以谈论的东西很多，聊下我个人认为最基本的两点：

1. 对象都有类型（type）

    在Python里，字符串”1“和整数1是不相等的 —— 类型都不同，怎么相等嘛。

    所以Python是强类型语言。

    Python的内建函数 type() 可以查看某个对象的类型。

    像这样：



    python2有两个类型系统，type 和 class。

    因为历史原因，内建的类型叫type, 是用C实现的。用户定义的叫class。较早的时候，class不能继承type的。现在，两个概念在python2.7中已经基本没有差别了，但还是两个概念。

    所以理解python2的对象的时候，我们得知道下这两个概念。

    其实是一个东西，但却是两个概念，简直逼疯处女座嘛。

    到了python3，终于把两个系统统一了，



    从此可以说：   

    对象都有类。

2. 对象有属性（attribute)

    Python里的对象，可以用内建函数dir 来查看它的属性。

    比如代码片段里的ip4对象，可以查看下它的属性：



    知道了属性名称，就可以调用属性了。

    基本所有的属性，都可以用

some_object.some_attribute
 

来进行调用。
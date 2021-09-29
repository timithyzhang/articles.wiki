三、“压制”还是“除了”：

```python
from contextlib import suppress

d = {1: 'one', 2: 'two'}
with suppress(KeyError):
  print(d[3])

### is way easier to read than:

try:
  print(d[3])
except KeyError:
  pass
```
上面这段代码中，值得注意的地方：

0. with 的广义用法，

1. contextlib 里有啥？

2. suppress 好在哪儿？

下面来详细说道说道：

0. 先说 with。我把它叫作第0项，如果了解的同学就不用看我叨叨了，直接往下看1。

对于 with，大家第一反应就是 with open("some_file") as fh 这个用法。这么写相较于 fh = open("some_file") 的好处大家也肯定脱口而出：这样在离开 with 的语法块的时候，不必手动关闭文件handler。

是这样。

不过，with 可以做的事情远比这个多。

首先，介绍一个概念，叫 context manager。

插播一个英语小课堂:

  context /ˈkɑːn.tekst/ n 上下文

 例句：I had never really attached the plays fully to the social context they came from.

context 直译作 “上下文”， 其实这个翻译有点太不接地气了。这个词要表达一种“语境”，什么叫”语境“呢？

举个栗子说明一下：现在很多流行语，如 ”文体两开花“。要懂它，你得先了解一个人物和事件。当你懂了这个人物和事件后，就会用这个流行语了。这里的”人物和事件“，就是”语境“，就是”上下文“。

而在Python里，with 语句后面跟的这个缩进的代码块，就叫一个 context。

那么 context manager 就好理解了：管理context的对象（万物皆对象）。

这里有段话，摘自 Fluent Python 这本书：

The with statement sets up a temporary context and reliably tears it down, under the
control of a context manager object. This prevents errors and reduces boilerplate code,
making APIs at the same time safer and easier to use. 

这段话里说了三个 with 语句的收益：

 a> 阻止错误;

 b> 减少模板代码；

 c> 使API更安全，同时更易用。

说得这么好，那怎么来用呢？

很简单，关键就在__enter__ 和 __exit__ 两个方法上。

当我们 with some_obj 的时候，some_obj 的 __enter__ 方法就会被执行。

而当离开语句块的时候， __exit__ 方法就会被执行。 

值得一提的是，这里的 __exit__ 方法和 try ... finally 语句中的 finally 语句块一样，即使前面的语句中有 1)异常抛出， 2)函数return, 3) sys.exit, 这三种离开控制流的情况，依然会在执行它们之前先被执行。

不过，比起自己写一个 context manager，有没有现成的 context manager 可以使用？

当然有啦，在contextlib里。



1. contextlib是 Python的标准库。

在Python2.7中，它里面只有两个方法，用来更便捷地写context manager。

而在Python3中，它一下被扩充进了好几个很方便的context manager。suppress 就是其中的一个：https://docs.python.org/3/library/contextlib.html



2. 再来个英语小课堂：

    suppress /səˈpres/ vt 压制

    例句：Dani bit her lip, trying to suppress her feelings of desire.

这个代码片段的注释里写了使用suppress的Python2等价代码。所以大家一下就能明白suppress是“压制”了 with 语句块中会出现的KeyError。

这里，我们能很明显得对比出可读性上的差异。

和suppress 相比，Python2 中的 except 语句块中放 pass，

显得是那么的乏味，

那么的无可奈何，

那么的缺少美感。

对的，就是美感。



 

四、重定向标准输出：

```
import io
from contextlib import redirect_stdout

# Easy redirect sys.stdout to another file or file-like object

f = io.StringIO()
with redirect_stdout(f):
    import this
f.getvalue()

# You could easily redirect stdout to a file:

with open('import_this.txt', 'w') as f:
    with redirect_stdout(f):
        import this

# You could also make a custom StringIO with a complex behavior

class CaptureStdOutput(io.StringIO):
    """Captures IO stream and emit a signal."""

    def write(self, text):
        """Do something awesome instead of writing to std."""
        pass

d = CaptureStdOutput()
with redirect_stdout(d):
    import this
d.getvalue()

# In python2 you should overwrite sys.stdout
# and pull it back after redirecting the output
import sys
stdout = sys.stdout
sys.stdout = open('import_this.txt', 'w')
import this
sys.stdout = stdout
```
这个代码片段，其实是讲了print的故事。

大家和Python的情缘，都是从 print "hello world" 开始的。

说到print，就不得不提到stdin, stdout和stderr。

如图：

每一个Python代码运行起来都是一个进程，每一个进程都会有标准输入，标准输出和错误输出。默认情况下，标准输入由键盘获取，而标准输出和错误输出进行打印显示。

对subprocess.Popen 使用有研究的同学，肯定知道它有三个选填参数，stdin, stdou和stderr。

subprocess.Popen是在当前进程中开启一个子进程，子进程也是进程，也有上图的这三个输入和输出。

好的，开启子进程的时候可以在Popen里改输入输出，那普通进程在哪里改呢？

我们就可以看代码片段最后一部分，它展示了怎要更改Python进程的标准输出: 替换sys.stdout

sys.stdout其实是一个文件对象：



所以，当代码示例中将它替换成一个文件对象后，import this 本该打印出来的 Zen of Python 就写到了文件对象之中。

我不知道有多少同学用过sys.stdout, 说实话，这么更改挺生僻的，而且，挺危险的。

一旦在使用完成后没有改回来，那后续的类似 print 操作可真就看不到输出了。

所以，Python3中的这个 redirect_stdout，真的像现在的数码相机呢，不需要很多专业知识，直接按快门就行了~

延伸思考：那怎样重定向stderr呢？



<待续>
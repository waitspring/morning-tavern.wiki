<div align="center">
<h1 align="center">Python 工程常用的公共对象</h1>

![environment](https://img.shields.io/badge/Python-2.7_|_3.6-2B5F75)

</div>

**一、日志输出工具**

> 日志输出的标准格式为  
> 2022-08-19 09:07:22.977 INFO demo log string  
> 2022-08-19 11:12:33.435 WARN demo log string  
> 2022-08-19 13:29:10.614 ERROR IndentationError: expected an indented block

我们使用 `os` / `logging` 库为基础，制作私有的日志输出工具：

```python
class Logger(object):
    output = logging.getLogger()
    output.setLevel(logging.DEBUG)
    formatter = logging.Formatter(fmt='%(asctime)s.%(msecs)03d %(levelname)s %(message)s', datefmt='%Y-%m-%d %H:%M:%S')
    logfile = os.path.join(os.path.dirname(os.path.abspath('__file__')), 'log', 'xxxxxx.log')
    if not os.path.isdir(os.path.dirname(logfile)):
        os.makedirs(os.path.dirname(logfile))
    _x = logging.FileHandler(filename=logfile, mode='a', encoding='UTF-8')
    _x.setLevel(logging.INFO)
    _x.setFormatter(formatter)
    _y = logging.StreamHandler()
    _y.setLevel(logging.ERROR)
    _y.setFormatter(formatter)
    output.addHandler(_x)
    output.addHandler(_y)

    @staticmethod
    def debug(message=str):
        Logger.output.debug(message)

    @staticmethod
    def info(message=str):
        Logger.output.info(message)

    @staticmethod
    def warn(message=str):
        Logger.output.warn(message)

    @staticmethod
    def error(message=str):
        Logger.output.error(message)
```
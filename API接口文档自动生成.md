从apistellar>=1.1.0开始，apistellar开始支持生成API接口文档通过`apistar-create document -m 要为哪个项目模块生成文档 -l 文档所以路径 文档名称`来为一个项目创建API文档
# 用法
具体命令如下：
```
(blog) ➜  blog git:(master) ✗ apistar-create document -h
usage: apistar-create document [-h] [-t TEMPLATES] -m MODULE [-l LOCATION]
                               [-p PARSER]
                               name

positional arguments:
  name                  文档名称

optional arguments:
  -h, --help            show this help message and exit
  -t TEMPLATES, --templates TEMPLATES
                        模板路径.
  -m MODULE, --module MODULE
                        模块地址
  -l LOCATION, --location LOCATION
                        文章地址
  -p PARSER, --parser PARSER
                        parser模块地址
``` 
如上所示，-t为使用的模板路径，一般来说使用的默认的即可，-m为项目包地址，如我的博客项目，在项目根目录，通过`pip install -e .`安装之后，blog作为一个模块被安装到了python可搜索路径下面，所以-m blog就可以指定为其生成文档，-l为生成的文档所在路径，-p为controller解析器类所以路径，通过`module.class`的形式指定，一般来说使用的默认的即可。
# 展示
在创建完文档之后，我们可以在指定文档路径下找到以`name`全名的文档文件夹, 如[blog-api文档](https://github.com/ShichaoMa/blog/tree/master/docs/blog-api%E6%96%87%E6%A1%A3)
以每个controller为单位各生成一个文档文件夹及文档文件，md和html格式的各一份，同时还会在根目录生成一个index文件，用来索引文档。index.html会被自动打开。接下来我们就可以浏览文档了
# 文档组成
接下来我们将以[blog-api文档](https://github.com/ShichaoMa/blog/blob/master/docs/blog-api%E6%96%87%E6%A1%A3/article/%E6%96%87%E7%AB%A0%E7%9B%B8%E5%85%B3%E7%9A%84api.md)来举例说明文档的规范。
apistellar项目API文档主要分主两大部分：
## 模型定义

### blog.article.article.Article
字段名|类型|是否必须|是否可为空值|默认值|描述|示例
:--|:--|:--|:--|:--|:--|:--
title|String|是|否||标题|
id|String|否|否|20190120000658|每篇文章的唯一id，日期字符串的形式表示|
tags|Tags|是|否||关键字|`["python", "apistellar"]`
description|String|否|否||描述信息|
author|String|否|否|夏洛之枫|作者信息|
feature|Boolean|否|否|False|是否为精品|
created_at|Timestamp|否|否|1547914018.668977|创建时间|
updated_at|Timestamp|否|否|1547914018.669005|更新时间|
show|Boolean|否|否|True|是否在文章列表中展示|
article|String|否|否||文章正文|

这部分主要声明了文档接口中可能会引用到的模型，这部分详细说明了模型的定义，其生成规则主要来源于解析该模型的各种字段参数，以及其注释。代码中的模型是如下定义的：
```python
class Article(PersistentType, SqliteDriverMixin, SettingsMixin):
    """
    文章模型
    :param title: 标题
    :ex `我的主页`
    :param id: 每篇文章的唯一id，日期字符串的形式表示
    :param tags: 关键字
    :ex tags:
    `["python", "apistellar"]`
    :param description: 描述信息
    :param author: 作者信息
    :param feature: 是否为精品
    :ex feature: True/False
    :param updated_at: 更新时间
    :param created_at: 创建时间
    :param show: 是否在文章列表中展示
    :ex show: True/False
    :param article: 文章正文
    """
    TABLE = "articles"

    title = validators.String()
    id = validators.String(default=get_id)
    tags = Tags()
    description = validators.String(default="")
    author = validators.String(default=settings_wrapper.settings["AUTHOR"])
    feature = Boolean(default=False)
    created_at = Timestamp(default=datetime.datetime.now().timestamp)
    updated_at = Timestamp(default=datetime.datetime.now().timestamp)
    show = Boolean(default=True)
    article = validators.String(default=str)

```
`:param`样式为rst标准注释规范，使用pycharm会默认生成该样式的注释。而`:ex`样式为我定制的扩展注释，其后通过markdown语法反引号来指定一段示例。上述注释是可以省略的，但并不推荐，完善的注释才能生成规范的文档。
需要注意的一点是，当字段的default属性等于一个工厂函数时，在生成文档时默认值一栏会被填充为工厂的返回值。

## 接口定义
### 3. 测试
#### URL: /a/{+path}
#### 方法: POST

#### 查询参数:
参数名|类型|是否必须|默认值|描述|示例
:--|:--|:--|:--|:--|:--
a|int|是|||`1`
b|int|是|||`2`

#### 路径参数:
参数名|类型|是否必须|默认值|描述|示例
:--|:--|:--|:--|:--|:--
path|path|是||传个地址|

#### 表单参数:
参数名|类型|是否必须|默认值|描述|示例
:--|:--|:--|:--|:--|:--
name|str|是||输入地址|`abcd`

#### json请求体

##### 请求描述
post过来的参数集合

##### 模型类型
```blog.article.article.Article```


##### 请求示例


###### 示例1

```json
        {"a": 1}
```


###### 示例2

```json
        {"ab": 1}
```



#### 返回信息
##### 返回类型
```{"code": xx, "data": typing.List[blog.article.article.Article], "message": "xx"}```



##### 返回示例


```json
        {"code": 0, "data": {"a": 1}}
```



#### 返回响应码
响应码|描述
:--|:--
0|返回成功

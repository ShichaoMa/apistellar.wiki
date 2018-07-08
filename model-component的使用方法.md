### 定义model component
model同model component通常定义在模块根目录下以model命名的文件中。
```python
class ArticleComponent(Component):

    async def resolve(self,
                      sqlite: Sqlite,
                      form: RequestData,
                      id: QueryParam,
                      settings: FrozenSettings) -> Article:
        Article.init(sqlite=sqlite)
        params = {}
        if not form:
            form = {}

        file = form.get("article")
        if hasattr(file, "read"):
            params["article"] = decode(file.read())
        else:
            params["article"] = file

        params["id"] = form.get("id") or id
        params["author"] = form.get("author") or settings.AUTHOR
        params["title"] = form.get("title") or \
                          file and file.filename.replace(".md", "")
        params["feature"] = eval(form.get("feature") or "False")
        params["description"] = form.get("description") or ""
        params["tags"] = form.get("tags") or ""
        return Article(params)
```
当Controller中的action的参数列表声明自己需要File model时，会从所有component中查找resolve方法可以返回File类型的component，并调用将File model注入。我们可以在resolve中初始化model类。并返回model对象。resolve方法类似controller中的action，会根据参数列表从其它component中获取必要的参数。系统自带的可注入类型大都位于apistar.http中。同时还包括当前的controller，所有的service， 所有的ModelComponent resolve方法的返回值，FrozenSettings, Mongo, Session, Cookie等等。

这样定义的好处在于。某次请求可能都带来了id参数，需要将其转换成Article对象，比如/upload, /modify。model对象的创建被解耦到了Component中。代码更易维护。

当然，我们还可以定义复杂一点的。
```python
class ArticleListComponent(Component):
    async def resolve(self,
                      sqlite: Sqlite,
                      ids: QueryParam,
                      _from: QueryParam,
                      size: QueryParam) -> typing.List[Article]:
        if ids:
            ids = ids.split(",")
        else:
            ids = []
        Article.init(sqlite=sqlite)
        return await Article.load_list(ids, _from, size)

```
上述组件返回了一个 typing.List[Article] ，需要的action会将其引入。
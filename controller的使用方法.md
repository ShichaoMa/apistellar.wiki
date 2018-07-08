controller通常定义在模块根目录__init__.py中。

controller层主要定义了对外的接口，由于model的创建被抽象到了component，所以controller层相对比较简单。
```python
@route("", name="article")
class ArticleController(Controller):

    @get("/import")
    async def _import(app: App,
                article: Article,
                session: Session):
        if not session.get("login"):
            return app.render_template("login.html", ref="import")
        else:
            return app.render_template("import.html", success="", **article.to_json())

    @post("/check")
    async def check(app: App,
                article: Article,
                username: FormParam,
                password: FormParam,
                ref: FormParam,
                settings: FrozenSettings,
                session: Session):
        if username == settings.USERNAME and password == settings.PASSWORD:
            session["login"] = f'{username}:{password}'
            if hasattr(article, "id"):
                article = await article.load()
            return app.render_template(
                f"{ref}.html", success="", ref=ref, **article.to_json())
        else:
            return app.render_template("login.html", ref=ref, **article.to_json())

    @get('/load')
    async def load(username: FormParam,
             password: FormParam,
             settings: FrozenSettings,
             session: Session):
        if username == settings.USERNAME and password == settings.PASSWORD:
            session["login"] = f'{username}:{password}'
            return {"result": 1}
        else:
            return {"result": 0}

    @post("/upload")
    async def upload(app: App,
               article: Article,
               session: Session):
        if not session.get("login"):
            return app.render_template("login.html", ref="import")
        await article.save()
        return app.render_template("import.html", success="success")
```
controller中使用了两种装饰器方法

route：指定了该controller当前的uri，如果controller继承自其它controller，uri也会被连接。
get, post等：指定了该方法是一个Http 方法请求绑定的视图函数，第一个参数是url，同时会连接上controller的uri，省略的话url为/{方法名}。一个方法可以使用多个http请求方法装饰器。

controller中的action方法一般会调用注入的service对象，来完成复杂的业务逻辑。
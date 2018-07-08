原生的apistar并没有session支持，star_builder将flask的session实现融合到了apistar中，我们可以很轻松的使用session。

通过star_builder构建的项目，session是可以被直接注入的：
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
            return app.render_template("import.html", success="", **article.to_dict())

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
                f"{ref}.html", success="", ref=ref, **article.to_dict())
        else:
            return app.render_template("login.html", ref=ref, **article.to_dict())
```
我们可以像使用flask中的session一样使用被注入的session。
session的一些参数可以在settings.py中配置。
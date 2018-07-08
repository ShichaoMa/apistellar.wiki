star-builder通常可以使用apistar-create project来创建一个完整的项目。项目主体主要分为三部分。controller, service, model，三种组件共同组成了一个服务模块。通常可以使用paas-create service命令一次创建多个服务模块。Service中定义了所有action，是请求的入口。在请求发起后，框架首先尝试调用action。当发现action需要特定参数时，则查找所有组件resolve方法的返回值来匹配参数类型。通常，我们选择使用model类型作为参数。apistar提供了component来实现依赖注入功能。通常，我们会在model中定义component来向controller层注入model。同样，service也是可以被注入的。

### model component 
组件resolve方法的返回值可以直接注入，所以model component用来初始化model和注入model实例，如
```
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
article和article_list会被注入到需要他们的action中。
### model
模型层用来定义数据类型，并执行数据库操作。例如
```
class Article(Type):
    TABLE = "articles"
    title = validators.String()
    id = validators.String(default=get_id)
    tags = Tags()
    description = validators.String()
    author = validators.String()
    feature = Boolean(default=False)
    created_at = Timestamp(default=datetime.datetime.now().timestamp)
    updated_at = Timestamp(default=datetime.datetime.now().timestamp)
    show = Boolean(default=True)
    article = validators.String(default=str)

    async def load(self, **kwargs):
        if not kwargs:
            kwargs["id"] = self.id
        sub, args = self.build_sub_sql(kwargs)
        with self.sqlite as cur:
            cur.execute(f"SELECT * FROM {self.TABLE} WHERE 1=1 {sub}", args)
            data = cur.fetchone()
            if data:
                new = Article(dict(zip(
                    (col[0] for col in cur.description), data)))
            else:
                new = Article()
            super(Article, self).update(**new)
            return new

    @classmethod
    async def load_list(cls, ids, projection=None,
                        _from=None, size=None, sub="",
                        args=None, **kwargs):
        sub, args = cls.build_sub_sql(kwargs, sub, args)
        if ids:
            sub += 'and id in ({})'.format(", ".join(repeat("?", len(ids))))
            args.extend(ids)
        if size:
            sub += f"limit {size} offset {_from};"
        else:
            sub += ";"
        if projection:
            fields = ", ".join(projection)
        else:
            fields = "*"

        with cls.sqlite as cur:
            cur.execute(f"SELECT {fields} FROM {cls.TABLE} WHERE 1=1 {sub}", args)
            data_list = cur.fetchall()
            return [Article(dict(zip(
                (col[0] for col in cur.description), data)))
                for data in data_list]

    @staticmethod
    def build_sub_sql(kwargs, sub="", args=None):
        if args is None:
            args = list()
        for k, v in kwargs.items():
            sub += "and {}=?".format(k)
            args.append(v)
        return sub, args

    async def save(self):
        self.format()
        with self.sqlite as cur:
            cur.execute(
                f"INSERT INTO {self.TABLE} "
                f"VALUES(?, ?, ?, ?, ?, ?, ?, ?, ?, ?);", (
                self.id,
                self.description,
                ",".join(self.tags),
                self.article,
                self.author,
                self.title,
                self.feature,
                self.created_at,
                self.updated_at,
                self.show))

    async def remove(self):
        with self.sqlite as cur:
            cur.execute(
                f"DELETE FROM {self.TABLE} WHERE show=1 and id=?;", (self.id, ))

    async def update(self):
        sql = f"UPDATE {self.TABLE} SET "
        args = []
        for name, value in self.items():
            if name != "id":
                sql += f"{name}=?, "
                args.append(value)

        sql += f"updated_at=? WHERE id=?;"
        args.append(int(datetime.datetime.now().timestamp()))
        args.append(self.id)

        with self.sqlite as cur:
            cur.execute(sql, args)

    @classmethod
    async def search(cls, search_field, _from, size, fulltext=False, **kwargs):
        sub, args = "", []
        if fulltext:
            if search_field:
                sub = f"AND (article LIKE ? OR tags LIKE ?)"
                args.append(f"%{search_field}%")
                args.append(f"%{search_field}%")
        else:
            if search_field:
                sub = "AND tags LIKE ?"
                args.append(f"%{search_field}%")

        return await cls.load_list(None, None, _from, size, sub, args, **kwargs)

```
### controller
一个python包组成一个服务模块，__init__中定义服务的controller类中包含该模块的所有action，例如
```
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
### service
业务层用来编写复杂的业务逻辑，可以注入到controller层
```
class ArticleService(Service):

    def __init__(self):
        self.executor = ProcessPoolExecutor()

    def resolve(self,
                cuter: Cuter,
                code: Code,
                url: http.URL,
                sqlite: Sqlite,
                settings: FrozenSettings):
        self.cuter = cuter
        self.code = code
        self.url = url
        self.sqlite = sqlite
        self.settings = settings
        return self

    def _repl(self, mth):
        url = mth.group(1)
        if not url.startswith("/cut"):
            return url
        parts = urlparse(url)
        params = dict(p.split("=", 1) for p in parts.query.split("&"))
        return urljoin(self.url, get_cut_file_name("", **params).strip("/"))

    def check_code(self, code):
        return code == self.code

    async def get(self, article):
        await article.load()
        format_article_body = markdown.markdown(
            article.article,
            extensions=['markdown.extensions.extra'])
        _, articles = format_articles([article.to_dict()])
        article = articles.pop()
        article["article"] = format_article_body
        return article

    async def export(self, article_list, code):
        zip_file = BytesIO()
        zf = zipfile.ZipFile(zip_file, "w")
        for article in article_list:
            ext = "md"
            if article.id == "me":
                if not self.check_code(code):
                    return {"error": True}
                from html.parser import unescape
                from weasyprint import HTML
                from urllib.parse import urlparse, urljoin
                html = markdown.markdown(
                    article.article, extensions=['markdown.extensions.extra'])
                html = unescape(html)

                html = '<div class="markdown-body">%s</div>' % re.sub(
                    r'(?<=src\=")(.+?)(?=")', self._repl, html)
                loop = asyncio.get_event_loop()
                buffer = await loop.run_in_executor(
                    None, partial(HTML(string=html).write_pdf, stylesheets=[
                        os.path.join(project_path, "static/css/pdf.css")]))
                ext = "pdf"
            else:
                buffer = "\n".join(
                    [article.article,
                     "[comment]: <tags> (%s)" % article.tags,
                     "[comment]: <description> (%s)" % article.description,
                     "[comment]: <title> (%s)" % article.title,
                     "[comment]: <author> (%s)" % article.author,
                ]).encode()
            zf.writestr("%s.%s" % (article.title, ext),  buffer)
        zf.close()
        zip_file.seek(0)
        body = zip_file.read()
        zip_file.close()
        return FileResponse(body, filename=f"{get_id()}.zip")
```
以上代码片断节选自[我的博客源码](https://github.com/ShichaoMa/blog)，
接下来的4节中会分别对上述组件展开进行讨论。
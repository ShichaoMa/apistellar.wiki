从0.6.0开始，star-builder提供IPython集成，并赋予了在IPython中执行异步代码的能力。可以通过同步的方式调试异步代码。

使用apistar-console进行IPython
```python
➜  blog git:(dev_star) ✗ apistar-console
Python 3.6.5 (default, Apr  5 2018, 11:02:32)
Type 'copyright', 'credits' or 'license' for more information
IPython 6.4.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: article = self.Article

In [2]: article.id = 20170710214424
---------------------------------------------------------------------------
ValidationError                           Traceback (most recent call last)
~/.pyenv/versions/3.6.5/lib/python3.6/site-packages/star_builder/console/__init__.py in <module>()
----> 1 article.id = 20170710214424

~/.pyenv/versions/3.6.5/lib/python3.6/site-packages/star_builder/types/__init__.py in __setattr__(self, key, value)
    150         if key not in self.validator.properties:
    151             raise AttributeError('Invalid attribute "%s"' % key)
--> 152         value = self.validator.properties[key].validate(value)
    153         self._dict[key] = value
    154

~/.pyenv/versions/3.6.5/lib/python3.6/site-packages/star_builder/types/validators.py in validate(self, value, definitions, allow_coerce)
    153             return value
    154         elif not isinstance(value, str):
--> 155             self.error('type')
    156
    157         if self.enum is not None:

~/.pyenv/versions/3.6.5/lib/python3.6/site-packages/star_builder/types/validators.py in error(self, code, **context)
     82     def error(self, code, **context):
     83         message = self.error_message(code, **context)
---> 84         raise ValidationError(message)
     85
     86     def error_message(self, code, **context):

ValidationError: Must be a string.

In [3]: article.id = "20170710214424"

In [4]: await(article.load())
Out[4]: <Article(id='20170710214424', description='树莓派配置静态ip', tags='raspberry', article='[comment]: <> (![](https://core-electronics.com.au/media/kbase/raspberry-pi-workshop-cover.png))\n### 使用 vi 编辑文件，增加下列配置项`vi /etc/dhcpcd.conf`\n\n    \n    \n    # 指定接口 eth0\n    interface eth0\n    # 指定静态IP，/24表示子网掩码为 255.255.255.0\n    static ip_address=192.168.1.20/24\n    # 路由器/网关IP地址\n    static routers=192.168.1.1\n    # 手动自定义DNS服务器\n    static domain_name_servers=114.114.114.114\n    \n\n### 修改完成后，按esc键后输入 :wq 保存。重启树莓派就生效了\n\n    \n    \n    sudo reboot\n    \n\n', author='夏洛之枫', title='树莓派手动指定静态IP和DNS', feature=1, created_at=1499694264, updated_at=1512737246, show=1)>

In [5]: print(article.article)
[comment]: <> (![](https://core-electronics.com.au/media/kbase/raspberry-pi-workshop-cover.png))
### 使用 vi 编辑文件，增加下列配置项`vi /etc/dhcpcd.conf`



    # 指定接口 eth0
    interface eth0
    # 指定静态IP，/24表示子网掩码为 255.255.255.0
    static ip_address=192.168.1.20/24
    # 路由器/网关IP地址
    static routers=192.168.1.1
    # 手动自定义DNS服务器
    static domain_name_servers=114.114.114.114


### 修改完成后，按esc键后输入 :wq 保存。重启树莓派就生效了



    sudo reboot




In [6]:
```
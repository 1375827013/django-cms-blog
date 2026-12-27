# Django 高考志愿填报 + 考研数据查询（部署说明）

## 项目现状

这是一个 Django 项目，包含两部分：

- **高考志愿填报助手**：学生档案、大学/专业查询、录取分数线、志愿推荐
- **考研数据查询**：`schools / provinces / categories` 三张只读表对应的页面（当前数据为空）

数据库已从已停用的 Supabase PostgreSQL 切换为 **SQLite**（`src/db.sqlite3`）。
`streamlit_app.py` 是旧的 Supabase 演示，保留作参考，不参与 Django 站点运行。

## PythonAnywhere

- 账号：`maplecloud`
- 站点：https://maplecloud.pythonanywhere.com
- 代码目录：`/home/maplecloud/django-cms-blog`
- 虚拟环境：`/home/maplecloud/.virtualenvs/django-cms-blog`
- Python 版本：3.12

## 本地运行

```bash
cd src
python -m venv ..\.venv
..\.venv\Scripts\python -m pip install -r requirements-deploy.txt
..\.venv\Scripts\python manage.py migrate
..\.venv\Scripts\python manage.py loaddata fixtures/initial_data.json
..\.venv\Scripts\python manage.py runserver
```

浏览器打开 http://127.0.0.1:8000/app_name/ 。

## PythonAnywhere 首次部署步骤

```bash
git clone https://github.com/1375827013/django-cms-blog.git
cd django-cms-blog
mkvirtualenv --python=/usr/bin/python3.12 django-cms-blog
pip install -r src/requirements-deploy.txt
cd src
python manage.py migrate
python manage.py loaddata fixtures/initial_data.json
python manage.py collectstatic --noinput
python manage.py createadmin   # 想设置自定义密码请用 createsuperuser
```

WSGI 配置（`/var/www/maplecloud_pythonanywhere_com_wsgi.py`）：

```python
import os
import sys

path = "/home/maplecloud/django-cms-blog/src"
if path not in sys.path:
    sys.path.insert(0, path)

os.environ["DJANGO_SETTINGS_MODULE"] = "project_name.settings"
os.environ["DJANGO_DEBUG"] = "False"
os.environ["DJANGO_ALLOWED_HOSTS"] = "maplecloud.pythonanywhere.com,localhost,127.0.0.1"

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

静态文件映射：URL `/static/` → `/home/maplecloud/django-cms-blog/src/staticfiles`。

## 数据

`src/fixtures/initial_data.json` 包含 39 所大学、14 个专业、150 条录取分数线。
考研的 `schools / provinces / categories` 三张表由迁移创建，目前为空。

## 参考路由

| 路径 | 说明 |
|---|---|
| `/app_name/` | 首页（高考志愿填报助手） |
| `/app_name/universities/` | 大学查询 |
| `/app_name/majors/` | 专业查询 |
| `/app_name/recommendation/` | 志愿推荐（需登录） |
| `/accounts/login/` | 学生登录 |
| `/app_name/kaoyan/schools/` | 考研院校（空） |
| `/admin/` | Django 后台 |

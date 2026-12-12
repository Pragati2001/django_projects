# Django Blog

A blog application built with **Django 5.2** and **Python 3.12**. Readers can browse published posts and open any post to read it in full. Authors write and manage posts in a customized Django admin.

The project follows Chapters 1 and 2 of *Django 5 By Example*. It covers models, migrations, the admin site, the ORM, custom managers, views, URLs and templates, and then moves on to SEO-friendly URLs, pagination, class-based views, sharing posts by email and comments.

---

## Features

### Core blog (Chapter 1)
- **`Post` model** with a title, slug, author, body, publish/created/updated timestamps and a Draft/Published status
- **Draft/Published workflow** that uses Django's `TextChoices` enumeration
- **Author relationship**: a `ForeignKey` to the user model (`user.blog_posts`)
- **Newest-first ordering** by default, with a descending database index on `publish`
- **Custom manager** `Post.published` that returns only published posts
- **Customized admin** with list display, filters, search, an auto-filled slug, a raw-ID author lookup, a date hierarchy and **facet counts** (Django 5)
- **List and detail views** (`post_list`, `post_detail`) that use `get_object_or_404`
- **Namespaced URLs** (`blog:post_list`, `blog:post_detail`)
- **Template inheritance** from a shared `base.html` with a sidebar, plus `list.html` and `detail.html`

### Enhancements (Chapter 2)
- [x] Canonical URLs through `Post.get_absolute_url()`
- [ ] SEO-friendly post URLs: `/blog/<year>/<month>/<day>/<slug>/` (slug is `unique_for_date='publish'`)
- [ ] Pagination on the post list
- [ ] Class-based `PostListView`
- [ ] Share a post by email (`post_share` view, Django forms, SMTP)
- [ ] Comments on posts (`Comment` model, `post_comment` view, `ModelForm`)

> Tick these off as you implement them.

---

## Tech stack

| Component | Version / choice |
|-----------|------------------|
| Python    | 3.12 (Django 5.2 supports 3.10–3.13) |
| Django    | 5.2 |
| Database  | SQLite (development) |

---

## Getting started

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Create and activate a virtual environment
**Linux / macOS**
```bash
python3 -m venv my_env
source my_env/bin/activate
```
**Windows**
```powershell
py -m venv my_env
.\my_env\Scripts\activate
```

### 3. Install dependencies
```bash
python -m pip install -r requirements.txt
```
Or install Django directly:
```bash
python -m pip install Django~=5.2
```

### 4. Apply migrations
```bash
cd mysite
python manage.py migrate
```

### 5. Create an admin user
```bash
python manage.py createsuperuser
```

### 6. Run the development server
```bash
python manage.py runserver
```

| URL | Page |
|-----|------|
| http://127.0.0.1:8000/blog/ | Post list |
| http://127.0.0.1:8000/blog/1/ | Post detail (by ID) |
| http://127.0.0.1:8000/admin/ | Admin site |

> Only posts with the **Published** status appear on the blog. New posts default to **Draft**, so change the status in the admin to make a post visible.

---

## Project structure

```
mysite/
├── manage.py
├── mysite/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py        # 'blog.apps.BlogConfig' added to INSTALLED_APPS
│   ├── urls.py            # includes blog.urls under /blog/ (namespace 'blog')
│   └── wsgi.py
└── blog/
    ├── __init__.py
    ├── admin.py           # PostAdmin configuration
    ├── apps.py
    ├── models.py          # Post model + PublishedManager
    ├── tests.py
    ├── urls.py            # post_list, post_detail
    ├── views.py
    ├── migrations/
    │   └── 0001_initial.py
    ├── static/
    │   └── css/blog.css
    └── templates/
        └── blog/
            ├── base.html
            └── post/
                ├── list.html
                └── detail.html
```

---

## Data model

```python
class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = 'DF', 'Draft'
        PUBLISHED = 'PB', 'Published'

    title   = models.CharField(max_length=250)
    slug    = models.SlugField(max_length=250)
    author  = models.ForeignKey(settings.AUTH_USER_MODEL,
                                on_delete=models.CASCADE,
                                related_name='blog_posts')
    body    = models.TextField()
    publish = models.DateTimeField(default=timezone.now)
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
    status  = models.CharField(max_length=2, choices=Status,
                               default=Status.DRAFT)

    objects   = models.Manager()     # default manager
    published = PublishedManager()   # published posts only

    class Meta:
        ordering = ['-publish']
        indexes = [models.Index(fields=['-publish'])]
```

Querying examples (`python manage.py shell`; Django 5.2 imports your models automatically):
```python
Post.published.all()
Post.published.filter(title__startswith='Who')
Post.objects.filter(publish__year=2024, author__username='admin')
```

---

## How a request flows

1. The browser requests a URL, for example `/blog/1/`.
2. Django checks the URL patterns and stops at the first one that matches (`blog:post_detail`).
3. The matched view runs and fetches data through the `Post` model or manager.
4. The view renders a template (`blog/post/detail.html`) with that data.
5. Django sends the rendered HTML back as an `HttpResponse`.

---

## Useful commands

| Command | Purpose |
|---------|---------|
| `python manage.py makemigrations blog` | Create migrations after you change a model |
| `python manage.py sqlmigrate blog 0001` | Show the SQL for a migration without running it |
| `python manage.py migrate` | Apply migrations |
| `python manage.py createsuperuser` | Create an admin user |
| `python manage.py runserver` | Start the development server |
| `python manage.py shell` | Open an interactive shell |

---

## Production notes

- Set `DEBUG = False` and add your domain to `ALLOWED_HOSTS`.
- Use a full database such as PostgreSQL instead of SQLite.
- Serve the app with Gunicorn or uWSGI (WSGI), or with Daphne or Uvicorn (ASGI). Don't use `runserver` in production.

---

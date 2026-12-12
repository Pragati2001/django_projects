# Django Blog

A blog application built with **Django 6.0** and **Python 3.14**. Readers can browse published posts page by page, read a post in full, share it by email and leave comments. Authors write and manage posts and moderate comments in a customized Django admin.

The project follows Chapters 1 and 2 of *Django 5 By Example*. It covers models, migrations, the admin site, the ORM, custom managers, views, URLs and templates, and then moves on to SEO-friendly URLs, pagination, class-based views, sharing posts by email and comments.

---

## Features

### Core blog (Chapter 1)
- **`Post` model** with a title, slug, author, body, publish/created/updated timestamps and a Draft/Published status
- **Draft/Published workflow** that uses Django's `TextChoices` enumeration
- **Author relationship**: a `ForeignKey` to `User` (`user.blog_posts`)
- **Newest-first ordering** by default, with a descending database index on `publish`
- **Custom manager** `Post.published` that returns only published posts
- **Customized admin** with list display, filters, search, an auto-filled slug, a raw-ID author lookup and a date hierarchy
- **Namespaced URLs** (`blog:post_list`, `blog:post_detail`, …)
- **Template inheritance** from a shared `base.html` with a sidebar

### Enhancements (Chapter 2)
- [x] Canonical URLs through `Post.get_absolute_url()`
- [x] SEO-friendly post URLs: `/blog/<year>/<month>/<day>/<slug>/` (slug is `unique_for_date='publish'`)
- [x] Pagination on the post list (3 posts per page, shared `pagination.html` template)
- [x] Class-based `PostListView` (the function-based `post_list` is kept as an alternative)
- [x] Share a post by email (`post_share` view, `EmailPostForm`, `send_mail`)
- [x] Comments on posts (`Comment` model, `post_comment` view, `CommentForm` `ModelForm`, comment moderation in the admin)

### Next up
- [ ] Tagging with `django-taggit` (already in `INSTALLED_APPS`, not yet used by the models)

---

## Tech stack

| Component | Version / choice |
|-----------|------------------|
| Python    | 3.14 |
| Django    | 6.0 |
| Tagging   | django-taggit 6.1 |
| Database  | SQLite (development) |
| Email     | Console backend in development (SMTP settings ready for Gmail) |

---

## Getting started

### 1. Clone the repository
```bash
git clone https://github.com/Pragati2001/django_projects.git
cd django_projects
```

### 2. Create and activate a virtual environment
**Linux / macOS**
```bash
python3 -m venv django_env
source django_env/bin/activate
```
**Windows**
```powershell
py -m venv django_env
.\django_env\Scripts\activate
```

### 3. Install dependencies
```bash
python -m pip install "Django~=6.0" "django-taggit~=6.1"
```

### 4. Apply migrations
```bash
cd pragati_site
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
| http://127.0.0.1:8000/blog/ | Post list (`?page=2` for the next page) |
| http://127.0.0.1:8000/blog/2026/12/12/my-post/ | Post detail (date + slug) |
| http://127.0.0.1:8000/blog/1/share/ | Share post 1 by email |
| http://127.0.0.1:8000/blog/1/comment/ | Comment endpoint (POST only) |
| http://127.0.0.1:8000/admin/ | Admin site |

> Only posts with the **Published** status appear on the blog. New posts default to **Draft**, so change the status in the admin to make a post visible.

> In development, `EMAIL_BACKEND` is the console backend, so shared-post emails are printed in the terminal that runs `runserver` instead of being sent.

---

## Project structure

```
pragati_site/
├── manage.py
├── pragati_site/
│   ├── __init__.py
│   ├── asgi.py
│   ├── settings.py        # blog + taggit in INSTALLED_APPS, email settings
│   ├── urls.py            # includes blog.urls under /blog/ (namespace 'blog')
│   └── wsgi.py
└── blog/
    ├── __init__.py
    ├── admin.py           # PostAdmin, CommentAdmin
    ├── apps.py
    ├── forms.py           # EmailPostForm, CommentForm
    ├── models.py          # Post, Comment, PublishedManager
    ├── tests.py
    ├── urls.py            # post_list, post_detail, post_share, post_comment
    ├── views.py           # post_list, PostListView, post_detail, post_share, post_comment
    ├── migrations/
    │   ├── 0001_initial.py
    │   ├── 0002_alter_post_slug.py
    │   └── 0003_comment.py
    ├── static/
    │   └── css/blog.css
    └── templates/
        ├── pagination.html
        └── blog/
            ├── base.html
            └── post/
                ├── list.html
                ├── detail.html
                ├── share.html
                ├── comment.html
                └── includes/
                    └── comment_form.html
```

---

## Data model

```python
class Post(models.Model):
    class Status(models.TextChoices):
        DRAFT = 'DF', 'Draft'
        PUBLISHED = 'PB', 'Published'

    title   = models.CharField(max_length=250)
    slug    = models.SlugField(max_length=250, unique_for_date='publish')
    author  = models.ForeignKey(User, on_delete=models.CASCADE,
                                related_name='blog_posts')
    body    = models.TextField()
    publish = models.DateTimeField(default=timezone.now)
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
    status  = models.CharField(max_length=2, choices=Status.choices,
                               default=Status.DRAFT)

    objects   = models.Manager()     # default manager
    published = PublishedManager()   # published posts only

    class Meta:
        ordering = ['-publish']
        indexes = [models.Index(fields=['-publish'])]


class Comment(models.Model):
    post    = models.ForeignKey(Post, on_delete=models.CASCADE,
                                related_name='comments')
    name    = models.CharField(max_length=80)
    email   = models.EmailField()
    body    = models.TextField()
    created = models.DateTimeField(auto_now_add=True)
    updated = models.DateTimeField(auto_now=True)
    active  = models.BooleanField(default=True)   # untick in admin to hide

    class Meta:
        ordering = ['created']
        indexes = [models.Index(fields=['created'])]
```

Querying examples (`python manage.py shell`; Django imports your models automatically):
```python
Post.published.all()
Post.published.filter(title__startswith='Who')
Post.objects.filter(publish__year=2026, author__username='admin')
Post.published.first().comments.filter(active=True)
```

---

## How a request flows

1. The browser requests a URL, for example `/blog/2026/12/12/my-post/`.
2. Django checks the URL patterns and stops at the first one that matches (`blog:post_detail`).
3. The matched view runs and fetches data through the `Post` model or manager (here, the published post for that date and slug, plus its active comments).
4. The view renders a template (`blog/post/detail.html`) with that data and an empty `CommentForm`.
5. Django sends the rendered HTML back as an `HttpResponse`.

Submitting the comment form sends a POST to `/blog/<post_id>/comment/`. The `post_comment` view validates the form, attaches the comment to the post, saves it and renders `comment.html`.

---

## Useful commands

| Command | Purpose |
|---------|---------|
| `python manage.py makemigrations blog` | Create migrations after you change a model |
| `python manage.py sqlmigrate blog 0003` | Show the SQL for a migration without running it |
| `python manage.py migrate` | Apply migrations |
| `python manage.py createsuperuser` | Create an admin user |
| `python manage.py runserver` | Start the development server |
| `python manage.py shell` | Open an interactive shell |

---

## Production notes

- Set `DEBUG = False` and add your domain to `ALLOWED_HOSTS`.
- Move `SECRET_KEY` and the email credentials out of `settings.py` into environment variables, and use a Gmail app password for SMTP.
- Switch `EMAIL_BACKEND` to `django.core.mail.backends.smtp.EmailBackend` to send real email.
- Use a full database such as PostgreSQL instead of SQLite.
- Serve the app with Gunicorn or uWSGI (WSGI), or with Daphne or Uvicorn (ASGI). Don't use `runserver` in production.

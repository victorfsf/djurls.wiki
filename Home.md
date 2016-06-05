# Sumary

- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#)
  - [The **umap** decorator](#the-umap-decorator)
    - [Namespaces & Includes](#namespaces--includes)
    - [What does it do?](#what-does-it-do)
  - [The **uconf** function](#)


# Installation

Install via pip:

```
$ pip install djurls
```

# Requirements

djURLs works with the following Python/Django versions:

- **Python 2.7 & 3.4**: Django >= 1.7
- **Python 3.5**: Django >= 1.8

# Usage

*Based on Django 1.9 & Python 3.5* (it's basically the same with the other versions).

## The `umap` decorator

###### `umap` lets you create a URL for a given view, by using it as a decorator. See the examples below:

File: **project/urls.py**
```python
from django.conf.urls import include
from django.conf.urls import url

urlpatterns = [
    url('^app/', include('app.urls', namespace='app'))
]

```

File: **project/app/urls.py**
```python
# Define an empty 'urlpatterns' list
urlpatterns = []
```

File: **project/app/views.py**
```python
from django.views.generic import View
from djurls import umap


@umap(r'^fn-based/$', name='fn_based')
def fn_based_view(request):
    return


@umap(r'^class-based/$', name='class_based')
class ClassBasedView(View):
    template_name = 'app/index.html'


umap(r'^example/$', name='example')(
    ClassBasedView.as_view(template_name='app/example.html')
)
```

### Namespaces & Includes

###### You can also use namespaces/includes with `umap`:

File: **project/app/urls.py**
```python
from django.conf.urls import include
from django.conf.urls import url

namespace_patterns = []
included_patterns = []

urlpatterns = [
    url(r'^namespace/$', include(namespace_patterns, namespace='test'),
    url(r'^include/$', include(included_patterns),
]
```

File: **project/app/views.py**
```python
from django.views.generic import View
from djurls import umap


@umap(r'^fn-based/$', name='fn_based', namespace='test')
def fn_based_view(request):
    return


@umap(r'^class-based/$', name='class_based', include='included_patterns')
class ClassBasedView(View):
    pass

```

### What does it do?

###### By using the `umap` decorator, you won't need to set your URLs like in the example below:

File: **project/app/urls.py**
```python
from app.views import fn_based_view
from app.views import ClassBasedView
from django.conf.urls import include
from django.conf.urls import url

namespace_patterns = [
    url(r'^fn-based/$', fn_based_view, name='fn_based'),
]

included_patterns = [
    url(r'^class-based/$', ClassBasedView.as_view(), name='class_based'),
]

urlpatterns = [
    url(r'^namespace/', include(namespace_patterns, namespace='test'),
    url(r'^include/', include(included_patterns),
    url(r'^example/$', ClassBasedView.as_view(
            template_name='app/example.html'), name='example'),
]

```


## The `uconf` function

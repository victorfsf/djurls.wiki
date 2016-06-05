# Sumary

- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#)
  - [The **umap** decorator](#the-umap-decorator)
    - [Namespaces & Includes](#namespaces--includes)
    - [Patterns Priority](#patterns-priority)
    - [What does it do?](#what-does-it-do)
  - [The **uconf** function](#the-uconf-function)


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

### Patterns Priority

Setting a priority makes sure that certain patterns will be found first. Take the following URLs, for example:

File: **project/app/urls.py**
```python
from app.views import fn_based_view
from app.views import ClassBasedView
from django.conf.urls import url

urlpatterns = [
    url(r'^(?P<test>[-\w]+)/$', ClassBasedView.as_view()),
    url(r'^test/$', fn_based_view, name='example'),
]
```

Without the right order, you'll never be able to reach the last pattern, since the url `test/` will match the first case. By knowing which patterns should come first, you can avoid this problem. The right thing to do would be:

File: **project/app/urls.py**
```python
from app.views import fn_based_view
from app.views import ClassBasedView
from django.conf.urls import url

urlpatterns = [
    # if the URL is 'test/', it'll match the first one.
    url(r'^test/$', fn_based_view, name='example'),
    # otherwise, it'll match the last one.
    url(r'^(?P<step>[-\w]+)/$', ClassBasedView.as_view()),
]
```

Now, with `umap`'s `priority` argument, you can define which patterns comes first:

File: **project/app/views.py**
```python
from django.views.generic import View
from djurls import umap


# No priority means that umap will run 'urlpatterns.append'.
@umap(r'^(?P<step>[-\w]+)/$')
class ClassBasedView(View):
    pass

# priority 0 means it should be at the beginning of the urlpatterns list.
@umap(r'^test/$', name='example', priority=0)
def fn_based_view(request):
    return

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
    url(r'^namespace/', include(namespace_patterns, namespace='test')),
    url(r'^include/', include(included_patterns)),
    url(r'^example/$', ClassBasedView.as_view(
            template_name='app/example.html'), name='example'),
]

```


## The `uconf` function

###### `uconf` lets you set a namespace or include value, then returns a decorator with one of these values already set. See the examples below:

File: **project/app/views.py**
```python
from django.views.generic import View
from djurls import uconf

# creates a decorator with the namespace already set.
cbv = uconf(namespace='cbv')
# creates a decorator with the include already set.
fbv = uconf(include='fn_based_patterns')

# even though these views have the same name/url,
# they are not the same:
#     one belongs to the 'cbv' namespace, 
#     the other belongs to the 'fn_based_patterns' list.

@cbv(r'^example/$', name='example')
class ClassBasedView(View):
    pass

@fbv(r'^example/$', name='example')
def fn_based_view(request):
    return

```
_config.yml

```yaml
url: "https://dgeibi.github.io"
enforce_ssl: dgeibi.github.io
```


_includes/head.html

```Javascript
<head>
 {% if site.enforce_ssl %}
  <!--
    redirect users to the https version of the website.
    but: only check when on the production domain, as set in _config.yml.
   -->
  <script type="text/javascript">
    var enforce = "{{ site.enforce_ssl }}";
    if ((enforce == window.location.host) && (window.location.protocol != "https:"))
      window.location = window.location.toString().replace(/^http:/, "https:");
  </script>
 {% endif %}


...


 <link rel="canonical" href="{{ site.url }}{{ page.url }}" />
 <link rel="shortcut icon" type="image/png" href="/favicon.png">
</head>
```

[GitHub Pages Now (Sorta) Supports HTTPS, So Use It](https://konklone.com/post/github-pages-now-supports-https-so-use-it)
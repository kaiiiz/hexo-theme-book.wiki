```yml
home_page: home.md # filename under /source/_posts/
menu_page: menu.md # filename under /source/_posts/

lightgallery: false
disqus_shortname: 
```

## Home page

```yml
home_page: home.md # filename under /source/_posts/
```

This option specified the contents you want to render in home page (home page is the `url` specified in `_config.yml`)

The constraint of this option is that the post **must located in** `source/_post/`

For instance, if you want to render `source/_post/home.md` in home page, you must specified `home.md` in this option

## Sidebar menu

```yml
menu_page: menu.md # filename under /source/_posts/
```

This option specified the contents you want to render in sidebar menu

The constraint of this option is that the post **must located in** `source/_post/`

For instance, if you want to render `source/_post/menu.md` in sidebar menu, you must specified `menu.md` in this option

Here is the example in hexo-theme-book-demo: [/source/_posts/menu.md](https://raw.githubusercontent.com/kaiiiz/hexo-theme-book-demo/master/source/_posts/menu.md)

## Lightgallery

The result of lightgallery, see [demo](https://kaiiiz.github.io/hexo-theme-book-demo/hexo-unit-test/images/)
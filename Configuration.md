```yml
home_page: home.md        # filepath under /source/_posts/
menu_page: menu.md        # filepath under /source/_posts/
author_img:               # filepath of author image
favicon_url: favicon.png  # filepath of favicon

zoom_image: true
codeblock:
  # Code Highlight theme
  # Available values: normal | night | night eighties | night blue | night bright | solarized | solarized dark | galactic
  highlight_theme: normal

comments:
  utterances:
    enable: false
    user: # your github user name
    repo: # your github repo name
    theme: github-light # github-light | github-dark | github-dark-orange | icy-dark | dark-blue | photon-dark
  disqus:
    enable: false
    shortname: # your disqus shortname
  gitalk:
    enable: false
    githubID: # your github id
    repo: # GitHub repository e.g. kaiiiz.github.io
    ClientID: # GitHub Application Client ID
    ClientSecret: # GitHub Application Client Secret
    adminUser: # GitHub repository owner and collaborators
    labels: 'gitalk' # GitHub issue labels
    distractionFreeMode: true

google_analytics: # UA-XXXXX-Y
```

## Home page

```yml
home_page: home.md # filename under /source/_posts/
```

This option specified the contents you want to render in home page (home page is the `url` entry specified in root `_config.yml`)

The constraint of this option is that the post **must located in** `source/_post/`

For instance, if you want to render `source/_post/home.md` in home page, you must specified `home.md` in this option

## Sidebar menu

```yml
menu_page: menu.md # filename under /source/_posts/
```

This option specified the contents you want to render in sidebar menu

The constraint of this option is that the post **must located in** `source/_post/`

For instance, if you want to render `source/_post/menu.md` in sidebar menu, you must specified `menu.md` in this option

Sidebar menu syntax please check [Menu Realtime demo](https://kaiiiz.github.io/hexo-theme-book-demo/demo/menu-realtime/), here is the example in hexo-theme-book-demo: [/source/_posts/menu.md](https://raw.githubusercontent.com/kaiiiz/hexo-theme-book-demo/master/source/_posts/menu.md)
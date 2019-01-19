Welcome to the vue-ecommerce wiki!

jacobhsu vueapi  
jacob.hsu.tw@gmail.com / vueapi

Notes
=== 
`node_modules/bootstrap/_variables.scss` save as  `src/helpers/_variables.scss`  
缺 `<router-view/>` 重新執行 `vue init webpack eshop` install vue-router

import 'bootstrap'
> npm install --save jquery popper.js

$('#productModal').model('show');  
> import $ from 'jquery';  

Node Sass could not find a binding for your current environment: Windows 64-bit with Node.js 11.x  
> npm rebuild node-sass  


local 刪除遠端 branch
> git push origin :gh-pages


VUE項目中eslint報錯： [Expected linebreaks to be 'LF' but found 'CRLF'](https://blog.csdn.net/weixin_42342975/article/details/81486373)
> eslintrc.js中修改配置  在rules對象最後添加：  'linebreak-style': ["error", "windows"],


Updates were rejected because a pushed branch tip is behind its remote  

> [Git push to gh-pages (Updates were rejected)](https://stackoverflow.com/questions/52087783/git-push-to-gh-pages-updates-were-rejected)
```
$ git push origin --delete gh-pages
$ git subtree push --prefix dist origin gh-pages
```

[Git如何刪除版本庫中的一個提交?](https://segmentfault.com/q/1010000000115900)  
```
$ git reset --hard HEAD~1  
$ git push --force
```
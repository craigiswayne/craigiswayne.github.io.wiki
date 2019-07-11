## Angular Components should be named after function rather than location
Example, a component for your latest posts on your home page, should not be called the `home-posts-component` or worse yet, `home-component`

rather, encapsulate everything relating to that component within it's own folder, something like

```
app.component.html
app.component.ts
+ latest-posts
  |_ latest-posts.component.html
  |_ latest-posts.component.ts
```

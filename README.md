# SecondGitRepo

This small Git practice repository contains a page with three example paragraphs. The [stylesheet](style.css) controls their text color.

[Open the live demo on Vercel](https://adityagit-second-git-project.vercel.app)

## Local preview

Open the local copy of [index.html](index.html) in your browser. If you have Python 3, you can also preview the page over HTTP by running this command from the repository root.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [the local preview](http://127.0.0.1:8000/).

## Try a CSS change

In [style.css](style.css), change `firebrick` to `darkblue` in the `p` rule and save the file. Reload the page. The three paragraphs should change color and the heading should keep its original color.

Review the edit from the repository root.

```sh
git diff -- style.css
```

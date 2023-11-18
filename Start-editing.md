After you have setup your environment, you can start to add/edit content.

### How to add content

[Markdown links doc](https://vitepress.dev/guide/markdown#links)

All pages are built based on markdown syntax. Read Vitepress doc and know how to edit a markdown file and you should be fine.

### Content organization

Every file inside [/docs](https://github.com/PHAredes/Blas2-Speedrun-Guide/tree/content/docs) folder (excluding content inside /.vitepress and /public) is rendered as a html page and is accessible on the site through its path.

- /.vitepress is a configuration folder, you shouldn't bother with that
- /public folder is meant to serve assets for the project

The /docs folder is considered the root folder for indexing purposes. The /public folder can be referenced as it is the root folder for importing purposes.

```python
/docs/arsenal/ruego/index.md # can be referenced as /arsenal/ruego/index.md or just /arsenal/ruego/
/docs/arsenal/veredicto/veredicto.png # can be referenced as /arsenal/veredicto/veredicto.png
```

It is better explained [here](https://vitepress.dev/guide/routing)

### To which Branch should I open a pull request?

- If you are adding content to the guide, choose "content" branch;
- If you are purposing changes to guide behavior or site structure, choose "dev" branch;

Don't open a PR to "main" branch, it will be refused with no further explanations


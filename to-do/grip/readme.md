Grip is a markdown to html converter. I use it to generate documentation. This is the source grip because the version installed from brew has a couple of bugs this one doesn't have.

To install this version of grip do the following using the global (system) python.
``` 
pip install -e /Users/Rafa/Config/grip/src
```

Here are my original notes about grip and mermaid:

## Render markdown files with diagrams to html.

This is useful for writing documentation with or without diagrams. An example of this is [here](file:///Users/Rafa/Projects/MedTech/repos/guard_home_app/docs). 

The idea is to write markdown documents as usual in .md files, "draw" diagrams in mmd files as described [here](https://mermaid.js.org/intro/), convert the diagrams to svg as described [here](https://github.com/mermaid-js/mermaid-cli), and then view the whole thing in a web browser. From there you can print to pdf.

Here's an example, **note the img html tag** .

1. In something.md:
```
# Hello there

Blah Bluh

* Yas
* Yes

<p align="center"><img src="img/image.svg" width="200px" alt="hello" /></p>
```

2. In image.mmd:
```
---
title: Hello Title
config:
  theme: base
  themeVariables:
    primaryColor: "#DDDDDD"
---
flowchart
	Hello --> World
```

3. Convert .mmd to .svg
```
mkdir -p out/img
mmdc --theme neutral --outputFormat svg --input image-1.mmd -o out/img/image-1.svg
```
This should be useful for converting all mmd files:

`fd -e mmd -x mmdc --theme neutral --outputFormat svg --input {} --output out/img/{.}.svg`

4. Convert .md to .html
```
grip something.md --export out/index.html
```
5. Optionally run a live server for live preview of md stuff. You still need to generate the images with #3.
```
ln -s out/img
grip something.md --browser

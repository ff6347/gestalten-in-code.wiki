Contributing Projects
=====================

## Table of Contents



## Preamble 

Awesome You want to contribute a project! 👍  

If you want to contribute a project, or have to because you took the seminar, you should take the following things in account:   

- Text files should be markdown  
- Text files need a yaml frontmatter  
- Image files need fixed formats  
- Spell check the hell out of it  
- English please  
- Folder names need to be URL save  
- You need to follow a fixed folder structure and naming convention
- If you want a different license then the projects one you need to specify it  
- Code should be contributed as sketch and linked instead of pasting it here  

You can see the source for an example project here.  

## Structure  

Your folder structure should be as the following example:  

    .
    ├── assets
    │   ├── images
    │   │   └── out.png
    │   └── pdfs
    │       └── example.pdf
    ├── splash.png
    └── index.md

The main folder only contains three files: `index.md`, `splash.png` and `thumb.png` (the sizes for these are defined in the [Images section](#Images)). You can place additional files in the folder assets. Images go into `assets/images/` PDFs go into `assets/pdfs/`. If you need anything else create a folder in assets that contains other files.  

## Markdown Files  

Your whole project should fit into the `index.md` file. Use simple Markdown [M↓] to write your text. You can take a look into the basic Markdown rules [here](http://daringfireball.net/projects/markdown/syntax).  

## Frontmatter  

Your `index.md` needs a yaml frontmatter to be parsed. It should contain the following basic informations:  

    ---
    layout: project
    title: Rabbit Season vs. Duck Season  
    authors: [Bugs Bunny, Duffy Duck, Elmar Fudd]
    authors-url: [https://example.com,https://example.com,https://example.com]
    ---

You can extend these informations if you need to with [yaml syntax](https://en.wikipedia.org/wiki/YAML). These values can then be accessed within your markdown like this `{{my_variable}}`. Normally you should not need this.  

The layout variable is fixed. Do not change it. All others can be named by you. Titles should be `Title Case`, the `authors` and `authors-url` arrays need to be in the right order.  

## Images  

There are 3 different kinds of images. Splash images, normal images and thumbnails. All images should be PNG 24 images.  

__!Your project at least needs a splash and a thumbnail.__  

### Splash images  

A splash image can be used to show large things. For 
## Style  
## Naming  
## Code  
## License  
## Creating a Gallery
- After install ([click](https://github.com/ArTDsL/puregallery-js/wiki/Setting-up) here to learn how to install), you can create your first gallery, let's walkthrough this process together...

1. You need to create a DIV and set the ID to **puregallery**, this DIV will load the gallery elements when the page is load:
```html
<div id="puregallery">
</div>
```
2. In the same DIV that we create above we gonna set **2 parameters**, the first one is **data-pg-gallery** and the second one will be **data-pg-size**.<br>
2.1. **data-pg-gallery** - The `data-pg-gallery` is the gallery identification number;<br>
2.2. **data-pg-size** - The `data-pg-size` is the gallery size in pixels;<br>
```html
<div id="puregallery" data-pg-gallery="1" data-pg-size="800x600">
</div>
```
_PS: In the future if you want to create another gallery in the same page as this one you will change the ID to 2, the next one will be 3 and so on..._

***Pure Gallery is now set and ready to receive images!***
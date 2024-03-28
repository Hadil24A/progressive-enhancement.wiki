## Component 1: File upload  
### Analyseren
**Wat doet dit component en wat de core functionaliteit is?**
De core functionaliteit is het posten van data.

### Ontwerpen
**Component en interactie schets**

<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/93fca1f4-f592-4456-b793-0929de3eea72" height="250px">

### Analyseren
**Welke html heb je voor de core functionaliteit nodig?**
Om een afbeelding up te loaden heb je een `input` nodig. Je geeft dat de `type="file"` en `accept=".png" ".jpeg"`. Zo kan je een afbeelding uploaden. Ook maak en een upload button met `type="submit"`.

<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/b5b25609-6f5f-45d7-a015-b78b84f25103" width="500px">
<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/5ff0427f-1987-480b-8021-92c6304f5d47" width="500px">

**Bronnen**
* https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/file
* https://medium.com/geekculture/how-to-preview-images-before-upload-with-javascript-3420e3cd2f1c
* https://dev.to/jaymeeu/how-to-create-a-custom-image-uploader-with-image-preview-36lb
* https://levelup.gitconnected.com/preview-an-image-before-uploading-using-javascript-953557f54154

### Ontwerpen
**Breakdownschets**

<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/c3c103a5-6e71-4c59-80a2-b42ea8015a16" height="250px">

### Bouwen
[Commit](https://github.com/Hadil24A/progressive-enhancement/commit/a249c5c152ef9722615e1b6cb2b4abaeba72cbb1)

**HTML**
```
                <form method="post" >
                <div class="image-preview-container">
                        <div class="preview">
                                <img src=# alt="Preview uploaded image" id="imagePreview" />
                        </div>
                        <label for="file-upload">Selecteer je afbeelding</label>
                        <input type="file" id="file-upload" accept="image/*" onchange="previewImage(event);" />
                </div>
                <button type="submit" class="fdnd-button">Uploaden</button>
                </form>
```

**CSS** 

Voor de stijling heb ik het filmpje proberen na te maken.

<img src= "https://github.com/Hadil24A/progressive-enhancement/assets/144008714/25764253-7650-4b70-bec4-e9c5e4114e39" width= "200px">

**JavaScript**
Ik heb de JavaScript-code gebouwd met behulp van de bronnen hierboven.
```
                <script type="module">
                        let input = document.getElementById('file-upload');
                        let previewImage = () => {
                                let files = input.files;
                                if (files && files.length > 0) {
                                        let fileReader = new FileReader();
                                        let preview = document.getElementById('imagePreview'); 
                                        fileReader.onload = function (event) {
                                                preview.style.display = 'block';
                                                preview.setAttribute('src', event.target.result);
                                        }
                                        fileReader.readAsDataURL(files[0]);
                                }
                        }
                        input.addEventListener("change", previewImage);
                </script>
```
### Integreren
Via github pages heb ik de 'site' live gezet.

[Live URL](https://hadil24a.github.io/progressive-enhancement/file.html)

### Testen
**Test op verschillende browsers en devices.**

> Chrome, Canary & Edge
<img src= "https://github.com/Hadil24A/progressive-enhancement/assets/144008714/ee7640c2-84f2-4694-a8fa-d7bab23d1a94" width="400px">


> Chrome on mobile, Samsung internet
<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/84cd6557-1bac-4be8-89bb-ccc7213d66fc" height="400px">
<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/b51f5b25-fd9f-4b4f-9eca-0f6eb2110032" height="400px">


> Safari on mobile
<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/8e85fe3d-0c99-463f-8290-e78dd71678a6" height="400px">

> Opera gx
<img src="https://github.com/Hadil24A/progressive-enhancement/assets/144008714/08502b99-8b7e-4801-8973-363a436d2db9" width="400px">

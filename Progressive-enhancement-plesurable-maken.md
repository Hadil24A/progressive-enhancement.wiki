#### [Commit](https://github.com/Hadil24A/progressive-enhancement/commit/5e0ebd4a90aad6fcc1c790905016aa73bd130cf5)


## File upload
Ik heb de site more plesurable gemaakt door een animatie toe te voegen aan de 'upload' button.

<img src="https://i.imgur.com/Y0x0EQF.gif" width="800px">

### Hover animation
Ik heb een hover geplaatst op de button, het svg'tje in de button beweegt dan naar links.

```
.fdnd-button:hover #arrow {
	animation: ready infinite 1s ease-in-out;
}

@keyframes ready {
	0%, 
        100% { 
               transform: translateX(0); 
         }
	 40% { 
	       transform: translateX(0.5em); 
	 }
	 80% { 
	       transform: translateX(-0.1em); 
	 }
}
```

### On Click animation
Met behulp van JavaScript heb ik nog een animatie toegevoed. Als er op de upload 'button' wordt geklikt, vliegt de button als het ware weg.

```
.buttonGone {
	animation: done 1s 1;
}

@keyframes done {
	0% { transform: translateX(0); }
	100% { transform: translateX(100em) }
}
```

```
document.addEventListener('DOMContentLoaded', function () {
let button = document.querySelector('.fdnd-button');
	button.addEventListener('click', function () { 
		this.classList.toggle('buttonGone');
	});
});
```

## Frequently asked questions
Ik heb de markering aangepast en een animatie toegevoegd. Hiervoor heb ik geen JavaScript gebruikt, maar wel een animatie toegepast bij `details[open]`. Ook heb ik een keyframes animatie toegevoegd.

<img src="https://i.imgur.com/E6UHe6V.gif" width="800px">

**Open details animation:**

```
     details {
      border: 2px solid black;
      border-radius: 8px;
      cursor: pointer;
      margin: 2em;
      padding: 1em;
      width: max-content;
      border: solid 3px rosybrown;
    }

@keyframes opening {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
```

**Details marker animation:** 

```
details summary::before {
  content: "🡢";
  display: inline-block;
  margin-right: 10px;
  transition: transform 0.8s ease;
}

details[open] summary::before {
  transform: rotate(450deg) scale(1.2);
}
```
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

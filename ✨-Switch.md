De switch, ook wel een schuifje om iets in of uit te schakelen! Denk bijvoorbeeld aan je instellingen app. De core functionaliteit is dus echt om iets aan/uit te doen.

### Schets
![image](https://github.com/itsValyria/progressive-enhancement/assets/76444716/aa57f2e9-a8f6-4ba9-8c06-2982522a07c5)

### Eerste laag
De switch bestaat uit een div, met hierin een input checkbox en een label, en nog wat divjes voor het bolletje dat verschuift en de achtergrond. Eigenlijk best simpel! 

```html
		<div class="switch-container">
			<input type="checkbox" id="switch" class="switch-input">
			<label for="switch" class="switch-label">
				<div class="switch-inner"></div>
				<div class="switch-switch"></div>
			</label>
		</div>		
```

### Tweede laag
Hier word de checkbox zo gestyled dat het een slider wordt. De slide gebeurd door de regel ```left: 50%;```, hierdoor verschuift het witte bolletje naar de andere kant. Joepie. Ook word het tekstje ```aan``` op het checked witte bolletje weergeven door de psuedo class ```::before```.

```css
				.switch-container {
					position: relative;
					display: inline-block;
					width: 60px;
					height: 34px;
				}

				.switch-input {
					display: none;
				}

				.switch-inner {
					width: 100%;
					height: 100%;
					background-color: #ccc;
					border-radius: 17px;
					transition: background-color 0.3s;
					position: relative;
				}

				.switch-switch {
					position: absolute;
					top: 50%;
					left: 4px;
					transform: translateY(-50%);
					width: 26px;
					height: 26px;
					background-color: white;
					border-radius: 50%;
					transition: left 0.3s;
					cursor: pointer;
				}

				.switch-input:checked + .switch-label .switch-inner {
					background-color: #66E5BF;
				}

				.switch-input:checked + .switch-label .switch-switch::before {
					content: 'aan';
					position: absolute;
					top: 50%;
					left: 50%;
					transform: translate(-50%, -50%);
					font-size: 12px;
					font-weight: bold;
					color: black;
				}

				.switch-input:checked + .switch-label .switch-switch {
				  left: 50%;
				}
```

### Testing
Ik heb naast chrome (pc) getest op mijn telefoon (safari) en op firefox (pc). In alle browsers werkte het goed!
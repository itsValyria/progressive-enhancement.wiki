Ik ben begonnen bij de ratings, een leuke uitgaging. Het is mij uiteindelijk niet gelukt om de SVG sterren te gebruiken, dus ik heb daar een ```&#9733;``` voor gebruikt. Dit component is er een waar je iets een waardering kan geven, de core functionaliteit is om een input met fedback te genereren die je weer ergens voor kan gebruiken.

### Schets
![image](https://github.com/itsValyria/progressive-enhancement/assets/76444716/2f760ab2-ad90-4d34-bcba-743456d05ff5)

### Eerste laag
De HTML bestaat uit een form met daarin een fieldset, legend en een div. In deze div zitten alle labels en inputs. Deze inputs zijn uiteindelijk de sterren. 

```html
			<fieldset>
				<legend>Jouw beoordeling:</legend>
				<div class="star-rating">
					<input type="radio" id="5-stars" name="rating" value="5" />
					<label for="5-stars" class="star">&#9733;</label>
					<input type="radio" id="4-stars" name="rating" value="4" />
					<label for="4-stars" class="star">&#9733;</label>
					<input type="radio" id="3-stars" name="rating" value="3" />
					<label for="3-stars" class="star">&#9733;</label>
					<input type="radio" id="2-stars" name="rating" value="2" />
					<label for="2-stars" class="star">&#9733;</label>
					<input type="radio" id="1-star" name="rating" value="1" />
					<label for="1-star" class="star">&#9733;</label>
				</div>
			</fieldset>
```

### Tweede laag
De CSS, is heel simpel. De sterren zet ik naast elkaar met flexbox, ook zorg ik dat ze van 1 naar 5 gaan door row reverse te gebruiken, ze staan namelijk andersom in de HTML. Verder geef ik de labels een grijze kleur, en bij het klikken/hoveren word deze de FDND groen.

```css
			.star-rating {
				display:flex;
				flex-direction: row-reverse;
				font-size: 2em;
				justify-content: space-around;
				text-align:center;
				width:5em;
			}

			.star-rating input {
				display: none;
			}

			.star-rating label {
				color: #ddd;
				cursor: pointer;
			}

			.star-rating :checked ~ label {
				color: var(--green);
			}

			.star-rating label:hover,
			.star-rating label:hover ~ label {
				color:var(--green);
			}

```

### Testing
Ik heb naast chrome (pc) getest op mijn telefoon (safari) en op firefox (pc). In alle browsers werkte het goed!
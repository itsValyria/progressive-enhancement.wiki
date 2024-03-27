# ✨ Ratings
Ik ben begonnen bij de ratings, een leuke uitgaging. Het is mij uiteindelijk niet gelukt om de SVG sterren te gebruiken, dus ik heb daar een ```&#9733;``` voor gebruikt. Dit component is er een waar je iets een waardering kan geven, de core functionaliteit is om een input met fedback te genereren die je weer ergens voor kan gebruiken.

### Schets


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

# ✨ Switch
De switch, ook wel een schuifje om iets in of uit te schakelen! Denk bijvoorbeeld aan je instellingen app. De core functionaliteit is dus echt om iets aan/uit te doen.

### Schets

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

# ✨ Carrousel
De carrousel! Yes! Dit gebruik je om meerdere informatie te displayen, maar op een manier die niet gelijk de website ontiegelijk lang maakt. De core functionality is dus eigenlijk om informatie te displayen, maar dit alles op 1 plek. De user kan zelf kiezen wanneer hij verder of terug wil.

### Schets

### Eerste laag
Ik heb hier twee buttons, deze werken alleen met JavaScript en worden daarom ook alleen weergeven wanneer JavaSript het doet. Daar onder vind je een list, met de list items. Vrij simpel.

```html
		<button id="prevBtn" class="prev-btn" onclick="scrollCarousel('prev')">Vorige</button>
		<button id="nextBtn" class="next-btn" onclick="scrollCarousel('next')">Volgende</button>		

		<ul id="carousel">
			<li>“Websites leren bouwen, én praktijkervaring opdoen?”</li>
			<li>“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</li>
			<li>“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</li>
			<li>“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</li>
			<li>“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</li>
			<li>“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</li>
		</ul>
```

### Tweede laag
Hier zorg ik ervoor dat door middel van flex en een overflow-x alles naast elkaar staat en er een scrollbar ontstaat. Door scrollbar snapping te gebruiken, kom je altijd goed op een stukje content terecht. Op browsers waar het ondersteund wordt, haal ik de scrollbar weg met een ```@supports``` query.

```css
			ul {
				display: flex;
				overflow-x: auto;
				scroll-snap-type: x mandatory;
				scroll-behavior: smooth;

				font-size: 2em;
				font-weight: bold;
				text-align: center;
				height: 12em;
			}

			li {
				display: flex;
				align-items: center;
				justify-content: center;
				padding: 2em;
				min-width: 24em;
				scroll-snap-align: start;
			}
			.prev-btn, .next-btn {
					position: absolute;
					top: 50%;
					transform: translateY(-200%);
					z-index: 1;
			}

			.prev-btn,
			.next-btn {
					display: none;
			}

                       @supports (-webkit-scrollbar-width: none) or (scrollbar-width: none) {
				ul {
					scrollbar-width: none;
				}
			}
```

### Derde laag
Hier worden de buttons pas ingeladen wanneer de DOMcontent geladen is, dus als JavaScript het niet doet zullen de buttons niet verschijnen. Dit is handig omdat de buttons het zonder JS toch niet doen, en dan is het alleen maar verwarrend. Met de functie scrollCarrousel schuift de carrousel 400 pixels op of terug, zodat je de knoppen kan gebruiken om over de carrousel heen te klikken zonder dat je ergens in het midden van de content belandt. De scroll behavior staat op smooth, zodat het niet ineens in een miliseconde voor je neus veranderd.

```js
			document.addEventListener('DOMContentLoaded', function() {
			document.getElementById('prevBtn').style.display = 'inline-block';
			document.getElementById('nextBtn').style.display = 'inline-block';
			});

			function scrollCarousel(direction) {
					const carousel = document.getElementById('carousel');
					const scrollAmount = direction === 'prev' ? -400 : 400;
					carousel.scrollBy({
							left: scrollAmount,
							behavior: 'smooth'
					});
			}
```
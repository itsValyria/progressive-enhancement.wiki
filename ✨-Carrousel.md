De carrousel! Yes! Dit gebruik je om meerdere informatie te displayen, maar op een manier die niet gelijk de website ontiegelijk lang maakt. De core functionality is dus eigenlijk om informatie te displayen, maar dit alles op 1 plek. De user kan zelf kiezen wanneer hij verder of terug wil.

### Schets
![image](https://github.com/itsValyria/progressive-enhancement/assets/76444716/5d6b6176-5105-4ca5-881f-e938227a235c)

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

### Testing
Ik heb naast chrome (pc) getest op mijn telefoon (safari) en op firefox (pc). In alle browsers werkte het goed, als in de buttons deden het.

Enkel op mijn telefoon was de snap afstand te groot, dat komt omdat deze in pixels gaat. Dit kan ik oplossen door het om te zetten naar em, of media queries te schrijven/de javascript aan te passen.
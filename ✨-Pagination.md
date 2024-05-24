# 📅 23-05-2024 | Pagination

### Wat heb ik gemaakt
Ik heb een pagination functie gemaakt voor de overzicht pagina in mijn leertaak. Deze zorgt ervoor dat er maar maximaal 6 initiatieven worden weergeven.

<img width="1698" alt="image" src="https://github.com/itsValyria/progressive-enhancement/assets/76444716/e8e07371-0948-4c7d-9439-e56cb951277b">

### Eerste laag: HTML & Server-side

Voor de eerste laag heb ik gebruik gemaakt van HTML en server-side JavaScript. Dit zorgt ervoor dat zonder CSS en client-side JavaScript de functie alsnog werkt. Dit heb ik getest. Het ziet er alleen heel lelijk uit ;)

Het enige is dat zonder de CSS present, een diabled knop bijvootbeeld niet disabled lijkt, alleen standaard styling. Zonder CSS is de pagina navigeren dus een stuk lastiger, maar ik heb wel mijn best gedaan.

```html
  <div class="overzicht__pagination">
    <!-- Previous link -->
    <a href="/overzicht?page=<%= currentPage - 1 %>"
       class="pagination__link <%= currentPage === 1 ? 'disabled' : '' %>">
      Vorige
    </a>
    
    <!-- Page numbers -->
    <% for (let i = 1; i <= totalPages; i++) { %>
      <a href="/overzicht?page=<%= i %>"
         class="pagination__link pagination__number <%= currentPage === i ? 'pagination__current' : '' %>">
        <%= i %>
      </a>
    <% } %>
    
    <!-- Next link -->
    <a href="/overzicht?page=<%= currentPage + 1 %>"
       class="pagination__link <%= currentPage === totalPages ? 'disabled' : '' %>">
      Volgende
    </a>
  </div>
```

```js
  // GET-route voor de overzichtspagina met pagination en search
  app.get("/overzicht", function (request, response) {
    const page = parseInt(request.query.page) || 1; 
    const itemsPerPage = 6;
    const startIndex = (page - 1) * itemsPerPage;
    const endIndex = startIndex + itemsPerPage;
    const totalPages = Math.ceil(allAdvertisementsData.length / itemsPerPage);

    // Filter initiatieven op basis van de query, if provided!
    let servicesOnPage = allAdvertisementsData;
    const searchQuery = request.query.q;
    if (searchQuery) {
      servicesOnPage = allAdvertisementsData.filter(service =>
        service.title.toLowerCase().includes(searchQuery.toLowerCase())
      );
    } else {
      servicesOnPage = allAdvertisementsData.slice(startIndex, endIndex);
    }

    response.render("overzicht", {
      services: servicesOnPage,
      currentPage: page,
      totalPages: totalPages,
      searchQuery: searchQuery
    });
  });
```

### Tweede laag: CSS

Met de CSS heb ik benodigde styles toegevoegd voor de pagination, zoals de styling voor de disabled knoppen, placement van de pagination etc. Ook heb ik media queries gebruikt om de site responsive te maken, jeej! Super fijn. De site is sowieso mobile first gebouwd.

Daarnaast heb ik een fade-in animatie voor de initiatieven, zodat ze fijn in je beeld komen. Dit maakt het extra pleasureable ;)

```css
.overzicht__pagination {
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 2em;
  padding-top: 0;
}

.overzicht__pagination span {
  margin: 1em;
}

.overzicht__pagination a {
  margin: 1em;
}

.overzicht__pagination a.disabled {
  color: var(--base--grey-62);
  pointer-events: none;
}

.pagination__current {
  color: var(--primary--green-accent);
  transform: scale(1.2);
  transition: transform 0.3s ease-in-out;
}

.pagination__number:hover {
  transform: scale(1.2);
  transition: transform 0.3s ease-in-out;
}

.fade-in {
  animation: fadeIn 0.5s ease-in-out forwards;
  opacity: 0;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
```

### Derde laag: Client-side enhancements

Voor de derde laag heb ik client-side code geschreven die het toelaat dat je de pagination kunt gebruiken zonder refresh, dat is namelijk super fijn!

```js
document.addEventListener('DOMContentLoaded', function() {
  const paginationLinks = document.querySelectorAll('.pagination__link');

  // Koppel een event listener aan elke pagination link
  paginationLinks.forEach(link => {
    link.addEventListener('click', function(event) {
      event.preventDefault(); // WOOP! PREVENT DEFAULT BITCH

      // Haal de URL en content van de volgende pagina op
      const nextPageUrl = this.getAttribute('href');
      fetchPage(nextPageUrl);
    });
  });

  // Functie om een pagina op te halen via Fetch API
  function fetchPage(url) {
    fetch(url)
      .then(response => response.text())
      .then(html => {
        // Maak een DOM-parser aan
        const parser = new DOMParser();
        // Parse de HTML van de nieuwe pagina
        const newDocument = parser.parseFromString(html, 'text/html');
        // Selecteer de inhoud van de nieuwe pagina
        const newContent = newDocument.querySelector('.overzicht__container');
        // Selecteer de pagination van de nieuwe pagina
        const newPagination = newDocument.querySelector('.overzicht__pagination');

        // Controleer of zowel inhoud als pagination zijn gevonden, anders PROBLEMEN
        if (newContent && newPagination) {
          // Selecteer de container van de huidige pagina-inhoud
          const container = document.querySelector('.overzicht__container');
          // Vervang de inhoud van de container door de nieuwe inhoud
          container.innerHTML = newContent.innerHTML;

          // Selecteer de container van de pagination
          const paginationContainer = document.querySelector('.overzicht__pagination');
          // Vervang de inhoud van de pagination door de nieuwe pagination
          paginationContainer.innerHTML = newPagination.innerHTML;
        } else {
          console.error('Oeps! Geen inhoud of paginering gevonden in de respons.');
        }
      })
      .catch(error => {
        console.error('Fout bij het ophalen van de pagina:', error);
      });
  }
});

```

### Known bugs that need fixing

Er zijn een paar dingen die ik nog wil of moet veranderen.

* Er is nog geen message wanneer je geen zoekresultaten hebt.
* Hij kijkt nu in het algemeen of een letter in de titel zit, voor optimaal gebruik moet hij eigenlijk kijken naar een heel woord.
* Als je meer dan 6 resultaten hebt, werkt de pagination niet meer. Je ziet het wel staan, maar het maximum van 6 items per page werkt niet meer.
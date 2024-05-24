# 📅 23-05-2024 | Like

### Wat heb ik gemaakt?

Ik heb een like interaction die eigenlijk bestaat uit een form met een checkbox, die op elk initiatief getoond wordt.

### Eerste laag: HTML & Server-side JS

```html
<form action="/like" method="POST" class="overzicht__like--form">
          <label class="heart-checkbox" for="<%= service.id %>-like">
            <input type="checkbox" name="like" id="<%= service.id %>-like" value="<%= service.id %>" />
            <i class="fas fa-heart"></i>
            <div class="spinner"></div>
            <span><%= service.likes %></span>
          </label>
        </form>
```

```js
// POST-route voor het liken van een service
  app.post("/like", async function (request, response) {
    const { like_id } = request.body;
    console.log("Like verzoek voor service met ID:", like_id);
    const service = allAdvertisementsData.find(
      (service) => service.id === parseInt(like_id)
    );
    if (service) {
      // Up het aantal likes voor de service
      service.likes = (service.likes || 0) + 1;
      // Update het aantal likes in de Directus API
      try {
        await fetchJson(baseUrl + `/items/dh_services/${like_id}`, {
          method: "PATCH",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify({ likes: service.likes }),
        });
      } catch (error) {
        console.error(
          "Fout bij het patchen van het aantal likes in de Directus API:",
          error
        );
        // Hier kun je een fout behandelen voor de user.
      }
      //Laat het weten als het liken succesvol is.
      console.log("Aantal likes bijgewerkt voor service:", service); // Log het bijgewerkte service object
    } else {
      // Laat het weten als de service niet gevonden is.
      console.log("Service niet gevonden voor ID:", like_id);
      response.status(404).send("Service niet gevonden");
    }
  });
```
```

### Tweede laag: CSS

Met CSS style ik de checkbox als een hartje, en zorg ik voor duidelijke states zoals unliked, liked en error.

```css
.heart-checkbox {
  display: flex;
  justify-content: center;
  align-items: center;
  position: absolute;
  background-color: var(--base--white);
  border-radius: 8px;
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  top: 14px;
  left: 14px;
  padding: 0 10px 0 6px;
}

.heart-checkbox span {
  color: var(--base--grey-19);
  font-size: 24px;
}

.heart-checkbox input {
  opacity: 0;
  cursor: pointer;
  display: none;
}

.heart-checkbox i {
  display: flex;
  align-items: center;
  justify-content: center;
}

.heart-checkbox .fa-heart {
  font-size: 22px;
  height: 40px;
  width: 40px;
  color: #ccc;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: var(--base--white);
  border-radius: 8px;
  transition: ease-in-out 0.2s;
}

.heart-checkbox input:checked + i.fa-heart {
  color: var(--primary--green-accent);
}

.heart-checkbox:hover i.fa-heart {
  color: var(--base--grey-19);
}

.heart-checkbox-error {
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 22px;
  height: 40px;
  width: 40px;
  color: var(--base--black);
}
```

<img width="315" alt="image" src="https://github.com/itsValyria/progressive-enhancement/assets/76444716/1e934ac0-57a5-4fb0-9a5e-4481047d0926">


### Derde laag: Client-side JS

Met client-side code zorg ik ervoor dat de like werkt zonder refresh, dat is wel zo pleasurable. Ook heb je dan een loading state. Jeej.

```js
// Voeg een eventListener toe voor alle checkboxes
  likeCheckboxes.forEach(function (checkbox) {
    checkbox.addEventListener("change", function () {
      const serviceId = this.value;
      const isLike = this.checked;
      const likeCount = this.parentElement.querySelector("span");
      const heartIcon = this.parentElement.querySelector("i.fas.fa-heart");
      const spinner = this.parentElement.querySelector(".spinner");

      console.log("Checkbox changed:", this.checked);
      console.log("Initial state - heartIcon:", heartIcon.style.display, "spinner:", spinner.style.display);

      // Show spinner en hide heart icon
      heartIcon.style.display = "none";
      spinner.style.display = "block";

      // Als de checkbox checked is, up de like count, anders eentje eraf halen!
      if (this.checked) {
        likeCount.textContent = parseInt(likeCount.textContent) + 1;
      } else {
        likeCount.textContent = parseInt(likeCount.textContent) - 1;
      }

      console.log("Updated like count:", likeCount.textContent);

      // Update de Like count in de Directus API
      fetch("/like", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({ like_id: serviceId, isLike: isLike }), // Voeg isLike parameter toe
      }).then(function (response) {
        if (!response.ok) {
          throw new Error("Failed to update likes count in Directus API");
        }
        console.log("Like count successfully updated");
        // Hide spinner and show heart icon when request is complete
        spinner.style.display = "none";
        heartIcon.style.display = "flex";
      }).catch(function (error) {
        console.error("Error updating likes count:", error);
        // Hide spinner and show heart icon if there's an error
        spinner.style.display = "none";
        heartIcon.style.display = "flex";

        // Verander naar een broken heart
        heartIcon.className = "fas fa-heart-broken heart-checkbox-error";
        // Disable de checkbox tot een refresh
        checkbox.disabled = true;
        // Geef een pop-up met een foutmelding en instructie hoe nu verder
        alert(
          "Oeps! Er is iets mis gegaan bij het liken van dit initiatief. Herlaad de pagina en probeer het opnieuw."
        );
      });
    });
  });
```

![image](https://github.com/itsValyria/progressive-enhancement/assets/76444716/b27ed718-c2a8-44cc-888f-d87358f16c14)


### Known bugs that need fixing

None so far! WOOP!
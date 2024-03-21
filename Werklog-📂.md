## 18 maart - setup

het is me deze keer wel gelukt om zelf het server.js bestand in te richten en de eerste routes te maken!! nu coderen :D 

## 20 maart - /playlist/:slug

het begin is er! dit werkt (kind of..)!

```js
app.get("/playlist/:slug", function (request, response) {
  fetchJson(apiUrl + "/tm_playlist?fields=slug" + request.params.slug).then((apiData) => {
    response.render("playlist-detail", {
      stories: storiesData.data,
      playlists: playlistsData.data,
      favs: favs,
    })
  })
})
```

nu nog zien te ontdekken waarom het de content niet laat zien op die pagina..

## 21 maart - side quest: penguin animation / empty state

eerst nog geprobeerd om die route en de detail page te fixen maar het werkt niet echt mee. dus. wat anders gaan doen:

![ezgif com-video-to-gif-converter](https://github.com/lisagjh/tumi-mundo-interactive-functionality/assets/131701505/fbb09556-3753-4c52-9421-97d05f562186)

het begin van de empty state voor de fav playlist section.

very important business here!!


### animatie verbeterd 

een extra frame toegevoegd waardoor die een ietsje smoother is

![ezgif com-video-to-gif-converter (1)](https://github.com/lisagjh/tumi-mundo-interactive-functionality/assets/131701505/aa558b79-7dac-457a-89c7-267d4f60528a)


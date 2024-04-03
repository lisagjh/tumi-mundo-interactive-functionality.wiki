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


## 25 maart - /playlist/:slug

finally. 

![Scherm­afbeelding 2024-03-26 om 17 34 33](https://github.com/lisagjh/tumi-mundo-interactive-functionality/assets/131701505/b5a79b60-d4f3-43b2-a7a4-d91e1ed322c2)

eindelijk rendert het alleen de ene playlist. mede mogelijk gemaakt door joost en suus :D 
nu nog uitvinden hoe je alleen de stories die in die playlist zitten laat zien..... 🤔

## 26 maart - WIP

begonnen met het stylen van de playlist detail page! 

![Scherm­afbeelding 2024-03-26 om 18 13 09](https://github.com/lisagjh/tumi-mundo-interactive-functionality/assets/131701505/a390afe7-ae4c-4e68-8149-ccb2c9411e78)

Ik heb eerst het idee in figma uitgewerkt. Nu bouwen! lets go :) 


## 3 april - eindsprintje!

Vandaag veel gedaan. Eindelijk de POST route kunnen fixen! jeej. Dit is de code in de server.js die gebruikt word;

```js
// POST route for liking a playlist
app.post("/playlist/:slug/like", function (request, response) {
  // Extract the playlist ID from the request parameters
  const playlistSlug = request.params.slug;

  // Check if the playlist ID exists
  const playlist = playlistsData.data.find(
    (playlist) => playlist.slug === playlistSlug
  );

  // If the playlist is found, add it to the favs array
  if (playlist) {
    // Check if the playlist is already in the favs array
    if (!favs.some(item => item.slug === playlist.slug)) {
      // Add the playlist to the favs array
      favs.push(playlist);
      console.log("Playlist added to favs:", playlist);
    } else {
      console.log("Playlist is already in favs:", playlist);
    }
  } else {
    console.log("Playlist not found with slug:", playlistSlug);
  }

  // Redirect back to the home page after liking the playlist
  response.redirect(303, '/')
});
```

in de html word deze form gebruikt:

```ejs 
<form action="/playlist/<%= playlist.slug %>/like" method="POST">
                    <button class="like-button" aria-label="like">
                      <svg class="unliked" width="24" height="24" viewBox="0 0 24 24" fill="none"
                        xmlns="http://www.w3.org/2000/svg">
                        <path
                          d="M11.6536 7.15238C11.8471 7.33832 12.1529 7.33832 12.3464 7.15238C13.1829 6.34871 14.326 5.75 15.6 5.75C18.1489 5.75 20.25 7.64769 20.25 10.0298C20.25 11.7261 19.4577 13.1809 18.348 14.428C17.2397 15.6736 15.7972 16.7316 14.4588 17.6376L12.1401 19.207C12.0555 19.2643 11.9445 19.2643 11.8599 19.207L9.54125 17.6376C8.20278 16.7316 6.76035 15.6736 5.65201 14.428C4.54225 13.1809 3.75 11.7261 3.75 10.0298C3.75 7.64769 5.85106 5.75 8.4 5.75C9.67403 5.75 10.8171 6.34871 11.6536 7.15238Z"
                          stroke="#C4C4C4" stroke-linecap="round" stroke-linejoin="round" />
                      </svg>
                    </button>
```
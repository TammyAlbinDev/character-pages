# Character Pages

A Rick and Morty character website built using HTML,
CSS, Bootstrap, JavaScript, and API pagination.

## API

Rick and Morty API
https://rickandmortyapi.com/

## How paging works

The ?page= parameter tells the API which page of
characters to return.

When I click Next, the page variable increases by
one and loads the next group of characters.

I calculate the total pages by dividing the total
character count by 20 and rounding up using Math.ceil().

The Prev button is disabled on the first page,
and the Next button is disabled on the last page.

## Live site

https://tammyalbindev.github.io/character-pages/
# gik339 labb 3 grupp 27

Labb 3 i kursen Dynamiska webbapplikationer. Vi har byggt ett litet API med Express där man kan hämta och skapa tasks. Allt sparas i en array så det försvinner när servern startas om.

## Vad som finns

- GET /tasks – hämtar alla tasks
- POST /tasks – skapar en ny task, title måste finnas annars blir det 422
- GET /tasks/:id – hämtar en task, finns den inte blir det 404

## Köra

npm install
npm run dev
npm test

Node 24 behövs annars funkar inte npm install

## Gjort av

Felix Göstasson och Osama Bahssas

## How to edit content for:
### the website

Open the project with a 'IDE' software used for programming.
Makes use of the feature 'search everywhere', usually triggered by `Ctrl+Maj+F` to search for the text you want to modify.
This will show you which file to modify

### the automatic mailing after inscription
Le texte se trouve dans `/src/controllers/inscription/etape4.js#L34-L37`, balise `text`
```
).then(result => {
    const message = {
      from: config.email.from,
      to: result[1][0].email,
      subject: 'Hello',
      text: 'Bienvenue chez nous!'
    };
```

Ce qui active un envoi par https://www.mailgun.com/  


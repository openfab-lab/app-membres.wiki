## How to edit content for:
### the website

Open the project with a 'IDE' software used for programming. Le contenu des pages se trouve dans `/view`
I use for example: [Atom](https://atom.io/)  
> Makes use of the feature 'search everywhere', usually triggered by `Ctrl+Maj+F` to search for the text you want to modify.
> This will show you which file to modify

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

![image](https://user-images.githubusercontent.com/12049360/76939773-4c089e00-68f9-11ea-85ec-96b56b838375.png)
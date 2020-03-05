L'objectif de ce document est de rassembler les notes concernant les fonctions et l'utilisation de l'app. Ainsi que de préciser ce qui est implémenté, en cours et à faire.

_je commence en français, you're welcome to help and to translate it in any language you want.  
The following will also explain where we are at, and on what we need help.  
**Qapla'**_

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Roadmap?](#roadmap)
- [Howto:](#howto)
	- [website](#website)
	- [appMembre](#appmembre)
	- [inscription](#inscription)
	- [welcome mail](#welcome-mail)
	- [Registre BDD](#registre-bdd)

<!-- /TOC -->


## Roadmap?

L'application est intégrée au site web, et a pour but de

1. Communiquer sur nos activités (siteweb général)

- [x] onePage de présentation
- [ ] nouvelle version pour préciser `TODO`
  - [ ] l'association, les activités du club de geek
  - [ ] les workshops en cours et à préparer
  - [ ] les services non-DIY accessibles + galerie des jobs
  - [ ] Lien vers [RTFM](https://openfab.gitbook.io/rtfm/)

2. Nous localiser et permettre de nous contacter via un formulaire

- [x] formulaire vers mail @contact (mailgun?)
- [ ] manque un capcha anti spambot `TODO first`

3. Permettre une gestion en ligne des membres de l'association, càd l'inscription et l'affichage des profiles sur le site [openfab.be](https://openfab.be)

- [x] inscription via homepage
	- [ ] contenu des [étapes d'inscription](#inscription) `TODO first`
		- [ ] coordonées
		- [ ] assurance
		- [ ] RTFM
		- [ ] ... autres?
  - [x] [welcome mail](#welcome-mail) auto
  - [ ] notification des admins d'une nouvelle inscription `TODO`
  - [ ] statut des membres inscrits, affichage des actifs sur la page membre `TODO first`
      _suite à la validation manuelle de l'inscription_
	- [ ] ajout d'une récurrence de la cotisation, manuellement dans zoho. `TODO`
  - [ ] connect to zoho pour l'automatisation de la validation et des paiements `TODO next`

4. La gestion des profils membres.
- [x] numéro unique pour passport maker
- [ ] pour Admin, `TODO`
	- [x] liste des membres
	- [ ] où est la base de donnée complète, [condition d'accès](#registre-bdd)?
	- [ ] validation du profil, pour
		- [ ] cotisation
		- [ ] TVA si applicable
		- [ ] type d'usager: adhérent, effectif, accessibilité (local, machine, facturation, skill)
		- [ ] ajout de crédit
- [ ] pour Users, `TODO`
	- [x] vérification de son statut, accès à son profil
	- [ ] ajout du blaz
		- [x] github
		- [ ] instagram?
		- [ ] autre?
	- [ ] ajout du lien vers portfolio
	- [x] courte présentation
	- [ ] crédits disponible [Wallet]
	- [ ] badges skills?

5. Automatisation.  `TODO next`
- [ ] changement de banque, pour accès et consultation des soldes auto.
- [ ] lien entre zoho et banque
- [ ] génération facture pour la cotisation et
	- [ ] envoi pour paiement manuel.
	- [ ] paiement en ligne
- [ ] validation automatique de l'inscription. Zoho>appMembre
- [ ] Recharge en crédit en ligne. [Wallet]
- [ ] identification interaction avec RFID
	- [ ] machines
	- [ ] entrée local


## Howto:

### website
La techno utilisée? comment tester en local avant PR? voir README   
Comment aider sur le contenu, le design? Issue>branche>PR>review  
https://github.com/openfab-lab/app-membres/tree/master/src/views  
?? à compléter.

### appMembre
La techno utilisée? comment tester en local avant PR? voir README  
- Comment aider sur une fonctionnalité? Issue>branche>PR>review  
> Note pour la review des PullRequest:  
> C'est Louis qui `appouved`, mais le `Merge` et le `delete branch` est la responsabilité du "demandeur".  
Ex: #16 121593 wants to merge xxx.xxx, satblip approved these changes, 121593 merge and close PR   
?? à compléter.

### inscription
Les pages sont ici: https://github.com/openfab-lab/app-membres/tree/master/src/views/inscription

### welcome mail
https://www.mailgun.com/  
?? à compléter.

### Registre BDD
Où est stocké la BDD, est-ce qu'on a accès en consultation, édition manuelle?   
?? à compléter.

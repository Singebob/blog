---
title: 'Git Gamble'
pageTitle: 'Git Gamble'
type: 'Code'
---
Git Gamble est un jeu de pari : avant d'exécuter vos tests, vous pariez sur leur résultat. Si vous avez raison, vous commitez ; si vous avez tort, vous revertez.

1. Écrivez un peu de code (en TDD)
2. Avant de lancer les tests, **pariez** sur leur résultat :
   1. Pari « pass » : vous pensez que tous les tests passent (étapes "Green" et "Refactor")
   2. Pari « fail » : vous pensez qu'au moins un test échoue (étape "Red")
3. Lancez les tests
   1. Si votre pari est juste, commitez votre code
   2. Si votre pari est faux, revertez tout votre code de travail
4. Recommencez

> 💡Conseil
>
> Ce jeu pousse naturellement à faire de très petits pas : plus votre changement est petit, plus vous êtes sûr de votre pari.

### 🔗 Ressources
- [git-gamble.is-cool.dev](https://git-gamble.is-cool.dev/#do-all-tests-pass-)

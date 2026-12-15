


1/   exploration des entêtes HTTP  requêtes network. 






EN TÊTES : 


sur les pages : 

- A priori pas de Content-Security-Policy :  xss possible 
-  pas de Strict-Transport-Security : traffique clair ? ; ==> cadenas a cote des deomaine a gauche donc a priori https 
- pas de X-Content-Type-Options: nosniff : on peut mettre des injection d'image
- pas de http only : on peut récuperer les cookies


COOKIES


- aucun cookies à première vue




REQUÊTES 




RÉPONSES


- dans reponse de console_eggs  on a pleins de fonction pour le consol log.  pleins de hints 

* fonction hint avec tous les hints




DÉLAIS








2/ Lister les URL used 






=================================


     const hints = [
        "The rabbit hole starts where the robots tell you not to go.",
        "Base64 is not encryption. It's a costume.",
        "Read the HTML source. wil and emilie argue in the comments — better than TV.",
        "Every maintenance page has a note. wil never reads his own notes.",
        "wil left something in the forum. He swears it's fine.",
        "You found the console. That's more curiosity than wil has shown in years.",
        "sophie is level 42. coincidence? (yes. but also no.)",
        "Keep poking. Worst case, you learn something.",
      ];
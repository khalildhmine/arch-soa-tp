# TP1 — SOAP et WSDL — Réponses

**Étudiants :** 24073 / 24069  
**Année :** 2026-2027

---

## Partie A — Code-first

### Étape 1 — Créer et lancer le service

**1. Quelle annotation fait de EmpruntService un service web ? Quelle annotation fait de LivreIndisponibleException une erreur déclarée dans le contrat ?**

- `@WebService` (avec `serviceName`, `portName` et `targetNamespace`) fait de `EmpruntService` un service web JAX-WS.
- `@WebFault(name = "LivreIndisponible", targetNamespace = "http://supnum.mr/bib")` fait de `LivreIndisponibleException` une faute déclarée dans le contrat WSDL.

**2. Pourquoi les classes de données doivent-elles avoir un constructeur vide ?**

JAXB (utilisé par JAX-WS pour la (dé)sérialisation XML) a besoin d'un constructeur sans argument pour instancier les objets avant de remplir les champs publics (ou via setters). Sans constructeur vide, la désérialisation des messages SOAP échoue.

---

### Étape 2 — Lire le WSDL généré

**1. Quelle est l'URL du service ? Quelles sont les deux opérations et leurs messages d'entrée et de sortie ?**

- URL du service : `http://localhost:8080/bib/EmpruntService`
- Opérations :
  - `emprunterLivre` : entrée `emprunterLivre` (paramètres `idAdherent`, `isbn`), sortie `emprunterLivreResponse` (élément `emprunt`)
  - `rendreLivre` : entrée `rendreLivre` (paramètre `numeroEmprunt`), sortie `rendreLivreResponse` (élément `penalite`)

**2. Quel style (document ou rpc) et quel use (literal ou encoded) le binding déclare-t-il ? Est-ce du SOAP 1.1 ou 1.2 ?**

- Style : `document`
- Use : `literal`
- SOAP statique 1.1 (namespace `http://schemas.xmlsoap.org/soap/envelope/` et transport SOAP/HTTP classique). Le WSDL généré par Metro/JAX-WS pour ce code est en SOAP 1.1 document/literal.

**3. Quel type XSD a été généré pour isbn et pour dateRetour ? La règle de format de l'ISBN apparaît-elle ?**

- `isbn` et `dateRetour` sont typés `xs:string`.
- La règle de format de l'ISBN (expression régulière) n'apparaît **pas** dans le schéma XSD généré. Elle n'est contrôlée que dans le code Java.

**4. Dans la requête SoapUI, les paramètres idAdherent et isbn portent-ils un préfixe d'espace de noms ?**

Oui. Avec `elementFormDefault` qualifié (comportement par défaut de JAX-WS), les éléments enfants portent le préfixe du namespace cible (`bib:` ou équivalent).

**5. Dans l'onglet Raw, où voyez-vous HTTP, XML, SOAP ? Quel rôle joue chacun de ces standards, et quel rôle joue le WSDL ?**

- **HTTP** : couche de transport (méthode POST, en-têtes `Content-Type`, `SOAPAction`, code de statut).
- **XML** : format de sérialisation des données.
- **SOAP** : protocole d'échange (enveloppe, Header, Body, Fault) qui structure le message XML.
- **WSDL** : contrat qui décrit les opérations, les messages, le binding et l'adresse du service. Il permet de générer automatiquement les clients et de valider les messages.

---

### Étape 3 — Envoyer des messages SOAP

**1. Pourquoi la requête utilise-t-elle POST, même pour lire une information ?**

SOAP (surtout en binding document/literal over HTTP) utilise presque toujours POST. L'opération est identifiée dans le Body XML et non dans l'URL ou la méthode HTTP. Cela permet d'envoyer un corps structuré et d'éviter les limitations des méthodes GET (taille d'URL, pas de body).

**2. Le bloc jeton du Header a-t-il empêché le traitement ? Pourquoi ?**

Non. Le service n'a pas déclaré de traitement obligatoire pour cet en-tête. Sans `mustUnderstand="1"`, un Header inconnu est simplement ignoré.

**3. Que répond le service au message SOAP 1.2 ? Expliquez avec le binding lu à l'étape 2.**

Le service répond par une Fault (ou refuse le message) car le binding généré est SOAP 1.1. Un message dont l'enveloppe utilise le namespace SOAP 1.2 (`http://www.w3.org/2003/05/soap-envelope`) n'est pas accepté par un endpoint SOAP 1.1.

**4. Listez les cinq erreurs du dernier message et leur correction. Certaines ne déclenchent aucune erreur côté serveur : lesquelles, et pourquoi ?**

Erreurs :

1. `<soap:envelope>` (minuscule) → doit être `<soap:Envelope>` (sensible à la casse).
2. Namespace incorrect : `http://supnum.mr/bibliotheque` → `http://supnum.mr/bib`.
3. Élément fermant incorrect : `</rendreLivre>` au lieu de `</bib:rendreLivre>`.
4. Nom du paramètre : `<bib:numero>` → doit être `<bib:numeroEmprunt>` (selon le WSDL généré).
5. Header placé après le Body → le Header doit précéder le Body.

Les erreurs de namespace sur les éléments enfants et le placement du Header peuvent ne pas toujours produire une Fault immédiate selon le parser, mais la casse de l'enveloppe et le mauvais namespace cible empêchent en général le routage correct vers l'opération.

---

### Étape 4 — Provoquer et construire des Faults

**1. Pour les cas 1 et 2, quels faultcode et faultstring recevez-vous, et quel code HTTP ?**

- Cas 1 (ISBN mal formé) : `faultcode` = `soap:Client` (ou `Client`), `faultstring` = « ISBN mal formé : 978-2-10 », HTTP 500.
- Cas 2 (livre déjà emprunté) : `faultcode` = `soap:Server` (comportement par défaut des exceptions `@WebFault` non mappées explicitement en Client), `faultstring` = « Livre indisponible », HTTP 500. Le détail contient l'élément `LivreIndisponible`.

**2. Dans le cas 2, que contient `<detail>` ? Où sa structure est-elle décrite dans le WSDL ?**

`<detail>` contient un élément `LivreIndisponible` avec les enfants `isbn` et `retourPrevu`. Sa structure est décrite dans la partie `types` du WSDL (schéma XSD) et référencée par le message de fault `LivreIndisponible`.

**3. Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Est-ce une erreur du client ou du serveur ? Qu'auriez-vous choisi ?**

JAX-WS mappe par défaut une exception métier `@WebFault` vers un code `Server` (SOAP 1.1). Conceptuellement c'est plutôt une erreur du client (demande d'un livre déjà sorti). On aurait pu forcer un code `Client` via une `SOAPFaultException` comme pour l'ISBN invalide.

**4. Que se passe-t-il avec mustUnderstand="1" ? Et avec "0" ?**

- `mustUnderstand="1"` : si le service ne comprend pas l'en-tête `jeton`, il doit répondre par une Fault `MustUnderstand`.
- `mustUnderstand="0"` (ou absence) : l'en-tête peut être ignoré sans erreur.

**5. Quelle différence voyez-vous entre votre Fault 1.2 et les Faults 1.1 reçues ?**

SOAP 1.2 utilise une structure différente : `Code/Value` (`soap:Sender` / `soap:Receiver`) + `Reason/Text` (avec `xml:lang`) + `Detail`, alors que SOAP 1.1 utilise `faultcode`, `faultstring` et `detail`. Les codes `Client`/`Server` de 1.1 correspondent à `Sender`/`Receiver` en 1.2.

---

## Partie B — Contract-first

### Étape 5 — Générer le code depuis le WSDL

**1. Dans ce WSDL, retrouvez l'opération, son message de fault et l'action SOAP à envoyer.**

- Opération : `emprunterLivre`
- Message de fault : `LivreIndisponibleFault` (élément `LivreIndisponible`)
- SOAPAction : `http://supnum.mr/bib/emprunterLivre`

**2. Quelle est la signature de emprunterLivre dans EmpruntPortType ?**

```java
EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault;
```

**3. Quel type Java a été généré pour dateRetour ? Comparez avec la partie A.**

Type généré : `javax.xml.datatype.XMLGregorianCalendar` (car le XSD déclare `xs:date`).  
En partie A (code-first), `dateRetour` était un simple `String`.

**4. Quel est le nom de la classe d'exception générée, et d'où vient ce nom dans le WSDL ?**

Classe : `LivreIndisponibleFault`.  
Le nom vient de l'attribut `name` du `wsdl:fault` (`LivreIndisponible`) auquel le suffixe `Fault` est ajouté par `wsimport`.

---

### Étape 6 — Implémenter et comparer

**1. Le WSDL publié est-il celui que vous avez fourni ? Contient-il le motif de l'ISBN et le type xs:date ?**

Oui, lorsque `wsdlLocation` est présent, le WSDL publié est (essentiellement) celui fourni. Il contient le `xs:pattern` de l'`IsbnType` et le type `xs:date` pour `dateRetour` et `retourPrevu`.

**2. Avez-vous dû modifier 01-emprunter.xml pour qu'il fonctionne ici ? Pourquoi ?**

Oui : il faut ajouter l'en-tête HTTP `SOAPAction: "http://supnum.mr/bib/emprunterLivre"`. Le binding contract-first déclare explicitement un `soapAction` non vide, contrairement au binding généré en code-first (souvent `""`).

**3. Sans @SchemaValidation, l'ISBN 978-2-10 est-il refusé ? Et avec ? Quelle Fault obtenez-vous ?**

- Sans `@SchemaValidation` : l'ISBN invalide n'est pas refusé par le runtime (la validation XSD n'est pas activée par défaut) ; le service peut renvoyer une réponse ou une Fault métier selon le code.
- Avec `@SchemaValidation` : l'ISBN est rejeté avant l'appel de la méthode, produisant une Fault de validation (généralement code Client/Sender) indiquant une violation de contrainte de schéma.

**4. Retirez wsdlLocation de l'annotation et redémarrez : qu'est-ce qui change dans le WSDL publié ?**

JAX-WS régénère un WSDL à partir des annotations de l'implémentation (et de l'interface). Le WSDL publié n'est plus strictement celui du fichier fourni ; certains détails (pattern exact, organisation des types) peuvent différer.

---

## Conclusion — Choisir et rendre

**1. Citez deux différences que vous avez observées entre le WSDL de la partie A et celui de la partie B.**

1. En partie B le type `isbn` est un `simpleType` avec `xs:pattern` ; en partie A c'est un simple `xs:string`.
2. En partie B `dateRetour` est `xs:date` ; en partie A c'est `xs:string`. De plus le WSDL contract-first ne contient que l'opération `emprunterLivre`.

**2. Si on renomme le champ dateRetour dans le code, quel projet voit son contrat changer ? Quel risque pour les clients ?**

Le projet code-first voit son WSDL généré changer automatiquement. Les clients déjà générés à partir de l'ancien WSDL deviennent incompatibles (changement de contrat non maîtrisé).

**3. Quelle approche choisiriez-vous pour le service Paiement, appelé par Scolarité (.NET), Bibliothèque (PHP) et le portail (Node.js) ? Et pour un prototype interne de deux jours ?**

- Service Paiement multi-équipes / multi-langages : **contract-first** (le WSDL est le contrat partagé, stable et indépendant des implémentations).
- Prototype interne de deux jours : **code-first** (plus rapide à écrire et itérer).

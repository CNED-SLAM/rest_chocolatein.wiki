Ce guide permet de créer pas à pas une API REST exploitant une BDD MySQL, avec accès sécurisé donc ayant pour vocation de répondre aux attentes d'une application cliente qui a besoin d'accéder à une BDD MySQL. <br>
Au final, vous obtiendrez une API réutilisable, adaptable aux besoins de n'importe quelle application qui a besoin d'exploiter une BDD MySQL. <br>
Pour exploiter un autre type de BDD (sql), il suffirait d'adapter la classe Connexion. <br>
Le code obtenu à la fin de ce guide est téléchargeable dans le dépôt (branche 'master'). <br>
Pour tester cette API, le logiciel Postman sera utilisé. <br> <br>
<strong>Important :</strong> <br>
Ce guide donne, étape par étape, tous les codes à insérer, accompagné d'explications. Il est primordial de ne pas se contenter de copier/coller les codes mais de bien comprendre leur contenu en lisant attentivement les explications. Cela permet d'acquérir les multiples compétences abordées dans ce guide et de comprendre la logique des API REST.

<h1>Préparer l'environnement et la BDD</h1>
Pour créer et tester en local l'API, voici ce qu'il faut d'abord mettre en place :

<h2>WampServer</h2>
Il est nécessaire d'avoir un serveur Apache, un interpréteur PHP et le sgbdr MySQL. Le logiciel WampServer permet d'installer tous ces outils en local. Si WampServer n'est pas encore installé (ou un logiciel équivalent), le récupérer et l'installer en suivant bien les indications données dans l'installeur.

<h2>Postman</h2>
Ce logiciel est idéal pour tester les API REST. Il sera utilisé à la fin de ce guide. Pour savoir comment l'installer et l'utiliser, consulter l'article suivant :  <br>
<a href="https://github.com/CNED-SLAM/rest_mediatekdocuments/wiki/Utiliser-Postman-pour-tester-une-API">https://github.com/CNED-SLAM/rest_mediatekdocuments/wiki/Utiliser-Postman-pour-tester-une-API</a>

<h2>BDD de test</h2>
Pour l'exemple, cette API va exploiter la bdd chocolatein. Voici le mode opératoire pour la créer :
<ul>
   <li>Dans le code du dépôt actuel (qui contient l'API dans sa version finale), récupérer le fichier d'extension sql. </li>
   <li>Dans wamp (ou équivalent), ouvrir phpMyAdmin et se connecter en 'root' sans mot de passe. </li>
   <li>Créer la BDD 'chocolatein' avec l'encodage 'utf8mb4_unicode_ci'. </li>
   <li>Ouvrir la BDD, aller dans l'onglet SQL, coller le contenu du fichier sql précédemment téléchargé et cliquer sur 'Exécuter' pour remplir la BDD. </li>
</ul>

<h2>NetBeans</h2>
Il est conseillé de travailler avec un IDE professionnel : NetBeans ou autre IDE. Ce guide a été fait sous NetBeans.

<h1>Créer le projet</h1>
Avant de commencer à coder, voici les dernières étapes de mise en place :

<h2>Créer le dossier du projet</h2>
Dans le dossier 'www' de WampServer (ou équivalent), créer le dossier 'rest_chocolatein'. Ce dossier contiendra les fichiers de l'API.

<h2>Créer le projet dans NetBeans</h2>
Voici le mode opératoire :
<ul>
   <li>Ouvrir NetBeans. </li>
   <li>Menu 'File > New Project'. </li>
   <li>Dans la nouvelle fenêtre : 'PHP > PHP Application' puis 'Next'. </li>
   <li>Donner le nom 'rest_chocolatein', sélectionner le dossier 'C:\wamp64\www\rest_chocolatein' au niveau 'Source Folder', sélectionner la version PHP correspondant au wamp, puis 'Finish'. </li>
   <li>Vérifier que le projet est bien créé : présent dans NetBeans et dossier 'nbproject' ajouté dans le dossier 'rest_chocolatein' sur le disque (attention ce dossier n'est pas visible dans NetBeans). </li>
</ul>

<h2>Installer le composant de récupération des variables d'environnement</h2>
Pour isoler les données sensibles (authentification, accès à la BDD...), il faut ensuite pouvoir les récupérer. Il est bien sûr possible de créer une fonction qui parse le fichier et récupère son contenu. Cela aurait l'avantage d'éviter tout ajout de composant externe et de rendre l'API totalement indépendante. Au final, le code serait même plus léger. Mais l'idée, ici, et de montrer aussi comment installer et exploiter un composant externe dans une application personnelle : notion qui n'est généralement montrée que dans les Frameworks. Du coup, pour récupérer le contenu du fichier '.env', on va installer le composant 'vlucas/phpdotenv'. Voici le mode opératoire :
<ul>
   <li>Ouvrir une fenêtre de commandes en mode 'admin' et se positionner dans le dossier de l'API (C:\wamp64\www\rest_chocolatein). </li>
   <li>Vérifier que 'Composer' est installé en tapant juste 'composer' et en validant : les informations de 'composer' doivent apparaitre. En cas d'erreur, il faut installer 'Composer' avant de passer à la suite. </li>
   <li>Pour installer le composant nécessaire, taper la commande : <br>
       <pre><code>composer require vlucas/phpdotenv</code></pre>
    </li>
   <li>Vérifier que l'installation a fonctionné en contrôlant la présence d'un nouveau dossier 'vendor' dans le dossier du projet. <br>
Si le dossier n'est pas présent, contrôler, dans la fenêtre de commandes, si un message d'erreur en rouge est apparu. Si oui, essayer de résoudre le problème : c'est peut-être un problème de compatibilité de version avec PHP.
    </li>
</ul>
Pour éviter que le dossier 'vendor' soit enregistré dans le dépôt (qui va être géré juste après), on va tout de suite créer un fichier pour signaler les dossiers à ignorer. Voici le mode opératoire :
<ul>
   <li>Dans NetBeans, partie gauche (onglet 'Projects'), clic droit sur le projet 'rest_chocolatein > New > Other > Other > Empty File' puis 'Next'.  </li>
   <li>Donner le nom '.gitignore' (sans oublier le point au début du nom) puis 'Finish'. </li>
   <li>Dans ce fichier, le but est non seulement d'ignorer le dossier 'vendor' qui peut être reconstruit avec 'composer' mais aussi le dossier 'nbproject/private' qui ne contient que des informations utiles uniquement en local. Voici le code à insérer : <br>
   <pre><code>/nbproject/private/
/vendor/</code></pre>
Enregistrer.
    </li>
</ul>

<h2>Créer un dépôt local</h2>
Dans le but de travailler toujours de façon professionnelle, l'idée est de gérer un versioning avec un dépôt local dans NetBeans relié à un dépôt distant sur Github (par exemple). Voici la démarche à suivre :
<ul>
   <li>Dans NetBeans, clic droit sur 'rest_chocolatein > Versioning > Initialize Git Repository' puis 'OK'. Vérifier que le dossier '.git' a été créé dans le dossier du projet (non visible dans NetBeans). </li>
   <li>Dans NetBeans, onglet 'Projets', vérifier que les fichiers sont en verts (prêts à être ajoutés) et le dossier 'vendor' en gris (car exclus). </li>
   <li>Pour commiter en local cette première version, clic droit sur 'rest_chocolatein > Git > Commit' .Dans 'Commit Message', saisir 'Phase 1 : initialisation du projet'. Dans la liste de 'Files to Commit', vérifier qu'il n'y a que 5 fichiers (donc pas le dossier 'vendor' et son contenu), puis cliquer sur 'Commit' : les fichiers en vert redeviennent noirs. </li>
</ul>

<h2>Créer un dépôt distant</h2>
Le but est maintenant d'enregistrer le projet dans un dépôt distant.
<ul>
   <li>Aller sur votre compte Github (ou en créer un si vous n'avez pas encore de compte). </li>
   <li>Créer un dépôt plublic 'rest_chocolatein' sans readme. </li>
   <li>Pour pousser cette toute première version vers Github, dans NetBeans, faire un clic droit sur 'rest_chocolatein > Git > Remote > Push'. </li>
   <li>Comme c'est le premier, 'Specify Git Repository Location' est sélectionné par défaut. Mettre l'URL du repository (récupérable dans Github et qui doit se terminer par 'rest_chocolatein.git'). </li>
   <li>Saisir le 'user' (le nom du compte Github). </li>
   <li>Pour le password, il faut mettre un token qu'il faut créer au préalable dans le compte Github : clic en haut à droite sur l'icône du compte > Settings > Developer settings (en bas à gauche) > Personal access tokens > Token (classic) > Generate new token (classic), saisir un nom (peu importe), choisir un délai (30 jours est conseillé, il est toujours possible de créer ensuite un nouveau token), cocher la case 'repo' puis, tout en bas, cliquer sur 'Generate token'. Copier le token créé. </li>
   <li>De retour dans NetBeans, coller le token dans l'emplacement du Password, puis 'Next'. </li>
   <li>Sélectionner 'master -> master' (c'est normalement la seule proposition) puis 'Next' et 'Finish'. </li>
   <li>Une fenêtre s'ouvre : cliquer sur 'Yes'. </li>
   <li>Dans Github, rafraichir la page : le dépôt contient maintenant les premiers fichiers. </li>
</ul>

<h1>Coder l'API REST</h1>
Il faut maintenant coder les fichiers de l'API.
Tous les fichiers qui vont être créés, vont être isolés dans un dossier, excepté le fichier '.htaccess'.  <br>
Commencer par créer le dossier 'src' : dans NetBeans, clic droit sur 'SourceFiles (dans rest_chocolatein) > New > Folder', donner le nom 'src' puis cliquer sur 'Finish'. 

<h2>Fichier .env</h2>
Ce fichier va contenir les données sensibles :
<ul>
   <li>le mode d'authentification, si authentification demandée (ce qui n'est pas systématique, par exemple ce n'est pas le cas pour les API publiques) ; </li>
   <li>les éventuelles données d'authentification pour l'accès à l'API ; </li>
   <li>les données d'accès à la base de données. </li>
</ul>
Commencer par créer le fichier : clic droit sur le dossier 'src > New > Other > Other > Empty File', cliquer sur 'Next', donner le nom '.env' (sans oublier le point au début) puis cliquer sur 'Finish'. <br>
Commencer par insérer la variable qui va permettre de savoir si une authentification est demandée. Pour l'exemple, on va demander une authentification 'basic'. Insérer la variable correspondante :
<pre><code>AUTHENTIFICATION=basic</code></pre>
Du coup, on va mémoriser le login (AUTH_USER) et le pwd (AUTH_PW) nécessaires pour ce type d'authentification. Insérer les 2 variables avec leurs valeurs :
<pre><code>AUTH_USER=admin
AUTH_PW=adminpwd</code></pre>
Le choix des valeurs n'est évidemment pas judicieux, mais c'est ici juste pour l'exemple. <br>
Il faut ensuite insérer les données pour la connexion à la BDD :
<pre><code>BDD_LOGIN=root
BDD_PWD=
BDD_BD=chocolatein
BDD_SERVER=localhost
BDD_PORT=3306</code></pre>
Pour les tests, l'accès se fait en 'root' sans pwd : il faudra évidemment sécuriser l'accès lors du passage en production.

<h2>Fichier .htaccess</h2>
Ce fichier va contenir les routes autorisées pour l'accès à l'API et va solliciter index.php suivant la route reçue. Attention, ce fichier ne doit pas être dans le dossier 'src' mais en racine de l'API. <br>
<strong>Important :</strong> <br>
Les routes qui vont être proposées sont adaptées à une API REST privée, exploitée par une application cliente. Dans le cas des API REST publiques, donc non sécurisées, certains choix peuvent être différents : quelques explications complémentaires plus loin.

<h3>Création et rôle du fichier</h3>
Commencer par créer le fichier : clic droit sur le projet 'rest_chocolatein > New > Other > Other > Empty File', cliquer sur 'Next', donner le nom '.htaccess' (sans oublier le point au début) puis cliquer sur 'Finish'. <br>
Lorsqu'un fichier '.htaccess' est présent dans le dossier sollicité par la route, il est automatiquement appelé. Du coup, il permet de filtrer les demandes et d'intégrer toute sorte de paramétrage. Ici, il va servir à filtrer les routes (les URL reçues) pour contrôler si elles sont correctes puis, il va réécrire l'URL pour qu'elle redirige vers le bon fichier PHP avec les bons paramètres. <br>
Dans notre exemple, l'accès au dossier contenant '.htaccess' se fait avec l'URL commençant par : <br>
<code>http://localhost/rest_chocolatein/</code> <br>
Tout ce qui sera ajouté à la suite de cette URL sera analysé dans '.htaccess'.

<h3>Construction du fichier</h3>
Voici sa construction pas à pas. 

<h4>Activation de la réécriture d'URL</h4>
Commencer par insérer cette ligne de code :
<pre><code>RewriteEngine on</code></pre>
Cela permet d'activer la possibilité de réécrire les URL.

<h4>1e route</h4>
Insérer ensuite ces 2 lignes :
<pre><code>RewriteCond %{REQUEST_METHOD} =GET
RewriteRule ^([a-zA-Z0-9_]+)$ src/index.php?table=$1 [B,L]</code></pre>

<strong>Décryptage de la ligne 'RewriteRule' :</strong> <br>
<ul>
   <li><strong><code>RewriteRule</code></strong> : signale que cette ligne va servir à analyser une route entrante pour la rediriger vers un fichier PHP avec éventuellement des paramètres (il est question de 'réécriture d'URL'). </li>
   <li><strong><code>^([a-zA-Z0-9_]+)$</code></strong> : format attendu à la suite de l'URL. Tout est mis entre '^' et '$'. <br>
      '()' entoure les critères attendus pour un paramètre (il peut y en avoir plusieurs). <br>
      '+' signifie 'un ou plusieurs' caractères répondant aux critères mis entre crochets, juste avant. <br>
      '[a-zA-Z0-9_]' précise les caractères acceptés (lettres minuscules, lettres majuscules, chiffres et le caractère underscore '_').
    </li>
   <li><strong><code>src/index.php?table=$1</code></strong> : redirige vers 'index.php' en envoyant directement dans l'URL, le paramètre 'table' avec la valeur du première paramètre de la route. Ici, il n'y a qu'un paramètre reçu puisqu'il n'y a qu'une seule fois de parenthèses. On va voir plus loin le cas de plusieurs paramètres. </li>
   <li><strong><code>[B,L]</code></strong> :  <br>
       [B] signifie que si l'URL contient des espaces, elle ne provoquera pas d'erreur. Dans ce cas précis de route, le problème ne se posera pas car la règle ne permet pas les espaces. Cependant, c'est une bonne habitude d'ajouter 'B' car si plus tard on décide de changer la règle, le paramètre sera déjà correct. <br>
       [L] signifie que si l'URL reçue satisfait cette règle, alors les lignes suivantes du fichier '.htaccess' ne sont pas consultées. Là aussi, c'est une bonne pratique, évidemment sauf si, pour une même URL, on veut envoyer vers plusieurs routes.
    </li>
</ul>
<strong>Exemple :</strong> <br>
Si l'URL suivante est soumise : <br>
<code>http://localhost/rest_chocolatein/produit</code> <br>
Elle respecte cette règle et l'URL va être réécrite en : <br>
<code>http://localhost/rest_chocolatein/src/index.php?table=produit</code> <br>
Vu que c'est une demande en GET, on se doute que l'API va retourner toutes les lignes de la table 'produit'. Mais ce n'est pas une obligation. On peut très bien envoyer un nom qui fait référence à une demande particulière nécessitant par exemple des jointures. On verra ce cas particulier plus loin. <br> <br>

<strong>Décryptage de la ligne 'RewriteCond' :</strong> <br>
Lorsque cette ligne est présente au-dessus de la ligne 'RewriteRule', elle précise quelle méthode HTTP est attendue (GET, POST, PUT, DELETE). <br>
Ici, la méthode HTTP attendue est GET. <br>
Donc, uniquement si l'URL arrive en GET, alors cette règle RewriteRule est testée. <br>
Dans une API REST, la méthode GET est classiquement utilisée pour une demande de type 'select'. <br> <br>

Pour plus d'informations sur l'URL rewriting, consulter cette page : <br>
<a href="https://httpd.apache.org/docs/2.4/rewrite/intro.html">https://httpd.apache.org/docs/2.4/rewrite/intro.html</a>

<h4>2e route</h4>
Insérer ensuite ces 2 lignes :
<pre><code>RewriteCond %{REQUEST_METHOD} =GET
RewriteRule ^([a-zA-Z0-9_]+)/({.*})$ src/index.php?table=$1&champs=$2 [B,L]</code></pre>
L'attente est toujours en GET. <br>
Cette fois il est attendu 2 paramètres dans l'URL (entre parenthèses et séparés par '/') :
<ul>
   <li><strong><code>[a-zA-Z0-9_]+</code></strong> : comme précédemment, 1 à plusieurs caractères alphanumériques ou '_'. </li>
   <li><strong><code>{.*}</code></strong> : le point représente n'importe quel caractère, l'étoile signifie "0 à plusieurs", les accolades sont des caractères précisément attendus. Donc le second paramètre attend 2 accolades (ouvrante et fermante) contenant de 0 à plusieurs caractères quelconques. Cela convient très bien à une variable au format json. </li>
</ul>
<strong>Exemple :</strong> <br>
Si l'URL suivante est soumise : <br>
<code>http://localhost/rest_chocolatein/produit/{"idgamme":"confiseries"}</code> <br>
Elle respecte cette règle et l'URL va être réécrite en : <br>
<code>http://localhost/rest_chocolatein/src/index.php?table=produit&champs={"idgamme":"confiseries"}</code> <br>
Vu que c'est une demande en GET, on se doute que l'API va retourner les lignes de la table 'produit' de la gamme "confiseries". <br>
<strong>Important :</strong> <br>
Dans le cas d'une demande en GET, le fait d'envoyer les champs au format json directement dans l'URL est adapté pour généraliser les traitements, uniquement dans le cadre d'une API REST privée, exploitée par une application cliente. <br>
Dans le cadre d'une API publique où les utilisateurs vont directement saisir la demande dans l'URL d'un navigateur, ce n'est pas une bonne pratique car l'écriture au format json est assez complexe. On préfèrera une succession de paramètres séparés par des "/", par exemple, la route pourrait être écrite sous cette forme : <br>
<code>http://localhost/rest_chocolatein/produit/confiseries</code> <br>
Cela suppose d'avoir une route adaptée dans '.htaccess' et de gérer ce cas dans le reste de l'API. <br>
Cette explication est donnée à titre informatif. L'API actuelle étant privée, ce cas ne sera pas traité. Cependant, il n'est pas très complexe d'adapter cette API à ce genre de besoins. Pour cela, il faut ajouter une route dans '.htaccess'

<h4>3e route</h4>
Insérer ensuite ces 2 lignes :
<pre><code>RewriteCond %{REQUEST_METHOD} =POST
RewriteRule ^([a-zA-Z0-9_]+)$ src/index.php?table=$1 [B,L]</code></pre>
L'attente est cette fois en POST. Dans une API REST, la méthode POST est classiquement utilisée pour une demande de type 'insert'. <br>
Il n'est attendu qu'un seul paramètre (la table) car pour plus de sécurité, les champs doivent être mis en 'cachés', dans le body. On verra plus loin comment les récupérer.
<strong>Exemple :</strong> <br>
Si l'URL suivante est soumise : <br>
<code>http://localhost/rest_chocolatein/produit</code> <br>
Elle respecte cette règle et l'URL va être réécrite en : <br>
<code>http://localhost/rest_chocolatein/src/index.php?table=produit</code> <br>
Vu que c'est une demande en POST, on se doute que l'API va insérer une ligne dans la table 'produit' à partir des valeurs contenues dans 'champs' qui sera, cette fois, inséré dans le body. <br>
Comment 'index.php' va faire la distinction entre cette URL et la première, vu qu'elles sont identiques ? En regardant quelle méthode HTTP a été utilisée. On le verra plus loin.

<h4>4e route et 5e route</h4>
Insérer ensuite ces 4 lignes :
<pre><code>RewriteCond %{REQUEST_METHOD} =PUT
RewriteRule ^([a-zA-Z0-9_]+)$ src/index.php?table=$1 [B,L]
RewriteCond %{REQUEST_METHOD} =PUT
RewriteRule ^([a-zA-Z0-9_]+)/([a-zA-Z0-9]+)$ src/index.php?table=$1&id=$2 [B,L]</code></pre>
L'attente est cette fois en PUT. Dans une API REST, la méthode PUT est classiquement utilisée pour une demande de type 'update'. <br>
2 routes sont proposées : soit juste avec un nom de table, soit aussi avec l'id (au format alphanumérique) représentant normalement l'id de la ligne à modifier, dans la table. <br>
Comme pour l'insertion, les champs seront envoyés dans le body. <br>
Pourquoi 2 routes ? Pour plus de flexibilité : ainsi on peut ne pas préciser l'id dans l'URL. Dans ce cas, soit il sera dans les champs du body (à condition qu'il ait le nom 'id'), soit le nom donné dans 'table' déclenchera une requête spécifique : on verra se cas plus loin. <br>
<strong>Exemple :</strong> <br>
Si l'URL suivante est soumise : <br>
<code>http://localhost/rest_chocolatein/produit/12</code> <br>
Elle respecte la seconde des 2 règles en PUT et l'URL va être réécrite en : <br>
<code>http://localhost/rest_chocolatein/src/index.php?table=produit&id=12</code> <br>
Vu que c'est une demande en PUT, on se doute que l'API va modifier la ligne dont l'id est '12' dans la table 'produit' à partir des valeurs contenues dans 'champs' qui sera inséré dans le body. Mais encore une fois, cela peut donner lieu à une modification plus complexe.

<h4>6e route et 7e route</h4>
Insérer enfin ces 4 lignes :
<pre><code>RewriteCond %{REQUEST_METHOD} =DELETE
RewriteRule ^([a-zA-Z0-9_]+)$ src/index.php?table=$1 [B,L]
RewriteCond %{REQUEST_METHOD} =DELETE
RewriteRule ^([a-zA-Z0-9_]+)/({.*})$ src/index.php?table=$1&champs=$2 [B,L]</code></pre>
L'attente est cette fois en DELETE. Dans une API REST, la méthode DELETE est classiquement utilisée pour une demande de type 'delete'. <br>
Il est attendu soit juste un nom de table (pour une suppression de tout le contenu de la table ou pour le traitement d'une demande particulière) soit aussi une liste de champs. <br>
Les champs peuvent être dans l'URL ou dans le body. La possibilité de les mettre dans l'URL vient du fait que certains langages ne proposent pas l'envoi de données dans le body, pour la méthode DELETE. <br>
<strong>Exemple :</strong> <br>
Si l'URL suivante est soumise en PUT : <br>
<code>http://localhost/rest_chocolatein/produit/{"idgamme":"confiseries"}</code> <br>
Elle respecte cette règle et l'URL va être réécrite en : <br>
<code>http://localhost/rest_chocolatein/src/index.php?table=produit&champs={"idgamme":"confiseries"}</code> <br>
Vu que c'est une demande en DELETET, on se doute que l'API va supprimer les lignes produits dont la gamme est "confiserie" dans la table 'produit'. Mais encore une fois, cela peut donner lieu à une gestion de suppression plus complexe.

<h3>Routes admises par l'API</h3>
Pour accéder à une API, un catalogue de routes est donc mis à disposition. Il est possible alors d'exploiter l'API soit directement (en utilisant un navigateur pour les routes en GET ou le logiciel Postman qui permet de tester toutes les méthodes HTTP) soit à partir d'une application cliente. <br>
Attention, dans le cas d'une API avec un accès sécurisé comme ici, les tests directement avec un navigateur ne sont pas possibles. <br>
Le fichier '.htaccess' permet donc, entre autres, de contrôler le respect des routes possibles. <br>
En résumé, les routes possibles dans cette API REST sont les suivantes (dans le respect des bonnes pratiques des API REST, donc en cachant le maximum d'informations, tout en offrant un panel de possibilités) :
<ul>
   <li><strong>Récupération de contenu (select) :</strong> <br>
   Méthode HTTP : <strong>GET</strong> <br>
   <code>http://localhost/rest_chocolatein/table</code> <br>
   (ou) <br>
   <code>http://localhost/rest_chocolatein/table/champs</code> <br>
   'table' doit être remplacé par un nom de table (caractères acceptés : alphanumériques et '_')
   'champs' (s'il est présent) doit être remplacé par la liste des champs (nom/valeur) qui serviront à la recherche (au format json)
    </li>
   <li><strong>Demande d'insertion (insert) :</strong> <br>
   Méthode HTTP : <strong>POST</strong> <br>
   <code>http://localhost/rest_chocolatein/table</code> <br>
   'table' doit être remplacé par un nom de table (caractères acceptés : alphanumériques et '_') <br>
   Dans le body : <br>
   - 'Key' : 'champs' <br>
   - 'Value' : liste des champs (nom/valeur) qui serviront à l'insertion (au format json)
    </li>
   <li><strong>Demande de modification (update) :</strong> <br>
   Méthode HTTP : <strong>PUT</strong> <br>
   <code>http://localhost/rest_chocolatein/table</code> <br>
   (ou) <br>
   <code>http://localhost/rest_chocolatein/table/id</code> <br>
   'table' doit être remplacé par un nom de table (caractères acceptés : alphanumériques et '_') <br>
   'id' (s'il est présent) doit être remplacé par l'identifiant de la ligne à modifier (caractères acceptés : alphanumériques) <br>
   Dans le body : <br>
   - 'Key' : 'champs' <br>
   - 'Value' : liste des champs (nom/valeur) qui serviront à la modification (au format json)
    </li>
   <li><strong>Demande de suppression (delete) :</strong> <br>
   Méthode HTTP : <strong>DELETE</strong> <br>
   <code>http://localhost/rest_chocolatein/table</code> <br>
   (ou) <br>
   <code>http://localhost/rest_chocolatein/table/champs</code> <br>
   'table' doit être remplacé par un nom de table (caractères acceptés : alphanumériques et '_') <br>
   'champs' (s'il est présent) doit être remplacé par la liste des champs (nom/valeur) qui serviront à la recherche des lignes à supprimer (au format json)
    </li>
</ul>

<h3>Demandes de requêtes plus complexes</h3>
Il arrive (souvent) que certaines demandes nécessitent l'intervention de plusieurs tables. Même avec les URL actuellement acceptées, donnant l'impression qu'à chaque fois une seule table est concernée, rien n'empêche de gérer, dans le code de l'URL, des cas particuliers, suivant le nom reçu dans 'table', en créant des requêtes avec jointures (pour les select) voire plusieurs requêtes (pour les LMD). Par exemple, dans de cas d'un héritage, l'insertion va forcément se faire sur 2 tables (fille et mère). Un exemple concret sera donné plus loin.

<h2>Fichier Url.php</h2>
Avant d'écrire le code du point d'entrée appelé par '.htaccess' (fichier 'index.php'), on va créer la classe Url qui va récupérer et traiter toutes les données (visibles ou cachées) provenant de l'URL.
Le fichier 'Url.php' va donc contenir la classe 'Url'. <br>
Commencer par créer le fichier : clic droit sur le dossier 'src > New > PHP Class' (et non 'PHP File' car cette fois c'est une classe qui va être créée), donner le nom 'Url.php' puis cliquer sur 'Finish'. S'ils sont présents, enlever les premiers commentaires (pas ceux qui décrivent la classe). <br>

<h3>Accès au variables contenues dans '.env'</h3>
Le composant 'phpdotenv' a été préalablement installé. C'est lui qui permet l'accès aux variables d'environnement. <br>
En haut du fichier, insérer le code suivant :
<pre><code>require '../vendor/autoload.php';
use Dotenv\Dotenv;
</code></pre>
La classe 'Dotenv' pourra alors être utilisée pour accéder à '.env'.

<h3>Singleton</h3>
Les informations provenant de l'URL ne pouvant être chargées qu'une fois, il est préférable de faire de cette classe un singleton. <br>
Pour cela, on a besoin d'une propriété statique $instance qui contiendra l'instance de la classe, d'un constructeur privé et d'une méthode statique 'getInstance' qui s'occupe de créer l'instance unique. Voici le code à mettre dans la classe :
<pre><code>    /**
     * instance de la classe actuelle
     * @var Url
     */
    private static $instance = null;
    
    /**
     * constructeur privé
     * récupère les variables d'environnement
     * récupère les variables envoyées via l'url
     */
    private function __construct() {

    }

    /**
     * méthode statique de création de l'instance unique
     * @return Url
     */
    public static function getInstance() : Url{
        if(self::$instance === null){
            self::$instance = new Url();
        }
        return self::$instance;
    }
</code></pre>
Le constructeur sera rempli plus loin.

<h3>Constructeur</h3>
Comme indiqué dans les commentaires, il doit récupérer les variables d'environnement de l'application (pour l'authentification) ainsi que les variables envoyées via l'URL. <br>
Dans le constructeur, voici le code à insérer pour récupérer les variables d'environnement :
<pre><code>    private function __construct() {
        // variables d'environnement
        $this->dotenv = Dotenv::createImmutable(__DIR__);
        $this->dotenv->load();

    }
</code></pre>
Pour récupérer les variables provenant de l'URL, on va d'abord écrire une fonction qui va s'en charger. Elle va récupérer les variables arrivées en GET, en POST mais aussi celles dans le body ('php://input'), non accessibles en POST quand la méthode HTTP utilisée est PUT. <br>
Toutes les variables sont stockées dans le même tableau associatif ($data) et ont été soumises à la fonction 'htmlspecialchars' pour ne pas laisser de code HTML potentiellement dangereux. <br>
Voici la fonction :
<pre><code>    /**
     * récupération de toutes les variables envoyées par l'URL
     * nettoyage et retour dans un tableau associatif
     * @return array
     */
    private function recupAllData() : array{
        $data = [];
        if(!empty($_GET)){
            $data = array_merge($data, $_GET);
        }
        if(!empty($_POST)){
            $data = array_merge($data, $_POST);
        }
        $input = file_get_contents('php://input');
        parse_str($input, $postData);
        $data = array_merge($data, $postData);    
        // htmlspecialchars appliqué à chaque valeur du tableau
        $data = array_map(function($value) {
            return htmlspecialchars($value, ENT_NOQUOTES);
        }, $data);
        return $data;
    }
</code></pre>
Bien observer comment le tableau $data est rempli étape par étape, puis son contenu transformé avec 'htmlspecialchars'. <br>
Maintenant il est possible d'appeler cette fonction dans le constructeur, mais ce qu'elle retourne doit être mémorisé pour être réutilisé. Pour cela, il faut commencer par déclarer une propriété en haut de la classe :
<pre><code>    /**
     * tableau contenant toutes les variables transmises
     * @var array
     */
    private $data = [];
</code></pre>
Il ne reste plus qu'à valoriser cette propriété en insérant la ligne suivante en fin de constructeur :
<pre><code>        // variables envoyées par l'url
        $this->data = $this->recupAllData();
</code></pre>

<h3>Fonction recupVariable</h3>
Le fichier 'index/php' va avoir besoin de demander de récupérer des variables précises. Maintenant que toutes les variables de l'URL sont chargées dans la propriété $data, il est possible d'écrire une fonction publique qui retourne le contenu d'une variable présente dans $data, après avoir reçu son nom en paramètre. Toutes les variables sont par défaut en type 'string' mais peuvent contenir des données qui ont un format particulier, par exemple 'json'. Voilà pourquoi il y a un second paramètre qui permet de préciser le format. Un switch gère alors les formats et propose un nouveau formatage. Par exemple, ici, on a décidé que les variables au format json devait être transformées en tableau associatif.
<pre><code>    /**
     * retour d'une variable avec les caractères spéciaux convertis
     * et au format array si format "json" reçu
     * possibilité d'ajouter d'autres 'case' de conversions
     * @param string $nom
     * @param string $format
     * @return string|array|null
     */
    public function recupVariable(string $nom, string $format="string") : string|array|null{
        $variable = $this->data[$nom] ?? '';
        switch ($format){
            case "json" : 
                $variable = $variable ? json_decode($variable, true) : null;
                break;
        }
        return $variable;
    }  
</code></pre>

<h3>Fonction recupMethodeHTTP</h3>
Cette fonction publique, récupère et retourne la méthode HTTP utilisée pour accéder à l'API. Cette information est primordiale pour savoir comment traiter la demande (select si GET, insert si POST, update si PUT, delete si DELETE).
<pre><code>    /**
     * récupère la méthode HTTP utilisée pour le transfert
     * @return string
     */
    public function recupMethodeHTTP() : string{
        return filter_input(INPUT_SERVER, 'REQUEST_METHOD');
    }   
</code></pre>

<h3>Fonction basicAuthentification</h3>
Cette API ne va contenir, pour le moment, que le code concernant l'authentification basique. Par la suite, il sera toujours possible d'ajouter d'autres fonctions (accès par token...). <br>
Cette fonction récupère le 'AUTH_USER' et le 'AUTH_PW' (stockées dans le tableau $_ENV, provenant du fichier '.env') et récupère aussi les 2 variables équivalentes arrivées via l'URL (dans le tableau $_SERVER) puis les compare. La fonction retourne 'true' si les variables sont identiques, donc si l'authentification est correcte.
<pre><code>    /**
     * compare le user/pwd reçu en 'basic auth' 
     * avec le user/pwd dans les variables d'environnement
     * @return bool true si authentification réussie
     */
    private function basicAuthentification() : bool{
        // récupère les variables d'environnement de l'authentification
        $expectedUser = htmlspecialchars($_ENV['AUTH_USER'] ?? '');
        $expectedPw = htmlspecialchars($_ENV['AUTH_PW'] ?? '');  
        // récupère les variables envoyées en 'basic auth'
        $authUser = htmlspecialchars($_SERVER['PHP_AUTH_USER'] ?? '');
        $authPw = htmlspecialchars($_SERVER['PHP_AUTH_PW'] ?? '');    
        // Contrôle si les valeurs d'authentification sont identiques
        return ($authUser === $expectedUser && $authPw === $expectedPw) ;
    } 
</code></pre>
Cette fonction est privée car elle va être appelée par la fonction suivante ('authentification') qui a pour vocation de gérer toutes les authentifications. <br>
La fonction PHP 'htmlspecialchars' est utilisée pour convertir les caractères spéciaux en entité HTML, afin d'éviter l'insertion de scripts malveillants.

<h3>Fonction authentification</h3>
Cette fonction est publique. Elle commence par récupérer la variable d'environnement 'AUTHENTIFICATION' et stocke son contenu dans $authentification, ou une chaîne vide si la variable n'existe pas. <br>
Une fois le type d'authentification récupéré, un switch permet de traiter chaque cas. En 'default', donc dans le cas où aucune authentification n'est attendue, la fonction retourne 'true'. <br>
Pour le moment, un seul 'case' est géré : celui de l'authentification 'basic'. D'autres 'case' pourrait être ajouté (en ajoutant aussi une fonction).
<pre><code>    /**
     * vérifie l'authentification suivant la demande
     * possibilité d'ajouter des 'case' et de nouvelles fonctions 
     * si besoin d'un autre type d'authentification
     * @return bool
     */
    public function authentification(): bool{
        $authentification = htmlspecialchars($_ENV['AUTHENTIFICATION'] ?? '');
        switch ($authentification){
            case '' : return true ;
            case 'basic' : return self::basicAuthentification() ;
            default : return true;
        }
    }
</code></pre>

<h2>Fichier index.php</h2>
Ce fichier est celui sollicité par '.htaccess'. C'est donc le premier fichier PHP de l'API : le point d'entrée. C'est aussi le seul qui n'est pas une classe. <br>
Il doit contrôler l'accès sécurisé (authen0tification) s'il est demandé, récupérer les variables de l'URL puis, solliciter la classe Controle (qui sera écrite plus loin) pour traiter la demande. <br>
Commencer par créer le fichier : clic droit sur le dossier 'src > New > PHP File' (et non 'PHP Class' car ce n'est pas une classe), donner le nom 'index.php' puis cliquer sur 'Finish'. <br>
Dans le fichier, ne garder que le début ('<?php') et supprimer le reste (les commentaires).

<h3>Includes et instances nécessaires</h3>
Le fichier va avoir besoin d'accéder à 2 classes : 'Url' pour récupérer les informations de l'URL' et 'Controle' pour lui demander de traiter la demande. Voici les 2 includes à insérer en début de fichier.
<pre><code>include_once ("Url.php");
include_once("Controle.php");
</code></pre>
Ces 2 includes permettent de créer les instances correspondantes pour accéder aux classes.
<pre><code>// crée l'objet d'accès aux informations de l'URL qui sollicite l'API
$url = Url::getInstance();
// crée l'objet d'accès au contrôleur
$controle = new Controle();
</code></pre>

<h3>Test de l'authentification</h3>
Au niveau des fonctionnalités attendues, il faut commencer par tester l'authentification, en appelant la méthode 'authentification' de la classe 'Url'. En cas d'échec, il faut le signaler au contrôleur en appelant une fonction qui sera écrite plus loin (dans la classe Controle) :
<pre><code>// vérifie l'authentification
if (!$url->authentification()){
    // l'authentification a échoué
    $controle->unauthorized();
}else{

}
</code></pre>

<h3>Traitement d'une demande légitime</h3>
La suite du code va être placée dans la partie 'else', donc dans le cas où l'authentification a réussi. Il faut d'abord récupérer la méthode HTTP utilisée pour accéder à l'API (GET, POST, PUT ou DELETE) :
<pre><code>    // récupère la méthode HTTP utilisée pour accéder à l'API
    $methodeHTTP = $url->recupMethodeHTTP();
	</code></pre>
Puis vient la récupération des variables ('table', 'id', 'champs') :
<pre><code>    //récupère les données passées dans l'url (visibles ou cachées)
    $table = $url->recupVariable("table");
    $id = $url->recupVariable("id");
    $champs = $url->recupVariable("champs", "json");
	</code></pre>
Enfin, il ne reste plus qu'à solliciter le contrôleur en appelant une méthode ('demande') qui sera écrite plus tard, et qui attend en paramètre : la méthode HTTP et les variables récupérées.
<pre><code>    // demande au controleur de traiter la demande
    $controle->demande($methodeHTTP, $table, $id, $champs);
</code></pre>

<h2>Fichier Controle.php</h2>
Il va contenir la classe Controle qui va demander à une autre classe (MyAccessBDD) d'exécuter des requêtes et qui se charge de retourner (afficher) le résultat au format json. <br>
Commencer par créer le fichier : clic droit sur le dossier 'src > New > PHP Class' (attention, c'est bien une classe), donner le nom 'Controle.php' puis cliquer sur 'Finish'. S'ils sont présents, enlever les premiers commentaires (pas ceux qui décrivent la classe). <br>

<h3>La fonction appelée par 'index.php'</h3>
Le fichier 'index.php' a sollicité la fonction 'demande'. Voici le squelette avec, pour un premier test, un affichage contenant certains paramètres : 
<pre><code>    public function demande(string $methodeHTTP, string $table, ?string $id, ?array $champs){
        echo "$methodeHTTP : table=$table, id=$id, champs=". json_encode($champs) ;
    }
</code></pre>
Dans Postman, onglet 'Authorization', choisir 'Basic Auth' et renseigner : <br>
- Username : admin <br>
- Password : adminpwd <br>
Il est maintenant possible de contrôler que tout fonctionne en faisant les tests suivants :
<ul>
   <li>méthode : GET <br>
       URL : <code>http://localhost/rest_chocolatein/produit</code> <br>
       résultat : "GET : table=produit, id=, champs=null"
    </li>
   <li>méthode : GET <br>
       URL : <code>http://localhost/rest_chocolatein/produit/{"idgamme":"confiseries"}</code> <br>
       résultat : GET : table=produit, id=, champs={"idgamme":"confiseries"}
    </li>
   <li>méthode : POST <br>
       URL : <code>http://localhost/rest_chocolatein/produit</code> <br>
       Body : <br>
       - Key : champs <br>
       - Value : {"id":"12","nom":"marron glacé"} <br>
       résultat : POST : table=produit, id=, champs={"id":"12","nom":"marron glacé"}
    </li>
   <li>méthode : PUT <br>
       URL : <code>http://localhost/rest_chocolatein/produit/12</code> <br>
       Body : <br>
       - Key : champs <br>
       - Value : {"nom":"marron glacé de luxe"} <br>
       résultat : PUT : table=produit, id=12, champs={"nom":"marron glacé de luxe"}
    </li>
   <li>méthode : DELETE <br>
       URL : <code>http://localhost/rest_chocolatein/produit/{"idgamme":"confiseries"}</code> <br>
       résultat : DELETE : table=produit, id=, champs={"idgamme":"confiseries"}
    </li>
</ul>
Après ces tests, enlever aussi le contenu de la fonction : elle sera remplie plus tard..

<h3>Fonction 'reponse'</h3>
L'idée est de formater une réponse à afficher, quels que soient les résultats obtenus. Dans le respect des bonnes pratiques des API REST, l'affichage (ce que renvoie l'API) doit être au format json, comprenant 3 parties :
<ul>
   <li>'code' : code de réponse HTTP (200, si ok...) </li>
   <li>'message' : message HTTP correspondant au code ("OK"…) </li>
   <li>'result' : résultat de la demande (lignes obtenues sous forme de tableau associatif pour une requête 'select', nombre de lignes impactées pour une requête de type LMD, null si erreur) </li>
</ul>
Voici le code de la fonction :
<pre><code>    /**
     * réponse renvoyée (affichée) au client au format json
     * @param int $code code standard HTTP (200, 500, ...)
     * @param string $message message correspondant au code
     * @param array|int|string|null $result
     */
    private function reponse(int $code, string $message, array|int|string|null $result=""){
        $retour = array(
            'code' => $code,
            'message' => $message,
            'result' => $result
        );
        echo json_encode($retour, JSON_UNESCAPED_UNICODE);
    }
</code></pre>
Le paramètre 'result' est initialisé avec une chaîne vide pour permettre d'appeler cette fonction sans envoyer d'information à afficher (autre que le code et le message). Voilà pourquoi, en plus des types 'array', 'int' et null, le type 'string' a été ajouté.

<h3>Sollicitation de la classe MyAccessBDD</h3>
Ce n'est pas le contrôleur qui va construire et exécuter les requêtes. Pour cela, il va faire appel à une autre classe ('MyAccessBDD') qui sera créée plus loin. <br>
Il faut donc l'inclure dès le début du fichier :
<pre><code>
include_once("MyAccessBDD.php");
</code></pre>
Il est nécessaire de déclarer une propriété qui servira à recevoir une instance de cette classe (à mettre dans la classe, de préférence au début) :
<pre><code>    /**
     * 
     * @var MyAccessBDD
     */
    private $myAaccessBDD;
</code></pre>

<h3>Constructeur</h3>
Il permet d'instancier MyAccessBDD qui va gérer les requêtes. Il capture aussi une éventuelle erreur qui remontrait de la classe appelée, au cas où l'accès à la BDD aurait échoué. Dans ce cas, l'appel à la fonction précédente ('reponse') se fait en envoyant un message d'erreur et l'application est arrêtée :
<pre><code>    /**
     * Constructeur : récupère l'instance d'accès à la BDD
     */
    public function __construct(){
        try{
            $this->myAaccessBDD = new MyAccessBDD();
        }catch(Exception $e){
            $this->reponse(500, "erreur serveur");
            die();
        }
    }
</code></pre>

<h3>Fonction unauthorized</h3>
En cas d'erreur d'authentification, il faut tout de même afficher une information. Le fichier 'index.php' a demandé au contrôleur de le faire, en appelant la fonction 'unauthorized' que l'on va ajouter ici :
<pre><code>    /**
     * authentification incorrecte
     */
    public function unauthorized(){
        $this->reponse(401, "authentification incorrecte");
    }
</code></pre>
Cette fonction se contente d'appeler 'reponse' en lui envoyant les informations à afficher.

<h3>Fonction controleResult</h3>
Si ce n'est pas déjà fait, supprimer les fonctions 'get', 'post', 'put', 'delete' qui ont servi de tests car même les signatures vont être améliorées. <br>
Chacune de ces 4 fonctions va recevoir le résultat de la requête et a besoin d'appeler la fonction 'reponse' en envoyant les bonnes informations (suivant si la requête a réussi ou échoué). Le test du résultat (null ou non null) et la sollicitation de 'reponse' seront les mêmes pour les 4 fonctions. Donc autant créer une fonction privée qui sera appelée 4 fois :
<pre><code>    /**
     * contrôle si le résultat n'est pas null
     * demande l'affichage de la réponse adéquate
     * @param array|int|null $result résultat de la requête
     */
    private function controleResult(array|int|null $result) {
        if (!is_null($result)){
            $this->reponse(200, "OK", $result);
        }else{	
            $this->reponse(400, "requete invalide");
        }        
    }
</code></pre>
Si $result contient 'null', c'est qu'il y a eu une erreur : la fonction 'reponse' est appelée en envoyant un message d'erreur. Dans les autres cas ($result contient soit les lignes du résultat d'une requête 'select' sous forme de tableau, soit le nombre de lignes impactées par une requête LMD), la fonction 'reponse' est appelée en envoyant le résultat.

<h3>Fonction demande</h3>
Il ne reste plus qu'à remplir la fonction 'demande'. Elle va juste faire appel à la fonction équivalente dans MyAccessBDD (écrite plus loin) et récupérer le résultat de la requête qui sera alors exécutée, en fonction de la demande. <br>
Une fois le résultat obtenu, il suffit d'appeler la fonction précédente 'controleResult' pour le traiter afin d'afficher le bon message.
<pre><code>    /**
     * réception d'une demande de requête
     * demande de traiter la requête puis demande d'afficher la réponse
     * @param string $methodeHTTP
     * @param string $table
     * @param string|null $id
     * @param array|null $champs
     */
    public function demande(string $methodeHTTP, string $table, ?string $id, ?array $champs){
        $result = $this->myAaccessBDD->demande($methodeHTTP, $table, $id, $champs);
        $this->controleResult($result);
    }

</code></pre>

<h2>Fichier Connexion.php</h2>
On commence par cette classe, plutôt que MyAccessBDD, car les autres vont dépendre d'elle. Ce sera plus facile ensuite pour faire des tests intermédiaires. Cette classe est totalement indépendante de tout contexte, donc réutilisable dans n'importe quelle API REST voulant exploiter une BDD au format MySQL. <br>
Elle gère la connexion à la BDD, exécute les demandes de requêtes de type LID (select) et les demandes de requêtes de type LMD (insert, update, delete). <br>
Toujours dans le dossier 'src', créer le fichier de type 'PHP Class' en donnant le nom 'Connexion.php'. <br>
Cette classe est un singleton pour éviter de créer plusieurs connexions. <br>
Au niveau des propriétés, il faut donc une instance de la classe et une propriété qui va mémoriser la connexion.
<pre><code>    /**
     * 
     * @var Connexion
     */
    private static $instance = null;
    /**
     * 
     * @var \PDO
     */
    private $conn = null;
</code></pre>

<h3>Constructeur</h3>
Le constructeur doit être privé pour éviter toute instanciation directe. Il attend tous les paramètres nécessaires pour créer la connexion à la BDD. Une erreur est capturée et remontée, en cas d'échec de connexion.
<pre><code>    /**
     * constructeur privé : connexion à la BDD
     * @param string $login 
     * @param string $pwd
     * @param string $bd
     * @param string $server
     * @param string $port
     */
    private function __construct(string $login, string $pwd, string $bd, string $server, string $port){
        try {
            $this->conn = new \PDO("mysql:host=$server;dbname=$bd;port=$port", $login, $pwd);
            $this->conn->query('SET CHARACTER SET utf8');
        } catch (\Exception $e) {
            throw $e;
        }
    }
</code></pre>
PDO est une classe PHP déjà existante, d'où l'utilisation de '\'.

<h3>Fonction getInstance</h3>
Cette fonction doit être statique et publique pour pouvoir être appelée de l'extérieur à partir du nom de la classe. C'est elle qui crée l'instance de la classe actuelle, si elle n'existe pas déjà.
<pre><code>    /**
     * méthode statique de création de l'instance unique
     * @param string $login
     * @param string $pwd
     * @param string $bd
     * @param string $server
     * @param string $port
     * @return Connexion instance unique de la classe
     */
    public static function getInstance(string $login, string $pwd, string $bd, string $server, string $port) : Connexion{
        if(self::$instance === null){
            self::$instance = new Connexion($login, $pwd, $bd, $server, $port);
        }
        return self::$instance;
    }
</code></pre> 

<h3>Fonction prepareRequete</h3>
Les demandes de requêtes sont parfois accompagnées de paramètres (requêtes paramétrées pour éviter les injections SQL). Ceci est valable aussi bien pour les requêtes LID que les requêtes LMD. Sachant qu'il va falloir gérer l'intégration des paramètres dans les 2 cas, autant faire une fonction qui s'en occupe et qui pourra être appelée 2 fois.
<pre><code>    /**
     * prépare la requête
     * @param string $requete
     * @param array|null $param
     * @return \PDOStatement requête préparée
     */
    private function prepareRequete(string $requete, ?array $param=null) : \PDOStatement{
        try{
            $requetePrepare = $this->conn->prepare($requete);
            if($param !== null && is_array($param)){
                foreach($param as $key => &$value){
                    $requetePrepare->bindParam(":$key", $value);
                }
            }
            return $requetePrepare;
        }catch(Exception $e){
            throw $e;
        }
    }
</code></pre>
Cette fonction reçoit en paramètres la requête et éventuellement les paramètres (sous forme de tableau associatif), intègre les paramètres dans la requête (en parcourant les paramètres avec une boucle) et retourne la requête préparée, avec l'intégration des paramètres. S'il y a une erreur, elle est capturée et remontée.

<h3>Fonction updateBDD</h3>
Cette fonction traite les demandes de requêtes de type LMD, donc qui modifient le contenu des tables de la BDD (insert, update, delete). <br>
Elle reçoit en paramètres, la requête SQL et les paramètres. Elle demande la préparation (en appelant la fonction précédente) puis l'exécution de la requête. Elle retourne le nombre de lignes impactées par la requête, ou 'false' en cas d'impossibilité d'exécuter la requête (exemple : violation d'intégrité en tentant d'ajouter une ligne avec un identifiant existant) ou null en cas d'erreur de syntaxe.
<pre><code>    /**
     * exécute une requête de mise à jour (insert, update, delete)
     * @param string $requete
     * @param array|null $param
     * @return int|null nombre de lignes affectées ou null si erreur
     */
    public function updateBDD(string $requete, ?array $param=null) : ?int{
        try{
            $result = $this->prepareRequete($requete, $param);
            $reponse = $result->execute();
            if($reponse === true){
                return $result->rowCount();
            }else{
                return null;
            }
        }catch(Exception $e){
            return null;
        }
    }
</code></pre>

<h3>Fonction queryBDD</h3>
Cette fonction traite les demandes de requêtes de type LID, donc qui réalisent des recherches sur les tables de la BDD (select). <br>
Comme la fonction précédente, elle reçoit les mêmes paramètres, demande de préparer la requête et de l'exécuter. Mais cette fois, si la requête a pu s'exécuter, alors c'est le contenu complet du retour d'exécution qui est renvoyé, donc les lignes du résultat de la requête.
<pre><code>    /**
     * execute une requête select retournant 0 à plusieurs lignes
     * @param string $requete
     * @param array|null $param
     * @return array|null lignes récupérées ou null si erreur
     */
    public function queryBDD(string $requete, ?array $param=null) : ?array{     
        try{
            $result = $this->prepareRequete($requete, $param);
            $reponse = $result->execute();
            if($reponse === true){
                return $result->fetchAll(PDO::FETCH_ASSOC);
            }else{
                return null;
            } 
        }catch(Exception $e){
            return null;
        }
    }
</code></pre>


<h2>Fichier AccessBDD.php</h2>
On crée ce fichier avant MyAccessBDD car ce dernier va hériter de AccessBDD. <br>
Toujours dans le dossier 'src', créer le fichier de type 'PHP Class' en donnant le nom 'AccessBDD.php'. <br>
Cette classe va récupérer les variables d'environnement de connexion à la BDD, va demander à la classe Connexion de se connecter, puis va répondre aux demandes de la classe Controle. <br>
Puisqu'elle a besoin de la classe Connexion, il faut dès le début importer le fichier correspondant.
<pre><code>
include_once("Connexion.php");
</code></pre>
AccessBDD ne doit pas être directement instanciable car elle va contenir des fonctions abstraites qui seront redéfinies dans la classe fille MyAccessBDD. L'intérêt est de mettre dans AccessBDD tout ce qui concerne la connexion et de laisser MyAccessBDD créer les fonctions qui vont contenir les requêtes. <br>
Donc avant tout, il faut rendre cette classe, abstraite en ajoutant 'abstract' au début de la ligne de déclaration de la classe :
<pre><code>abstract class AccessBDD {</code></pre>

<h3>Constructeur</h3>
Son rôle est de récupérer les variables d'environnement et de récupérer l'instance de la classe Connexion (qui est un singleton). <br>
Pour récupérer l'instance de la classe Connexion, il faut avant tout déclarer une propriété :
<pre><code>    /**
     * 
     * @var Connexion
     */
    protected $conn = null;	
</code></pre>
Le constructeur doit être protégé ('protected') pour pouvoir être appelé par le constructeur de la classe fille. <br>
La syntaxe pour récupérer les variables d'environnement a déjà été vue. Toutes ces variables sont transférées à Connexion pour gérer la connexion.
<pre><code>    /**
     * constructeur : récupère les variables d'environnement 
     * et récupère l'instance de connexion à la BDD
     */
    protected function __construct(){
        try{
            // récupération des variables d'environnement de l'accès à la BDD 
            $login = htmlspecialchars($_ENV['BDD_LOGIN'] ?? '');
            $pwd = htmlspecialchars($_ENV['BDD_PWD'] ?? '');
            $bd = htmlspecialchars($_ENV['BDD_BD'] ?? '');
            $server = htmlspecialchars($_ENV['BDD_SERVER'] ?? '');
            $port = htmlspecialchars($_ENV['BDD_PORT'] ?? '');    
            // création de la connexion à la BDD
            $this->conn = Connexion::getInstance($login, $pwd, $bd, $server, $port);
        }catch(Exception $e){
            throw $e;
        }
    }
</code></pre>
La capture d'erreur est présente dans le cas où la connexion a échoué. L'erreur est alors remontée vers la classe Controle qui traite l'erreur (on l'a vu plus haut). <br>
Il faut maintenant créer chaque fonction qui répond aux attentes de la classe Controle (qui appelait respectivement les fonctions 'select', 'insert', 'update' et 'delete').

<h3>Fonction demande</h3>
C'est la fonction appelée par la classe Controle. Elle est donc publique. <br>
Elle vérifie d'abord que la connexion est valide, ce qui devrait être le cas, mais c'est une sécurité supplémentaire car AccessBDD n'est pas censé savoir ce que fait Controle lorsque la connexion échoue dans le constructeur, vu que l'erreur est juste remontée (avec throw). <br>
Suivant la méthode HTTP (GET, POST, PUT, DELETE), elle appelle des fonctions abstraites, qui doivent donc être redéfinies dans MyAccessBDD. Pour rappel, c'est dans cette classe qu'il y aura la construction des requêtes. <br>
Voici le code de la fonction :
<pre><code>    /**
     * demande de traitement de la demande
     * @param string $methodeHTTP
     * @param string $table
     * @param string|null $id
     * @param array|null $champs
     * @return array|int|null
     */
    public function demande(string $methodeHTTP, string $table, ?string $id, ?array $champs) : array|int|null {
        if(is_null($this->conn)){
            return null;
        }
        switch ($methodeHTTP){
            case 'GET' : 
                return $this->traitementSelect($table, $champs);
            case 'POST' : 
                return $this->traitementInsert($table, $champs);
            case 'PUT' : 
                return $this->traitementUpdate($table, $id, $champs);
            case 'DELETE' : 
                return $this->traitementDelete($table, $champs);
            default :
                return null;
        }       
    }
</code></pre>

<h3>Les fonctions à redéfinir</h3>
Toutes les fonctions qui viennent d'être appelées, doivent être créées dans la classe fille. <br> Pour cela, il faut les déclarer abstraites dans cette classe.
<pre><code>    abstract protected function traitementSelect(string $table, ?array $champs) : ?array;
    abstract protected function traitementInsert(string $table, ?array $champs) : ?int;
    abstract protected function traitementUpdate(string $table, ?string $id, ?array $champs) : ?int;
    abstract protected function traitementDelete(string $table, ?array $champs) : ?int;
</code></pre>
C'est donc bien dans la classe MyAccessBDD qu'il y aura toutes les constructions de requêtes.


<h2>Fichier MyAccessBDD.php</h2>
Toujours dans le dossier 'src', créer le fichier de type 'PHP Class' en donnant le nom 'MyAccessBDD.php'. <br>
Normalement, avec le fichier '.env' (où il faut mettre les bonnes valeurs des variables d'environnement), c'est le seul fichier où le développeur doit intervenir pour insérer les requêtes voulues, spécifiques à l'API. <br> 
Cette classe hérite de la classe AccessBDD. Il faut donc avant tout insérer le fichier correspondant, dès le début.
<pre><code>
include_once("AccessBDD.php");
</code></pre>
Et ne pas oublier d'ajouter l'héritage.
<pre><code>class MyAccessBDD extends AccessBDD {</code></pre>
Le nom de la classe est souligné en rouge car, comme elle hérite de AccessBDD, elle doit redéfinir les fonctions abstraites. Cliquer sur le triangle rouge dans la marge de la ligne et sélectionner "Implement All Abstract Methods". Les 4 fonctions concernées sont insérées. 

<h3>Constructeur</h3>
Il doit juste faire appel au constructeur de la classe mère et doit capturer une éventuelle erreur (de connexion à la BDD) en la faisant remonter à la classe Controle qui se charge d'afficher un message correspondant à ce type d'erreur.
<pre><code>    /**
     * constructeur qui appelle celui de la classe mère
     */
    public function __construct(){
        try{
            parent::__construct();
        }catch(Exception $e){
            throw $e;
        }
    }
</code></pre>

<h3>Fonction traitementSelect</h3>
C'est une des fonctions redéfinies. On peut d'ailleurs le préciser en mettant '@override' en fin de commentaire de la fonction : ce n'est pas obligatoire mais c'est plus explicite. Voici la fonction et les explications qui suivent :
<pre><code>    /**
     * demande de recherche
     * @param string $table
     * @param array|null $champs nom et valeur de chaque champ
     * @return array|null tuples du résultat de la requête ou null si erreur
     * @override
     */	
    protected function traitementSelect(string $table, ?array $champs) : ?array{
        switch($table){
            case "" :
                // return $this->uneFonction(parametres);
            default:
                // cas général
                return $this->selectTuplesOneTable($table, $champs);
        }	
    }
</code></pre>
Les 4 fonctions redéfinies vont toutes être construites suivant la même logique : par rapport au contenu du paramètre $table, un switch donne la possibilité d'ajouter des 'case' pour traiter les cas particuliers. Il est d'ailleurs tout à fait possible d'envoyer dans 'table' de l'URL, un nom différent d'une des tables mais qui permettra ici, d'obtenir une requête spécifique, éventuellement avec des jointures. Par exemple, on peut décider que 'produit_gamme' doit permettre de retourner tous les produits avec aussi, pour chaque produit, les informations de la gamme, ce qui impose une jointure. <br>
Donc en cas de besoin, il faut écrire une fonction spécifique et l'appeler dans un 'case' qu'on ajoute ici. <br>
La partie 'default' du 'switch' permet de traiter le cas général en appelant une fonction qui construira la ou les requêtes nécessaires. 

<h3>Fonction selectTuplesOneTable</h3>
Cette fonction, appelée par la précédente, permet de gérer une recherche simple sur une table, avec ou sans condition, suivant si $champs est rempli ou non. C'est aussi l'occasion de voir comment construire une requête.
<pre><code>    /**
     * récupère les tuples d'une seule table
     * @param string $table
     * @param array|null $champs
     * @return array|null 
     */
    private function selectTuplesOneTable(string $table, ?array $champs) : ?array{
        if(empty($champs)){
            // tous les tuples d'une table
            $requete = "select * from $table;";
            return $this->conn->queryBDD($requete);  
        }else{
            // tuples spécifiques d'une table
            $requete = "select * from $table where ";
            foreach ($champs as $key => $value){
                $requete .= "$key=:$key and ";
            }
            // (enlève le dernier and)
            $requete = substr($requete, 0, strlen($requete)-5);	 
            return $this->conn->queryBDD($requete, $champs);
        }
    }	
</code></pre>
Dans le cas où $champs est vide, la requête est très simple et permet de récupérer toutes les lignes d'une table. <br>
Dans le cas où $champs n'est pas vide, la construction est un peu plus complexe. La boucle 'foreach' permet d'ajouter les conditions paramétrées séparées par des 'and'. On part ici du principe que la recherche se fait en respectant tous les critères. L'utilisation de 'substr' permet d'enlever le dernier ' and ' en trop. <br>
Une fois la requête construite, la fonction 'queryBDD' de la classe Connexion est appelée et le résultat est retourné. <br>
<strong>Test avec Postman :</strong> <br>
Il est possible de faire deux tests avec Postman. <br>
<ul>
   <li>méthode : GET </li>
   <li>URL : <code>http://localhost/rest_chocolatein/produit</code> </li>
   <li>résultat : liste de tous les produits </li>
   <li>URL : <code>http://localhost/rest_chocolatein/produit/{"idgamme":"confiseries"}</code> </li>
   <li>résultat : liste des produits dont la gamme est "confiseries" </li>
</ul>

<h3>Fonction traitementInsert</h3>
Nouvelle fonction redéfinie pour gérer les ajouts. La logique est la même : possibilité d'ajouter des cas particuliers (avec 'case') et appel d'une fonction pour le cas général (écrite juste après). 
<pre><code>    /**
     * demande d'ajout (insert)
     * @param string $table
     * @param array|null $champs nom et valeur de chaque champ
     * @return int|null nombre de tuples ajoutés ou null si erreur
     * @override
     */	
    protected function traitementInsert(string $table, ?array $champs) : ?int{
        switch($table){
            case "" :
                // return $this->uneFonction(parametres);
            default:                    
                // cas général
                return $this->insertOneTupleOneTable($table, $champs);	
        }
    }
</code></pre>

<h3>Fonction insertOneTupleOneTable</h3>
Cette fonction, appelée par la précédente, permet de gérer le cas général d'ajout d'une seule ligne, en construisant la requête paramétrée suivant la même logique que vu précédemment, excepté bien sûr que cette fois, c'est une requête d'insert.
<pre><code>    /**
     * demande d'ajout (insert) d'un tuple dans une table
     * @param string $table
     * @param array|null $champs
     * @return int|null nombre de tuples ajoutés (0 ou 1) ou null si erreur
     */	
    private function insertOneTupleOneTable(string $table, ?array $champs) : ?int{
        if(empty($champs)){
            return null;
        }
        // construction de la requête
        $requete = "insert into $table (";
        foreach ($champs as $key => $value){
            $requete .= "$key,";
        }
        // (enlève la dernière virgule)
        $requete = substr($requete, 0, strlen($requete)-1);
        $requete .= ") values (";
        foreach ($champs as $key => $value){
            $requete .= ":$key,";
        }
        // (enlève la dernière virgule)
        $requete = substr($requete, 0, strlen($requete)-1);
        $requete .= ");";
        return $this->conn->updateBDD($requete, $champs);
    }
</code></pre>
Avant la construction de la requête, un test vérifie que $champs est bien rempli, sinon la requête ne peut pas se faire. <br>
Il a été décidé de laisser à chaque fonction finale (celle qui construit la requête) la responsabilité de tester et filtrer les paramètres. <br>
<strong>Test avec Postman :</strong> <br>
<ul>
   <li>méthode : POST </li>
   <li>URL : <code>http://localhost/rest_chocolatein/gamme</code> </li>
   <li>Dans l'onglet 'body' (en 'x-www-form-urlencoded') : <br>
   - 'Key' : 'champs' <br>
   - 'Value' : {"id":"luxe","libelle":"Produits de luxe"}
    </li>
   <li>résultat : 1 (représentant le nombre de lignes ajoutées) <br>
   Contrôler dans phpMyAdmin, table 'gamme', l'ajout de la ligne.
    </li>
</ul>

<h3>Fonction traitementUpdate</h3>
Nouvelle fonction redéfinie pour gérer les modifications. La logique est la même. Par rapport à l'ajout, il y a juste l'id en plus pour savoir quelle ligne modifier.
<pre><code>    /**
     * demande de modification (update)
     * @param string $table
     * @param string|null $id
     * @param array|null $champs nom et valeur de chaque champ
     * @return int|null nombre de tuples modifiés ou null si erreur
     * @override
     */	
    protected function traitementUpdate(string $table, ?string $id, ?array $champs) : ?int{
        switch($table){
            case "" :
                // return $this->uneFonction(parametres);
            default:                    
                // cas général
                return $this->updateOneTupleOneTable($table, $id, $champs);
        }	
    }  
</code></pre>

<h3>Fonction updateOneTupleOneTable</h3>
Cette fonction, appelée par la précédente, permet de gérer le cas général de modification, en construisant la requête paramétrée suivant la même logique que vu précédemment, excepté bien sûr que cette fois, c'est une requête d'update. Encore une fois, les paramètres sont contrôlés.
<pre><code>    /**
     * demande de modification (update) d'un tuple dans une table
     * @param string $table
     * @param string\null $id
     * @param array|null $champs 
     * @return int|null nombre de tuples modifiés (0 ou 1) ou null si erreur
     */	
    private function updateOneTupleOneTable(string $table, ?string $id, ?array $champs) : ?int {
        if(empty($champs)){
            return null;
        }
        if(is_null($id)){
            return null;
        }
        // construction de la requête
        $requete = "update $table set ";
        foreach ($champs as $key => $value){
            $requete .= "$key=:$key,";
        }
        // (enlève la dernière virgule)
        $requete = substr($requete, 0, strlen($requete)-1);				
        $champs["id"] = $id;
        $requete .= " where id=:id;";		
        return $this->conn->updateBDD($requete, $champs);	        
    }
	
</code></pre>
Il y a une différence par rapport à l'id. Celui reçu en paramètre de la fonction (donc provenant de l'id mis dans l'URL) est ajouté dans $champs pour être pris en compte dans la requête paramétrée, sachant que la modification va porter sur une seule ligne : celle correspondant à cet id. <br>
<strong>Test avec Postman :</strong> <br>
<ul>
   <li>méthode : PUT </li>
   <li>URL : <code>http://localhost/rest_chocolatein/gamme/luxe</code> </li>
   <li>Dans l'onglet 'body' (en 'x-www-form-urlencoded') : <br>
   - 'Key' : 'champs' <br>
   - 'Value' : {"libelle":"Produits rares","picto":"gifts"}
    </li>
   <li>résultat : 1 (représentant le nombre de lignes modifiées) <br>
   Contrôler dans phpMyAdmin, table 'gamme', la modification de la ligne.
    </li>
</ul>

<h3>traitementDelete</h3>
Enfin, la dernière fonction redéfinie pour gérer les suppressions. La logique est toujours la même. 
<pre><code>    /**
     * demande de suppression (delete)
     * @param string $table
     * @param array|null $champs nom et valeur de chaque champ
     * @return int|null nombre de tuples supprimés ou null si erreur
     * @override
     */	
    protected function traitementDelete(string $table, ?array $champs) : ?int{
        switch($table){
            case "" :
                // return $this->uneFonction(parametres);
            default:                    
                // cas général
                return $this->deleteTuplesOneTable($table, $champs);	
        }
    }	    	  
</code></pre>

<h3>deleteTuplesOneTable</h3>
Cette fonction, appelée par la précédente, permet de gérer le cas général de suppression, en construisant la requête paramétrée suivant la même logique que vu précédemment, excepté que cette fois, suivant les critères, plusieurs lignes peuvent être supprimées.
<pre><code>    /**
     * demande de suppression (delete) d'un ou plusieurs tuples dans une table
     * @param string $table
     * @param array|null $champs
     * @return int|null nombre de tuples supprimés ou null si erreur
     */
    private function deleteTuplesOneTable(string $table, ?array $champs) : ?int{
        if(empty($champs)){
            return null;
        }
        // construction de la requête
        $requete = "delete from $table where ";
        foreach ($champs as $key => $value){
            $requete .= "$key=:$key and ";
        }
        // (enlève le dernier and)
        $requete = substr($requete, 0, strlen($requete)-5);   
        return $this->conn->updateBDD($requete, $champs);	        
    }
</code></pre>
<strong>Test avec Postman :</strong> <br>
<ul>
   <li>méthode : DELETE </li>
   <li>URL : <code>http://localhost/rest_chocolatein/gamme/{"id":"luxe"}</code> </li>
   <li>résultat : 1 (représentant le nombre de lignes supprimées) <br>
   Contrôler dans phpMyAdmin, table 'gamme', la suppression de la ligne.
    </li>
</ul>
Ici une seule ligne a été supprimée car c'est un 'id' qui a été envoyé. Cependant, contrairement aux fonctions standards précédentes d'insertion et de modifications qui ne pouvaient agir que sur une ligne, la fonction standard de suppression permet de supprimer plusieurs lignes en une fois, suivant les conditions envoyées. <br>
<strong>Important :</strong> <br>
Ici, pour la suppression, les informations ont été mises directement dans l'URL. Les mettre dans le body aurait aussi marcher avec Postman. Cependant, à partir d'une application, il semblerait que l'envoi d'informations ne puissent pas se faire dans le body, lors d'un envoi avec la méthode DELETE, d'où cet exemple.

<h3>Ajout d'un besoin spécifique</h3>
Pour bien comprendre comment fonctionne cette classe, voici un exemple de besoin qui nécessite l'ajout d'une fonction spécifique. <br>

<strong>Déterminer le besoin :</strong> <br>
Certains clients demandent les produits contenant du chocolat noir, ou au lait, ou caramel... <br>
Par rapport à un mot clé reçu en paramètre ("noir", "lait", "caramel"...), le but est d'obtenir la liste des produits (nom, description, détails) qui contiennent le mot clé dans le champ 'description' de la table 'produit' ou dans le champ 'details' de la table 'details_produits'. Le résultat doit être trié sur le nom du produit. <br>

<strong>Construire la requête :</strong> <br>
Voici un exemple de requête avec le mot clé "noir" :
<pre><code>select p.nom, p.description, dp.details
from produit p left join details_produits dp on (p.id = dp.idproduit)
where p.description like '%noir%' or dp.details like '%noir%'
order by p.nom</code></pre>
Tester la requête dans phpMyAdmin pour voir le résultat. Normalement on obtient 13 produits. L'idée est bien sûr de faire une requête paramétrée, construite dans une fonction. <br>

<strong>Créer la fonction correspondante :</strong> <br>
Toujours dans la classe MyAccessBDD, ajouter la fonction qui construit et exécute la requête paramétrée, dans la logique des autres fonctions de ce type :
<pre><code>    /**
     * récupère le nom, la description et les détails des produits
     * dont 'description' ou 'détails' contient le mot clé présent dans $champs
     * @param array|null $champs contient juste 'cle' avec une valeur de cle
     * @return ?array
     */
    private function selectMotCle(?array $champs) : ?array{
        if(empty($champs)){
            return null;
        }
        if(!array_key_exists('cle', $champs)){
            return null;  
        }
        // construction de la requête
        $requete = "select p.nom, p.description, dp.details ";
        $requete .= "from produit p left join details_produits dp on (p.id = dp.idproduit) ";
        $requete .= "where p.description like :cle or dp.details like :cle ";
        $requete .= "order by p.nom";
        // ajoute le % au paramètre
        $champsRequete['cle'] = '%' . $champs['cle'] . '%';        
        return $this->conn->queryBDD($requete, $champsRequete);		
    }
</code></pre>

<strong>Appeler la fonction au bon endroit</strong> <br>
Sachant que c'est une requête de type 'select', c'est dans la fonction 'traitementSelect' qu'il faut ajouter un 'case'. <br>
Il faut bien sûr trouver un nom spécifique au niveau 'table' pour demander l'exécution de cette fonction de recherche. On peut décider que le nom attendu sera 'produit_specifique' et, dans 'champs', il faudra mettre '{"cle":"valeur de clé"}' (par exemple '{"cle":"noir"}'). <br>
Dans la fonction 'traitementSelect', ajouter le 'case' suivant :
<pre><code>            case "produit_specifique" :
                 return $this->selectMotCle($champs);
</code></pre>
<strong>Test avec Postman :</strong> <br>
<ul>
   <li>méthode : GET </li>
   <li>URL : <code>http://localhost/rest_chocolatein/produit_specifique/{"cle":"noir"}</code> </li>
   <li>résultat : normalement la même liste que celle obtenue dans phpMyAdmin </li>
</ul>

 <br>
La construction de l'API REST est terminée. Pour avoir une version réutilisable, il est conseillé d'enlever le dernier test (la fonction 'selectMotCle' et le 'case' dans la fonction 'traitementSelect'). <br>
Par la suite, pour exploiter cette API REST, il suffira de : <br>
- renseigner correctement le fichier '.env' ; <br>
- compléter la classe MyAccessBDD avec les fonctions spécifiques nécessaires. <br><br>
Si un dépôt distant a été créé, il est conseillé de faire un 'commit' puis 'push' vers le dépôt distant. <br>

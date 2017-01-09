Minuterie journalière avec chevauchement sur 2 jours
-------------

#### DailyTimer(IO_Pin, invertedRelay)
 Instancie l'objet DailyTimer.
 
Paramètres	  | Type | Requis | Description
------------- | ---- | ------ | -----------
IO_Pin		  | int  | Oui	  | Numéro de la broche utilisé.
invertedRelay | bool | Non	  | Par défaut égal `false`. Inverse l'état de la broche utilisé si égal `true`.


-------------

#### getValue(type)
Renvoie le paramètre souhaité sous la fourme d'un entier, représentant un nombre de minute depuis minuit.

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
type	   | int  | Oui	   | Utiliser les constantes `TIMER_ON` et `TIMER_OFF`.


-------------

#### setValue(type, minute)
Permet de configurer un paramètre.

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
type	   | int  | Oui	   | Utiliser les constantes `TIMER_ON` et `TIMER_OFF`.
minute	   | int  | Oui	   | Nombre de minute depuis minuit. Exemple pour *10:27* `minute = (10*60) + 27`


-------------

#### setValue(type, HH, MM)
Permet de configurer un paramètre.

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
type	   | int  | Oui	   | Utiliser les constantes `TIMER_ON` et `TIMER_OFF`.
HH	   	   | int  | Oui	   | Heure. Exemple pour *10:27* `HH = 10`
MM	       | int  | Oui	   | Minute. Exemple pour *10:27* `MM = 27`


-------------

#### saveValue(loc, type)
Sauvegarde le paramètre dans l'EEPROM.

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
loc		   | int  | Oui	   | Position de l'objet dans la mémoire EEPROM.
type	   | int  | Oui	   | Utiliser les constantes `TIMER_ON` , `TIMER_OFF` et `TIMER_ENABLE`.


-------------

#### run(currentTime)
Lance l'analyse.

Paramètres	  | Type | Requis | Description
------------- | ---- | ------ | -----------
currentTime	  | int  | Oui	  | Nombre de minute depuis minuit. Exemple pour *10:27* `minute = (10*60) + 27`


-------------

#### isWorking()
Renvoie un booléen signifiant l'état de la broche. Si elle est à l'etat HIGH ou LOW.


-------------

#### enable(value)
Active ou désactive le timer.

Paramètres	  | Type | Requis | Description
------------- | ---- | ------ | -----------
value		  | bool | Non	  | Par défaut égal `true`. Active `true` ou désactive `false` le timer.


-------------

#### isEnable()
Renvoie un booléen si le timer est actif ou non.


-------------

#### loadAll(loc)
Lis et remplace la configuration depuis l'EEPROM (5 octets).

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
loc		   | int  | Oui	   | Position de l'objet dans la mémoire EEPROM.


-------------

#### saveAll(loc)
Sauvegarde la configuration dans l'EEPROM (5 octets).

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
loc		   | int  | Oui	   | Position de l'objet dans la mémoire EEPROM.


-------------

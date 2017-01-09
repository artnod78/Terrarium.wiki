Minuterie cyclique. Précision à la seconde.
 - **CyclicTimer(IO_Pin, invertedRelay)** : Instancie l'objet CyclicTimer.

Parameters	  | Type | Required | Description
------------- | ---- | -------- | -----------
IO_Pin		  | int  | Oui		| Numéro de la broche utilisé.
invertedRelay | bool | Non		| Par défaut égal `false`. Inverse l'état de la broche utilisé si égal `true`.

 - **getValue(type)** : Renvoie le paramètre souhaité sous la fourme d'un long non signé, représentant un nombre de seconde.

Parameters | Type | Required | Description
---------- | ---- | -------- | -----------
type	   | int  | Oui	  | Utiliser les constantes `CYCLIC_DAY_ON` , `CYCLIC_DAY_OFF` , `CYCLIC_NIGHT_ON` , `CYCLIC_NIGHT_OFF`.

 - **setValue(type, sec)** : Permet de configurer un paramètre.

Parameters | Type		   | Required | Description
---------- | ------------- | -------- | -----------
type	   | int		   | Oui		 | Utiliser les constantes `CYCLIC_DAY_ON` , `CYCLIC_DAY_OFF` , `CYCLIC_NIGHT_ON` , `CYCLIC_NIGHT_OFF`.
sec	   	   | unsigned long | Oui		 | Nombre de seconde.

  - **saveValue(loc, type)** : Sauvegarde le paramètre dans l'EEPROM.

Parameters | Type | Required | Description
---------- | ---- | -------- | -----------
loc		   | int  | Oui		 | Position de l'objet dans la mémoire EEPROM.
type	   | int  | Oui		 | Utiliser les constantes `CYCLIC_DAY_ON` , `CYCLIC_DAY_OFF` , `CYCLIC_NIGHT_ON` , `CYCLIC_NIGHT_OFF`.

 - **run(currentUnixTime, lightMode)** : Lance l'analyse.

Parameters		| Type			| Required | Description
--------------- | ------------- | -------- | -----------
currentUnixTime | unsigned long | Oui	   | Numéro de la broche utilisé.
lightMode		| bool			| Non	   | Par défaut égal `true`. Jour ou nuit.

 - **isWorking()** : Renvoie un booléen signifiant l'état de la broche. Si elle est à l'etat HIGH ou LOW.
 - **enable(value)** :  Active ou désactive le timer.

Parameters	  | Type | Required | Description
------------- | ---- | -------- | -----------
value		  | bool | Non		| Par défaut égal `true`. Active `true` ou désactive `false` le timer.

  - **isEnable()** : Renvoie un booléen si le timer est actif ou non.
  - **loadAll(loc)** : Lis et remplace la configuration depuis l'EEPROM (17 octets).

Parameters | Type | Required | Description
---------- | ---- | -------- | -----------
loc		   | int  | Oui		 | Position de l'objet dans la mémoire EEPROM.

  - **saveAll(loc)** : Sauvegarde la configuration dans l'EEPROM (17 octets).

Parameters | Type | Required | Description
---------- | ---- | -------- | -----------
loc		   | int  | Oui		 | Position de l'objet dans la mémoire EEPROM.
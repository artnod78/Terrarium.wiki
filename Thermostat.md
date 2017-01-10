Thermostat. Active ou désactive une broche en dehors de la plage définis. Peut être utilisé avec une plage de température ou de taux d'humidité. Configuration différente pour le jour et la nuit.
* [Thermostat()](https://github.com/artnod78/Terrarium/wiki/Thermostat#thermostatio_pin-ee_addr-invertedrelay)
* [getValue()](https://github.com/artnod78/Terrarium/wiki/Thermostat#getvaluetype)
* [setValue()](https://github.com/artnod78/Terrarium/wiki/Thermostat#setvaluetype-value)
* [saveValue()](https://github.com/artnod78/Terrarium/wiki/Thermostat#savevaluetype)
* [run()](https://github.com/artnod78/Terrarium/wiki/Thermostat#runcurrentvalue-lightmode)
* [isWorking()](https://github.com/artnod78/Terrarium/wiki/Thermostat#isworking)
* [enable()](https://github.com/artnod78/Terrarium/wiki/Thermostat#enablevalue)
* [isEnable()](https://github.com/artnod78/Terrarium/wiki/Thermostat#isenable)
* [loadAll()](https://github.com/artnod78/Terrarium/wiki/Thermostat#loadall)
* [saveAll()](https://github.com/artnod78/Terrarium/wiki/Thermostat#saveall)

-------------

#### Thermostat(IO_Pin, ee_addr, invertedRelay)
Instancie l'objet Thermostat.

Paramètres	  | Type | Requis | Description
------------- | ---- | ------ | -----------
IO_Pin		  | int  | Oui	  | Numéro de la broche utilisé.
ee_addr	      | int  | Non	  | Par défaut égal `0`. Position de début dans l'EEPROM. Occupe 17 octets.
invertedRelay | bool | Non	  | Par défaut égal `false`. Inverse l'état de la broche utilisé si égal `true`.


-------------

#### getValue(type)
Renvoie le paramètre souhaité sous la fourme d'un flottant.

Paramètres | Type  | Requis | Description
---------- | ----- | ------ | -----------
type	   | int   | Oui	| Utiliser les constantes `THERMO_DAY_MIN` , `THERMO_DAY_MAX` , `THERMO_NIGHT_MIN` , `THERMO_NIGHT_MAX`.


-------------

#### setValue(type, value)
Permet de configurer un paramètre.

Parametres | Type  | Requis | Description
---------- | ----- | ------ | -----------
type	   | int   | Oui	| Utiliser les constantes `THERMO_DAY_MIN` , `THERMO_DAY_MAX` , `THERMO_NIGHT_MIN` , `THERMO_NIGHT_MAX`.
value  	   | float | Oui	| Nombre de seconde.


-------------

#### saveValue(type)
Sauvegarde le paramètre dans l'EEPROM.

Paramètres | Type | Requis | Description
---------- | ---- | ------ | -----------
type	   | int  | Oui	   | Utiliser les constantes `THERMO_DAY_MIN` , `THERMO_DAY_MAX` , `THERMO_NIGHT_MIN` , `THERMO_NIGHT_MAX` , `THERMO_ENABLE`.


-------------

#### run(currentValue, lightMode)
Lance l'analyse.

Paramètres	 | Type	 | Requis | Description
------------ | ----- | ------ | -----------
currentValue | float | Oui	  | Numéro de la broche utilisé.
lightMode	 | bool	 | Non	  | Par défaut égal `true`. Jour ou nuit.


-------------

#### isWorking()
Renvoie un booléen signifiant l'état de la broche. Si elle est à l'etat HIGH ou LOW.


-------------

#### enable(value)
Active ou désactive le timer.

Parameters	  | Type | Requis | Description
------------- | ---- | ------ | -----------
value		  | bool | Non	  | Par défaut égal `true`. Active `true` ou désactive `false` le timer.


-------------

#### isEnable()
Renvoie un booléen si le timer est actif ou non.


-------------

#### loadAll()
Lis et remplace la configuration depuis l'EEPROM (17 octets).


-------------

#### saveAll()
Sauvegarde la configuration dans l'EEPROM (17 octets).


-------------

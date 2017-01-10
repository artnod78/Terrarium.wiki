Permet la lecture du keypad.

-------------

#### ReadKey(IO_Pin)
Instancie l'objet ReadKey.
 
Paramètres	  | Type | Requis | Description
------------- | ---- | ------ | -----------
IO_Pin		  | int  | Oui	  | Numéro de la broche utilisé.


-------------

#### read()
Lance la lecture.


-------------

#### isPress()
Renvoie `true` si une touche a été pressé. Sinon `false`.


-------------

#### key()
Renvoie sous la forme d'un entier la valeur associé à une touche. Les constantes correspondant aux touche sont: `btnRIGHT`, `btnUP`, `btnDOWN`, `btnLEFT`, `btnSELECT` et `btnNONE`.


-------------

#### val()
Renvoie sous la forme d'un entier la valeur obtenue par la fonction `analogRead()` lors de l'appel de la méthode `run()`.


-------------

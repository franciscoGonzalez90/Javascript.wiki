# Wiki Javascript

**Whitespace**

> El espaciado en blanco entre var y that no puede ser eliminado.

```javascript
	var that = this;
```

>  Cuando se utiliza expresiones regulares se debe utilizar "//" para comentar.

```javascript
	//var rm=/a*/.match('s'); 
```

**Nombres de atributos**

> No se debe utilizar las siguiente palabras reservadas.

```javascript
	abstract
	boolean break byte
	case catch char class const continue
	debugger default  delete do double
	else enum export extends
	false final finally float for  function
	goto
	if implements import in instanceof int  inteface
	long
	native new null
	package private protected public 
	return
	short static super switch synchronized
	this throw throws transient true try typeof
	var volatile void
	while with
	undefined NaN Infinity
```

> Los nombres de variables o atributos solo deben ser usados por bloques, parametros,
> nombres de propiedades, operadores y etiquetas.
> Solo deben estar formados por letras, números y los simbolos dolar($) y guion bajo(_).
> Las variables que no estan permitidas son las que comienzan con un numero

```javascript
    // Variables Correctas
    var _variable1;
    var otraVariable;
    var Mi_variable_custom;
    var $_mivar;
    var $otraVar;
```

```javascript
    // Variables Incorrectas
    var 1variable;
    var variable_4, 123var;
```
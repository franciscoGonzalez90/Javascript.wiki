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

> Las variables que no estan permitidas son las que comienzan con un numero.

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

**Numbers**

> NaN es un valor numerico que no puede ser comparado con otro valor ni con el 
> mismo, si no que con la funcion isNaN(valor_a_evaluar).

> Infinity es el valor que se utiliza para reprensentar valores mas grandes 
> que 1.79769313486231570e+308.

> Number tiene metodos como la libreria Math.floor(valor_a_evaluar) que es 
> utilizado para convertir numeros en interger.

```javascript
        var a=5;
    	var b=2.4;
    	var c=0.1e+2;
    	console.log(c);
    	console.log(Math.floor(2.2));
```

**Strings**

> Un string puede estar conformado por ''(comillas simples) o ""(comillas dobles).

> El \(backslash) es un caracter de escape.

> Una vez que un string esta hecho no se puede desarmar pero si se puede concatenar mas valores con el signo "+".

> Concatenar palabras 'c'+'a'+'t' === 'cat'(TRUE).

```javascript
		console.log("\u0041");
    	console.log(("\u0041").length);
    	console.log("CAT".toLowerCase());	
```

**Statments**

> Cuando un statments esta dentro de una funcion este pasa a ser una variable privada.

> Statments tienden a ser ejecutadas en orden desde arriba hacia abajo.

> Las varibles deben estar definidas al comienzo, no en los bloques.

```javascript
		var variable = "asignacion";
```

**IF**

> if(expression){block;}else{block;}

> valores falsos: false, null, undefined, empty string(''), number 0 the number NaN.

> valores verdaderos: include, true, the string 'false' and all objects.

```javascript
		if(true)
		{
		    console.log('its true');
		}
		else
		{
		    console.log('false');
		}
```

**SWITCH**

>  switch(expression){case clause:statments;break; default: statments;}

```javascript
	switch('hi')
	{
        case 'hi': console.log('say hi');
        default: console.log('say bye');
    }
```

**WHILE**

> while(expression){statments;};

> Si la expression es verdadera se ejecuta el statments, si es falso no se ejecuta.

```javascript
        var h=0;
        while(h < 5){
            console.log("while verdadero");
            h++;
        };
```

**FOR**

> Existen 2 tipos de for (for-forIn)

```javascript
    var obj=[{nombre:'francisco',apellido:'gonzalez'},{nombre:'cristina',apellido:'caro'}];
    
    for (var i = 0; i < 5; i++)
    {
        console.log('for normal');
    };

    for(o in  obj)
    {
        console.log(obj[o].nombre+' '+obj[o].apellido);
    };
```

**DO WHILE**

> El bloque siempre es ejecutado al menos una vez.

```javascript
    	var incrementos=0;
    	
    	do{
            incrementos++;	
            console.log('do while');
    	}while(incrementos < 5);
```

**Statments - Try**

> try{block;}catch(variable name);

> El statment try ejecuta un bloque y atrapa alguna excepcion que
> fue lanzada por el bloque. 

>catch define  una nueva variable que 
> recibe el objeto exception.

```javascript
    try
    {
       adddlert("wena");
    }catch(err){
       console.log(err.message);
    }
```

**THROW**

> Invoca una excepcion.

> Si esta dentro de una clausula try se envia directamente al catch , el cual retorna una mensaje.

> El objeto  que retorna entrega el name y el message property.

```javascript
    	var x=NaN;
        
        try
        {
         if(isNaN(x)) throw "Es NaN";
         
        }catch(e)
        {
        	console.log(e);
        };	
```

**Return**

> Especifica el valor que va a ser retornado.

> Cuando la funcion es invocada, este comienza por el primer bloque y termina con },
> la cual cierra la funcion.

> Esto causa que la funcion retorne parte del control del programa a la funcion invocada.

> Return puede ser usada para retornar prontamente valores.

> Cuando return es usado dentro del programa, este inmediatamente sale sin seguir
> ejecutando ninguna instruccion.

> Una funcion siempre retorna un valor.

> Si el valor del return no es especificado, entonces  entrega undefined.

> Si la funcion  fue invocado con el nuevo prefijo y si el valor del return no es un objeto, entonces this(el nuevo objeto) es retornado en su lugar.

> Si el valor return no esta especificado este se define por defecto como undefined.

```javascript
    	if(true)
    	{
    		console.log('antes del return');
    		 return; 
    	}
        //esta funcion no se muestra debido a que se lanza un return
    	console.log('despues del return');	
```

**Delete**

> Elimina una propiedad de un objeto.

> Las variables no pueden ser borradas.

```javascript
    	 _objeto=[
        	{nombre:'francisco',apellido:'gonzalez'},
        	{nombre:'cristina',apellido:'caro'}
        ];
        
        for(ob in _objeto)
        {
        	console.log(_objeto[ob].nombre);
        }
        
        delete _objeto[0];
        
        for(ob in _objeto){
        	console.log(_objeto[ob]);
        }
```

**Expression**

> Una expresion es un valor literal como un string o un number
> o un valor incorporado (true, false, null, undefined, NaN, Infinity)
> una invocacion precedida por new o delete, una expresion entre parentesis
> , una expresion precedida por un operador de prefijo o una expresion seguida
> por un ternario (?).

```javascript
    	foo={};
        foo.bar=123;
        console.log(foo);	
```

**Expressions - Order Precedence**

> Los parentesis son alteradores de la precedencia.

```javascript
    /*
    1.- . [] ()
    2.- delete new typeof + - !
    3.- * / %
    4.- + -
    5.- >= <= > <
    6.- === !==
    7.- &&
    8.- ||
    9.- ?:
    */
```

**Expressions - typeof**

> Los valores devueltos por typeof son 'number', 'string', 'boolean' , 'undefined', 'function' y 'object'.

> Si el operando es un array o null, el resultado es un 'object' lo cual esta malo.

> NaN lo marca como un valor number.


```javascript
    var func=function()
    {
    	return 'funcion';
    };
    
    arr=['nombre','francisco'];
    
    console.log(typeof(true));			
    console.log(typeof(3));
    console.log(typeof('test'));
    console.log(typeof(arr));
    console.log(typeof(arr[1])); 
    console.log(typeof({nombre:'francisco'}));
    console.log(typeof(func));
    console.log(typeof(NaN));
```

**Objects Literals**

> Los nombres de las propiedades puedes ser especificadas como nombre o strings.

> Los nombres de las propiedades pueden ser conocidos en tiempo de compilacion.

> Los valores de las propiedades son expresiones.

> Los array literales son una forma conveniente de crear nuevos arrays.


```javascript
    objetoLiteral={nombre:'francisco'};
    	
    arrayLiteral=['hola','soy','francisco'];
    	
    function funcionLiteral(){return 'hola'}	
```

**Literals**

> Los objetos en javascript son mutables.

> En JS los arrays son objetos, las funciones son objetos, las expresiones regulares son objetos y los objetos son objetos.

> Un objeto es un contendor de propiedades, definidos por una propiedad
> nombre/valor, el nombre de una propiedad puede ser un string, incluyendo
> un string vacio. La propiedad valor puede ser cualquier valor JS menos
> undefined.

> Los objetos en JS son sin clases. No existen restricciones en los
> nombres de las propiedades de un objeto(clave/valor). Los objetos son
> usados para organizar y coleccionar datos.

> Los objetos puedes contener otros objetos, estos son formas faciles de representar arboles o grafos estructurales de datos.

> JS incluye herencia por prototypes. el cual permite pasar las funcionalidades a otro objeto. 

> Cuando esto es usado de forma correcta reduce el tiempo y el consumo de memoria.


```javascript
    persona=[{nombre:"francisco"},{nombre:"cristina"}];
    personas={persona,otraPersona:persona};
    console.log(persona);
    console.log(personas);  
```

**Objetc Literals**

> Proveen una conveniente notacion para crear nuevos objetos.

> Un objeto literal esta conformado por un par de llaves {} teniendo
> cero o más(name/value) datos.

> (nombre/valor) El nombre puede tener o no comillas dobles, pero estas
> ayudan a conformar nombres complejos como "first-name", al no tener
> las comillas nos lanzaria un error de Sintaxis.

> Se pueden conformar objetos anidados.

```javascript
    //definicion de un objeto literal
    var empty_object={};
      
    var stooge={
      	"first-name":"jerome",
      	"last-name": "Howard"
    };
      
    console.log("Valor obtenido con []: "+stooge["first-name"]);
    console.log(stooge["third-name"]);
      
      
    var persona4 = {
        /* definiendo propiedades */
        nombre : "adan",
        edad   : 33,
      	/* método simple */
      	comer  : function(){
            return this.nombre + " esta comiendo.<br>";
      	},
      	dormir:function(){
            document.writeln(this.nombre+" esta durmiendo<br>");
        }
    };
      			
    /* accediendo al método comer de nuestro objeto literal persona */
    document.writeln(persona4.comer());
    persona4.dormir();
                
    // Definicion de otro objeto Literal
    var _obj_literal = {};

    //objeto literal con valores
     _obj_literal = {
        nombre: "francisco",
        apellido: "Gonzalez",
        direccion: {
            calle: "aerodromo bernardo ohiggins",
            numero: "s/n",
            depto: ""
        }
     };

    //diferentes formas de mostrar los datos de un objeto literal
    document.writeln(_obj_literal.nombre + " " + _obj_literal["apellido"] + " " + _obj_literal["direccion"].calle);

    document.writeln("<br>retornando un objeto que no existe: " + _obj_literal["edad"]);

    document.writeln("<br>retornando un objeto que no existe y agregandole un valor por defecto: " + (_obj_literal["edad"] || "No existe"));

    //capturando una excepcion typeError de una propiedad que no existe en el objeto literal
    try {
        document.writeln("<br>retornando un objeto que genera una excepcion typeError: " + _obj_literal.fechaNacimiento.dia);
    } catch (err)
    {
        console.log(err.name + ": " + err.message);
    }
    ;

    //modificando una propiedad
    _obj_literal.nombre = "Francisco";
    document.writeln("<br>El nuevo nombre es: " + _obj_literal["nombre"]);

    //agregando un objeto que no existe
    _obj_literal.direccion.edad = 25;
    document.writeln("<br>El campo edad contiene: " + _obj_literal.direccion.edad + " años");

    //creando un nuevo objeto y heredando los valores del objeto anterior prototype and delegation
    var _otro_objeto = Object.create(_obj_literal); //objeto 1
    var another_stooge = Object.create(_obj_literal); //objeto 2
    _obj_literal.profesion = {"name": "informatico"};

    console.log(_obj_literal.nombre);
    console.log(_otro_objeto.nombre);

    //inspeccionar un objeto para ver el tipo de sus prioridades
    console.log(typeof _obj_literal.nombre);
    console.log(typeof _obj_literal.direccion.edad);
    console.log(typeof _obj_literal);
    console.log(_obj_literal.hasOwnProperty('constructor')); //false
    console.log(_obj_literal.direccion.hasOwnProperty('number')); //false

    //recorrer un objeto literal
    var name;
    for (name in another_stooge) {
        if (typeof another_stooge[name] !== 'function' && typeof another_stooge[name] !== 'object') {
            document.writeln('<br>' + name + ': ' + another_stooge[name]);
        }

        if (typeof another_stooge[name] == 'object') {
            document.writeln('<br>' + name.toUpperCase() + ': <br>{');
            for (subname in another_stooge[name]) {
                document.writeln("<br>&nbsp; " + subname + ": " + (another_stooge[name][subname] || "-"));
            }
            document.writeln("<br>}<br>");
        }
    }

    //delete permite eliminar propiedades de un objeto, como tambien de la herencia o prototype
    delete _otro_objeto.direccion.edad;
    console.log(_otro_objeto);



    // Disminucion de las variables globales(global abatement).
    // Lo ideal es declarar una variable global, que sirve como contenedor para tu app.
    // Permite tener codigo mas legible, ya que al tener esta estructura sabemos que existe un 
    // contenedor de variables.
    // reduce problemas de nombre con librerias externas o widgets al estar dentro de un contenedor.

    var _variable_global = {};
```

**Functions**

 ***Funciones como Objeto***

 > Las funciones son la parte fundamental de Javascript.

 > Permite reutilizar, esconder y composiciones.

 > Las funciones son usadas especificamente para el comportamiento de objetos.

 > Cuando creamos funciones, creamos tambien otras propiedades como son el contexto y la implementacion
 > del comportamiento de la funcion.

 > Cada funcion de tipo objeto creada, esta linkeada a la propiedades de prototype.

 > Este valor es un objeto con las propiedades de un constructor, el valor es la funcion.

 > Las funciones puedes ser almacenadas en variables, objetos y arreglos.

 > Las funciones pueden ser pasadas como argumentos en las funciones,ademas pueden ser retornadas
 > desde otra funcion.

 > Desde que las funciones son objetos, estas pueden tener metodos.

 > Lo especial de las funciones es que puede ser invocadas.

```javascript
    var persona = new Function('alert("Hola que hace")');

    persona();
```

 ***Funciones como literales***

 > Las funciones literales se componen de 4 partes:

 > La primera es la palabra reservada function.

 > La segunda es el nombre de la funcion, este nombre puede ser usado para llamarlos recursivamente
 > el nombre tambien puede ser usado por  debuggers y herramientas de desarrollo para identificarla.

 > Si la funcion no tiene nombre, es llamada anonymous.

 > La tercera son los parametros encerrados en parentesis, estas variables son declaradas para usarlas
 > dentro de la funcion.

 > El cuarto es el grupo de codigo encerrados entre {} llaves, las cuales son ejecutadas en la invocacion
 > de la funcion.

 > Una funcion puede aparecen donde una expression pueda ser utilizada.

 > Una funcion puede ser definida dentro de otra funcion.

 > Una funcion dentro de otra tiene acceso a las variables y parametros de la funcion mas arriba.

 > Tambien tiene acceso una funcion, variables y parametros aunque esten anidadas.

 > Una funcion objeto creada por una funcion literal tiene acceso al contexto superior, llamados closures.

```javascript
    var main = function (a,b){
        return a+b;
    }

    main(2,2);
```

**Tipos de Invocaciones**

> Al invocar una funcion, esta suspende la ejecucion de la funcion actual y pasa el control
> y los parametros, a la nueva funcion.

> Cada funcion recibe almenos 2 parametros: this y arguments.

> This es muy importante en la OOP y este valor es determinado por el patron de invocacion.

> Existen 4 tipos de invocacion en Javascript: Method Invocation, function invocation,
> constructor invocation, apply invocation.

> Estos se diferencian en como se inicializa las variable this.


***Invocation Method Pattern***

> Al llamar al metodo greet() desde el objeto persona, la variable this cambia
> su referencia al objeto invocado, en este caso a person.greet(). 

```javascript
    var person = {
        name: "Calvin",
        age: 25,
        greet: function () {
        console.log("My name is: " + this.name + ".");
        }
    };

    // this tiene acceso a variables del objeto persona. 
    // Puede obtenerlas y modificarlas.
    person.greet();
```

***Invocation Function Pattern***

> La variable this referencia al scope global.

```javascript
    var value = 500; //Global variable

    var obj = {
        value: 0,
        increment: function() {
        this.value++;

        var innerFunction = function() {
            alert(this.value);
        }

        innerFunction(); //Function invocation pattern
        }
    }

    obj.increment(); //Method invocation pattern
```

***Invocation Constructor Pattern***

> Javascript es un lenguaje con herencia prototipada (prototype).

> Esto significa que puede heredar propiedades directamente desde otros objetos.

> Por convencion siempre la primera letra del constructor va en mayuscula.

> Se define el constructor, se pasa el constructor del objeto al constructor del
> nuevo objeto que es instanciado con la palabra new. 

```javascript

    var Quo = function () {
    this.status = "Osita";
    this.status = "Osita"; };

    Quo.prototype.get_status = function () {
        return this.status;
    };

    var myQuo = new Quo("confundido");

    document.writeln("<br>" + myQuo.get_status());

    //otro ejemplo
    var Persona = function () { // nuestro "constructor"
        this.nombre = 'José';
    };

    Persona.prototype.mostrarNombre = function () {
        console.log(this.nombre); //con this accedemos al constructor
    };

    var p = new Persona();
    p.mostrarNombre(); //imprime 'José'
```

***Invocation Apply and Call Pattern***

 > El metodos apply nos permite construir arrays de argumentos en la invocacion de una funcion.

 > Esto nos permite elegir el valor de this, el metodo apply toma 2 parametros,
 > el primer valor es el valor que podria tener this en ese momento
 > el segundo es un array con parametros.

 > El parametro this hace referencia al objeto en el cual se desea aplicar el contexto.

```javascript
    var valores = [3, 4];

    var sumar = function (a,b){
        return a+b;
    };
    
    console.log(sumar.apply(null,valores));
    
    // otro ejemplo
    var obj = {
        data:'Hello World'
    }

    var displayData = function() {
        console.info(this.data);
    }

    displayData(); //undefined
    displayData.apply(obj); //Hello World
```

**Arguments**

 > Al invocar la funcion, se puede tener acceso a los argumentos de la funcion invocada.

```javascript
    var sum = function (){
        var i, sum = 0;

        for (var i = 0; i < arguments.length; i++) {
            sum += arguments[i];
        };

        return sum;
    };

    console.log(sum(5,2,2));
```

**Exceptions**

> Javascript provee un mecanismo de lanzar excepciones desde una funcion.

> El throw interrumpe la ejecucion de la funcion y lanza un objeto con un name y
> message descriptivos del error.

> El throw es capturado por el bloque try catch.

```javascript
    var lanzadorErrores = function (a, b) {
        if (typeof a !== 'number' || typeof b !== 'number') {
                throw {
                    name: 'TypeError',
                    message: 'solo se aceptan numeros'
            };
        }
        return  a + b;
    };

    try{
        console.log(lanzadorErrores("test", 3));
    } catch (err) {
        console.log(err.name + ": " + err.message);
    }
```

**Augmenting Types**

> Aumentar las funcionalidades de los tipos de Javascript.

> Mejora la expresion del lenguaje.

```javascript
    Function.prototype.method = function (name, func) {
        this.prototype[name] = func;
        return this;
    };
    
    // Metodo para verificar si hay otra funcion con el mismo nombre.
    Function.prototype.method = function (name, func) {
        if (!this.prototype[name]) {
            this.prototype[name] = func;
        } else {
            console.log("la funcion ya existe");
        }
    };

    Number.method('integer', function () {
        return Math[this < 0 ? 'ceil' : 'floor'](this);
    });

    String.method('upper', function () {
        return this.toUpperCase();
    });

    String.prototype.minuscula = function () {
        return this.toLowerCase();
    };

    String.method('trim', function ( ) {
        return this.replace(/^\s+|\s+$/g, '');
    });
    
    console.log((-10 / 3).integer()); // -3
    console.log("anime".upper());
    console.log("BETELGEUSE".minuscula());
    console.log("              BETELGEUSE                ".trim());
```

**Recursion**

> Recursion es cuando una funcion se llama asi misma, directa o indirectamente.

> La recursion es una tecnica poderosa en las programacion en la cual un problema
> es divido en subproblemas, cada uno con su forma trivial de resolverlo.

> La torre de hanoi es un puzzle muy famoso.

```javascript
    function factorial(n) {
        if (n == 1 || n == 0) {
            return 1;
        } else {
            return n * factorial(n - 1);
        }
    }

    console.log(factorial(3));

    var hanoi = function (disc, src, aux, dst) {
        if (disc > 0) {
            hanoi(disc - 1, src, dst, aux);
            console.log('Mueve el disco ' + disc + ' desde ' + src + ' a ' + dst);
            hanoi(disc - 1, aux, src, dst);
        }
    };

    hanoi(3, 'Torre 1', 'Torre 2', 'Torre 3');
```

**Scope**

> Scope en la programacion controla la visibilidad y el ciclo de vida  de variables y parametros.

> Esto es un importante servicio para el programador, porque reduce la colicion de nombres y
> provee la administracion de memoria.

> Las variables definidas dentro de la funcion no son visibles fuera de la funcion.

> La mejor forma de declarar las variables es definir al comiendo de tu programa.

```javascript
    var foo = function () {

        var a = 35, b = 5; // scope de variables globales

        var bar = function () {
            var b = 7, c = 11; // scope de variables locales
            return  a += b + c;
        };

        bar();
    };
```

**Closures**

> Los closures permiten el acceso a las variable y parametros dentro de una funcion,
> con la excepcion de this y arguments.

```javascript
    var _myObj = function () {

        var value = 0;

        return {
            increment: function (inc) {
                value += typeof inc === 'number' ? inc : 1;
            },
            
            getValue: function () {
                return value;
            }
        };

    }(); // El parentesis ejecuta la funcion automaticamente.
```

**Callbacks**

> Los callbacks nos permite realizar peticiones asincronas.

> Permiten realizar peticiones asincronas al servidor y obtener la respuesta.

> El problema de las solicitudes sincronas sobre la red pueden dejar congelada la
> peticion del cliente.

> Si la red y el servidor es lento, la degradacion en las respuesta podria ser inaceptable.

> Una mejor opcion es hacer una solicitud asincrona. 

> Crer callbacks para obtener la respuesta del servidor.

> Retorna una funcion asincrona inmediatamente sin bloquear al usuario.

```javascript
   function haceAlgo(miCallback){
        //hago algo y llamo al callback avisando que terminé
        miCallback('cualquier cosa');
    }

    haceAlgo(function(queHizo){
        console.log('terminó de hacer ' + queHizo);
    });

    // otro ejemplo
    function myCallBack(callBack_1,callBack_2,callBack_3){
        callBack_1("primer CallBack");
        callBack_2("segundo CallBack");
        callBack_3("tercer CallBack");
    }

    myCallBack(
        function(var_1){
            console.log(var_1);
        },

        function(var_2){
            console.log(var_2);
        },

        function(var_3){
            console.log(var_3);
        }
    );

    // setTimeout es una funcion con callback
    setTimeout(function(){
        console.log("mensaje despues de 2 segundos");
    },2000);
```

**Module**

> Usamos funciones y closures para hacer modulos.

> Un modulo es una funcion u objeto que representa una interface pero que esconde
> su estado e implementacion.

> Usando funciones podemos crear modulos, con lo cual podemos eliminar las variables
> globales, la cual es una muy mala practica.

> Usar el patron module nos permite esconder informacion y tener buenas practicas,
> ademas de encapsular aplicaciones.

> Nos ayuda a crear objetos de manera segura.

```javascript
    var modularpattern = (function() {
        // your module code goes here
        var sum = 0 ;

        return {
            add:function() {
                sum = sum + 1;
                return sum;
            },
            reset:function() {
                return sum = 0;    
            }  
        }   
    }());
    
    console.log(modularpattern.add());    // return 1
    console.log(modularpattern.add());    // return 2
    console.log(modularpattern.reset());  // return 0
```

**Memoization**

> Permite almacenar operaciones realizadas con anterioridad, para poder
> minimizar el consumo de recursos.

```javascript
    var consultarNombre = function (name) {
        consultarNombre._cache = consultarNombre._cache || {};

        if (!consultarNombre._cache[name]) {
            console.info("Nombre no guardado");
            consultarNombre._cache[name] = name;
        }

        return consultarNombre._cache[name];
    };
```

http://whatpixel.com/best-symfony-php-books/
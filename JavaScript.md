# Introducción
JavaScript es un lenguaje de programación de alto nivel y dinámico que se utiliza principalmente para crear contenido interactivo en sitios web. Aunque se originó como una forma de añadir funcionalidad a las páginas web, hoy en día se utiliza en una variedad de aplicaciones, desde sitios web interactivos hasta aplicaciones móviles y de escritorio.  

JavaScript es un lenguaje de programación interpretado, lo que significa que no necesita ser compilado antes de ser ejecutado. Esto facilita el desarrollo y la depuración, ya que los errores se pueden detectar y corregir en tiempo real.

JavaScript se ejecuta en el lado del cliente, lo que significa que el código se ejecuta directamente en el navegador del usuario. Esto permite a los desarrolladores crear páginas web que responden rápidamente a la entrada del usuario sin tener que esperar a que se comunique con un servidor.  

Uno de los aspectos más importantes de JavaScript es su capacidad para manipular y modificar el contenido de una página web en tiempo real. Por ejemplo, se puede utilizar para validar formularios, mostrar mensajes de error, ocultar y mostrar elementos en la página, y crear efectos visuales como animaciones y transiciones.  

Además de su uso en el lado del cliente, JavaScript también se utiliza en el lado del servidor mediante Node.js. Node.js es un entorno de ejecución de JavaScript que permite a los desarrolladores ejecutar código JavaScript en un servidor. Esto permite a los desarrolladores crear aplicaciones web completas utilizando solo JavaScript.  

# JS uno de los lenguajes más demandados
<img src="https://i0.wp.com/imgs.hipertextual.com/wp-content/uploads/2022/07/DevJobsScanner-Top-8-Most-Demanded-Programming-Languages-2022.jpg" width=800/>

[Encuesta StackOverFlow - 2022](https://survey.stackoverflow.co/2022/)

# Ámbito o Scope
El scope en JavaScript se refiere a la zona o ámbito de acceso de las variables, funciones y objetos. En JavaScript, el scope se divide en dos tipos: el scope global y el scope local.   El scope global se refiere al ámbito de acceso de las variables y funciones declaradas fuera de cualquier función.   
El scope local se refiere al ámbito de acceso de las variables y funciones declaradas dentro de una función específica. En general, las variables declaradas dentro de una función solo son accesibles dentro de esa función, mientras que las variables declaradas fuera de cualquier función son accesibles en todo el código.  

# Var, Let y Const  
En JavaScript, las palabras clave var, let y const se utilizan para declarar variables. Sin embargo, existen algunas diferencias fundamentales entre estas palabras clave:  

> **var**: Es la forma más antigua de declarar variables en JavaScript. Las variables declaradas con var tienen un scope global o de función, lo que significa que pueden ser accedidas desde cualquier parte del código, dentro o fuera de una función. Además, las variables declaradas con var no tienen un valor inicial y su valor es undefined hasta que es asignado.  

> **let**: Es una forma más moderna de declarar variables en JavaScript. Al igual que var, las variables declaradas con let tienen un scope de función o bloque. Sin embargo, las variables declaradas con let no pueden ser redeclaradas en el mismo scope, mientras que las declaradas con var si.    

> **const**: Es similar a let, pero las variables declaradas con const son constantes, es decir, no se pueden reasignar después de su declaración. Si se intenta reasignar una variable declarada con const, se generará un error. Al igual que let, las variables declaradas con const tienen un scope de bloque o función y no pueden ser redeclaradas en el mismo scope.  

  ![varlet](https://user-images.githubusercontent.com/4384524/116123586-76fc1e80-a6c3-11eb-9da9-75c8bd588959.PNG)  

En resumen, var se usa para declarar variables con un scope global o de función y pueden ser redeclaradas y reasignadas, let se usa para declarar variables con un scope de bloque o función y no pueden ser redeclaradas pero pueden ser reasignadas y const se usa para declarar variables constantes, con un scope de bloque o función y no pueden ser redeclaradas ni reasignadas.  
## Recursos  
[MDN - Var](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/var)  
[MDN - Let](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/let)  
[MDN - Const](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/const)  
[Video - VAR, LET o CONST: ¿cuál debería usar? | JS en Español](https://www.youtube.com/watch?v=bvkY9ey83yY)  
[Cybmeta - Diferencias clave entre var, let y const en JavaScript](https://cybmeta.com/var-let-y-const-en-javascript)  [¿Qué es la TEMPORAL DEAD ZONE (Zona Muerta Temporal) en JavaScript? | JS en ESPAÑOL](https://www.youtube.com/watch?v=cTfGyVFrLxQ)
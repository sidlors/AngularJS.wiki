#¿Qué es AngularJS?

Angularjs es un MVW muy popular (Modelo/Vista/*Lo que quieras*) un framework mantenido por Google. Angularjs permite web desarrolladores para imponer estructuras MVC en su lado del cliente código y para crear aplicaciones web dinámicas con mayor facilidad.

Angularjs induce a una arquitectura basada en componentes. También incluye una variedad de convenios que los desarrolladores deberían conocer y utilizar, que se presentará en esta wiki. Angularjs incluye una amplia gama de características que ayudan a construir Aplicaciones de 'una sola página' (SPAs) más rápido y se considera una "Ventanilla única" para la creación de las SPAs. Otro buen aspecto de Angularjs es que fue escrito con la capacidad de testeo.

Aprenderemos que angularjs es expresivo, fácil de leer, extensible, y rápido para desarrollar. Todas estas cualidades hacer angularjs uno de los mejores frameworks de JavaScript para la desarrollo de aplicaciones
vamos a conocer las partes esenciales de la Angularjs. 

###AngularJS BuildingBlocks

AngularJS incluye un par de bloques de construcción que debemos entender primero:


|Version|Implementacion|
|---|---|
|Modules|Contenedores lógicos para diferentes partes de objetos angularjs|
|Controllers|A funciones constructoras que se utilizan para mantener ámbitos y exponer los comportamientos que las vistas pueden utilizar|
|scopes|Los objetos que hacen referencia al modelo de aplicación|
|Views|HTML que presenta los modelos e interactúa con el usuario|
|Templates|HTML que contiene elementos angularjs específicas y atributos,
|Servicios|Son Los objetos que le permiten organizar y compartir código en una aplicación angularjs|
|Filters|Transformar los datos del modelo a una representación adecuada en la vista|
|Transform|los datos del modelo a una representación adecuada en la vista|
|Directives|Componentes web reutilizables que indican al compilador HTML-angularjs  cómo *rendelearlos* y cómo se comportaran dichos componentes. Puede ayudar a enriquecer los elementos HTML existentes o crear los tuyos propios personalizados|
|Routing|Un módulo que asigna las direcciones URL de estados de aplicación / maneja la conmutación del estado y vista|
|Inyección de dependencia|Patrón de diseño que se ocupa de cómo inyectar las dependencias de un objeto dependiente. Angularjs utiliza este patrón y le permite inyectar las dependencias de una manera declarativa|

El siguiente diagrama muestra cómo estos bloques de construcción trabajan juntos para construir el ecosistema angularjs:

![](http://snag.gy/7wW2V.jpg)

Vamos a explorar cómo algunas de estas partes se relacionan con el patrón de diseño MVC:

![](http://snag.gy/W1Go0.jpg)


###El modelo

El modelo es la estructura de datos que contiene algunos datos de negocio. Por lo general residirá desde el lado del servidor utilizando una API REST o de un servicio. El modelo se expone a las vista angularjs  usando el objeto $scope.

###La vista

La vista es la parte HTML que presenta la estructura de datos y permite a las interacciones del usuario. La vista se une a un modelo mediante el objeto $scope. Se puede llamar a funciones del controlador a través del objeto $scope también. Se utiliza filtros para transformar los datos del modelo a una representación apropiada. También utiliza directivas como componentes web reutilizables y para la manipulación DOM.

###El controlador

El controlador realiza toda la lógica de negocio y organiza operaciones. Es el responsable de la inicialización de los $scope, puede interactuar con los servicios angularjs, y expone las funciones de la vista con el objeto $scope. El controlador también es responsable de actualizar el modelo basado en vista de las interacciones del usuario.

###Configuracion del Ambiente

Lo primero que tendrá que hacer es configurar el entorno.

Angularjs se pueden descargar desde www.angularjs.org e incluidos en nuestra página web o que se pueden incluir directamente desde el Content Delivery Network Google (CDN):

```javascript
<script src=”https://ajax.googleapis.com/ajax/libs/angularjs/1.2.9/angular.min.js”></script>
```

Otra opción es instalar angularjs utilizanado el gestor de paquetes favorito y luego incluir la linea de inclusion. Por ejemplo, puede utilizar Bower instalar angularjs utilizando la siguiente sintaxis:

```
bower install angular
```


Una tercera opción es para clonar el repositorio de GitHub angular de la semilla. Angular-semilla es un esqueleto de aplicaciones para la web angularjs solicitud.

Una vez angularjs está instalado en su aplicación web, puede empezar trabajar con él

###La Directiva ng-app

Una de las directivas más importantes es la directiva ng-app. ng-app *bootstrapea* la aplicación e instruye angularjs para cargar el módulo principal que se da como el parámetro de directiva. El ejemplo de código siguiente muestra cómo configurar la directiva de aplicación ng al módulo myApp:

```html
<!doctype html>
<html ng-app=”myApp”>
<head>
      <script src=”https://ajax.googleapis.com/ajax/libs/angularjs/1.2.9/angular.min.js”></script>
</head>
<body>
  <div> 
  </div>
</body>
</html>
```

##Bootstraping

Una vez que el navegador carga una página web y que incluye el guión angularjs junto con la directiva ng-aplicación, angularjs es bootstrapeado. Hay dos opciones para bootstrapping:

bootstrap automático y manual. Vamos a explorar estas dos opciones:

###Bootstraping automática

Tres cosas principales ocurren cuando angularjs es automáticamente bootstrapeado. En primer lugar, angularjs crea un objeto inyector, el cual se utilizará más tarde para la inyección de dependencia. Luego, angularjs crea el scope de la raíz, que es la raíz de todos los ámbitos de la solicitud. Por último, angularjs compila el Document Object Model (DOM) a partir de la directiva *ng-aplicación*, la compilación y el procesamiento de todas las directivas y los enlaces que encuentra en la DOM.

El siguiente diagrama muestra el proceso:

![](http://snag.gy/uT4Q0.jpg)

###BootStrapping Manual 

A veces se desea realizar operaciones antes de comenzar angularjs. Estas operaciones pueden ser configurables, recuperar relevante de datos o cualquier otra cosa que pensar. angularjs permite arranque manual de la aplicación. Usted tendrá que quitar la directiva ng aplicación del HTML y usar el angular. la función de arranque en su lugar. Preste atención, ya que tendrá que declarar sus módulos antes de usarlos en el angular.bootstrap función. Angularjs Manual bootstrapping no es tan común. Ahora que sabemos acerca de cómo iniciar una aplicación angularjs, vamos a explorar el primer bloque de construcción angularjs - módulos.

##Modules

Módulos Angularjs  son contenedores lógicos para diferentes partes de objetos Angularjs. Las aplicaciones Angularjs  se crean normalmente con uno o más módulos. Los módulos pueden tener dependencias en otros módulos. Estas dependencias se resuelven automáticamente por Angularjs cuando un módulo se carga en memoria.


###Creacion de Modulos

Se Puede crear módulos usando la función *angular.module* Cada módulo creado debe tener un nombre único que se pasa como el primer argumento de la función *angular.module* El segundo argumento es un array de dependencias, lo que puede tener cero a muchas dependencias. He aquí un ejemplo del uso de la función angular.module declarar un módulo myApp, que es depende de un modulo llamado *storageService*

```javascript
angular.module(‘myApp’, [‘storageService’]);
```
###Configuracion de un Modulo

Se puede agregar la configuración del módulo mediante la función de configuración una vez se declara un módulo. La configuración se ejecutan cuando el módulo se está cargando. se puede inyectar proveedores o constantes
(que se discutirá más adelante) al bloquea de configuración. He aquí un ejemplo de una llamada a la función config

```javascript
angular.module(‘myApp’, [‘storageService’])
.config(function ($provide, $filterProvider) {
$provide.value(‘myValue’, 1);
$filterProvider.register(‘myFilter’, ...);
});
```

En el código anterior, hay dos objetos inyectados *$provider* y *$filterProvider* en el cuerpo de la función de configuración, creamos un valor constante llamada *myValue* que se pone a 1. También registramos un filtro llamado *myFilter* en el $ filterProvider.

Otra opción para interactuar con un módulo de ejecución angularjs es utilizar la función de ejecución. La función de ejecución se ejecuta después de que se han cargado todos los módulos. La función se utiliza para ejecutar literalmente la aplicación angularjs.se puede inyectar servicios y constantes en la devolución de llamada función de ejecución. El código siguiente muestra cómo utilizar la función run:

```javascript
angular.module(‘myApp’, [‘storageService’])
.run(function (someInstance) {
someInstance.doSomething();
});
```

Ahora que entendemos cómo crear y utilizar módulos, vamos a explorar el mecanismo de inyección dependencia (DI).

##Inyección dependencia (DI).


Cada aplicación angularjs incluye un objeto $inyector que es responsable de la gestión de la dependencia y de búsquedas de dependencia. Aquí hay un diagrama que muestra cómo funciona DI en angularjs:

![](http://snag.gy/cGJbl.jpg)

Vamos a analizar lo que está pasando en el diagrama. Una vez que la raízse crea el módulo, angularjs va a crear un nuevo objeto $inyector. Mientras se ejecuta la aplicación, una gran cantidad de objetos como controladores, servicios, y los filtros están registrados en los recipientes $inyector. Más adelante, si un objeto tiene una dependencia, angularjs utilizará el objeto $inyector para buscarla. Si una instancia de la la dependencia se encuentra disponible, se devuelve por el $inyector. Si no hay ninguna instancia de la dependencia, un nuevo objeto se crea con el la instancia $inyector fábrica. El nuevo objeto se devuelve y también almacenado en la memoria caché instancia.

Algunos de los principales angularjs objetos tales como módulos, controladores, y los servicios pueden declarar que necesitan una dependencia. A fin de que hace eso, usted necesita agregar argumentos de la función con el nombre exacto de la dependencia. Eso significa que si usted tiene un objeto denominado obj y quiere inyectarla, usted tendrá que tener una función argumento a los angularjs objeto con el mismo nombre. Este es un ejemplo controlador que declara que necesita un objeto $scope inyectada:

```javascript
var myApp = angular.module(‘myApp’,[]);
myApp.controller(‘MyController ‘, function($scope) {
});
```
como se puede ver el uso de la sintaxis DI explícita ['$ ámbito de aplicación », función ($ alcance) {}] que ayuda a evitar problemas de minimización.

Esta es la mejor forma de utilizar DI en angularjs, y en el código ejemplo usamos para crear un controlador. Hablando de los controladores, vamos a explorar lo que estos objetos son.

##Controladores

###¿Qué es un controlador?

Los controladores son sólo funciones constructoras de JavaScript que se utilizan para mantener ámbitos y exponer los comportamientos que las vistas que pueden utilizar. se puede pensar en los controladores como la lógica detrás de la vista. Cada controlador tiene un nuevo scope hijo que está disponible como argumento $scope en la función constructora. Cuando se crea un controlador en tiempo de ejecución, el $inyector inyectará el argumento $scope Controladores de añadir propiedades y funciones de los $scope.

###Creación de un controlador

Con el fin de crear un controlador, todo lo que tiene que hacer es declarar una función constructora. El siguiente código muestra un controlador simple

```javascript
var myApp = angular.module(‘myApp’,[]);
myApp.controller(‘MyController’, [‘$scope’, 
function($scope) {
}]);
```

La forma de cablear una función de controlador de constructor a una vista es usando la directiva ng-controller:

```html
<div ng-controller=”MyController”>
</div>
```

Algunas notas sobre las mejores prácticas de controlador:

* Los controladores deben contener únicamente la lógica de negocio que se relaciona con la idea de que están obligados a.
* La lógica de negocio que no está relacionado con el punto de vista regulador atado debe inyectarse en los controladores como servicios.
• No utilice los controladores para la manipulación DOM, el formato, o filtrado. Vamos a discutir las maneras de hacer las operaciones más tarde

Ahora que estamos mas familiarizados con los controladores, vamos a hablar acerca de los scopes.

##Scope

###¿Qué es un Scope?

Scopes son objetos que incluyen propiedades y las funciones establecidas por controladores que una vista puede utilizar más tarde. Se puede pensar en scopes como el pegamento entre un controlador y un único punto de vista.

Una vez que un controlador está conectado a una vista utilizando el controlador ng Directiva, todas las propiedades de ámbito y funciones son datos ligados a la vista, y puede usarlos. Los cambios en las propiedades de alcance se reflejan en la vista y el usuario delimitadas interacciones pueden también cambiar las propiedades consolidados.



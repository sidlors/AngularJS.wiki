#¿Qué es AngularJS?

Angularjs es un MVW muy popular (Modelo/Vista/*Lo que quieras*) un framework mantenido por Google. Angularjs permite web desarrolladores para imponer estructuras MVC en su lado del cliente código y para crear aplicaciones web dinámicas con mayor facilidad.

Angularjs introduce arquitectura basada en componentes. También incluye una variedad de convenios que los desarrolladores deberían conocer y utilizar, que se presentará en este refcard. Angularjs incluye una amplia gama de características que ayudan a construir Aplicaciones sola página (ZEPA) más rápido y se considera una "Ventanilla única" para la creación de las ZPE. Otro buen aspecto de Angularjs es que fue escrito con la capacidad de prueba en mente.

Usted aprenderá que angularjs es expresivo, fácil de leer, extensible, y rápido para desarrollar. Todas estas cualidades hacer angularjs uno de los mejores marcos de JavaScript para la desarrollo de aplicaciones
En este refcard, se llega a conocer las partes esenciales de la Angularjs. El refcard también tratará de ayudar a acelerar su proceso de desarrollo cuando se utiliza angularjs.

###AnGulArJS BuIlDInGBlockS

AngularJS incluye un par de bloques de construncción que debemos entender primero:


|Version|Implementacion|
|---|---|
|Modules|Contenedores lógicos para diferentes partes de objetos angularjs|
|Controllers|A funciones constructoras que se utilizan para mantener ámbitos y exponer los comportamientos que las vistas pueden utilizar|
|scopes|Objects that reference the application model|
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

El modelo es la estructura de datos que contiene algunos datos de negocio. Por lo general residirá desde el lado del servidor utilizando una API REST o de un servicio. El modelo se expone a los angularjs vista usando el objeto $scope.

###La vista

La vista es la parte HTML que presenta la estructura de datos y permite a las interacciones del usuario. La vista se une a un modelo mediante el objeto $scope. Se puede llamar a funciones del controlador a través del objeto $scope también. Se utiliza filtros para transformar los datos del modelo a una representación apropiada. También utiliza directivas como componentes web reutilizables y para la manipulación DOM.

###El controlador

El controlador realiza toda la lógica de negocio y organiza operaciones. Es responsable de la inicialización de los $scope, puede interactuar con los servicios angularjs, y expone las funciones de la vista con el objeto $scope. El controlador también es responsable de actualizar el modelo basado en vista de las interacciones del usuario.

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

Una de las directivas angularjs más importantes es la directiva ng-app. ng-app bootstraps la aplicación, e instruye angularjs para cargar el módulo principal que se da como el parámetro de directiva. El ejemplo de código siguiente muestra cómo configurar la directiva de aplicación ng al módulo myApp:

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

Una vez que el navegador carga una página web y que incluye el guión angularjs junto con la directiva ng-aplicación, angularjs es bootstrapping. Hay dos opciones para bootstrapping:

bootstrap bootstrap automático y manual. Vamos a explorar estas dos opciones:

###Bootstraping automática

Tres cosas principales ocurren cuando angularjs es automáticamente bootstrapping. En primer lugar, angularjs crea un objeto inyector, el cual se utilizará más tarde para la inyección de dependencia. Luego, angularjs crea el alcance de la raíz, que es la raíz de todos los ámbitos de la solicitud. Por último, angularjs compila el Document Object Model (DOM) a partir de la directiva ng-aplicación, la compilación y el procesamiento de todas las directivas y los enlaces que encuentra en la DOM.

El siguiente diagrama muestra el proceso:

![](http://snag.gy/uT4Q0.jpg)

###BootStrapping Manual 

A veces se desea realizar operaciones antes angularjs comienza. Estas operaciones pueden ser configuraciones, recuperar relevante de datos o cualquier otra cosa que pensar. angularjs permite a de arranque manual de la aplicación. Usted tendrá que quitar la directiva ng aplicación del HTML y usar el angular.
la función de arranque en su lugar. Preste atención, ya que tendrá que declarar sus módulos antes de usarlos en el angular.bootstrap función. Angularjs Manual bootstrapping no es tan común. Ahora que sabemos acerca de cómo iniciar una aplicación angularjs, vamos a explorar el primer bloque de construcción angularjs - módulos.

##Modules

Módulos Angularjs  son contenedores lógicos para diferentes partes de Angularjs objetos. Angularjs aplicaciones se crean normalmente con uno o más módulos. Los módulos pueden tener dependencias en otros módulos. Estas dependencias se resuelven automáticamente por Angularjs cuando un módulo se carga en memoria.


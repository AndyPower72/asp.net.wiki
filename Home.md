Como cambiar el lenguaje de los filtros en Telerik usando radgrid en Visual Studio
**# paso 1** crear o copiar la carpeta del repositorio global normalmente se encuentra donde se instalo Telerik dentro de Archivos de programa.
App_globalResources la creamos o la copiamos dentro de nuestro proyecto

**# paso 2** dentro de esta copiamos los repositorios 
RadGrid.Main.resx 
RadFilter.Main.resx 
RadGrid.Main.es-AR.resx (español de Argentina).

**# Paso 3 ** dentro del código fuente del formulario agregamos las siguientes lineas
Nombramos las librerías a utilizar

using System.Globalization;

y en el Evento Load de nuestra pagina

CultureInfo nuevoLenguaje = CultureInfo.CreateSpecificCulture("es-AR");
RadGrid1.Culture = nuevoLenguaje;
RadGrid1.Rebind();

Con estos pasos todo el grid y sus filtros quedan en español
Espero les sirva



En Elementary OS, como en la mayoría de Escritorios Linux, tenemos las fabulosas Áreas de Trabajo. El atajo de teclado suelen ser:  
* Consecutivamente -> **Tecla de Windows** + **Flecha izquierda/derecha**  
* Por número -> **Tecla de Windows** + **número**  

Si tenemos más de un monitor, podemos comprobar como el área de trabajo solo cambia en el monitor principal. Para que funcione en todas nuestras pantallas debemos hacer lo siguiente (la solución está sacada de [aquí](https://bugs.launchpad.net/elementaryos/+bug/1383161)):  

1. Instalar DConf-Tools  
`sudo apt install dconf-tools`  

2. Abrimos **dconf-editor** y vamos a **org** -> **gnome** -> **mutter**
3. Desmarcamos la opción **workspaces-only-on-primary**  

En esta imagen se muestra como debe quedar  

![Areas de Trabajo](https://raw.githubusercontent.com/crisconru/eOS/master/img/eos-areas-de-trabajo.png)

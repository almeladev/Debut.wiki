### **Instalación**

Puedes instalar un servidor con todo lo necesario para que Debut funcione con <a href="https://www.vagrantup.com/downloads.html">Vagrant</a> y los archivos <b>Vagrantfile</b> y <b>config.sh</b> que se encuentran en la carpeta "_install". Añadiendo estos dos archivos a cualquier directorio de tu equipo, sitúandote en él y ejecutando un <b>vagrant up</b>. ¡Así de simple!

Los datos por defecto del servidor son los siguientes:
* Box: <code>Ubuntu 16.04</code>
* Memoria: <code>1024 MB</code>
* CPUs: <code>1</code>
* Ip: <code>192.168.56.101</code>

Si no usas Vagrant, puedes instalar Debut y su base de datos manualmente en tu servidor si cumple con los requerimientos de la aplicación:

<ul>
<li>PHP 5.3.0+</li>
<li>Módulo reescritura para urls amigables (mod_rewrite) activado</li>
<li>Composer</li>
</ul>

### **Configuración**

Una vez tengamos Debut corriendo en nuestro servidor, debemos establecer la configuración que tendrá nuestro framework. El archivo de configuración que usa Debut se encuentra en <b>app/config.php</b>, en él debemos establecer nuestra configuración propia.

Es necesario dar permisos a la carpeta "storage" y a sus subcarpetas: <code>$ chmod 777 -R storage/</code>

¡Extra! (opcional): En principio el cache para <i>Twig</i> está desactivado, si queremos usar cache para las vistas debemos descomentar en la clase View en el método template la línea que establece el directorio para la cache. 
<pre><code>$twig = new \Twig_Environment($loader, array(
  //'cache' => ROOT . 'storage/cache',
));
</code></pre>
¡Genial para el modo producción!

Podemos además en un futuro establecer nuevas configuraciones en el directorio **config**
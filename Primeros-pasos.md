# Instalación
## Via npm

```
npm install --save @afipsdk/afip.js
```

## Via Yarn

```
yarn add @afipsdk/afip.js
```

# Siguiente paso 
* Remplazar *node_modules/@afipsdk/afip.js/Afip_res/cert* por tu certificado provisto por AFIP y *node_modules/@afipsdk/afip.js/Afip_res/key* por la clave generada. 
* La carpeta *Afip_res* deberá tener permisos de escritura.

Ir a [Tutoriales para la página AFIP](https://afipsdk.com/wiki/js/tutorials/index.html) para obtener mas información de como generar la clave y certificado

# Como usarlo

Lo primero es incluir el SDK en tu aplicación
````js
const Afip = require('@afipsdk/afip.js');
````

Luego creamos una instancia de la clase Afip pasandole un Objeto como parámetro.
````js
const afip = new Afip({ CUIT: 20111111112 });
````
Opciones disponibles: 

| Parametro     | Tipo          | Descripcion   |
| ------------- | ------------- | ------------- | 
| CUIT          | `int` | El CUIT a usar en los Web Services |
| production    | `bool` | `default false` (Opcional) true para usar los Web Services en modo producción |
| cert          | `string` | `default 'cert'` (Opcional) ruta donde se encuentra el certificado, relativa a res_folder|
| key           | `string` | `default 'key'` (Opcional) ruta donde se encuentra el certificado, relativa a res_folder|
| res_folder    | `string` | `default 'Afip_res'` (Opcional) Ruta de la carpeta donde se encuentran el cert y key|
| ta_folder     | `string` | `default 'Afip_res'` (Opcional) Ruta de la carpeta donde se guardaran los Token|


Una vez realizado esto podemos comenzar a usar el SDK con los Web Services disponibles
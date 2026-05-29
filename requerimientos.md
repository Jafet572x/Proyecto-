Se requiere desarrollar una aplicación web tipo Progressive Web App (PWA) capaz de funcionar completamente offline, cuyo objetivo principal será generar y leer códigos QR que contengan información de contacto encriptada.

La aplicación permitirá:

Capturar información de contacto.
Generar un payload JSON.
Encriptar la información utilizando una llave configurable por el usuario.
Generar un código QR a partir de la información encriptada.
Imprimir etiquetas compatibles con impresoras térmicas.
Escanear códigos QR.
Desencriptar la información contenida.
Mostrar los datos de contacto obtenidos.

La aplicación deberá ser compatible con despliegues estáticos gratuitos como GitHub Pages y operar completamente del lado del cliente (Frontend Only Architecture).

2. Objetivo del Sistema

Permitir que un usuario genere etiquetas físicas con códigos QR que contengan información sensible de contacto protegida mediante cifrado simétrico.

Cada etiqueta deberá contener:

Código QR con información encriptada.
Número de placa vehicular visible en texto plano.
Diseño optimizado para impresión térmica.

Posteriormente, la aplicación deberá permitir leer el QR, desencriptar la información y mostrar los datos del contacto de manera accesible y accionable.

3. Arquitectura General
3.1 Tipo de Aplicación
Aplicación Web SPA (Single Page Application)
PWA (Progressive Web App)
100% Client-Side
Funcionamiento completamente offline
Sin backend
Sin dependencias de servidores externos para operación principal
3.2 Tecnologías Sugeridas
Frontend
React / Vue / Svelte (preferentemente React)
TypeScript
Vite
Persistencia
IndexedDB
LocalStorage (solo como redundancia secundaria)
PWA
Service Workers
Web App Manifest
Librerías sugeridas
QRCode.js / qrcode
html5-qrcode
crypto-js o Web Crypto API
idb (wrapper para IndexedDB)
4. Funcionalidades Principales
4.1 Generación de QR
Formulario de captura

La sección “Generar QR” deberá contener un formulario con los siguientes campos:

Campo	Tipo	Obligatorio
Nombre	Texto	Sí
Teléfono	Teléfono	Sí
Placa Vehicular	Texto	Sí
Validaciones
Nombre
No vacío
Longitud mínima: 3 caracteres
Teléfono
Solo números y caracteres permitidos (+, -, espacios)
Longitud configurable
Placa
Convertir automáticamente a mayúsculas
Eliminar espacios innecesarios
4.2 Estructura del Payload

La información deberá convertirse a formato JSON antes de encriptarse.

Ejemplo:
{
  "name": "Juan Perez",
  "phone": "6641234567",
  "plate": "ABC123"
}
4.3 Encriptación
Requerimientos
Utilizar cifrado simétrico AES-256.
La llave será configurable desde Settings.
La llave deberá ser requerida tanto para encriptar como desencriptar.
El algoritmo debe ejecutarse completamente en el navegador.
Resultado esperado

El JSON deberá transformarse en:

Texto JSON
Texto cifrado
Cadena serializable
Generación del QR
Recomendación técnica

Utilizar:

AES-GCM o AES-CBC
Web Crypto API (preferente)
IV aleatorio por operación
4.4 Generación de QR

El contenido del QR será exclusivamente el string encriptado.

El QR deberá:

Tener tamaño configurable
Ser exportable
Ser imprimible
Tener buena tolerancia de lectura
Mantener compatibilidad con cámaras móviles
4.5 Diseño de Etiqueta

La etiqueta deberá incluir:

Elementos visuales
Código QR
Número de placa en texto plano
Opcionalmente:
fecha de generación
identificador interno
Compatibilidad de impresión

La impresión deberá ser compatible con:

Impresoras térmicas de etiquetas
Navegadores Chromium
Impresión mediante window.print()
Consideraciones
Optimización para etiquetas pequeñas
Alto contraste
Layout responsive para distintos tamaños
5. Lectura y Desencriptación de QR
5.1 Escaneo

La sección “Leer QR” deberá:

Acceder a la cámara del dispositivo
Escanear códigos QR en tiempo real
Permitir carga de imagen manual
Detectar automáticamente el contenido
5.2 Desencriptación

Al leer el QR:

Obtener cadena cifrada
Desencriptar usando la llave configurada
Convertir resultado nuevamente a JSON
Mostrar información del contacto
5.3 Visualización del Resultado
Información mostrada
Campo	Comportamiento
Nombre	Texto
Teléfono	Link clickeable
Placa	Texto
Link Telefónico

El teléfono deberá renderizarse utilizando:

<a href="tel:6641234567">

Esto permitirá realizar llamadas directamente desde dispositivos móviles.

6. Settings
6.1 Gestión de Llave de Encriptación

La sección “Settings” deberá permitir:

Crear llave
Editar llave
Persistir llave
Validar llave
Campo Password

El input deberá ser:

<input type="password">

para evitar mostrar visualmente la contraseña.

6.2 Persistencia de la Llave
Requerimiento Crítico

La llave deberá persistir incluso si:

Se cierra el navegador
Se reinicia el dispositivo
Se actualiza la aplicación
Estrategia de Persistencia
Principal
IndexedDB
Redundancia secundaria
LocalStorage
Comportamiento esperado

Al iniciar la aplicación:

Buscar llave en IndexedDB
Si no existe:
buscar en LocalStorage
Si existe en LocalStorage:
restaurar automáticamente en IndexedDB
Seguridad

La llave nunca deberá:

enviarse a servidores
almacenarse remotamente
registrarse en logs

Toda operación criptográfica deberá realizarse localmente.

7. Requerimientos Offline
7.1 Funcionamiento Offline

La aplicación deberá funcionar completamente sin internet después de la primera instalación.

Debe operar offline:
Generación de QR
Lectura de QR
Encriptación
Desencriptación
Persistencia
Impresión
7.2 PWA

La aplicación deberá:

Ser instalable
Tener ícono
Tener splash screen
Funcionar como app nativa
Requerimientos PWA
Service Worker

Cachear:

HTML
CSS
JS
Assets
Librerías
Manifest

Debe incluir:

name
short_name
theme_color
background_color
display standalone
8. Compatibilidad
Navegadores Soportados
Google Chrome
Microsoft Edge
Android Chrome
Safari iOS (limitaciones conocidas)
9. Requerimientos No Funcionales
Categoría	Requerimiento
Seguridad	Cifrado AES-256
Performance	Operación instantánea
Offline	100% funcional
UX	Interfaz simple
Mantenibilidad	Código modular
Escalabilidad	Arquitectura desacoplada
Portabilidad	Compatible con GitHub Pages
10. Flujo General del Sistema
Generación
Usuario captura datos
Sistema genera JSON
Sistema encripta JSON
Sistema genera QR
Sistema muestra etiqueta
Usuario imprime etiqueta
Lectura
Usuario escanea QR
Sistema obtiene string cifrado
Sistema desencripta
Sistema parsea JSON
Sistema muestra contacto
11. Restricciones Técnicas
No utilizar backend
No utilizar bases de datos remotas
No depender de APIs externas
Todo el procesamiento debe ejecutarse localmente
12. Posibles Mejoras Futuras
Historial de etiquetas
Exportación PDF
Múltiples perfiles de llaves
Firma digital
Expiración de códigos
Soporte multiusuario
Plantillas de etiquetas
Backup local cifrado
13. Resultado Esperado

Una aplicación web PWA completamente funcional que permita:

Generar códigos QR seguros
Imprimir etiquetas térmicas
Escanear y recuperar información
Operar completamente offline
Persistir configuración localmente
Ser desplegada gratuitamente en GitHub Pages

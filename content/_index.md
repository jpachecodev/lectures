---
title: "Inicio"
type: docs
---

# Cátedras de Ingeniería — Universidad de Carabobo

Repositorio central de guías de estudio, enunciados de ejercicios y material de apoyo para el semestre **2-2026** (Departamento de Sistemas y Automática):

- **Arquitectura del Computador I (SA8E06):** Organización de procesadores, repertorio de instrucciones RISC-V y jerarquía de memoria.
- **Principios de Ingeniería de las Comunicaciones (EC7E05):** Análisis de señales, modulación analógica/digital y sistemas de transmisión.
- **Lógica Digital (SA6E01):** Álgebra de Boole, circuitos combinacionales y sistemas secuenciales.

## Guía Práctica: Configuración de Privacidad PGP en Windows (Gpg4win y Kleopatra)
En este curso utilizaremos cifrado **OpenPGP** para garantizar que los comunicados oficiales provengan realmente del profesor y para que
 puedas recibir información confidencial (como calificaciones o retroalimentación individual) de forma privada.

Sigue estos pasos para configurar tus herramientas en Windows:

### Paso 1: Descargar e instalar Gpg4win

1. Ingresa al sitio oficial de Gpg4win: https://www.gpg4win.org/download.html
2. Descarga el instalador haciendo clic en el botón Download Gpg4win (si solicita una donación, puedes seleccionar $0 para descargar gratuitamente).
3. Ejecuta el archivo descargado (gpg4win-x.x.x.exe) y selecciona el idioma Español.
4. En la pantalla Seleccionar componentes, verifica que la casilla Kleopatra esté marcada (es el programa que usaremos). Deja el resto por defecto y haz clic en Siguiente hasta completar la instalación.

### Paso 2: Crear tu par de llaves (Pública y Privada)

Una vez instalado, abre el programa Kleopatra desde el menú Inicio de Windows.

1. En el menú superior, haz clic en Archivo →  Nuevo par de llaves...
2. Selecciona la opción Crear un par de llaves OpenPGP personal.
3. Completa tus datos:
  * Nombre: Tu nombre y apellido completos (ej. Ana Pérez).
  * Correo electrónico: Tu correo institucional o el correo oficial con el que estás inscrito en la materia.
4. Haz clic en el botón Configuración avanzada... (en la parte inferior):
  * En Material de la clave, verifica que esté seleccionado ed25519 (o RSA de 4096 bits).
  * En Válido hasta, marca la casilla y establece una fecha de expiración de 6 meses a partir de hoy, o puedes seleccionar que no expire nunca. Haz clic en Aceptar.
5. Haz clic en Siguiente, revisa que tu nombre y correo estén bien escritos y presiona Crear.
6. Crear una clave o Passphrase: El sistema te pedirá una contraseña robusta. Escríbela y guárdala en un lugar seguro; la **necesitarás cada vez que quieras abrir mensajes cifrados o firmar tus propios archivos***.

### Paso 3: Guardar una copia de respaldo de tu llave

Al finalizar la creación, Kleopatra te mostrará una pantalla de confirmación:

1. Haz clic en Hacer una copia de seguridad de su par de claves...
2. Guarda el archivo resultante (.asc o .gpg) en una memoria USB o carpeta personal segura en tu PC.  Nunca envíes este archivo de respaldo a nadie, ya que contiene tu llave privada.

### Paso 4: Exportar tu llave pública para enviarla al profesor

Para que el profesor pueda enviarte mensajes cifrados exclusivamente para ti, necesitas entregarle únicamente tu llave pública:

1. En la ventana principal de Kleopatra, haz clic derecho sobre el certificado con tu nombre y correo.
2. Selecciona Exportar...
3. Guarda el archivo en tu escritorio o carpeta de documentos con el formato Nombre_Apellido_publica.asc (asegúrate de que termine en .asc).
4. Verificación rápida: Si abres ese archivo .asc con el Bloc de notas de Windows, debe comenzar exactamente con la línea:-----BEGIN PGP PUBLIC KEY BLOCK-----(Si dice PRIVATE KEY BLOCK, detente: exportaste la llave equivocada).
5. Envía ese archivo .asc al profesor por correo-e siguiendo estas instrucciones:
  * Asunto de correo: Llave publica
  * Texto del documento:
    - Nombres y apellidos
    - Cedula de identidad
    - Curso en el que esta inscrito; en caso de estar en más de uno, debe enviar solamente un correo y decir en cuáles cursos se encuentra inscrito.

### Reglas de seguridad importantes

* Tu llave pública es como un **candado abierto**: puedes compartirla libremente para que otros te envíen mensajes cifrados.
* Tu llave privada y tu frase de paso son la **única llave** que abre ese candado: jamás las compartas con nadie, ni siquiera con el profesor.











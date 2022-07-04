# Antecedentes
## ¿Qué es una historia médica?
Una historia médica es una recopilación de información perteneciente a un paciente que ofrece una visión de su estado de salud actual al personal médico. Esto con el objetivo de comprender mejor cualquier problema de salud que pueda sufrir.
## ¿Qué ventajas posee?
"Cuando la historia clínica de un paciente se hace correctamente, suministra al profesional médico hechos importantes que ayudarán a hacer un diagnóstico y establecer el tratamiento más adecuado" - Llordachs, F. (2021) 
# Problemática
## ¿Qué pasa cuando se visita a un nuevo especialista?
Cuando una persona decide cambiar de médico de cabecera por una o otra razón, el nuevo especialista se ve en la necesidad de armar desde cero la historia médica para poder atenderla. 
Al no existir un registro detallado previo de las condiciones y hechos que proporcionan una imagen del estado de salud actual del paciente, se tiende a dejar elementos fuera de esta nueva redacción, ya sea porque la persona no se acuerda o simplemente considera que no son importantes.
Esta situación trae como consecuencia diagnósticos inconclusos o incorrectos, debido a que el nuevo especialista no posee toda la información para evaluar al paciente.
# Solución
## ¿En qué consiste?
La solución que proponemos es una aplicación que permite al usuario llevar su propia historia médica de manera personal, es decir, aquellas informaciones relacionadas con su estado de salud actual, al suministrar hechos importantes que ayudarán al seguimiento con sus diferentes especialistas.
## Componentes
1. **Login**: Permitirá al usuario ingresar al sistema. 
2. **Crear Cuenta y Recuperar contraseña**: En caso de no tener una cuenta, podrá crearla y restablecer la contraseña en caso de que se le haya olvidado.
3. **Perfil Personal**: Se mostrarán los datos personales del usuario 
4. **Calendario de visitas médicas**: Permitirá agendar próximas visitas al médico y visualizar las pasadas.
5. **Registro de los analíticas**: Almacenará los documentos de las analíticas que se realicen en el paciente.
6. **Registro de padecimientos**: Registrará las condiciones y enfermedades que ha padecido el usuario.
7. **Registro de fármacos**: Llevará control de los medicamentos que el usuario toma de manera regular.
8. **Registro de doctores**: Llevará un control de los médicos con los que usuario se atiende.
9. **Resumen de historia médica**: Generará un documento en PDF que incluye información básica del paciente.
# Tecnologías implementadas
## Base de datos
SQLite
## Interfaz
WinForms
## Trabajo en equipo
Git y Trello
## Librerias
PDFSharp y Acroforms
# Requerimientos de uso
* Debe tener la aplicación Adobe Acrobat Reader DC instalada en su computador. Aquí un enlace para descargarla: [https://get.adobe.com/es/reader/](https://get.adobe.com/es/reader/)
* Solo es compatible con el sistema operativo Windows
* Debe tener instalado el .Net Framework 4.7.2 o versiones posteriores
* Antes de ejecutar el proyecto es necesario que reconstruya las referencias, haciendo click en la opción **Build** del Visual Studio
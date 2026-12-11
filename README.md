Ejercicio 4 del TP1
<img width="1920" height="1080" alt="EJ4TP1" src="https://github.com/user-attachments/assets/1d360d07-7e0f-4b35-afed-8c6532efe522" />

# Sistema de Gestión de Eventos Universitarios

Aplicación en Java para administrar cursos y talleres universitarios: permite crear eventos, registrar alumnos, inscribirlos y emitir un certificado de inscripción.

Proyecto individual desarrollado en la UTN Facultad Regional Mendoza (Ingeniería en Sistemas de Información).

## Funcionalidades

- Crear eventos de distintos tipos (curso o taller), por ejemplo un curso de literatura.
- Registrar alumnos.
- Inscribir alumnos a los eventos disponibles.
- Emitir un certificado de inscripción.
- Guardado básico de datos en archivos.

## Conceptos aplicados

- **Programación orientada a objetos:** clases y herencia (los cursos y talleres comparten una estructura común).
- **Colecciones:** manejo de listas para eventos y alumnos.
- **Manejo de archivos:** persistencia básica de datos.

## Tecnologías

- Java

## Cómo ejecutarlo

1. Clonar el repositorio:
   ```bash
   git clone https://github.com/TU_USUARIO/NOMBRE_DEL_REPOSITORIO.git
   ```
2. Abrir el proyecto en un IDE (IntelliJ IDEA, Eclipse o NetBeans) o compilar desde la terminal:
   ```bash
   javac *.java
   java Main
   ```
   *(Ajustá estos comandos según la estructura de tu proyecto y el nombre de tu clase principal.)*

## Estructura del proyecto

```
NOMBRE_DEL_REPOSITORIO/
├── (clase base de eventos)
├── (clases Curso y Taller)
├── (clase Alumno)
├── (clase principal)
└── (archivos de datos)
```

*(Reemplazá esta sección con tus archivos reales.)*

## Posibles mejoras

- Incorporar una base de datos para reemplazar el guardado en archivos.
- Agregar una interfaz gráfica.
- Personalizar los certificados con los datos del evento y del alumno.

## Autor

**Alejo Moyano**
Estudiante de Ingeniería en Sistemas de Información, UTN FRM
alejomoyano0702@gmail.com

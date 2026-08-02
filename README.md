# Framework de Autoestudio de Programación con IA

Sistema basado en archivos de texto para aprender programación Full Stack desde cero, guiado por una IA conversacional (Claude, ChatGPT, o cualquier otra). No depende de ninguna plataforma: todo el progreso vive en 3 archivos de texto plano que tú controlas.

## Qué es esto

En vez de un curso online cerrado, este proyecto es un **conjunto de instrucciones para que cualquier IA actúe como tu profesor**, siguiendo una ruta de 12 módulos (lógica, un lenguaje de programación, HTML/CSS, Git, bases de datos, APIs, proyecto final). La IA lee tu progreso desde un archivo, te hace clases, y actualiza ese archivo al final de cada sesión.

## Cómo usarlo

1. Descarga o clona este repositorio.
2. Copia `Plan_Estudios.md` y `Estado_Alumno.md` a tu propia carpeta de trabajo.
3. Abre un chat nuevo con tu IA de preferencia y sube esos 2 archivos.
4. Escribe **"Iniciar clase"**. Si es tu primera sesión, la IA te preguntará tu nombre y con qué lenguaje quieres estudiar.
5. Al terminar, escribe **"Cerrar clase"**. La IA te entrega `Estado_Alumno.md` actualizado y un `README.md` nuevo (resumen de tu progreso) — guarda ambos, reemplazando los anteriores.
6. Repite desde el paso 3 en cada nueva sesión.

Las reglas completas de cómo enseña la IA están documentadas dentro de `Plan_Estudios.md`.

## Lenguajes soportados

Recomendados y verificados contra los 12 módulos: **JavaScript, Python, Java, C#, TypeScript, Go, Kotlin**. También puedes pedir otro lenguaje; la IA te avisará que no está verificado antes de continuar.

## Estructura del repositorio

```
.
├── README.md            ← este archivo, es solo de este repositorio; el sistema genera el tuyo al cerrar cada clase
├── Plan_Estudios.md      ← reglas del profesor IA, no se toca
├── Estado_Alumno.md      ← tu progreso, se sube y se actualiza cada sesión
└── LICENSE               ← términos de uso del proyecto (MIT), no es necesario que lo descargues.
```

## ⚠️ Sobre el README que la IA te va a generar

Cuando uses el sistema, al cerrar tu primera clase la IA te va a entregar un `README.md` nuevo (un resumen de tu progreso) además de tu `Estado_Alumno.md` actualizado. Ese archivo **es distinto a este** — este es la presentación del proyecto en GitHub; el que te genere la IA es tuyo, personal, y vas reemplazándolo sesión a sesión en tu propia carpeta de trabajo (no en este repositorio).

## Licencia

MIT — puedes usar, copiar, modificar y distribuir este proyecto libremente, manteniendo el aviso de copyright original.

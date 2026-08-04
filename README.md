# Framework de Autoestudio de Programación con IA

Sistema basado en archivos de texto para aprender programación Full Stack desde cero, guiado por una IA conversacional (Claude, ChatGPT, o cualquier otra). No depende de ninguna plataforma: todo el progreso vive en 3 archivos de texto plano que tú controlas.

## Qué es esto

En vez de un curso online cerrado, este proyecto es un **conjunto de instrucciones para que cualquier IA actúe como tu profesor**, siguiendo una ruta de 12 módulos (lógica, un lenguaje de programación, HTML/CSS, Git, bases de datos, APIs, proyecto final). La IA lee tu progreso desde un archivo, te hace clases, y actualiza ese archivo al final de cada sesión.

## Cómo usarlo

1. Descarga o clona este repositorio.
2. Copia `Plan_Estudios.md`, `Estado_Alumno.md` y `README.md` a tu propia carpeta de trabajo.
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
├── README.md            ← muestra tu progreso en caso que uses github.
├── Plan_Estudios.md      ← reglas del profesor IA, no se toca.
└── Estado_Alumno.md      ← tu progreso, se sube y se actualiza cada sesión.
```

## ⚠️ Sobre el README 

El `READEM.md` que esta en la raiz del proyecto NO es necesario que lo descargues, este es solo para este github, el que debes descargar esta en la carpet llamada `archivos-a-subir`.

## Licencia

MIT — puedes usar, copiar, modificar y distribuir este proyecto libremente, manteniendo el aviso de copyright original.

# Cifrado de Hill (MATLAB / GUI)

Implementación del algoritmo criptográfico clásico **Cifrado de Hill** con interfaz gráfica de usuario (GUI) en **MATLAB**. Permite cifrar y descifrar mensajes de texto utilizando una matriz clave de 2x2 y aritmética modular, acompañado de documentación teórica y técnica.

## Características principales

- **Interfaz gráfica interactiva (GUI):** Ventana desarrollada con `figure` y `uicontrol` en MATLAB para ingresar mensajes, matrices clave `2x2` y visualizar resultados en tiempo real.
- **Cifrado y descifrado modular:** Implementación completa de las operaciones matriciales (`cifrarHill` y descifrado mediante matriz inversa modular).
- **Validación de entradas:** Verificación de dimensiones de la matriz clave (`2x2`) y mensajes ingresados antes de ejecutar el algoritmo.
- **Documentación técnica incluida:** Incluye el documento `Información_Teorica_Tecnica.pdf` con el respaldo matemático y teórico del cifrado.

## Stack tecnológico

- **Lenguaje / Entorno:** MATLAB (compatible con GNU Octave)
- **Interfaz Gráfica:** MATLAB GUI (`uicontrol`)

## Estructura del proyecto

```text
Cifrado_de_HILL/
├── Cifrado_HILL/
│   ├── Cifrado_de_Hill.m                  # Script principal con GUI y lógica del cifrado
│   └── Información_Teorica_Tecnica.pdf    # Documentación teórica y técnica
└── README.md
```

## Capturas de pantalla

[Agregar captura aquí]

## Instalación y ejecución local

1. **Clonar el repositorio:**
```bash
git clone https://github.com/Ordones18/Cifrado_de_HILL.git
cd Cifrado_de_HILL
```

2. **Abrir en MATLAB (o GNU Octave):**
   - Navegar a la carpeta `Cifrado_HILL/`.
   - Ejecutar en la ventana de comandos de MATLAB:
```matlab
hill_cipher_gui
```

3. **Uso:**
   - Ingresar el mensaje a cifrar o descifrar.
   - Ingresar una matriz clave `2x2` invertible módulo 26 en el formato `a,b;c,d` (ejemplo: `3,3;2,5`).

## Autor

**Luis Gonzalo Ordoñez Yaguana** — Ciencia de Datos e IA (UNACH) | [LinkedIn](https://www.linkedin.com/in/luisordonez25) | [GitHub](https://github.com/Ordones18)

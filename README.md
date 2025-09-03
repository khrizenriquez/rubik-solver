# Rubik's Cube Solver and Learner

Este proyecto es una aplicación web interactiva diseñada para ayudar a los usuarios a aprender y resolver cubos de Rubik de diferentes tamaños, incluyendo 2x2, 3x3, 4x4 y 5x5. La aplicación proporcionará una experiencia visual e interactiva utilizando **three.js** para el renderizado 3D del cubo y funcionalidades de arrastrar y soltar (drag and drop) para la manipulación de sus piezas.

## Características Planeadas

- **Visualización 3D Interactiva:** Renderizado de alta calidad de los cubos de Rubik utilizando `three.js`.
- **Manipulación Intuitiva:** Funcionalidad de arrastrar y soltar para girar las caras del cubo.
- **Soporte para Múltiples Tamaños:**
    - Cubo de 2x2
    - Cubo de 3x3 (el cubo de Rubik estándar)
    - Cubo de 4x4 (la Venganza de Rubik)
    - Cubo de 5x5 (el Cubo del Profesor)
- **Herramientas de Aprendizaje:**
    - Tutoriales paso a paso para aprender a resolver cada tipo de cubo.
    - Visualización de algoritmos y movimientos.
- **Solucionador de Cubos:**
    - Una herramienta que calcula y muestra la solución más corta para un cubo mezclado.
    - El usuario podrá introducir su mezcla para obtener la solución.
- **Modo de Práctica:**
    - Un temporizador para que los usuarios puedan medir su velocidad de resolución.
    - Generador de mezclas aleatorias.

## Tecnología

- **Frontend:** React 19, TypeScript
- **Renderizado 3D:** three.js
- **Componentes UI:** DaisyUI
- **Gestión de Estado:** Zustand (si es necesario)
- **Bundler:** Vite
- **Testing:** Vitest

## Contribuciones

Las contribuciones son bienvenidas. Si deseas contribuir, por favor sigue los siguientes pasos:
1. Haz un fork del repositorio.
2. Crea una nueva rama para tu feature (`git checkout -b feature/nueva-caracteristica`).
3. Realiza tus cambios y haz commit (`git commit -m 'Añade nueva característica'`).
4. Haz push a tu rama (`git push origin feature/nueva-caracteristica`).
5. Abre un Pull Request.

## Licencia

Este proyecto está bajo la Licencia MIT.

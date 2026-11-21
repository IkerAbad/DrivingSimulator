# DrivingSimulator

Prototipo de conducción en Unity (abril de 2023), hecho con Unity 2020.3.47f1. Es un coche sobre una carretera con obstáculos que se controla con el teclado y una cámara que lo sigue. La escena se llama `Prototype 1` y usa la `Course Library` de Unity, así que parte de un ejercicio de los cursos de Unity Learn.

## Qué hay

- `Assets/Scripts/PlayerController.cs`: mueve el vehículo hacia delante y atrás y lo gira con los ejes `Horizontal` y `Vertical`.
- `Assets/Scripts/FollowPlayer.cs`: coloca la cámara a una distancia fija detrás del jugador.
- `Assets/Scenes/Prototype 1.unity`: la escena con la carretera, los vehículos y los obstáculos.
- `Assets/Course Library`: prefabs, modelos y texturas de Unity.

No lo he ejecutado desde aquí: Unity no está disponible en mi entorno de revisión, así que no he comprobado que abra y funcione.

## Cómo abrirlo

Abre la carpeta con Unity Hub usando la versión 2020.3.47f1 (u otra 2020.3 compatible) y carga la escena `Assets/Scenes/Prototype 1.unity`. Flechas o WASD para conducir.

## Licencia

Mi código (los scripts de `Assets/Scripts`) es MIT, ver [LICENSE](LICENSE). Los recursos de `Assets/Course Library` son de Unity Technologies y se rigen por sus propias condiciones, no por esta licencia.

---

# DrivingSimulator (English)

A driving prototype in Unity (April 2023), made with Unity 2020.3.47f1. A car on a road with obstacles, controlled from the keyboard, with a camera that follows it. The scene is called `Prototype 1` and uses Unity's `Course Library`, so it starts from an exercise of the Unity Learn courses.

## What's inside

- `Assets/Scripts/PlayerController.cs`: moves the vehicle forward and back and turns it using the `Horizontal` and `Vertical` axes.
- `Assets/Scripts/FollowPlayer.cs`: keeps the camera at a fixed offset behind the player.
- `Assets/Scenes/Prototype 1.unity`: the scene with the road, vehicles and obstacles.
- `Assets/Course Library`: prefabs, models and textures from Unity.

I have not run it from here: Unity is not available in my review environment, so I have not checked that it opens and works.

## Opening it

Open the folder with Unity Hub using version 2020.3.47f1 (or another compatible 2020.3) and load the scene `Assets/Scenes/Prototype 1.unity`. Arrow keys or WASD to drive.

## License

My code (the scripts in `Assets/Scripts`) is MIT, see [LICENSE](LICENSE). The assets in `Assets/Course Library` belong to Unity Technologies and are governed by their own terms, not by this license.

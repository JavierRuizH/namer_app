# 🧠 Namer App

Una aplicación Flutter que genera nombres aleatorios combinando dos
palabras en inglés, permitiendo al usuario guardar sus combinaciones
favoritas.\
Este proyecto forma parte del **tutorial oficial de Flutter**, adaptado
y comentado por **Javier Ruiz Hoyos**.

------------------------------------------------------------------------

## 🚀 Características principales

-   🔤 Generación aleatoria de pares de palabras (usando el paquete
    [`english_words`](https://pub.dev/packages/english_words))\
-   ❤️ Guardar y eliminar combinaciones favoritas\
-   🧭 Navegación mediante `NavigationRail` (modo escritorio y adaptable
    a pantallas pequeñas)\
-   🧩 Uso del patrón **Provider** para la gestión de estado\
-   🎨 Diseño basado en **Material 3** y **colorScheme dinámico**

------------------------------------------------------------------------

## 🛠️ Tecnologías utilizadas

  Tecnología          Descripción
  ------------------- --------------------------------------------------------
  **Flutter**         Framework para construir aplicaciones multiplataforma.
  **Dart**            Lenguaje de programación principal del proyecto.
  **Provider**        Gestión de estado reactivo.
  **english_words**   Generador de pares de palabras aleatorias.
  **Material 3**      Estilo moderno y adaptable.

------------------------------------------------------------------------

## 📦 Instalación

1.  Clona este repositorio:

    ``` bash
    git clone https://github.com/JavierRuizH/namer_app.git
    cd namer_app
    ```

2.  Instala las dependencias:

    ``` bash
    flutter pub get
    ```

3.  Ejecuta la app en un emulador o dispositivo físico:

    ``` bash
    flutter run
    ```

## 📱 Funcionalidades

### 🏠 Home (GeneratorPage)

-   Muestra una combinación de palabras aleatorias (`WordPair`).
-   Botón **Like**: agrega o quita el par actual de los favoritos.
-   Botón **Next**: genera una nueva combinación de palabras.

### ❤️ Favorites (FavoritesPage)

-   Muestra una lista con todos los pares marcados como favoritos.
-   Indica cuántos favoritos tienes actualmente.

------------------------------------------------------------------------

## 🧠 Conceptos de Flutter utilizados

-   **`ChangeNotifier` + `Provider`**: Para actualizar la UI en tiempo
    real cuando cambian los datos.\
-   **`NavigationRail`**: Navegación lateral adaptable para escritorio o
    tablet.\
-   **`LayoutBuilder`**: Permite adaptar la interfaz según el ancho de
    pantalla.\
-   **`ThemeData`** y **`ColorScheme`**: Personalización visual global
    de la app.

------------------------------------------------------------------------

------------------------------------------------------------------------

## 🧑‍💻 Autor

**Javier Ruiz Hoyos**\
Ingeniero de software y entusiasta de Flutter.\
💼 [GitHub](https://github.com/JavierRuizH)

------------------------------------------------------------------------

## 📜 Licencia

Este proyecto se distribuye bajo la licencia MIT. Puedes usarlo y
modificarlo libremente.

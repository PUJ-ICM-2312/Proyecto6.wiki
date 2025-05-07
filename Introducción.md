## Introducción

TravelsColombia es una aplicación móvil de turismo enfocada en conectar viajeros con los destinos más atractivos de Colombia. Desarrollada en Kotlin con Jetpack Compose y servicios de Firebase, esta aplicación permite explorar lugares turísticos, interactuar con otros viajeros y planificar experiencias, todo desde un solo lugar.

### Propósito

Ofrecer una plataforma accesible y segura que facilite el descubrimiento de destinos turísticos colombianos y la interacción entre viajeros.

### Características principales

- Registro, login y recuperación de contraseña.
- Interfaz moderna con Jetpack Compose.
- Chat entre usuarios.
- Mapa de amigos y exploración de lugares.
- Navegación por barra inferior (BottomNavBar).
- Almacenamiento seguro de credenciales (EncryptedSharedPreferences).
- Backend en la nube con Firebase Auth y Firestore.

---

##  Descripción de la solución

La solución está estructurada bajo una arquitectura MVVM, separando claramente la lógica de negocio (ViewModel) de la interfaz de usuario (UI).

###  Componentes clave

- `MainActivity`: Controlador principal de navegación.
- `AuthViewModel`: Lógica de autenticación (login, registro, recuperación).
- `SecurePrefs`: Singleton para el manejo seguro de credenciales locales.
- `BottomNavBar` + `BottomNavItem`: Control de navegación principal.
- Pantallas: `LoginScreen`, `RegisterScreen`, `PasswordResetScreen`, `HomeScreen`, `ChatScreen`, `FriendsScreen`, `MapScreen`, `ProfileScreen`, etc.

### Tecnologías

| Herramienta           | Función                         |
|------------------------|----------------------------------|
| Kotlin + Jetpack Compose | UI declarativa                  |
| Firebase Auth           | Autenticación de usuarios       |
| Firebase Firestore      | Base de datos en la nube        |
| EncryptedSharedPreferences | Seguridad local de credenciales |

---
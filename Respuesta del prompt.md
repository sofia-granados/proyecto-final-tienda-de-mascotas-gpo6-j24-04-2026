¡Excelente iniciativa! Vamos a estructurar este ecosistema de automatización basado en el estándar de habilidades `.agents`. Este enfoque te permitirá escalar desde un CRUD básico hasta una tienda de mascotas altamente automatizada.

A continuación, presento la estructura de la habilidad, la configuración del entorno y el código base para el proyecto **proyectomascota**.

---

## 1. Estructura de la Habilidad: `.agents`

Esta carpeta servirá como el cerebro de tu automatización, separando la lógica de diseño, código y scraping.

```text
.agents/
├── SKILL.md            # Documentación y capacidades del agente
├── scripts/            # Automatizaciones en Dart/Bash para despliegue
├── ejemplos/           # Snippets de UI y lógica Firebase
└── resources/          # Activos, iconos y esquemas de Firestore
```

---

## 2. Prerrequisitos y Configuración del Entorno

Antes de codificar, debemos asegurar que el "terreno" esté firme.

### Verificación de Herramientas
Ejecuta estos comandos en tu terminal de **VS Code** o **Antigravity**:

1.  **Flutter:** `flutter --version` (Si no está instalado, descárgalo en [flutter.dev](https://docs.flutter.dev/get-started/install)).
2.  **Firebase CLI:** `firebase --version`.
    * Si falta: `npm install -g firebase-tools`.
3.  **FlutterFire CLI:** `dart pub global activate flutterfire_cli`.

### Vinculación con Firebase
1.  **Login:** `firebase login`.
2.  **Configurar Proyecto:**
    ```bash
    flutterfire configure --project=tu-proyecto-mascota
    ```
    *Esto generará automáticamente el archivo `firebase_options.dart` en tu carpeta `lib`.*

---

## 3. Estructura del Proyecto: `proyectomascota`

### Configuración de `pubspec.yaml`
Añade las dependencias necesarias para Firestore y navegación:

```yaml
dependencies:
  flutter:
    sdk: flutter
  firebase_core: ^3.1.1
  cloud_firestore: ^5.0.2
  cupertino_icons: ^1.0.6
```

---

## 4. Implementación del CRUD (Código Dart)

### Modelo de Datos: `lib/models/mascota_model.dart`
```dart
class Mascota {
  String id;
  String nombre;
  String especie;
  int edad;

  Mascota({required this.id, required this.nombre, required this.especie, required this.edad});

  Map<String, dynamic> toMap() => {
    "nombre": nombre,
    "especie": especie,
    "edad": edad,
  };

  factory Mascota.fromMap(String id, Map<String, dynamic> data) => Mascota(
    id: id,
    nombre: data["nombre"] ?? '',
    especie: data["especie"] ?? '',
    edad: data["edad"] ?? 0,
  );
}
```

### Servicio Firestore: `lib/services/firebase_service.dart`
```dart
import 'cloud_firestore/cloud_firestore.dart';
import '../models/mascota_model.dart';

final FirebaseFirestore _db = FirebaseFirestore.instance;

// CREATE
Future<void> addMascota(Mascota mascota) async {
  await _db.collection("mascotas").add(mascota.toMap());
}

// READ (Stream)
Stream<List<Mascota>> getMascotas() {
  return _db.collection("mascotas").snapshots().map((snapshot) =>
      snapshot.docs.map((doc) => Mascota.fromMap(doc.id, doc.data())).toList());
}

// UPDATE
Future<void> updateMascota(Mascota mascota) async {
  await _db.collection("mascotas").doc(mascota.id).update(mascota.toMap());
}

// DELETE
Future<void> deleteMascota(String id) async {
  await _db.collection("mascotas").doc(id).delete();
}
```

---

## 5. Interfaz de Usuario (UI)

### Pantalla Principal: `lib/screens/home_screen.dart`
Esta pantalla muestra la lista y permite navegar al formulario de creación.

```dart
import 'package:flutter/material.dart';
import '../services/firebase_service.dart';
import '../models/mascota_model.dart';

class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      app_label: Text("Tienda de Mascotas 🐾"),
      body: StreamBuilder<List<Mascota>>(
        stream: getMascotas(),
        builder: (context, snapshot) {
          if (!snapshot.hasData) return Center(child: CircularProgressIndicator());
          final mascotas = snapshot.data!;
          return ListView.builder(
            itemCount: mascotas.length,
            itemBuilder: (context, index) {
              final m = mascotas[index];
              return ListTile(
                title: Text(m.nombre),
                subtitle: Text("${m.especie} - ${m.edad} años"),
                trailing: IconButton(
                  icon: Icon(Icons.delete, color: Colors.red),
                  onPressed: () => deleteMascota(m.id),
                ),
              );
            },
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: () => _showForm(context),
      ),
    );
  }

  void _showForm(BuildContext context) {
    // Aquí abrirías un Modal o Pantalla para capturar datos
  }
}
```

---

## 6. Secuencia Lógica de Ejecución con `.agents`

Para que tu sistema de agentes funcione, sigue este orden:

1.  **Skill de Diseño:** Define en `.agents/resources` la paleta de colores (ej. Naranja para mascotas) y el esquema de Firestore.
2.  **Skill de Código:** Ejecuta el script de creación de carpetas `lib/models`, `lib/screens`, `lib/services`.
3.  **Skill de Scraping:** (Opcional) Úsalo para alimentar la base de datos con nombres de razas o precios de referencia desde sitios web de mascotas.

> **Nota Crítica:** Asegúrate de inicializar Firebase en tu `main.dart` usando:
> `await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);`

¿Te gustaría que desarrollemos el script específico para automatizar la creación de estos archivos desde la terminal?

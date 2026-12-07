# Super Dolores: una SuperApp completa

Mensajería, pagos, comercio y transporte en un solo ecosistema, con mini-apps, lealtad y métricas.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Super Dolores", una SuperApp didáctica donde conviven mensajería, pagos, comercio y transporte en una sola aplicación y una sola identidad. Todo el dominio es Dart puro y los servicios son simulados, por eso la app no usa paquetes externos.

Los servicios se integran por eventos, sin acoplarse. El monedero lleva libro de movimientos con idempotencia y límites, el comercio cobra comisión, el transporte usa máquina de estados con tarifa dinámica con tope, y hay un motor de lealtad con reglas explícitas y un tablero de métricas (DAU, WAU, MAU, stickiness y retención por cohortes). Las mini-apps se registran con permisos por capacidad y "kill switch".

## Estructura del proyecto

```text
super_dolores/
  (raíz)
    pubspec.yaml
  lib/
    main.dart
  lib/dominio/
    analitica.dart  comercio.dart  contexto.dart  dinero.dart  eventos.dart  excepciones.dart  lealtad.dart  mensajeria.dart  mini_app.dart  monedero.dart  notificaciones.dart  plataforma.dart  sugerencias.dart  transporte.dart
  lib/presentacion/pantallas/
    pantalla_chat.dart  pantalla_horoscopo.dart  pantalla_inicio.dart  pantalla_metricas.dart  pantalla_monedero.dart  pantalla_tienda.dart  pantalla_viajes.dart  widgets.dart
  lib/presentacion/vm/
    chat_vm.dart  inicio_vm.dart  metricas_vm.dart  monedero_vm.dart  tienda_vm.dart  viajes_vm.dart
  test/
    dominio_test.dart  retencion_test.dart  servicios_test.dart  vms_test.dart
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app. El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
flutter create .
flutter pub get
flutter test
flutter run
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

Esta app no usa plugins ni servicios externos, así que con la plataforma que genera `flutter create .` alcanza para correrla en el teléfono. No hace falta tocar el manifiesto.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Inicio con saldo, puntos y servicios" width="240">
<img src="capturas/app/app_2.jpg" alt="Servicio de viajes" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. Preparar el proyecto

**Código:** `pubspec.yaml`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 2. Dinero, fechas y errores

**Código:** `lib/dominio/dinero.dart`, `lib/dominio/excepciones.dart`

**Pruebas:** `test/dominio_test.dart`

```bash
flutter test test/dominio_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 2 en rojo](capturas/fases/fase_02_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 2 en verde](capturas/fases/fase_02_verde.png)

### Ronda 3. El monedero: contabilidad, no un número

**Código:** `lib/dominio/monedero.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 4. Eventos: el sistema nervioso

**Código:** `lib/dominio/eventos.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 5. Mensajería con dinero dentro del chat

**Código:** `lib/dominio/mensajeria.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 6. Comercio local con comisión

**Código:** `lib/dominio/comercio.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 7. Transporte: distancia, tarifa y máquina de estados

**Código:** `lib/dominio/transporte.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 8. Mini-apps, permisos y la plataforma

**Código:** `lib/dominio/mini_app.dart`, `lib/dominio/contexto.dart`, `lib/dominio/plataforma.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 9. Lealtad: el motor de retención

**Código:** `lib/dominio/lealtad.dart`

**Pruebas:** `test/retencion_test.dart`

```bash
flutter test test/retencion_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 9 en rojo](capturas/fases/fase_09_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 9 en verde](capturas/fases/fase_09_verde.png)

### Ronda 10. Analítica: medir la retención sin engañarse

**Código:** `lib/dominio/analitica.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 11. Notificaciones éticas y sugerencias

**Código:** `lib/dominio/notificaciones.dart`, `lib/dominio/sugerencias.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Ronda 12. ViewModels

**Código:** `lib/presentacion/vm/inicio_vm.dart`, `lib/presentacion/vm/monedero_vm.dart`, `lib/presentacion/vm/chat_vm.dart`, `lib/presentacion/vm/tienda_vm.dart`, `lib/presentacion/vm/viajes_vm.dart`, `lib/presentacion/vm/metricas_vm.dart`

**Pruebas:** `test/servicios_test.dart`, `test/vms_test.dart`

```bash
flutter test test/servicios_test.dart
```

```bash
flutter test test/vms_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

![Fase 12 en rojo](capturas/fases/fase_12_rojo.png)

🟢 **Verde** (con el código de la ronda la prueba pasa)

![Fase 12 en verde](capturas/fases/fase_12_verde.png)

### Ronda 13. Las pantallas y la concha de la SuperApp

**Código:** `lib/main.dart`, `lib/presentacion/pantallas/widgets.dart`, `lib/presentacion/pantallas/pantalla_inicio.dart`, `lib/presentacion/pantallas/pantalla_chat.dart`, `lib/presentacion/pantallas/pantalla_monedero.dart`, `lib/presentacion/pantallas/pantalla_tienda.dart`, `lib/presentacion/pantallas/pantalla_viajes.dart`, `lib/presentacion/pantallas/pantalla_metricas.dart`, `lib/presentacion/pantallas/pantalla_horoscopo.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `flutter test`.

### Suite completa en verde

Al terminar todas las rondas corrí `flutter test` sobre el proyecto completo y pasaron todas las pruebas.

![Suite de pruebas completa en verde, con el nombre del autor](capturas/flutter_test_final.png)

![Todas las pruebas en verde, corridas con --concurrency=1](capturas/fases/fase_final_verde.png)

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.

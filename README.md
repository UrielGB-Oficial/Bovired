# 🐄 BOVIRED

**Sistema de gestión y bitácora médica digital para ganado lechero con identificación NFC**

> ⚠️ **Proyecto en fase de desarrollo.** Aún no hay código publicado.

## ¿Qué es BOVIRED?

BOVIRED digitaliza la administración de hatos lecheros. Cada vaca porta un
collar con tag NFC; al acercar un teléfono Android, el usuario consulta o
actualiza su ficha individual, historial clínico y datos de producción,
sustituyendo los registros en libreta.

## El problema

Muchos productores llevan sus registros en papel: se pierden, se confunden
y no permiten analizar tendencias ni detectar problemas a tiempo. Además de 
la falta de herramientas colaborativas ante hatos grandes

## Funcionalidades

- **Identificación NFC:** escaneo del collar para abrir la ficha del animal.
- **Control de producción:** litros por vaca y por ordeño.
- **Nutrición:** dietas y raciones según la etapa de lactancia.
- **Reproducción:** celo, inseminación, diagnóstico de gestación, secado y fecha probable de parto.
- **Plan sanitario:** vacunación, desparasitación y alertas de vencimiento.
- **Bitácora médica:** síntomas, diagnósticos, tratamientos y observaciones.

## Usuarios

| Rol | Puede |
|---|---|
| Zootecnista | Ver todo el hato, reportes y alertas |
| Veterinario | Registrar diagnósticos y tratamientos |
| Ordeñador | Capturar producción diaria |
| Nutriologo | Manejar dietas |

## Cómo funciona

1. El tag NFC almacena únicamente un **ID único** del animal.
2. La app lee el ID y consulta la ficha en el servidor.
3. Sin conexión, los registros se guardan localmente y se sincronizan después.

## Arquitectura propuesta

| Capa | Tecnología |
|---|---|
| App móvil | Flutter & Dart |
| Arquitectura | Offline First |
| Base de datos | SQLite |
| Hardware | Collares con tags NFC 215|


## Estructura planeada del repositorio

```text
BOVIRED/
```

## Contribuyentes y contacto

Tania Citlali De Anda Lara
Sergio Gutiérrez García 
Uriel Guzmán Barba

## Licencia

Por definir.

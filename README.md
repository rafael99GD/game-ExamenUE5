# 🤖 PVAV Exam — AI Combat & Partner System en Unreal Engine 5

Proyecto de examen desarrollado en **Unreal Engine 5** con Blueprints. El jugador debe atravesar dos zonas hostiles junto a un partner de IA, esquivando granadas, proyectiles y el láser de una torreta de defensa, para activar al partner y llegar a la zona segura final.

---

## 🎮 Gameplay

El jugador aparece en la **Zona 1** del mapa junto a un partner inactivo. Para avanzar deberá:

1. Pulsar **dos botones** repartidos por el escenario para activar al partner.
2. El partner sigue al jugador hasta que detecta el **pulsador de presión (BP_PressurePlate)**, momento en que se dirige solo hacia él para activar la **plataforma elevadora** que da acceso a la Zona 2.
3. En la **Zona 2**, el jugador se enfrenta a un bot que dispara proyectiles y a una **torreta giratoria** que lanza un láser continuo.
4. El objetivo es llegar al fondo de la Zona 2 y atravesar el **trigger de victoria**, que teletransporta al jugador a una zona segura y muestra el menú final.

---

## 🤖 IAs implementadas

### Bot Granadas — `BP_Bot_Grenade1`
- Detecta al jugador mediante el **AI Perception System**.
- Lanza granadas (`BP_Grenade`) con cooldown configurable desde el Editor.
- Persigue al jugador y trata de mantenerse en su línea de visión.

### Bot Disparos — `BP_Bot_Shoot1`
- Detecta al jugador mediante el **AI Perception System**.
- Dispara proyectiles (sphere básica del motor) con cooldown configurable desde el Editor.

> Ninguno de los dos bots puede dañar al partner.

### Torreta — `Turret`
- Activa al detectar al jugador en la Zona 2.
- Sus partes móviles (cuerpo y antena) rotan continuamente para apuntar al jugador.
- Dispara un **láser** usando el efecto `DynamicBeam` con cooldown configurable.

---

## 🧑‍🤝‍🧑 Partner — `BP_Partner`

- Sigue al jugador a distancia prudencial mientras esté activo.
- Al detectar el `BP_PressurePlate` cercano, deja de seguir al jugador y se dirige a pisarlo, activando la plataforma elevadora.
- **No puede recibir daño** de ninguna IA ni torreta.

---

## 🕹️ Controles

| Acción | Control |
|---|---|
| Moverse | `W` `A` `S` `D` |
| Saltar | `Espacio` |
| Interactuar (botones) | `E` |

---

## 🖥️ HUD e interfaz

- **Barra de vida** del jugador visible en todo momento.
- **Prompt de interacción** al acercarse a los botones activadores del partner.
- **Menú final** con opciones de *Volver a jugar* y *Salir*, mostrado tras llegar a la zona segura.

---

## 🛠️ Tecnologías

- **Motor:** Unreal Engine 5
- **Lógica:** Blueprints
- **IA:** Behavior Trees + AI Perception System + EQS
- **Plataforma objetivo:** PC (Windows)

---

## 📁 Estructura del proyecto

```
PVAV_Exam_CO/
├── Content/
│   ├── Blueprints/
│   │   ├── Character/
│   │   │   ├── BP_Player          # Jugador principal
│   │   │   ├── BP_Bot             # Base de los bots
│   │   │   ├── BP_Bot_Grenade1    # Bot lanzagranadas
│   │   │   ├── BP_Bot_Shoot1      # Bot disparador
│   │   │   ├── BP_Partner         # IA compañera
│   │   │   └── BP_PressurePlate   # Pulsador de presión
│   │   └── Grenade/
│   │       └── BP_Grenade         # Proyectil granada
│   ├── Props/
│   │   └── Satellite/
│   │       ├── SM_SatelliteDish_Base
│   │       ├── SM_SatelliteDish_Body
│   │       └── SM_SatelliteDish_Dish
│   ├── FX/
│   │   └── DynamicBeam            # Efecto láser de la torreta
│   └── Audio/                     # Sonidos de feedback
```

---

## ✅ Funcionalidades implementadas

- [x] Bot lanzagranadas con persecución al jugador
- [x] Bot disparador con proyectiles
- [x] Torreta giratoria con láser
- [x] Partner con seguimiento y activación del pulsador
- [x] Plataforma elevadora activada por presión
- [x] Dos botones de activación del partner con HUD de interacción
- [x] Barra de vida del jugador
- [x] Trigger de victoria con teletransporte
- [ ] Pantalla de victoria/derrota *(en progreso)*
- [x] Menú principal con opciones de reinicio y salida

---

## 👤 Autor

Desarrollado por **Rafael** — Estudiante de Ingeniería en Desarrollo de Videojuegos en U-tad, Madrid.  
Proyecto de examen para la asignatura *Programación de Videojuegos con Agentes Virtuales (PVAV)*.

# Ægis Inquiry Wand — Complete Design Document v1.0

> Child-safe, field-ready exploration instrument for natural inquiry  
> Aligned with Montessori/Waldorf philosophy, Ægis tablet integration, and ESP32-class hardware

---

## 1. Product Overview

### Purpose

The Ægis Inquiry Wand is a child-safe, field-ready exploration instrument that:

- Encourages close observation of the natural world
- Captures intentional inquiry moments
- Interfaces with Ægis tablet
- Functions offline
- Scales developmentally

**It is not a toy.**  
**It is an instrument of attention.**

---

## 2. Core Design Principles

1. Physical world first, digital second
2. No constant scanning
3. Intentional capture via single action
4. Warm, natural materials
5. Repairable, modular construction
6. No addictive UI loops
7. Quiet by default

---

## 3. Physical Design

### 3.1 Dimensions

- Length: 180–220 mm (child-ergonomic)
- Diameter: 20–24 mm grip
- Weight target: &lt; 140g
- Balance point: slightly forward of center (feels purposeful)

### 3.2 Materials

| Component | Material | Rationale |
|-----------|----------|-----------|
| Shaft | Solid walnut or beech | Warm, durable |
| Tip accent | Brass or anodized aluminum | Heirloom feel |
| Star head | Solid wood | Thematic continuity |
| Internal chassis | CNC aluminum insert | Structural rigidity |
| Button | Silicone dome (natural tone) | Tactile |

No glossy plastic exterior.

---

## 4. Mechanical Architecture

### 4.1 Internal Layout

From bottom to top:

1. Battery compartment (18650 Li-ion or LiFePO4)
2. Main board (ESP32-S3 class)
3. Camera module (top)
4. Lens aperture
5. Decorative star cap

Wiring isolated from grip.

### 4.2 Access Panel

- Hidden bottom cap
- Magnetic latch or threaded wood insert
- Parent-accessible only
- No exposed screws

---

## 5. Electronics

### 5.1 MCU

**Recommended: ESP32-S3**

- BLE + WiFi
- Camera support
- Low power modes
- Future OTA

### 5.2 Camera

**Option A (v1 recommended):**

- Fixed-focus macro camera
- 3–6 cm working distance
- 2–5 MP sufficient

Camera sits below magnification lens (if used) OR directly at tip.

### 5.3 Lighting

- 4 warm white LEDs (2700–3000K)
- Diffused ring
- Auto-enabled indoors only
- Soft fade in/out

No cold blue LED.

### 5.4 Sensors (Optional v2)

- Ambient light sensor
- Temperature sensor
- IMU for gesture detection

---

## 6. Interaction Model

### 6.1 Single Button Interaction

One primary button.

| Action | Result |
|--------|--------|
| Short press | Capture image |
| Long press (2 sec) | Audio recording |
| Double press | Ask question prompt |

No screen. No menu.

### 6.2 Feedback

- Soft amber LED ring glow
- Gentle haptic click (optional)
- Subtle audio chime (from wand or tablet)

No reward sounds. No gamification.

---

## 7. Connectivity

### 7.1 BLE Pairing

- Auto-pairs with assigned Ægis tablet
- Parent pairing mode hidden via long press + magnet tap

### 7.2 Offline Mode

If no tablet present:

- Stores up to 50 captures locally
- Syncs when reconnecting

---

## 8. Power System

### 8.1 Battery

**Option A:** 18650 Li-ion (high capacity, replaceable)  
**Option B:** 2000–2500 mAh flat LiPo (sealed)

**Charging:**

- USB-C recessed port (bottom)
- Magnetic pogo dock option (future)

**Target:**

- 6–10 hours active use
- 1–2 weeks standby

---

## 9. Safety

- No small detachable parts
- Recessed lens
- Rounded star edges
- Overcurrent protection
- Battery thermal protection
- LED safe brightness limits

Compliant with toy standards if pursued.

---

## 10. Developmental Modes (Software Layer)

| Age | Capabilities |
|-----|--------------|
| 2–3 | Naming only, gentle tone, no taxonomy |
| 4–5 | Parts identification, compare prompts |
| 6–7 | Scientific detail, classification hints |
| 8+ | Structured inquiry prompts, field journal mode, hypothesis questions |

**All scaling happens in Ægis — not wand.**

---

## 11. Field Integration

Works with:

- Hinged field folio cover
- Canvas strap messenger orientation
- Wand slot in front panel
- Magnetized resting dock

---

## 12. Expandable Attachments (Future)

Modular tip thread (hidden internal brass collar):

- Macro tube
- Polarizing filter
- UV light cap
- Audio cone
- Soil probe

Thread pitch small and internal so toddler-safe.

---

## 13. Software Architecture

**Wand firmware:**

- Capture
- Compress
- Send via BLE
- Sleep

**Tablet:**

- AI recognition
- Developmental logic
- Journal storage
- Audio output

Clean separation of responsibilities.

---

## 14. Repairability

- Replaceable battery
- Replaceable lens module
- Replaceable star cap
- Standardized PCB footprint

Designed for 5+ year lifespan.

---

## 15. Manufacturing Strategy

**Prototype:**

- CNC wood shaft
- 3D printed internal chassis
- Off-the-shelf ESP32 cam module

**Production:**

- Custom PCB
- Injection-molded inner carrier
- CNC wood shell or wood-poly hybrid

---

## 16. Aesthetic Language

- Warm tones
- Brass accents
- No LEDs visible when off
- Subtle Inquiry Institute mark engraved

**Feels like:** Naturalist tool, Victorian field instrument, magical but grounded  
**Not:** Fantasy plastic

---

## 17. Psychological Positioning

**The wand is:**

- A focusing instrument
- A pause trigger
- A ritual object
- A bridge between physical and digital

**Not:**

- A scanner
- A toy laser
- A dopamine trigger

---

## 18. Version Roadmap

| Version | Features |
|---------|----------|
| v1 | Camera + LED + BLE |
| v2 | Environmental sensors |
| v3 | Modular tip system |

---

## 19. Open Questions

1. Do we want sound output in wand or only tablet?
2. Replaceable battery or sealed?
3. Do we allow continuous preview mode?
4. Should wand function independently without tablet?

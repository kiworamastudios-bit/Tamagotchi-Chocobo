import json
from datetime import datetime, timezone
from pathlib import Path

PET_PATH = Path("data/pet.json")
README_PATH = Path("README.md")

STAGES = [
    (0, "egg", "Huevo / Recién Nacido", "assets/1_egg.png"),
    (24, "baby", "Bebé", "assets/2_baby.png"),
    (72, "juvenile", "Juvenil", "assets/3_juvenile.png"),
    (168, "adult", "Adulto", "assets/4_adult.png"),
]

def parse_iso(value: str) -> datetime:
    return datetime.fromisoformat(value.replace("Z", "+00:00"))

def clamp(value: int) -> int:
    return max(0, min(100, int(round(value))))

def bar(value: int) -> str:
    filled = round(value / 10)
    return "█" * filled + "░" * (10 - filled) + f" {value}%"

def get_stage(age_hours: float):
    current = STAGES[0]
    for min_hours, key, label, img in STAGES:
        if age_hours >= min_hours:
            current = (min_hours, key, label, img)
    return current

def render_readme(pet: dict, img_path: str) -> str:
    stats = pet["stats"]
    mood = "Durmiendo 💤" if pet["is_sleeping"] else (
        "Radiante ✨" if min(stats["hunger"], stats["happiness"], stats["energy"]) >= 65
        else "Necesita mimos ⚠️"
    )
    return f"""# Tamagotchi Chocobo — {pet['name']}

<p align="center">
  <img src="{img_path}" alt="{pet['stage_display']}" width="320" />
</p>

- **Fase:** {pet['stage_display']}
- **Estado:** {mood}
- **Edad:** {pet['age_hours']} h

| Estadística | Barra |
| :--- | :--- |
| Hambre | `{bar(stats['hunger'])}` |
| Felicidad | `{bar(stats['happiness'])}` |
| Energía | `{bar(stats['energy'])}` |
| Salud | `{bar(stats['health'])}` |

## Cuidar a {pet['name']}
Abre una **Issue** con el título exacto:
- `[feed]` para darle comida
- `[play]` para jugar
- `[sleep]` para dormir
- `[wake]` para despertar
"""

def main():
    pet = json.loads(PET_PATH.read_text(encoding="utf-8"))
    now = datetime.now(timezone.utc)
    last_tick = parse_iso(pet["last_tick"])
    elapsed_hours = max(0.0, (now - last_tick).total_seconds() / 3600.0)

    birthday = parse_iso(pet["birthday"])
    age_hours = round(max(0.0, (now - birthday).total_seconds() / 3600.0), 1)
    pet["age_hours"] = age_hours

    stats = pet["stats"]
    if elapsed_hours > 0:
        stats["hunger"] = clamp(stats["hunger"] - elapsed_hours * 2.5)
        stats["happiness"] = clamp(stats["happiness"] - elapsed_hours * 2.0)
        if pet["is_sleeping"]:
            stats["energy"] = clamp(stats["energy"] + elapsed_hours * 8.0)
        else:
            stats["energy"] = clamp(stats["energy"] - elapsed_hours * 2.0)

        penalty = 0.0
        if stats["hunger"] == 0:
            penalty += elapsed_hours * 3.0
        if stats["energy"] == 0:
            penalty += elapsed_hours * 2.0
        if penalty > 0:
            stats["health"] = clamp(stats["health"] - penalty)
        else:
            stats["health"] = clamp(stats["health"] + elapsed_hours * 1.0)

    _, stage_key, stage_label, img_path = get_stage(age_hours)
    pet["stage"] = stage_key
    pet["stage_display"] = stage_label
    pet["last_tick"] = now.strftime("%Y-%m-%dT%H:%M:%SZ")

    PET_PATH.write_text(json.dumps(pet, indent=2, ensure_ascii=False) + "\n", encoding="utf-8")
    README_PATH.write_text(render_readme(pet, img_path), encoding="utf-8")

if __name__ == "__main__":
    main()

import json
import os
from datetime import datetime, timezone
from pathlib import Path

PET_PATH = Path("data/pet.json")

def clamp(value: int) -> int:
    return max(0, min(100, int(round(value))))

def main():
    title = os.environ.get("ISSUE_TITLE", "").strip().lower()
    actor = os.environ.get("ISSUE_USER", "alguien")
    now = datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ")

    pet = json.loads(PET_PATH.read_text(encoding="utf-8"))
    stats = pet["stats"]

    if title.startswith("[feed]"):
        stats["hunger"] = clamp(stats["hunger"] + 30)
        stats["happiness"] = clamp(stats["happiness"] + 5)
        pet["total_feedings"] += 1
        pet["last_feed"] = now
    elif title.startswith("[play]"):
        stats["happiness"] = clamp(stats["happiness"] + 25)
        stats["energy"] = clamp(stats["energy"] - 15)
        pet["total_plays"] += 1
        pet["last_play"] = now
    elif title.startswith("[sleep]"):
        pet["is_sleeping"] = True
        pet["total_sleeps"] += 1
    elif title.startswith("[wake]"):
        pet["is_sleeping"] = False

    pet["last_actor"] = actor
    PET_PATH.write_text(json.dumps(pet, indent=2, ensure_ascii=False) + "\n", encoding="utf-8")

if __name__ == "__main__":
    main()

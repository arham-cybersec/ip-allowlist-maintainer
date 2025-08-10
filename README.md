# Allow List Updater (Python)

Automate maintenance of an IP allow list: read a file of allowed IPs, remove entries that appear on a remove list, and write the cleaned list back. Built for a healthcare scenario (but generic).

## ✨ What it does
- Reads `allow_list.txt`
- Loads `remove_list.txt`
- Removes any IPs in the remove list (no duplicates after write)
- Writes updated list back (newline-separated)

## 🧠 Why it matters
Keeping allow lists clean reduces risk and operational noise, and it’s a simple way to show Python + security automation skills in your portfolio.

## 🚀 How to run
```bash
python update_allow_list.py
from pathlib import Path

ALLOW_FILE = Path("allow_list.txt")
REMOVE_FILE = Path("remove_list.txt")

SAMPLE_ALLOW = """192.168.1.10
172.16.0.1
10.0.0.5
192.168.1.25
"""
SAMPLE_REMOVE = """192.168.1.10
10.0.0.5
"""

def ensure_sample_files():
    """Create sample files if they don't exist, so the script works out-of-the-box."""
    if not ALLOW_FILE.exists():
        ALLOW_FILE.write_text(SAMPLE_ALLOW.strip() + "\n", encoding="utf-8")
    if not REMOVE_FILE.exists():
        REMOVE_FILE.write_text(SAMPLE_REMOVE.strip() + "\n", encoding="utf-8")

def read_lines(path: Path) -> list[str]:
    """Read a text file into a list of non-empty, stripped lines."""
    with path.open("r", encoding="utf-8") as f:
        # .split() splits on any whitespace; we strip and keep non-empty
        return [item.strip() for item in f.read().split() if item.strip()]

def write_lines(path: Path, lines: list[str]) -> None:
    """Write a list of lines to a file, newline-separated."""
    path.write_text("\n".join(lines) + ("\n" if lines else ""), encoding="utf-8")

def update_allow_list() -> None:
    """
    Algorithm:
      1) Open and read allow_list.txt -> string -> list via split()
      2) Iterate remove_list entries
      3) If an entry exists in allow list, remove it
      4) Join back to newline-separated string and write to allow_list.txt
    Assumption: allow_list has no duplicates (so .remove() is appropriate).
    """
    ip_addresses = read_lines(ALLOW_FILE)
    remove_list = read_lines(REMOVE_FILE)

    for element in remove_list:            # iterate through the remove list
        if element in ip_addresses:        # conditional check
            ip_addresses.remove(element)   # remove from allow list (no duplicates assumed)

    write_lines(ALLOW_FILE, ip_addresses)
    print("Allow list updated successfully.")
    print(f"Remaining IPs: {len(ip_addresses)}")

if __name__ == "__main__":
    try:
        ensure_sample_files()
        update_allow_list()
    except Exception as e:
        print(f"[ERROR] {e}")

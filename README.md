# VibeScout: Clean Up After AI 🧹✨

**Post-generation code intelligence for the AI era.**

> "AI writes code fast. VibeScout keeps it clean."

VibeScout is a local analysis tool designed to tidy up your codebase after heavy AI generation sessions (Cursor, Windsurf, Copilot). It identifies duplicate CSS styles, redundant functions, and logic clones that bloat your project and confuse your LLMs.

---

## 🚀 Features

### 🎨 StyleScout (CSS/SCSS/LESS)
![StyleScout Preview](images/stylescoutpreview.png)
*   **Duplicate Detection**: Finds identical CSS rules across different files or within the same file.
*   **Unused Selectors**: Identifies classes and IDs that are defined but never used in your HTML/Vue/JSX.
*   **Safe Merges**: Automagically merges duplicate rules that have no conflicts.
*   **Streaming Scan**: Fast, memory-efficient scanning (uses <50MB RAM even on huge repos!).

### 🧠 FunctionScout (Python/JS/TS/Go)
![FunctionScout Preview](images/functionscoutpreview.png)
*   **Safe Duplicates**: Detects functions with **identical code + identical names** (safe to delete).
*   **Logic Clones**: Finds functions with **identical logic but different names** (warning flags).
*   **Batch Cleanup**: Delete redundant functions in one click with "Bottom-Up" safety protocols.

---

## 🛠️ Installation & Setup

1.  **Install the Extension**: Download VibeScout from the marketplace (or sideload the `.vsix`).
2.  **Open Dashboard**: Click the VibeScout icon in the sidebar or run `VibeScout: Open Dashboard` from the command palette.
3.  **Enjoy Free Features**: 
    *   **Core features are currently 100% FREE!** 🎁
    *   No license key required for the current version.
    *   *(Stay tuned: Advanced premium features will be arriving in future updates!)*

---

## 🔒 Privacy & Security

*   **Local-First Architecture**: Your code **never** leaves your machine. 
*   **Offline Capable**: The scanning engine (`vibescout.exe`) runs entirely on your localhost.
*   **No Cloud Uploads**: We do not train on your code.

---

## ❓ Troubleshooting & FAQ

**"I closed the dashboard tab and now it won't load!"**
The server process is tied to your VS Code session. If it stops responding:
1.  Press `Ctrl + Shift + P`
2.  Type: `Developer: Reload Window` and press Enter.
3.  The extension will reboot and find a fresh port.

**How do I open it manually?**
*   **VS Code Command**: Press `Ctrl + Shift + P` -> Type `VibeScout: Open Dashboard`.
*   **Browser**: Visit `http://localhost:8001/hub.html` (Note: The port may vary if 8001 is busy. Check `.vscode/vibescout.json` for the active port).

---

Built with ❤️ to enhance your Vibe Experience and enable peak laziness.

---

**For Vibe Coders:**  
> This section is designed for your AI assistant. Expand the guide below, copy the content, and paste it into your chat with **Claude**, **ChatGPT**, or your favorite model's chat to teach them how to automatically clean your code using VibeScout's API.

## 🤝 For AI Agents
Are you an Agent (Claude, ChatGPT, etc.)? 

Below is the full technical documentation for interfacing with the VibeScout local API programmatically.

<details>
<summary><strong>🤖 Click here for the AI Integration Guide</strong></summary>

# StyleScout: AI Integration Guide

## What is StyleScout?
StyleScout is a local analysis server that scans a project directory to identify CSS technical debt. It detects:
*   **Duplicates**: Identical CSS rules defined multiple times.
*   **Conflicts**: Same selector defined with different properties (requires manual resolution).
*   **Safe Merges**: Duplicates within the same file that have NO conflicts and can be safely combined.
*   **Unused Selectors**: Classes or IDs defined in CSS but never referenced in your code.

AI Agents can use the API to programmatically "clean up" a codebase by scanning for issues and applying safe batch fixes.

**Base URL**: `http://localhost:8001` (Note: Port may vary if 8001 is busy. Check `.vscode/vibescout.json` for the active port).
**Authentication**: None required for the current free version. (Header `X-License-Key` is optional).

---

## 1. Scan Directory (`/api/scan`)

Analyzes a directory for CSS files and embedded styles, returning a report on duplicates and unused selectors.

**Endpoint**: `POST /api/scan`

**Input Payload**:
```json
{
  "root": "relative/path/to/scan" // e.g., ".", "client/src"
}
```

**Output Schema**:
```json
{
  "success": true,
  "scanned_files": 12,
  "merges": [
    {
      "selector": ".btn-primary",
      "media": null,
      "file": "src/components/Button.vue", // File containing the duplicate
      "count": 3,
      "conflicts": [], // Empty list = SAFE to merge
      "merged_css": ".btn-primary { ... }"
    }
  ],
  "duplicates": ["btn-primary"],
  "unused": [".old-class"]
}
```

---

## 2. Batch Merge (`/api/css/batch_merge`)

Applies multiple merge operations in sequence. Use this to fix "Safe Merges" identified in step 1.

**Endpoint**: `POST /api/css/batch_merge`

**Input Payload**:
```json
{
  "root": "relative/path/to/scan",
  "merges": [
    {
      "file": "src/components/Button.vue",
      "selector": ".btn-primary",
      "media": null
    }
  ]
}
```

**Output Schema**:
```json
{
  "status": "success",
  "processed": 1,
  "success_count": 1,
  "details": [
    { "file": "src/components/Button.vue", "status": "success", "message": "Merged successfully." }
  ]
}
```

---

## 3. Recommended AI Workflow (Python)

AI Agents should follow this "Safe Fix" loop:
1. **Scan** the target directory.
2. Filter for **Safe Merges** (where `conflicts` is empty and `file` is present).
3. **Apply** these merges in a batch.

```python
import requests

BASE_URL = "http://localhost:8001"
TARGET_DIR = "."
LICENSE_KEY = "YOUR_LICENSE_KEY_HERE"

def optimize_css():
    headers = {"X-License-Key": LICENSE_KEY}
    
    # 1. SCAN
    print(f"Scanning {TARGET_DIR}...")
    res = requests.post(f"{BASE_URL}/api/scan", json={"root": TARGET_DIR}, headers=headers)
    if res.status_code != 200: 
        print(f"Error: {res.text}")
        return
    
    data = res.json()
    merges = data.get('merges', [])
    
    # 2. FILTER SAFE MERGES
    # Rule: Must have 0 conflicts and be scoped to a specific file
    safe_merges = [
        m for m in merges 
        if len(m['conflicts']) == 0 and m.get('file')
    ]
    
    if not safe_merges:
        print("No safe optimizations found.")
        return

    # 3. APPLY BATCH FIX
    print(f"Applying {len(safe_merges)} safe fixes...")
    payload = {
        "root": TARGET_DIR,
        "merges": [
            { "file": m["file"], "selector": m["selector"], "media": m["media"] }
            for m in safe_merges
        ]
    }
    
    res = requests.post(f"{BASE_URL}/api/css/batch_merge", json=payload, headers=headers)
    print("Optimization Complete:", res.json())

if __name__ == "__main__":
    optimize_css()
```

---

# FunctionScout: AI Integration Guide

## What is FunctionScout?
FunctionScout is a logic deduplication engine. It parses Python and JavaScript files to find:
*   **Safe Duplicates**: Functions with **identical code + identical names** in the same file. (Safe to delete).
*   **Logic Clones**: Functions with **identical code but different names**. (Requires manual review, effectively "Unsafe").
*   **Redefinitions**: Multiple definitions of the same function name in the same file (Technical Error).

## 1. Scan Codebase (`/api/scan_functions`)
Analyzes a directory structure for duplicate logic.

**Endpoint**: `POST /api/scan_functions`

**Input Payload**:
```json
{
  "root": "relative/path/to/scan"
}
```

**Output Schema**:
```json
{
  "functions": [...],
  "duplicates": [
    {
      "hash": "a1b2c3",
      "count": 3,
      "has_safe": 1, // 1 = Contains at least one "Safe Duplicate"
      "instances": [
        { "file": "utils.py", "line": 10, "name": "helper", "tags": ["SAFE"] },
        { "file": "utils.py", "line": 50, "name": "helper", "tags": ["SAFE"] }
      ]
    }
  ],
  "collisions": [...]
}
```

---

## 2. Batch Delete (`/api/batch_delete_functions`)
Deletes specific redundant function definitions. This API is designed to be "Line-Order Safe" (deletes from bottom to top).

**Endpoint**: `POST /api/batch_delete_functions`

**Input Payload**:
```json
{
  "root": "relative/path/to/scan",
  "deletes": [
    { "file": "utils.py", "line": 50 },
    { "file": "utils.py", "line": 90 }
  ]
}
```

---

## 3. Recommended AI Workflow (Python)

AI Agents should strictly follow the **"Safe Fix"** protocol to avoid breaking code references.

**Protocol**:
1.  **Scan** the codebase.
2.  **Filter** for instances tagged as `SAFE`.
    *   `SAFE` = Same Name + Same Code.
    *   **Ignore** `CLONE` (Different Name) unless explicitly instructed to refactor.
3.  **Preserve One**: For every group of N safe duplicates, delete N-1, preserving the first occurrence.

```python
import requests

LICENSE_KEY = "YOUR_LICENSE_KEY_HERE"

def clean_logic_duplicates():
    headers = {"X-License-Key": LICENSE_KEY}

    # 1. SCAN
    res = requests.post("http://localhost:8001/api/scan_functions", json={"root": "."}, headers=headers)
    data = res.json()
    
    to_delete = []
    
    # 2. IDENTIFY SAFE DELETIONS
    if 'duplicates' in data:
        for group in data['duplicates']:
            # Filter for Safe instances only
            safe_instances = [i for i in group['instances'] if 'SAFE' in i.get('tags', [])]
            
            # 3. PRESERVE ONE POLICY
            if len(safe_instances) > 1:
                # Sort by file/line to be deterministic
                safe_instances.sort(key=lambda x: (x['file'], x['line']))
                
                # Queue all except the first one for deletion
                for inst in safe_instances[1:]:
                    to_delete.append({"file": inst['file'], "line": inst['line']})
    
    if not to_delete:
        print("Codebase is clean.")
        return

    # 4. EXECUTE BATCH DELETE
    print(f"Deleting {len(to_delete)} redundant functions...")
    res = requests.post("http://localhost:8001/api/batch_delete_functions", json={
        "root": ".",
        "deletes": to_delete
    }, headers=headers)
    print("Cleanup Complete:", res.json())
```
</details>

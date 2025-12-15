# Welcome to the go-workspace wiki!

| Section | Content |
| :--- | :--- |
| **Getting Started** | **Prerequisites** (Go 1.18+), **Cloning the Repo**. |
| **How to Build & Run** | Detailed steps for running the executable (`go run ./greetings <name>`). |
| **Go Feature Deep Dives** | Detailed notes on each feature you listed in your top-level comment: |
| | **1. Exporting Rules:** Go's public/private rules based on capitalization. |
| | **2. Error Handling:** A deeper look at returning multiple values and why Go uses `error` interfaces instead of exceptions. |
| | **3. The Go Workspace (`go.work`):** Explanation of why you used a workspace for module management. |
| | **4. Control Flow:** Detailed explanation of "if with initialization" and the "early exit" pattern. |

Once you have created these files locally, remember to stage, commit, and push them to GitHub!

```bash
# 1. Stage the new files
git add README.md LICENSE

# 2. Commit
git commit -m "docs: Add README and LICENSE for project clarity"

# 3. Push
git push

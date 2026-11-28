# Repository Guidelines

## Project Structure

- `note.txt` is the current project content. It contains a short Traditional Chinese note and lives at the repository root.
- Keep edits close to the content they affect. If a contribution adds new files, give them descriptive names and explain their purpose in the change description.

## Local Review

The repository currently contains plain text, so review changes directly in a text editor or from the repository root in PowerShell.

```powershell
Get-Content -LiteralPath .\note.txt -Encoding UTF8
```

This command reads the note as UTF-8. Check that the Traditional Chinese characters display correctly and that the text reads as intended. If you changed a single line, review the full note for accidental changes to nearby text or whitespace.

## Writing Conventions

- Save text files as UTF-8. Preserve the existing Traditional Chinese wording and punctuation unless the change calls for an edit.
- Use descriptive Markdown headings for contributor documentation. Format filenames and commands as inline code so readers can identify them quickly.

## Commits and Pull Requests

If you submit changes through Git, use a short, descriptive commit subject such as `Clarify the introductory note`. In the pull request, explain what changed, why, and how you checked it. Link a related issue when one exists.

## 工作規則

1. 所有對話、執行說明及結果皆使用繁體中文（台灣用語）。
2. 修改檔案前，先說明修改目的。
3. 不得擅自刪除或覆蓋原始檔案。
4. 不確定的資訊不得猜測。
5. 完成任務後，列出修改的檔案及執行結果。

# AI Job Search Project — Beginner's Guide

> Learning edition for Windows and PowerShell. This guide is a conceptual foundation; verify exact files and versions against your local clone before acting.

## How to use this guide
You do not need prior Git, GitHub, programming, or command-line experience. Start with safe inspection commands. Do not run scripts, publish personal documents, or change settings until you understand their purpose.

## 1. Git, GitHub, and Git GUI
- **Git** is version-control software. It records snapshots of files over time.
- **GitHub** hosts Git repositories online and adds collaboration features such as issues, pull requests, and automation.
- **Git GUI** is a graphical application for performing Git operations without typing every command. Examples include GitHub Desktop, GitKraken, Sourcetree, and VS Code Source Control.

Your local folder is your working copy. Git tracks changes in it. A **remote** is another repository, often on GitHub. You commit locally and push commits to the remote.

## 2. Essential vocabulary

| Term | Meaning |
|---|---|
| Repository | A project directory managed by Git |
| Clone | Make a local copy of a remote repository and its history |
| Fork | Create a GitHub copy under your account |
| Working tree | Files currently being edited |
| Staging area | Changes selected for the next commit |
| Commit | A named snapshot of staged changes |
| Branch | An independent line of development |
| Remote | A named connection to another Git repository |
| origin | Conventional remote name; not necessarily your own repository |
| upstream | Often the original project from which a fork was made |
| Fetch | Download remote references without integrating changes |
| Pull | Fetch and integrate remote changes |
| Push | Send local commits to a remote |
| Merge | Combine histories or changes |
| Pull request | Request review and merging of proposed changes |
| Issue | A bug report, question, or feature request |
| .gitignore | Rules for files Git should ignore |

## 3. Typical Git workflow
1. Edit files locally.
2. Run `git status`.
3. Review changes.
4. Stage selected changes with `git add`.
5. Save a snapshot with `git commit`.
6. Upload commits with `git push`.
7. Obtain remote changes with `git fetch` or `git pull`.

Safe inspection commands:
```powershell
git status
git remote -v
git branch -a
git log --oneline --decorate -10
git diff
git diff --staged
git check-ignore -v path\to\file
```
Commands such as `git push`, `git reset`, `git clean`, and `git remote set-url` can have consequential effects. Understand them before use.

## 4. What the AI Job Search project is for
At a high level, this project supports an AI-assisted job-search and application workflow: candidate profile setup, vacancy discovery, job evaluation, tailored CV and cover-letter preparation, quality review, interview preparation, outcome tracking, and upskilling.

AI output is not automatically reliable. Verify vacancies on the employer's actual application page and review every generated document before submitting it.

## 5. Common folders and typical purposes

| Folder | Typical purpose |
|---|---|
| `.claude/` | AI-agent instructions, commands, and reusable skills |
| `.github/` | GitHub collaboration and automation configuration |
| `assets/` | Images, diagrams, and static resources |
| `company_research/` | Employer research notes, if present |
| `cover_letters/` | Cover-letter templates and resources |
| `cv/` | CV templates or examples |
| `documents/` | Candidate source documents or generated documents; treat as sensitive |
| `job_scraper/` | Job-search code or data |
| `templates/` | Reusable output templates |
| `tests/` | Automated tests |
| `tools/` | Helper scripts |
| `upskill/` | Skill-gap and learning outputs |

Folder names are clues, not proof. Verify the exact contents of your clone.

## 6. Common file extensions
- `.md`: Markdown documentation.
- `.py`: Python source code.
- `.toml`: structured configuration.
- `.lock`: locked dependency versions.
- `.json`: structured data.
- `.yaml` / `.yml`: configuration and structured data.
- `.tex`: LaTeX document source.
- `.pdf`: rendered document.
- `.ps1`: PowerShell script.
- `.bat`: Windows batch script.
- `.gitignore`: Git ignore rules.
- `.env`: often environment settings or secrets; never commit real credentials.

## 7. Root-level files to inspect
- `README.md`: overview and quick-start instructions.
- `CLAUDE.md` / `AGENTS.md`: AI coding-agent instructions.
- `SETUP.md`: setup guidance.
- `CHANGELOG.md`: release history.
- `CONTRIBUTING.md`: contribution rules.
- `LICENSE`: legal terms.
- `SECURITY.md`: security guidance.
- `.gitignore`: ignore rules.
- `pyproject.toml`: Python metadata, dependencies, and tool configuration.
- `uv.lock`: resolved dependency versions, if uv is used.
- `.bun-version`: expected Bun runtime version, if applicable.

## 8. AI commands, skills, and agents
A slash command such as `/setup` is not a Git or Windows command. It is an entry point exposed by an AI environment. Its behaviour is defined by repository files.
- **Command:** user-invoked entry point.
- **Skill:** reusable instructions or specialist knowledge.
- **Agent:** AI worker assigned a task.
- **Tool:** capability an agent can call.
- **Permission:** rule controlling which actions the agent may perform.

Check the current repository files to confirm which commands exist.

## 9. Protect your CV and private information
A public GitHub repository can expose files to anyone. Private visibility reduces exposure but is not a substitute for careful handling.
```powershell
git ls-files documents/cv
git check-ignore -v documents/cv/your-cv.pdf
git status --short
Get-Content .gitignore
```
`.gitignore` prevents new untracked files from being added accidentally. It does not automatically untrack files already committed. Never commit passwords, API keys, access tokens, identity documents, or private records. If a secret is committed, revoke or rotate it; deleting the file later does not erase it from history.

## 10. Safe first inspection on Windows
```powershell
cd E:\GitHub\AI_Job_Search
Get-Location
Get-ChildItem -Force | Select-Object Mode, Name, Length
tree /A /F
git status
git remote -v
git branch -a
git ls-files documents/cv
git status --short --ignored
```
These commands inspect the repository. Redact personal information before sharing output.

## 11. Learning roadmap
1. Git basics: clone, fork, status, add, commit, push, pull, fetch, branch, merge.
2. GitHub website: repositories, Issues, Pull requests, Actions, Settings, and visibility.
3. Git GUI: view changes, stage, commit, fetch, pull, and push.
4. Project structure: read README, setup and agent instructions, then inspect folders.
5. File formats: Python, Markdown, JSON, YAML, TOML, and LaTeX.
6. AI architecture: commands, skills, agents, tools, prompts, and permissions.
7. Safe execution: controlled environment, dependencies, tests, and sample data.
8. Customisation: job filters, profile, templates, and vacancy verification.

## 12. Practical checklist
- [ ] I can explain Git vs GitHub.
- [ ] I know clone vs fork.
- [ ] I can run and understand `git status`.
- [ ] I understand `origin` and `upstream`.
- [ ] I can explain commit, push, pull, and fetch.
- [ ] I know how branches work.
- [ ] I have inspected README and setup instructions.
- [ ] I checked `.gitignore` and confirmed my CV is not tracked.
- [ ] I can identify common file types.
- [ ] I understand where AI commands and skills are defined.
- [ ] I can run the project safely with sample data.
- [ ] I know how to keep my learning repository private.

## 13. Glossary
- **CLI:** text-based interface such as PowerShell.
- **IDE:** application for editing, running, and debugging code.
- **Dependency:** library or tool a project needs.
- **Runtime:** environment that executes a program.
- **API:** defined interface for software systems to communicate.
- **Environment variable:** named setting supplied to a process.
- **CI/CD:** automated build, test, and release workflows.
- **ATS:** applicant tracking system used by employers.
- **Build:** process of turning source into an output, such as LaTeX to PDF.

## 14. Scope and limitations
This is a foundation guide, not a line-by-line audit of your local clone. Exact folders, command names, scripts, dependencies, and integrations must be confirmed against the current checked-out commit. Some features may be optional or absent in your version.

**Suggested next lesson:** inspect the root-level `README.md`, `.gitignore`, `pyproject.toml`, and complete folder tree. Then inspect `.claude/` and `tools/` in small groups. For each file ask: What is it? Who uses it? What does it read and write? What calls it? Does it handle personal data or credentials?

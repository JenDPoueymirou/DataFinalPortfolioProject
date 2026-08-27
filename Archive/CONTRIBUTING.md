## Contributing Guide
Thanks for contributing to this project! This guide explains how our team works together on this repo.

### Getting Started
1. Clone the repo: `git clone [repo-url]`
2. Create a virtual environment and install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Confirm you can run the notebooks/scripts in `/notebooks` or `/src`.

### Attribution & Commit Authorship
This is non-negotiable for our team and is also covered in our
[Code of Conduct](CODE_OF_CONDUCT.md):

- **Commit under your own name.** Every commit should reflect who actually did the work. Make sure your local Git config uses your own name and GitHub email (`git config user.name` / `git config user.email`) before committing.

- **Don't commit someone else's work as your own.** If you're pushing up code, analysis, or writing that a teammate produced, don't take authorship of it. In an academic setting this is plagiarism; in any setting it misrepresents your portfolio and your teammate's.

- **If you genuinely worked on something together**, use a co-authored commit so both of you get credit:
  ```git commit -m "Add outlier detection to preprocessing

  Co-authored-by: Teammate Name <teammate-username@users.noreply.github.com>"
  ```
- **Ask before committing on someone's behalf.** If you need to push a teammate's changes for them (e.g., they're offline and it's time-sensitive), get their OK first and use `--author` or a co-authored commit so it's still attributed to them, not you.

- **Advocate for your teammates' credit.** If you notice someone's contribution isn't reflected under their name, flag it — the goal is that everyone's GitHub history accurately reflects what they did, since this repo may be referenced in portfolios and job applications.

### Branching Strategy
- `main` — always working/presentable state
- `dev` — integration branch for in-progress work
- Feature branches: `feature/short-description` (e.g., `feature/clean-missing-values`)

### Making Changes
1. Create a branch off `dev`.
2. Make your changes, committing in small, logical chunks — under your own name (see Attribution above).
3. Write clear commit messages in present tense:
   `Add outlier detection to preprocessing step`
4. Push your branch and open a Pull Request into `dev`.
5. Tag at least one teammate for review before merging.
6. Merge `dev` into `main` only at agreed milestones (e.g., before a deadline).

### Commit Message Style
- Present tense, concise: "Fix data type bug in age column"
- Reference issue numbers where relevant: "Closes #12"

### Code Style
- Python: follow PEP 8; use clear variable names over abbreviations
- Notebooks: clear markdown headers between sections; clear outputs before committing large notebooks (or use `nbstripout`)
- Add comments explaining *why*, not just *what*

### Reporting Issues / Tasks
- Use GitHub Issues to track tasks, bugs, and questions
- Label issues: `data`, `analysis`, `docs`, `bug`, `question`
- Assign yourself before starting work on an issue

### Review Process
- All PRs need at least 1 approval before merging to `dev`
- Reviewers check: does it run, does it match the research plan, is it documented, and is authorship correctly attributed

### Communication
See [GOVERNANCE.md](GOVERNANCE.md) for how we communicate (Slack, GitHub, Google Doc) and how decisions get made.

### Code of Conduct
This project follows our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

### Questions?
Reach out in the team Slack or open a GitHub Discussion.
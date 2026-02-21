# Automated Security Updates Case Study

This repository demonstrates how Dependabot can automate dependency updates for a Python project.

**Contact:** 24f2008474@ds.study.iitm.ac.in

## Setup Instructions

1. Create a new GitHub repository and push the contents of this folder to it.
2. Ensure the `requirements.txt` file contains at least three dependencies (see below).
3. Dependabot will run weekly based on the configuration in `.github/dependabot.yml`.

## Files

- `requirements.txt` – lists project dependencies.
- `.github/dependabot.yml` – configuration for GitHub Dependabot.
- `README.md` – this document (contains the required email address).
- Optionally add Python source files for your project.

## Sample Dependencies

```
fastapi
requests
pandas
```

Once you push to GitHub the repository URL will look like:
`https://github.com/USER/REPO` (replace with your username and repo name).

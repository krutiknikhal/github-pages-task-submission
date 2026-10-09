# Host a Static Website with GitHub Pages

## Project Overview

This project demonstrates how to deploy a simple static website using GitHub Pages as part of a DevOps internship assignment.

The website is built using HTML and CSS and is hosted directly from a GitHub repository. The project covers Git-based version control, remote repository management, and static website deployment without requiring a dedicated web server or paid hosting service.

## Objective

Deploy a simple HTML website using GitHub Pages and make it accessible through a public URL.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| HTML5 | Website structure and content |
| CSS3 | Website styling and presentation |
| Git | Local version control |
| GitHub | Source code hosting |
| GitHub Pages | Static website deployment |
| Visual Studio Code | Code editing |
| Windows PowerShell | Executing Git commands |

## Project Structure

```text
github-pages-task-submission/
├── index.html
├── style.css
└── README.md
```

- **index.html:** Contains the website's HTML structure and content.
- **style.css:** Defines the visual styling of the website.
- **README.md:** Documents the project, deployment process, and learning outcomes.

## Implementation and Deployment

### 1. Website Development

Created a simple static website using HTML and CSS.

The `index.html` file provides the page structure, while `style.css` handles its appearance.

The website was initially tested locally before deployment.

### 2. Cloning the Existing Project

Cloned the original public GitHub repository into a separate local directory.

```powershell
git clone https://github.com/krutiknikhal/github-pages-static-website.git github-pages-task-submission
```

Switched to the `main` branch to work with the original internship website files.

```powershell
git switch main
git status
```

### 3. Initializing an Independent Git Repository

Removed the cloned repository's `.git` directory to create a fresh project history without importing unrelated branches or previous commits.

```powershell
Remove-Item -Recurse -Force .git
```

Initialized a new Git repository and configured the primary branch.

```powershell
git init
git branch -M main
```

### 4. Committing the Project

Staged the HTML and CSS files and created the initial commit.

```powershell
git add index.html style.css
git commit -m "Initial commit: GitHub Pages static website"
```

### 5. Connecting to GitHub

Created a new public GitHub repository named `github-pages-task-submission`.

Configured the remote repository and pushed the local `main` branch.

```powershell
git remote add origin https://github.com/krutiknikhal/github-pages-task-submission.git

git push -u origin main
```

### 6. Configuring GitHub Pages

Configured GitHub Pages through the repository settings:

1. Opened **Settings → Pages**.
2. Selected **Deploy from a branch**.
3. Chose the `main` branch.
4. Selected the `/(root)` directory.
5. Saved the deployment configuration.

GitHub Pages publishes the static website using the files stored in the configured branch and directory.

## Project Links

**GitHub Repository:**  
https://github.com/krutiknikhal/github-pages-task-submission

**Live Website:**  
https://krutiknikhal.github.io/github-pages-task-submission/

## Testing and Verification

The project was checked for the following:

- HTML and CSS files are present in the repository.
- The local Git repository contains a clean, independent history.
- The project is pushed to the `main` branch.
- GitHub Pages is configured to deploy from the repository root.
- The website is accessible through its GitHub Pages URL.

## Challenges and Troubleshooting

No significant deployment errors were encountered during the documented workflow.

The main repository-management consideration was keeping the internship project independent from the existing source repository. This was addressed by initializing a fresh Git repository containing only the required website files.

## Key Learnings

- Understood how GitHub Pages hosts static website content.
- Learned how to configure branch-based deployment using GitHub Pages.
- Practiced cloning an existing GitHub repository.
- Understood the difference between cloning a repository and initializing a new one.
- Practiced staging, committing, configuring remotes, and pushing code.
- Learned how to maintain independent Git histories for separate projects.
- Understood how GitHub Pages makes static websites accessible through a public URL.

## Conclusion

Successfully created and deployed a static HTML and CSS website using GitHub Pages.

This project provided practical experience with Git, GitHub repository management, and static website deployment. It also demonstrated how source code stored in a GitHub repository can be published as a publicly accessible website without maintaining a dedicated hosting server.
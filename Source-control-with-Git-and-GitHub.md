# Source Control with Git and GitHub

Source control is a system that manages changes to code and other files. It allows developers to track changes, collaborate with others, and revert to previous versions of code. Source control is an essential tool for software development, as it helps developers work more efficiently and reduces the risk of errors.

## Git

Git is a distributed version control system that is widely used in the software development community. It was created by Linus Torvalds in 2005 and is designed to be fast, flexible, and scalable. Git is a powerful tool that allows developers to track changes to code, collaborate with others, and manage codebases of any size.

### Features of Git

1. **Distributed**: Git is a distributed version control system, which means that every developer has a complete copy of the codebase on their local machine. This allows developers to work offline, commit changes locally, and synchronize with a central repository when they are ready to share their work.
2. **Branching**: Git uses branches to work on different versions of a codebase at the same time. Branches allow developers to work on new features or bug fixes without affecting the main codebase. Branches can be created, merged, and deleted easily in Git.
3. **Commits**: Commits are used to save changes to a codebase in Git. Each commit represents a snapshot of the code at a specific point in time. Commits are used to track changes, provide a history of the codebase, and revert to previous versions of code if needed.
4. **Merging**: Merging is the process of combining changes from one branch into another in Git. Merging allows developers to integrate new features or bug fixes into the main codebase. Git provides tools for resolving conflicts that may arise during the merging process.
5. **Reverting**: Reverting is the process of undoing changes to a codebase in Git. Developers can revert to a previous commit to undo changes that have been made since that commit. Reverting is a powerful tool for fixing mistakes and rolling back changes that have caused problems.
6. **Staging Area**: Git uses a staging area to prepare changes before committing them to the codebase. The staging area allows developers to review changes, select which changes to commit, and create atomic commits that represent logical units of work.
7. **History**: Git maintains a history of changes to a codebase, including commits, branches, merges, and other events. The history provides a record of how the codebase has evolved over time and helps developers understand the context of changes that have been made.
8. **Tagging**: Git allows developers to create tags to mark specific points in the history of a codebase. Tags are used to identify releases, milestones, or other important events in the development process. Tags provide a way to reference specific commits and create stable points in the codebase.

### Working with Git locally

To work with Git locally, you need to have Git installed on your machine. You can download Git from the official website (https://git-scm.com/). Once Git is installed, you can use the `git` command-line tool to interact with Git repositories.

### Git hooks

Git hooks are scripts that are executed automatically in response to certain events in Git. Git hooks can be used to enforce code quality, run tests, and automate tasks related to source control. Git provides several types of hooks, such as pre-commit, post-commit, pre-push, and post-merge hooks.

Git hooks can be any executable script or program that is placed in the `.git/hooks` directory of a Git repository. Git hooks are useful for automating repetitive tasks, enforcing coding standards, and integrating Git with other tools and services.

Git hook events include:

- **pre-commit**: This hook is run before a commit is created. It can be used to enforce coding standards, run tests, or perform other checks before code is committed.
- **post-commit**: This hook is run after a commit is created. It can be used to send notifications, update documentation, or perform other tasks after code is committed.
- **applypatch-msg**: This hook is run when a patch is applied to the codebase. It can be used to modify commit messages or perform other actions when patches are applied.
- **pre-applypatch**: This hook is run before a patch is applied to the codebase. It can be used to enforce policies, validate patches, or perform other checks before patches are applied.
- **post-applypatch**: This hook is run after a patch is applied to the codebase. It can be used to send notifications, update documentation, or perform other tasks after patches are applied.
- **pre-rebase**: This hook is run before a rebase operation is performed. It can be used to enforce policies, validate changes, or perform other checks before rebasing.
- **post-rewrite**: This hook is run after a commit is rewritten. It can be used to update references, send notifications, or perform other tasks after commits are rewritten.
- **prepare-commit-msg**: This hook is run before a commit message is created. It can be used to modify commit messages, add metadata, or perform other actions when commit messages are created.
- **commit-msg**: This hook is run after a commit message is created. It can be used to enforce policies, validate commit messages, or perform other checks after commit messages are created.
- **post-merge**: This hook is run after a merge operation is performed. It can be used to update references, send notifications, or perform other tasks after merges.
- **post-checkout**: This hook is run after a checkout operation is performed. It can be used to update references, send notifications, or perform other tasks after checkouts.
- **pre-push**: This hook is run before a push operation is performed. It can be used to enforce policies, validate changes, or perform other checks before pushing changes.
- **pre-auto-gc**: This hook is run before an automatic garbage collection operation is performed. It can be used to perform cleanup tasks, optimize the repository, or perform other actions before garbage collection.
- **pre-receive**: This hook is run before a receive operation is performed. It can be used to enforce policies, validate changes, or perform other checks before receiving changes.
- **update**: This hook is run when a reference is updated. It can be used to enforce policies, validate changes, or perform other checks when references are updated.
- **post-receive**: This hook is run after a receive operation is performed. It can be used to update references, send notifications, or perform other tasks after receiving changes.
- **post-update**: This hook is run after a reference is updated. It can be used to update references, send notifications, or perform other tasks after references are updated.

## Git LFS

Git LFS (Large File Storage) is an extension of Git that allows developers to manage large files in Git repositories. Git LFS replaces large files with text pointers in the Git repository, while storing the actual file content in a separate storage system. This allows developers to work with large files in Git repositories without affecting performance or consuming excessive disk space.

## GitHub

GitHub is a web-based platform that uses Git for source control. It is a place where developers can store their code and collaborate with others. GitHub is widely used in the software development community and is a valuable tool for managing and sharing code.

### Features of GitHub

1. **Repository**: A repository is a collection of files and folders that make up a project. It is where the code for a project is stored and managed.
2. **Branches**: Branches are used to work on different versions of a repository at the same time. They allow developers to work on new features or bug fixes without affecting the main codebase.
3. **Pull Requests**: Pull requests are used to propose changes to a repository. They allow developers to review and discuss code changes before merging them into the main codebase.
4. **Issues**: Issues are used to track bugs, feature requests, and other tasks related to a repository. They provide a way for developers to collaborate and keep track of work that needs to be done.
5. **Collaboration**: GitHub provides tools for collaboration, such as code reviews, project boards, and discussions. These tools help developers work together and communicate effectively.
6. **Integration**: GitHub integrates with other tools and services, such as continuous integration and deployment platforms, project management tools, and code editors. This makes it easy to automate workflows and streamline development processes.
7. **Documentation**: GitHub provides tools for documenting code, such as wikis, README files, and project pages. These tools help developers create and maintain documentation for their projects.

### GitHub Projects

GitHub Projects is a feature of GitHub that allows developers to manage and track work on their projects. It provides tools for creating and organizing tasks, tracking progress, and collaborating with others. GitHub Projects is a valuable tool for planning and managing software development projects.

### GitHub Actions

GitHub Actions is a feature of GitHub that allows developers to automate workflows for their projects. It provides tools for building, testing, and deploying code, as well as integrating with other tools and services. GitHub Actions is a powerful tool for streamlining development processes and improving productivity.

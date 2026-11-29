# RFC

A system which translates install recipes into reproducible setups, kinda like Nix but aiming to allow side effects so it can be also useful for regular distros.

Like Nix, no external dependencies. Dependencies must be pre-installed or defined as regular packages. This is meant for git projects with no external dependencies or used alongside another tool which installs them.

## Recipes file

```jsonc
[
  {
    "name": "package-name",
    "url": "git@github.com:username/repo.git",
    "branch": "main", // optional, conflicts with commit
    "commit": "srr6oq7", // optional, conflicts with branch
    "installSteps": [
      {
        "cmd": "just install",
      },
    ],
    "uninstallSteps": [
      {
        "cmd": "just uninstall",
      },
    ],
  },
]
```

## Lock file

Every install/update changes the lock file. Also inspired by Nix but also by lazy.nvim.

```jsonc
{
  "package-name": "srr6oq7",
}
```

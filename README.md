# Agent Skills

- [General coding standards](skills/general-coding-standards/SKILL.md) defines SOLID, Clean Architecture, and the one-type-per-file convention for C#/.NET and Java Spring Boot projects.
- [.NET](skills/dotnet/SKILL.md) applies all three shared standards independently in C#/.NET. [Draft .NET preferences](skills/dotnet/DRAFT-preferences.md) holds proposals for review.
- [Java Spring Boot](skills/java-spring-boot/SKILL.md) applies all three shared standards independently in Java Spring Boot projects.

## Back up with Git

Track the README and the `skills/` directory in this repository. Review changes with `git status` and `git diff`, stage the files you want to keep, and commit them. To back up off-device, configure a remote you control and push your commits there.

## Optional global Codex symlinks

On Linux, symlink individual skill directories into `~/.agents/skills` to make them available across projects. Keep the repository checked out at the target path. Run the commands from the repository root and use only names that are free in the destination.

```sh
mkdir -p ~/.agents/skills
ln -sT "$PWD/skills/general-coding-standards" ~/.agents/skills/general-coding-standards
ln -sT "$PWD/skills/dotnet" ~/.agents/skills/dotnet
ln -sT "$PWD/skills/java-spring-boot" ~/.agents/skills/java-spring-boot
```

Git stores the skill files in the repository. Recreate the local links as needed after cloning.

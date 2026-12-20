# dot-claude

Reusable Claude directives for my needs on different machines.

## Setup

Either clone directly in `~/.claude` if empty. Or make a symbolic link:

```bash
[ -e ~/.claude ] && mv ~/.claude ~/.claude.old
git clone git@github.com:tentacode/dot-claude.git ~/Workspace/dot-claude
ln -s ~/Workspace/dot-claude ~/.claude
claude
```
### Hooks doesn't run
Reinstall reinstall hooks:
```bash
# This command completely refresh .git/hooks directory
lefthook install -a

# Or if you have important files in .git/hooks directory
lefthook install -f
```

### How to upgrade
In most situations just reinstall hooks:
```
lefthook install -a
```

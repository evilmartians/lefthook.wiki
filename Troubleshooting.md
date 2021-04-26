### Hooks don't run
Reinstall reinstall hooks:
```bash
# This command completely refresh .git/hooks directory
lefthook install -a

# Or if you have important files in .git/hooks directory
lefthook install -f
```

If it does not help—make sure `core.hooksPath` is not overridden globally:

```bash
$ git config --global --get core.hooksPath

# clear global hooksPath
git config --global --unset core.hooksPath
```

### SKIP. NO FILES FOR INSPECTING
This means that after filtering the git files, nothing remains.
You can debug filtres by `-v` flag. Like this:
```
lefthook -v run pre-commit
```

This also happens often for fresh repositories. Just commit something.

Or you can add option `skip_empty: false` to igrore filter process.
```
pre-commit:
  commands:
    echo:
      skip_empty: false
      run: echo Yay
```

### How to upgrade
In most situations just reinstall hooks:
```
lefthook install -a
```

### RuboCop ignore my config
If using `all_files` with RuboCop, it will ignore RuboCop's `Exclude` configuration setting. To avoid this, pass `--force-exclusion`.
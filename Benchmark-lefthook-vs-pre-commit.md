Benchmark based on [discourse](https://github.com/discourse/discourse/blob/10b94e4530188931018e03755131cc67172d86c1/.travis.yml#L77-L83) project.
We take all commands from Travis CI.

## Lefthook

```yml
lints:
  parallel: true
  commands:
    rubocop:
      run: bundle exec rubocop --parallel
    prettier:
      run: yarn prettier --list-different app/assets/stylesheets/**/*.scss app/assets/javascripts/**/*.es6 test/javascripts/**/*.es6
    eslint-assets:
      run: yarn eslint --ext .es6 app/assets/javascripts
    eslint-test:
      run: yarn eslint --ext .es6 test/javascripts
    eslint-plugins-assets:
      run: yarn eslint --ext .es6 plugins/**/assets/javascripts
    eslint-plugins-test:
      run: yarn eslint --ext .es6 plugins/**/test/javascripts
    eslint-assets-tests:
      run: yarn eslint app/assets/javascripts test/javascripts
```

Run it:
```bash
lefthook run lints
```

## pre-commit

```yml
-   repo: local
    hooks:
    -   id: rubocop
        always_run: true
        name: rubocop
        files: git ls-files --cached
        entry: bundle exec rubocop --parallel
        language: system
    -   id: prettier
        always_run: true
        name: prettier
        files: git ls-files --cached
        entry: yarn prettier --list-different app/assets/stylesheets/**/*.scss app/assets/javascripts/**/*.es6 test/javascripts/**/*.es6
        language: system
    -   id: eslint-assets
        always_run: true
        name: eslint-assets
        files: git ls-files --cached
        entry: yarn eslint --ext .es6 app/assets/javascripts
        language: system
    -   id: eslint-test
        always_run: true
        name: eslint-test
        files: git ls-files --cached
        entry: yarn eslint --ext .es6 test/javascripts
        language: system
    -   id: eslint-plugins-assets
        always_run: true
        name: eslint-plugins-assets
        files: git ls-files --cached
        entry: yarn eslint --ext .es6 plugins/**/assets/javascripts
        language: system
    -   id: eslint-plugins-test
        always_run: true
        name: eslint-plugins-test
        files: git ls-files --cached
        entry: yarn eslint --ext .es6 plugins/**/test/javascripts
        language: system
    -   id:  eslint-assets-tests
        always_run: true
        name:  eslint-assets-tests
        files: git ls-files --cached
        entry: yarn eslint app/assets/javascripts test/javascripts
        language: system
```

Run it
```bash
pre-commit run
```

## Result
Lefthook ~300% faster than pre-commit. [discussion](https://github.com/Arkweid/lefthook/issues/25#issuecomment-510499955)

### More info
Have a qustions? Check the [wiki](https://github.com/Arkweid/lefthook/wiki).

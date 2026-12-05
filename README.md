# @bhsd/code-standard

[![npm version](https://badge.fury.io/js/@bhsd%2Fcode-standard.svg)](https://www.npmjs.com/package/@bhsd/code-standard)

## Command line interface for markdownlint

This package provides a command line interface for [markdownlint](https://www.npmjs.com/package/markdownlint).

```sh
npx myMarkdownlint [path]
```

The optional `path` argument specifies the directory to lint. If not provided,
the current working directory will be used.

If you want to use a specific configuration file, you can create a
`.markdownlint.json` file in the directory you are linting (`path` argument or
current working directory).

If you want to exclude certain files, you can create a `.markdownlintignore`
file in the same directory with the glob patterns to ignore one per line.

## Command line interface for Oxlint

This package provides a command line interface for [Oxlint](https://oxc.rs/docs/guide/usage/linter).

```sh
npx oxlint-migrate [path] [cwd] [subdir]
```

The optional `path` argument specifies the path to the ESLint configuration file.
If not provided, `eslint.config.js` in the working directory will be used.

The optional `cwd` argument specifies the path to the working directory. If not
provided, the current working directory will be used.

The optional `subdir` argument is necessary when the output Oxlint configuration
file is not the root configuration. It prevents configuration items that are not
applicable to the subdirectory from being included in the output configuration file.

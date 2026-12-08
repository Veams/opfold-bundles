# Opfold bundles

This repository holds bundles for Opfold vaults. Each bundle is one folder with a `bundle.json` and a `files/` folder.

| Folder | Bundle | Version | Content |
| --- | --- | --- | --- |
| [`insights-team/`](insights-team/README.md) | Insights team | 1.0.0 | 5 personas, 4 skills, and the team `Insights` with 5 members |

## Install a bundle

Add `//<bundle folder>` to the git address, and add the tag of the bundle after `#`:

```sh
opfold bundle add 'git@github.com:Veams/opfold-bundles.git//<bundle folder>#<bundle folder>/v<version>' --dry-run yes
opfold bundle add 'git@github.com:Veams/opfold-bundles.git//<bundle folder>#<bundle folder>/v<version>'
```

Warning: `--dry-run` needs the value `yes`. Without the value, the command installs.

The form `//<folder>` needs an Opfold version with the pull request Veams/opfold#119. For an older version, clone the repository and use the folder of the bundle as the source: `opfold bundle add opfold-bundles/<bundle folder>`.

## Add a bundle

1. Make a new folder with the id of the bundle as its name.
2. Put the `bundle.json` and the `files/` folder of the bundle into the folder.
3. Add a `README.md` to the folder.
4. Run `opfold bundle check <bundle folder>`.
5. Add a row to the table in this file.
6. Make an annotated tag `<bundle folder>/v<version>`, for example `insights-team/v1.0.0`, and push it.

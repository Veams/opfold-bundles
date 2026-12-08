# Opfold bundles

This repository holds bundles for Opfold vaults. Each bundle is one folder with a `bundle.json` and a `files/` folder.

| Folder | Bundle | Version | Content |
| --- | --- | --- | --- |
| [`insights-team/`](insights-team/README.md) | Insights team | 1.0.0 | 5 personas, 4 skills, and the team `Insights` with 5 members |

## Install a bundle

Clone the repository. Then use the folder of the bundle as the source:

```sh
git clone git@github.com:Veams/opfold-bundles.git
opfold bundle add opfold-bundles/<bundle folder> --dry-run yes
opfold bundle add opfold-bundles/<bundle folder>
```

Warning: `--dry-run` needs the value `yes`. Without the value, the command installs.

A git address as the source does not work. Opfold uses the root of a git repository as the bundle folder, and the root of this repository holds no `bundle.json`.

## Add a bundle

1. Make a new folder with the id of the bundle as its name.
2. Put the `bundle.json` and the `files/` folder of the bundle into the folder.
3. Add a `README.md` to the folder.
4. Run `opfold bundle check <bundle folder>`.
5. Add a row to the table in this file.

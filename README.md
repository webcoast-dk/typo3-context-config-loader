# TYPO3 context configuration loader

Loads PHP configuration files depending on the [application context](https://docs.typo3.org/permalink/t3coreapi:application-context) (`TYPO3_CONTEXT`) of TYPO3 CMS, e.g. different settings for `Development`, `Production` and `Production/Staging`.

The loader can include:

- a versioned configuration file per context, with the root context (e.g. `Production`) as base for its sub contexts (e.g. `Production/Staging`)
- local, unversioned configuration files per context for server specific settings and credentials
- a default configuration file for all contexts
- database credentials from `.my.cnf` files

The configuration files are plain PHP files, which are `require`d by the loader. There is no own configuration format: inside the files, you change `$GLOBALS['TYPO3_CONF_VARS']` as in any other TYPO3 configuration file.

Supports TYPO3 CMS 12.4, 13.4 and 14.

## Installation

```bash
composer require webcoast/typo3-context-config-loader
```

## Usage

Create the loader in `config/system/additional.php` and call `load()`:

```php
<?php

(new \WEBcoast\Typo3ConfigLoader\Loader())->load();
```

With the default settings, this includes `config/Production.php` in the `Production` context, and `config/Production.php` followed by `config/Production.Staging.php` in the `Production/Staging` context. Files that don't exist are skipped.

All settings are changed with setters on the loader, which can be chained:

```php
<?php

(new \WEBcoast\Typo3ConfigLoader\Loader())
    ->setUseFolderPerContext(true)
    ->setConfigFileSuffix('Config')
    ->setIncludeLocalConfigurationFiles(true)
    ->load();
```

A context configuration file changes `$GLOBALS['TYPO3_CONF_VARS']`, e.g. `config/Production/Config.php`:

```php
<?php

$GLOBALS['TYPO3_CONF_VARS'] = array_replace_recursive($GLOBALS['TYPO3_CONF_VARS'], [
    'SYS' => [
        'reverseProxyIP' => '10.0.0.8',
        'reverseProxySSL' => '*',
    ],
]);
```

The configuration folder is TYPO3's configuration path: `config/` in Composer based installations, `typo3conf/` in legacy installations. In the following examples, it is written as `config/`.

## Settings

| Setter | Type | Default | Description |
|---|---|---|---|
| `setInheritFromParentContext(bool)` | `bool` | `true` | In a sub context (e.g. `Production/Staging`), include the files of the root context (`Production`) first, then the files of the sub context. If disabled, only the sub context files are included. Without a sub context, the root context files are always included. |
| `setIncludeLocalConfigurationFiles(bool)` | `bool` | `false` | Also include the local configuration files (see below), e.g. for credentials that are not part of the repository. **Disabled by default**: local files are ignored until this is enabled. |
| `setIncludeDefaultConfiguration(bool)` | `bool` | `false` | Include `config/ConfigDefault.php` before all other files, in every context. The file name is fixed and does not depend on the other settings. |
| `setIncludeMyCnf(bool)` | `bool` | `false` | Read the database connection from `.my.cnf` files (see below). |
| `setUseFolderPerContext(bool)` | `bool` | `false` | Use a folder per context (`config/Production/Staging/…`) instead of putting all files directly into `config/`. Requires a config file suffix. |
| `setConfigFileSuffix(string)` | `string` | `''` | Appended to the file names, e.g. `Config` for `ProductionConfig.php`. With a folder per context, it is the whole file name, e.g. `Config` for `Production/Config.php`. |
| `setSubContextSeparator(string)` | `string` | `'.'` | Separates root and sub context in file names without a folder per context: `.`, `-`, `_` or `''` (e.g. `Production.Staging.php`, `Production_Staging.php`, `ProductionStaging.php`). |

The settings are validated in `load()`: an invalid separator, or a folder per context without a config file suffix, throws an `\InvalidArgumentException`.

Only two context levels are supported. In a context like `Production/Staging/Hotfix`, the third level is ignored, so the files of `Production/Staging` are loaded.

## File names

The file names depend on `setUseFolderPerContext()`, `setConfigFileSuffix()` and `setSubContextSeparator()`.

### All files in `config/` (default)

| Context | Context configuration | Local configuration | `.my.cnf` |
|---|---|---|---|
| `Production` | `config/Production.php` | `config/Production.Local.php` | `config/Production.my.cnf` |
| `Production/Staging` | `config/Production.Staging.php` | `config/Production.Staging.Local.php` | `config/Production.Staging.my.cnf` |

The separator also precedes `Local`; with `setSubContextSeparator('_')`, the files are `config/Production_Staging.php` and `config/Production_Staging_Local.php`.

With `setConfigFileSuffix('Config')`:

| Context | Context configuration | Local configuration | `.my.cnf` |
|---|---|---|---|
| `Production` | `config/ProductionConfig.php` | `config/Production.LocalConfig.php` | `config/Production.my.cnf` |
| `Production/Staging` | `config/Production.StagingConfig.php` | `config/Production.Staging.LocalConfig.php` | `config/Production.Staging.my.cnf` |

### Folder per context

With `setUseFolderPerContext(true)` and `setConfigFileSuffix('Config')`:

| Context | Context configuration | Local configuration | `.my.cnf` |
|---|---|---|---|
| `Production` | `config/Production/Config.php` | `config/Production/LocalConfig.php` | `config/Production/.my.cnf` |
| `Production/Staging` | `config/Production/Staging/Config.php` | `config/Production/Staging/LocalConfig.php` | `config/Production/Staging/.my.cnf` |

## Loading order

Later files override earlier ones:

1. `config/ConfigDefault.php`, if `setIncludeDefaultConfiguration(true)`
2. `.my.cnf` files, if `setIncludeMyCnf(true)`: root context, then sub context
3. Context configuration files: root context, then sub context
4. Local configuration files, if `setIncludeLocalConfigurationFiles(true)`: root context, then sub context

The root context files are skipped in a sub context if `setInheritFromParentContext(false)`.

As the PHP files are loaded after the `.my.cnf` files, they can still change the database connection, e.g. to add settings that `.my.cnf` can't provide.

## Versioned and local configuration

A typical setup keeps the context configuration in the repository and the local configuration only on the servers:

```
config/
├── system/
│   ├── additional.php          ← creates the loader
│   └── settings.php
├── Development/
│   └── Config.php              ← versioned, e.g. DDEV database and mail settings
└── Production/
    ├── Config.php              ← versioned, shared by production and staging
    ├── LocalConfig.php         ← server only: database, credentials
    └── Staging/
        ├── Config.php          ← versioned, staging specific
        └── LocalConfig.php     ← server only
```

```php
<?php

// config/system/additional.php
(new \WEBcoast\Typo3ConfigLoader\Loader())
    ->setUseFolderPerContext(true)
    ->setConfigFileSuffix('Config')
    ->setIncludeLocalConfigurationFiles(true)
    ->load();
```

Exclude the local files from the repository, e.g. with `config/**/LocalConfig.php` in `.gitignore`, and keep them as shared files in your deployment.

## Database credentials from `.my.cnf`

With `setIncludeMyCnf(true)`, the loader reads `.my.cnf` files of the MySQL/MariaDB command line client, so the same file can be used by TYPO3 and by `mysql`/`mysqldump`:

```ini
[client]
host = localhost
user = typo3
password = secret

[mysql]
database = typo3
```

- The values are read from the `[client]` and `[mysql]` sections.
- `host`, `user`, `password` and `database` are applied to `$GLOBALS['TYPO3_CONF_VARS']['DB']['Connections']['Default']` (`database` becomes `dbname`). Missing values keep the current configuration.
- Other options such as `port` or `socket` are not supported; set them in a PHP configuration file.
- The file is parsed with PHP's `parse_ini_file()`, which is stricter than the MySQL client. Use `;` for comments: comments starting with `#` only work as long as they contain no characters with a special meaning in INI files, such as parentheses. Otherwise PHP can't parse the file: a warning is logged and the file is ignored.

## Default configuration

With `setIncludeDefaultConfiguration(true)`, `config/ConfigDefault.php` is included first, in every context. It is meant for settings that apply everywhere but should not be written to `config/system/settings.php`, e.g. settings that TYPO3 would remove when it rewrites that file.

## License

GPL-3.0-or-later, see the [license file](LICENSE).

## Contribution

Open an issue or fork the repository and create a pull request.

# magento-surfaces

Ready-made data for [code-surface](https://github.com/speedupmate/code-surface): an index of the public surface of each
release of Magento, Mage-OS, Hyvä Theme and Magewire. The tool compares releases with it and checks extensions against
the changes.

## What is in it

One branch per release:

| Branch | Release of |
|---|---|
| `surface/magento-<version>` | Magento Open Source |
| `surface/mage-os-<version>` | Mage-OS |
| `surface/hyva-theme-module-<version>` | `hyva-themes/magento2-theme-module` |
| `surface/hyva-default-theme-<version>` | `hyva-themes/magento2-default-theme` |
| `surface/hyva-compat-module-fallback-<version>` | `hyva-themes/magento2-compat-module-fallback` |
| `surface/hyva-base-layout-reset-<version>` | `hyva-themes/magento2-base-layout-reset` |
| `surface/hyva-email-module-<version>` | `hyva-themes/magento2-email-module` |
| `surface/hyva-order-cancellation-webapi-<version>` | `hyva-themes/magento2-order-cancellation-webapi` |
| `surface/hyva-mollie-theme-bundle-<version>` | `hyva-themes/magento2-mollie-theme-bundle` |
| `surface/magewire-<version>` | `magewirephp/magewire` |

Each branch has a `manifest.json` and one `surface.json` per package. The Magento and Mage-OS branches also have a
`diff.json` per package with the changes since an earlier release.

The files are an index, not a copy of the packages: names and signatures of classes and methods, layout handles, template
names, events, configuration paths and short default values, each with its file and line. They hold no method bodies, no
template contents and no scripts.

## Use

```sh
git clone --bare https://github.com/speedupmate/magento-surfaces.git
```

The setup of code-surface says where the clone goes. The branches are generated; do not edit them.

## Licences

The indexed packages belong to their authors and keep their own licences. The manifest of each branch names them as the
package itself declares them (`packages.<name>.licence`). This repository gives no rights to the packages.

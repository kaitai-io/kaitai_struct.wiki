The [Kaitai Struct: runtime for PHP](https://github.com/kaitai-io/kaitai_struct_php_runtime) can be used in two different ways:

1) Usage as part of Kaitai Struct

2) Independently as Composer's library

The both approaches are described below in order.

## 1. Usage as part of Kaitai Struct

@TODO

## 2. Independent usage as Composer's library

```sh
cat <<'OUT' > composer.json
{
    "minimum-stability": "dev",
    "require": {
        "kaitai-io/kaitai_struct_php_runtime": "dev-master"
    },
    "repositories": [
        {
            "type": "vcs",
            "url":  "git@github.com:kaitai-io/kaitai_struct_php_runtime.git"
        }
    ]
}
OUT
composer install --prefer-source --no-dev
```
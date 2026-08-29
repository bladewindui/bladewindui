# BladewindUI has moved

This package has moved to **[`bladewindui/ui`](https://github.com/bladewindui/ui)**.

If your `composer.json` still requires `bladewindui/bladewindui`, this package
forwards to the real one automatically — running `composer update` pulls in
`bladewindui/ui` with no other changes needed. The PHP namespace, the
`x-bladewind::` Blade tags, `config/bladewind.php`, and published assets are
all unchanged by the move.

When convenient, update your own `composer.json`:

```diff
-        "bladewindui/bladewindui": "^4.4"
+        "bladewindui/ui": "^4.4"
```

## Why the name changed

`bladewindui/bladewindui` briefly existed because the project moved from the
`mkocansey` GitHub org to the `bladewindui` org, and the package name moved
with it. That left the package name doubled up with the org name, so it moved
again, this time to the shorter `bladewindui/ui`.

## License

MIT — see the [LICENSE](https://github.com/bladewindui/ui/blob/main/LICENSE) file.

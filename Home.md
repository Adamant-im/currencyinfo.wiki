
[Installation](./Installation)

[API Documentation](./API-specification)

[Saved rates format](./Saved-rates-format)

Configuration

- [Notifications](./Notifications)
- [Dealing with Rate Differences from Multiple Sources](./Dealing-with-Rate-Differences-from-Multiple-Sources)

[Contributing](https://github.com/Adamant-im/currencyinfo/blob/master/.github/CONTRIBUTING.md)

<h2>Migration from v3.x.x</h2>

If you want to update the info service from the previous version, you must [install it from scratch](../Installation).

You can use the migration script to help migrate the configuration file from v3. Place your old config file in the root of the app and run the following command from the root directory of the app:

```
pnpm run migrate ./config.json
```

This command will create the `config.jsonc` file in the same directory with the migrated properties.

> [!WARNING]
> Note any warnings when using the script to ensure everything works correctly.
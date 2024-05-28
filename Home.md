
[Installation](./Installation)

[API Documentation](./API-specification)

Configuration

- [Notifications](./Notifications)
- [Dealing with Rate Differences from Multiple Sources](./Dealing-with-Rate-Differences-from-Multiple-Sources)

<h1></h1>

[Contributing](https://github.com/Adamant-im/currencyinfo/blob/master/.github/CONTRIBUTING.md)

<h3>Migration from v3</h3>

If you want to update the info service from a previous version, you must install it from scratch. You can use the migration script to help migrate the configuration from v3. Place your old config file in the root of the app and run the following command from the root directory of the app:

```
pnpm run migrate ./config.json
```

This command will create the `config.jsonc` file in the same directory with the migrated properties.

> [!WARNING]
> Note any warnings when using the script to ensure everything works correctly.
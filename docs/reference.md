# MetroVPS B2B integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: infrastructure provider
- Slug: `metrovps`
- Class: `Modules\Providers\Metrovps\MetrovpsProvider`
- Installed path: `modules/providers/metrovps/MetrovpsProvider.php`

## Settings

- `api_key` (password), required — API Key
- `api_secret` (password), required — API Secret
- `api_url` (text) — API address. Leave empty to use https://dash.metrovps.com.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.

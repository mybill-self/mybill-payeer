# Payeer for MyBill

Payeer wallet, card and crypto payments. Every callback is checked against the SHA-256 signature built from your merchant secret key.

This is the official Payeer payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Payeer website: https://payeer.com
- Payeer API documentation: https://payeer.com/en/for-business/

## What it does

- Signed webhook notifications

## Supported currencies

USD, EUR and RUB

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Payeer** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Payeer credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID (m_shop) | text | Yes |
| Secret Key | password | Yes |

- **Merchant ID (m_shop)** — The shop number from Payeer > Merchant.
- **Secret Key** — The secret key set on your Payeer merchant page. It signs and verifies every payment.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-payeer/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.

# Payeer integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `payeer`
- Class: `Modules\PaymentGateways\Payeer\PayeerGateway`
- Installed path: `modules/payment-gateways/payeer/PayeerGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `merchant_id` (text), required — Merchant ID (m_shop). The shop number from Payeer > Merchant.
- `secret_key` (password), required — Secret Key. The secret key set on your Payeer merchant page. It signs and verifies every payment.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.

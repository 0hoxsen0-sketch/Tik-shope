# TIK SHOP — Professional Store Architecture

**Status:** Architecture baseline approved by the owner on 2026-12-21  
**Target:** Professional WooCommerce store with a balanced cost / quality / security profile  
**Domain:** tikshoop.ir  
**Current production:** Static GitHub Pages site in this repository; do not replace it until the WordPress store passes acceptance tests.

## 1. Architecture decisions

1. Use self-hosted WordPress + WooCommerce as the commerce engine.
2. Preserve the existing TIK SHOP visual identity (Persian RTL, black / neon green) by porting the design into a lightweight custom theme. Do not buy a paid theme unless a demonstrated requirement justifies it.
3. Build and validate on a staging hostname first. Keep the current GitHub Pages storefront available until launch approval.
4. Keep production credentials, payment keys, database dumps, customer exports, and backups out of GitHub. Production application code should live in a private repository or another access-controlled deployment location.
5. Use WooCommerce's native product, variation, stock, order, customer, coupon, and reporting models wherever practical. Avoid custom code for functions already handled reliably by WooCommerce.
6. Treat the owner as the only full administrator at launch. Add restricted staff roles only when needed.

## 2. Logical system

- Storefront: responsive Persian RTL theme, product catalog, search/filter, product detail, cart, checkout, customer account.
- Commerce: WooCommerce products and variations (size / color), stock per variation, order lifecycle, coupons, refunds and shipping methods.
- Payment: Zarinpal gateway registered to the owner; server-side payment verification and idempotent callback handling. Never store card numbers or CVV.
- Administration: WordPress admin with least-privilege roles and two-factor authentication for privileged accounts.
- Customer operations: customer order history, support notes and consent-aware CRM features. Marketing consent must be separate from transactional order communications.
- Analytics: WooCommerce reports and exports; Google Search Console and Google Analytics 4 after consent/privacy configuration and account ownership verification.
- Operations: off-site backups, restore tests, security/activity logs, uptime checks and documented incident recovery.

## 3. Hosting acceptance requirements

Do not buy or migrate to a hosting plan until the provider confirms, in writing:

- Supported PHP version compatible with current WordPress and WooCommerce (target PHP 8.3+; prefer a currently supported version tested with the chosen plugins).
- MySQL 8.0+ or MariaDB 10.6+.
- HTTPS / free SSL, Apache or Nginx (LiteSpeed acceptable), and PHP memory limit at least 256 MB (512 MB preferred for WooCommerce).
- NVMe storage, adequate inode/file limits, disclosed CPU / RAM / concurrent process limits, and ability to increase resources without rebuilding the store.
- Daily database backup and full-site backup; ability to restore; off-site copy must be arranged independently if the host does not provide it.
- Malware isolation/scanning, firewall details, support response expectations, and clear renewal price.
- A staging subdomain or a safe staging installation.

Initial capacity target: 10–15 GB storage is likely adequate for the current catalog and a modest number of additional models if product images are optimized. Reassess after measuring the real media library and backups.

## 4. Security baseline

- Enforce HTTPS and secure cookies.
- Unique administrator accounts; no shared admin login.
- Two-factor authentication for owner and staff with privileged access.
- Least privilege: separate store manager, inventory manager, support, and content editor capabilities; no unnecessary access to settings, exports or customer personal data.
- Strong passwords, login rate limiting, protected admin access, and activity logging.
- Keep WordPress core, WooCommerce, theme and plugins supported and patched; remove unused plugins/themes.
- Use maintained, minimal plugins only; test updates on staging before production.
- Use prepared queries, capability checks, nonces, validation and sanitization in all custom code.
- Payment secrets stored outside source control; never expose keys in frontend JavaScript.
- Passwords are stored using WordPress password hashing. HTTPS protects data in transit. Restrict database and backup access; encrypt off-site backups. Do not claim all customer fields are automatically encrypted at rest.
- Do not store payment-card details. Use the gateway's hosted/tokenized payment flow.
- Run periodic vulnerability/malware scans and review admin/activity logs.

## 5. Backup and recovery policy

- Database backup at least daily; more frequently if order volume justifies it.
- Full files + database backup at least weekly and before every major update.
- Keep copies off the production hosting account, with restricted access and encryption.
- Retain multiple restore points (initial target: 7 daily + 4 weekly).
- Test restoration to staging at least monthly and after major infrastructure changes.
- Incident sequence: isolate the affected site, preserve logs/evidence, rotate credentials, restore a known-clean backup, patch the cause, verify orders/payments, then reopen.

## 6. Roles and access matrix

- Owner: full administration, billing, security, exports and recovery.
- Store manager: orders, refunds (if authorized), customers and coupons; no server or security settings.
- Inventory manager: products, variations and stock only.
- Support: order lookup and customer support fields; no payment credentials, bulk exports or site settings.
- Content editor: pages, blog and media; no orders, customers or plugins.

Review permissions quarterly and immediately remove access when a staff member leaves.

## 7. Delivery phases and release gates

### Phase 0 — Discovery and protection
- Confirm domain registrar/DNS ownership and current GitHub Pages deployment.
- Confirm whether hosting has already been purchased; collect plan specifications, not passwords.
- Freeze risky changes to the current live site and preserve a clean backup/export.

### Phase 1 — Hosting and staging
- Compare hosting plans against Section 3.
- Create staging installation; enable SSL; install WordPress and WooCommerce.
- Set locale, timezone, currency, permalink structure and email delivery.

### Phase 2 — Storefront and catalog
- Port the current design into a lightweight theme.
- Rebuild products as WooCommerce products with variations and verified stock.
- Verify every image/model/size/price against the owner's catalog before publishing.

### Phase 3 — Checkout and operations
- Configure shipping, returns, transactional email and Zarinpal.
- Test successful, failed, cancelled, duplicate and delayed payment callbacks.
- Test order status, stock deduction/restoration, refunds and customer account.

### Phase 4 — Security, analytics and CRM
- Apply the security baseline and role matrix.
- Configure backups and complete a restore drill.
- Connect Search Console and Analytics; add CRM features only where they solve a real workflow.

### Phase 5 — Launch
- Run mobile, performance, accessibility, SEO, checkout and recovery acceptance tests.
- Switch DNS only after owner approval.
- Keep the old site/export and a rollback plan until the new store is stable.

## 8. Launch acceptance checklist

- [ ] Owner owns domain, hosting, payment gateway and analytics accounts.
- [ ] Staging and production are separated.
- [ ] HTTPS works on all pages; no mixed content.
- [ ] Products, colors, sizes, prices and stock match the approved catalog.
- [ ] Payment callbacks are verified server-side and duplicate callbacks cannot create duplicate orders.
- [ ] Staff accounts cannot exceed their role permissions.
- [ ] Customer data is not exposed in public files, logs or source control.
- [ ] Off-site backup exists and a restore test succeeds.
- [ ] Search Console verifies the correct domain; sitemap is submitted.
- [ ] Analytics respects applicable consent and privacy requirements.
- [ ] Privacy, terms, shipping and returns pages are published.
- [ ] Owner approves DNS cutover and rollback plan.

## 9. Open decisions (must be verified, not assumed)

- Hosting provider and exact plan / renewal price.
- Whether the previously discussed ParsVDS Standard 1 plan is already purchased.
- Whether the current domain is still routed to GitHub Pages and who controls DNS.
- Final Zarinpal onboarding and callback credentials.
- Shipping provider/rates and customer-support channel.
- Legal business details and the privacy/returns wording applicable to the store.

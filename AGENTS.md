# MageSuite_PersistentLogin

## Overview

- Module: `MageSuite_PersistentLogin`
- Namespace: `MageSuite\PersistentLogin`
- Package: `creativestyle/magesuite-persistent-login`
- GitLab repo: `magesuite/persistent-login`
- Project: reusable MageSuite module (optional)
- Depends on:
  - `Magento_Persistent`: persistent session model, cookie, config and "Remember Me"; all behaviour is built on it
  - `Magento_Customer`: customer session, account management, customer registry (not declared in `module.xml` sequence)
- Admin config: none of its own; uses core `persistent/options/*` (Customer Configuration > Persistent Shopping Cart: enabled, lifetime)

## Summary

Turns Magento's "Persistent Shopping Cart" into a real long-lived login: a customer who ticked "Remember Me" is fully logged in again on the next storefront request once the PHP session has expired, instead of Magento's emulated "persistent guest". The persistent cookie holds a key derived from the crypt key, customer ID and password hash, and the database stores only its SHA-256 hash, so a password change invalidates all remembered logins. It disables the core persistent predispatch observers, logs out customers whose cookie no longer matches the database, migrates old 50-character keys, and adds a JS check for fully cached pages.

## Features

### 1. Automatic login from the persistent cookie

- Entry: `Observer/LogInCustomer.php`, `controller_action_predispatch`, `etc/frontend/events.xml`
- Config: core `persistent/options/enabled`
- Logic:
  - skips AJAX requests, disabled persistence, and customers already logged in
  - loads the persistent session by cookie, `loginById()`, registers `CUSTOMER_LOGGED_IN_FROM_PERSISTENT` in the registry, sets `FLAG_NO_DISPATCH` and redirects to the same URL
  - session flag `redirect_for_persistent` skips the observer once on the request after that redirect (LP-2855, infinite redirect loop)
- Gotchas:
  - the same predispatch event disables core observers `persistent_synchronize`, `persistent_quote`, `persistent_customer` (customer emulation) and `persistent` (no such observer on this event in Magento 2.4.9; leftover); core `persistent_session` (`RenewCookieObserver`) still runs
  - use the injected request/response, not `$observer->getControllerAction()->getRequest()`: controllers that only implement `ActionInterface` (e.g. Dynamic Yield's `synccart`) have no `getRequest()` (KRG-2623, KRG-2898, KRG-3531)
  - a remembered customer is fully logged in (account, checkout) without entering a password
  - `creativestyle/magesuite-customer-mfa` wraps `execute()` with an around plugin (`DisablePersistentLoginForMfaUser`) to skip this login for MFA users

### 2. Hashed persistent key

- Why: the plain key in `persistent_session.key` would let anyone with DB read access take over sessions
- Entry: plugins on `Magento\Persistent\Model\Session` in `etc/di.xml` (global): `GenerateHashedKeyForDatabase` (around `setData`, sortOrder 10), `GenerateKeyForCookie` (around `setPersistentCookie`, 20), `LoadSessionUsingHashedKeyFromCookie` (around `loadByCookieKey`, 20)
- DB: `persistent_session.key` widened to varchar(64) in `etc/db_schema.xml` (core: 50)
- Logic:
  - cookie `persistent_shopping_cart` = `sha256(crypt key . customer ID . password hash)` (`Model/GenerateHashBasedOnCustomerData.php`); DB `key` = `sha256(cookie value)`
  - the DB key is regenerated only for new sessions or when `force_key_regeneration` is set; the incoming `setData('key', ...)` value is ignored
  - the cookie is HttpOnly, SameSite Lax, secure on HTTPS; the core `setPersistentCookie()` is never called
- Gotchas:
  - the key is deterministic: the same customer always gets the same cookie until the password or the crypt key changes; rotating the crypt key logs out all remembered customers
  - old 50-character keys are migrated on the first request (`migrateOldKeyToHashedKey`, also writes `$_COOKIE` so later plugins see the new value) and on login (`Plugin/Persistent/Observer/SynchronizePersistentOnLoginObserver/MigrateOldKeyOnLogin.php`, after `execute`, sortOrder 10)

### 3. Token reset after password change (MGS-4636, IPET-1517, KRG-3617)

- Why: after "forgot password" the old token stayed valid or did not match, so the customer could not log in
- Entry: `Plugin/Customer/Api/AccountManagementInterface/ResetTokenAfterPasswordChange.php`, `afterChangePassword` / `afterResetPassword` on `Magento\Customer\Api\AccountManagementInterface`, `etc/frontend/di.xml`, sortOrder 10
- Logic:
  - regenerates the DB key from the new password hash; `changePassword` also rewrites the cookie (the customer is logged in), `resetPassword` does not
  - errors are only logged
- Gotchas:
  - frontend only: a password changed in the admin or through REST leaves the DB key stale; the next request logs that customer out (feature 4)
  - since the APSB26-153 security patch (KRG-3617) `resetPassword` needs an email, so the plugin no longer resolves the customer from the reset token

### 4. Logout on mismatching token (IPET-1582)

- Why: earlier bugs stored wrong keys; a logged-in customer with a cookie that no longer finds a DB session must not stay logged in
- Entry: `Observer/LogOutCustomerWhenTokenDoesNotMatch.php`, `controller_action_predispatch`, `etc/frontend/events.xml`
- Logic:
  - runs for logged-in customers with a persistent cookie whose key loads no persistent session
  - if the customer's DB row matches the key expected from current data, only the cookie is removed; otherwise the DB row is deleted
  - then logs out; non-AJAX requests are redirected to the same URL

### 5. Login on fully cached pages

- Entry: `view/frontend/layout/default.xml` + `templates/initialize.phtml` (x-magento-init) and `view/frontend/requirejs-config.js` (`deps`), both load `web/js/persistent-login.js`; controller `Controller/Persistent/Login.php` (POST `persistent_login/persistent/login`, `etc/frontend/routes.xml`)
- Logic:
  - cookie `persistent_login_used` (not HttpOnly) is set/renewed/removed together with the persistent cookie (`Plugin/Persistent/Model/Session/SetFrontendCookie.php`, `etc/frontend/di.xml`, sortOrder 10)
  - JS: with that cookie and no customer in `customer-data`, reloads the `customer` section; if still anonymous, POSTs to the controller and reloads the page when it answers `refresh_page: true`
  - the controller only reports whether `LogInCustomer` logged the customer in during the same request (registry flag)
- Gotchas:
  - likely broken: `LogInCustomer` returns early for AJAX requests (since KRG-2898) and the JS call is an AJAX POST, so the controller always answers `false` and no login happens on cached pages; unverified in a browser

## Tests

- `Test/Integration/Observer/LogInCustomerTest.php`: login from cookie, redirect, no cookie, feature disabled, migration of old keys on request and on login
- `Test/Integration/Observer/LogOutCustomerWhenTokenDoesNotMatchTest.php`: DB key kept or removed depending on whether it matches
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-persistent-login/Test/` (run as in `mgs-cli`)
- Not covered: password change/reset plugin, the JS flow and controller, the frontend cookie plugin

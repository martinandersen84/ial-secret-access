# WP Secret Access

A lightweight, secure utility plugin that introduces a "Secret Question" mechanism to WordPress. It allows users to unlock specific privileges (User Roles) by answering a question correctly during registration or via their profile.

| | |
|---|---|
| **Slug** | `ial_secret_access` |
| **Version** | 1.3.1 |
| **Author** | [Martin Andersen](https://martinandersen.es) |
| **Requires WP** | 5.8+ |
| **Requires PHP** | 7.4+ |

## Features

* **Custom Secret Question:** Define any question (e.g., "What is the team passcode?").
* **Flexible Answers:** Support for **multiple correct answers** (comma-separated) to accommodate variations.
* **Case Sensitivity Control:** Toggle between strict (exact match) and case-insensitive matching.
* **Role Automation:**
    * **Grants Access:** Automatically adds a specific User Role when the correct answer is given.
    * **Revokes Access:** Automatically removes the role if the answer is later changed to an incorrect one or deleted.
* **Seamless Integration:**
    * **Registration Forms:** Compatible with standard WordPress Registration and WooCommerce Registration.
    * **User Profile:** Editable via the WP Admin Profile and WooCommerce "My Account" details.

## Installation

1.  Download `ial_secret_access-vX.Y.Z.zip` from the [Releases](https://github.com/martinandersen84/ial-secret-access/releases) page.
2.  In WordPress go to **Plugins > Add New > Upload Plugin** and upload the ZIP (it replaces an older copy of the plugin).
3.  Activate the plugin via the **Plugins** menu in WordPress.

## Updates

The plugin checks this repository's releases with [plugin-update-checker](https://github.com/YahnisElsts/plugin-update-checker) (bundled in `vendor/`). New versions show up in **Dashboard > Updates** and install by themselves when automatic updates are enabled for the plugin. The checker runs on every request, WordPress cron included, so nobody needs to open the dashboard.

To publish a version: bump `Version` in the plugin header and the changelog, commit to `main`, then `git tag -a vX.Y.Z -m vX.Y.Z && git push origin vX.Y.Z`. The `Release Plugin ZIP` workflow builds `ial_secret_access-vX.Y.Z.zip` and attaches it to the GitHub Release.

## Configuration

1.  Go to **Settings > Secret Access**.
2.  **Secret Question:** Enter the question visible to the user.
3.  **Correct Answers:** Enter valid answers separated by commas (e.g., `Code123, UnlockMe, secret`).
4.  **Case Sensitive:** Check this box if "Code" and "code" should be treated as different answers.
5.  **Target Role:** Select the User Role to assign upon success.
    * *Security Note:* Roles with back-office capabilities (`edit_posts`, `manage_options`, `manage_woocommerce`, `edit_shop_orders`, user management, plugin or theme management, `unfiltered_html`) are not listed and are never granted, so whoever learns the answer only gets front-end access. Administrator is always excluded.

## Usage

1.  **Restrict Content:** Use a third-party Content Restriction plugin (like *Block Visibility* or *Restrict Content*) to hide blocks/pages from everyone *except* the **Target Role** you selected.
2.  **User Flow:**
    * **New Users:** Can answer the question while registering to get immediate access.
    * **Existing Users:** Can visit their Profile (or WooCommerce Account Details), enter the answer, and unlock the new role instantly.

## Technical Details

* **Prefix:** `ial_sa_` used for settings and functions.
* **Security:**
    * Uses `sanitize_text_field` for all inputs.
    * Performs `current_user_can('edit_user')` checks for profile updates.
    * Limits guessing: after 10 wrong answers in an hour, a correct answer does not grant the role until the hour has passed.
    * Implements Singleton pattern for resource efficiency.
* **Compatibility:** Hooks into standard WordPress actions (`user_register`, `personal_options_update`) and WooCommerce actions (`woocommerce_save_account_details`).

## Changelog

### 1.3.1
- Renamed to WP Secret Access. The folder and slug stay `ial_secret_access`, so WordPress updates the installed plugin and keeps its settings.

### 1.3.0
- Automatic updates from this GitHub repository's releases (plugin-update-checker), on every request so WordPress cron installs them.
- Security: a role with back-office capabilities is no longer offered in the settings nor granted, even if it was saved before. The settings page warns when the saved role is blocked.
- Fix: a WooCommerce registration with a wrong answer counted twice towards the attempt limit (the plugin ran on both `user_register` and `woocommerce_created_customer`).
- Author is now Martin Andersen, linked to https://martinandersen.es.
- The plugin files now sit at the root of the repository.

### 1.2.1
- Fix: saving the account form with the field empty no longer removes a role granted at registration or by an administrator. Clearing an answer that was stored still removes access.
- Fix: a trailing or doubled comma in the answers no longer makes an empty answer valid.
- Security: after 10 wrong answers in an hour, a correct answer does not grant the role until the hour has passed.

### 1.2.0
- Version deployed on ideaalab.com before this repository.

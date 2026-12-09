# Privacy Policy

**Last updated: December 10, 2026**

## Overview

GitVault ("the App") is developed by Orchard Studio. This Privacy Policy explains how the App handles your information.

## Data Collection

GitVault does **not** collect, transmit, or share any personal data with the developer or third parties. The App operates entirely on your device with the following local data storage:

### Local Data Storage

- **Repository metadata**: Repository names, URLs, branch information, and file indexes are stored in a local SQLite database on your device.
- **File content cache**: Downloaded Markdown file contents and images referenced in your notes are cached locally for offline reading.
- **Access tokens**: If you configure a private repository, your access token for the Git hosting service (GitHub, GitLab, or Gitea / Forgejo) is stored securely in the iOS Keychain. The token is only used for requests to the API of the server where that repository is hosted.
- **App preferences**: Settings such as theme, font size, and default branch are stored in UserDefaults (SharedPreferences).

### Network Communication

The App communicates over HTTPS only with the Git hosting servers you specify (GitHub, GitLab, Codeberg, and any self-hosted GitHub Enterprise Server, GitLab, or Gitea / Forgejo server you add) to:
- Fetch repository file trees
- Download file contents (Markdown and images) and repository archives
- Validate repository access
- Automatically detect the type of a self-hosted server (GitHub Enterprise Server, GitLab, or Gitea / Forgejo) when you add a repository, by sending unauthenticated requests to that server's public version-information API

All network requests are made directly from your device to those servers. No data is routed through any intermediary server operated by the developer, and the developer never receives or stores your data or access tokens.

When downloading, a hosting server may redirect the App to a download domain or object storage used by that server (for example, `codeload.github.com` or storage configured by the server administrator). Your access token is never sent to such redirect destinations, and redirects to non-HTTPS destinations are refused.

If a note you are viewing references an image by an external URL (such as a README badge), the App connects directly to the server hosting that image to display it. Your access token is never sent with these requests.

## No Tracking

- The App does **not** use any analytics or tracking services.
- The App does **not** contain any advertising.
- The App does **not** use cookies or tracking pixels.
- The App does **not** collect device identifiers.

## In-App Purchase

The App offers a one-time Pro upgrade. Purchase transactions are handled entirely by Apple's App Store. The App only stores a local flag indicating your purchase status.

## Data Deletion

All data stored by the App can be deleted by:
- Using the "Clear Cache" feature in Settings to remove downloaded repository data (cached Markdown and images)
- Deleting a repository, which removes its cache and its access token from the Keychain
- Deleting the App from your device removes local databases and caches (if iOS retains any Keychain token across reinstall, GitVault automatically purges orphaned tokens on first launch)

## Children's Privacy

The App does not knowingly collect information from children under 13.

## Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted on this page with an updated date.

## Contact

If you have questions about this Privacy Policy, please contact us at:
- Email: orchard.studio.dev@gmail.com

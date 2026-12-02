# Privacy Policy for Xcatdot

**Last updated: December 2, 2026**

## About this tool

Xcatdot is a personal-use automation project maintained by its owner. It is used by the owner to upload videos to the owner's own YouTube channel through the YouTube Data API v3. It is not offered as a service to other users.

## Google data and permissions accessed

When the owner authorizes Xcatdot, the application requests the YouTube upload permission (`https://www.googleapis.com/auth/youtube.upload`). This permission is used to upload video files to the YouTube channel selected during authorization. Xcatdot does not request access to Gmail, contacts, Google Drive, or other Google account content.

## How information is used

- The OAuth access token is used to authenticate an upload request to YouTube.
- The owner stores the OAuth client credentials and refresh token as GitHub Actions secrets. The automation uses the refresh token to obtain access tokens when it runs.
- Video files and the title, description, and other upload metadata supplied by the owner are transmitted to YouTube so the owner can publish the video.
- Workflow logs may contain operational information returned by the upload process. The owner should not place access tokens, refresh tokens, or client secrets in logs.

## Storage, sharing, and retention

Xcatdot does not maintain a separate user database. OAuth secrets are stored by the owner in GitHub Actions secrets, subject to GitHub's service and security practices. Video files and upload metadata are handled by GitHub Actions during the workflow and by YouTube when the owner uploads or publishes a video. Xcatdot does not sell Google user data or share it with third parties for advertising.

## Revoking access and deleting credentials

The owner can revoke Xcatdot's Google account access at [Google Account third-party connections](https://myaccount.google.com/permissions). The owner can also delete the related GitHub Actions secrets from the repository settings. Revoking access prevents the application from obtaining new authorization for uploads unless the owner authorizes it again.

## Third-party services

Xcatdot uses YouTube API Services. Use of YouTube is subject to the [YouTube Terms of Service](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy). GitHub Actions is provided by GitHub and is subject to [GitHub's Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-privacy-statement).

## Changes and contact

This policy may be updated if the tool's data practices change. For questions, contact [fahim.islam20110907@gmail.com](mailto:fahim.islam20110907@gmail.com).

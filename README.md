![JT Login Menu for Joomla — guest login button and signed-in account menu](docs/images/jt-login-menu.svg)

<p align="center">
  <strong><a href="https://github.com/JoomTheme-Extensions/JTLoginMenu/releases/download/v3.0.0/mod_jtloginmenu-3.0.0.zip">Download v3.0.0 ZIP</a></strong> &nbsp; · &nbsp;
  <a href="#installation">Installation</a> &nbsp; · &nbsp;
  <a href="#upgrading-from-pro">Upgrade from Pro</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTLoginMenu/releases/tag/v3.0.0">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/JoomTheme-Extensions/JTLoginMenu/issues">Support</a>
</p>

# JT Login Menu

Give guests and members a single place to access their accounts. Guests open a login form in a side panel or a centered dialog. After sign-in, the same button becomes an avatar menu with profile, custom links and logout.

**Free and open source** · Joomla 6.2.2+ in the 6.x series · PHP 8.3+ · English and Turkish

## Installation

1. [Download the installable ZIP](https://github.com/JoomTheme-Extensions/JTLoginMenu/releases/download/v3.0.0/mod_jtloginmenu-3.0.0.zip) from **Assets**. GitHub’s automatic source archives contain the repository files.
2. In Joomla Administrator, open **System → Install → Extensions** and upload the ZIP.
3. Go to **Content → Site Modules → JT Login Menu**. Select a visible header position such as `search` in Cassiopeia. Hide the module title and choose **Public** access so both guests and members see the module.
4. Set **Menu Assignment** to the pages where you want the button. Publish and save.
5. Open a private browser window. Sign in with a test account, check the account links and log out.

Use a template that provides Bootstrap 5 styles. The module loads Bootstrap scripts through Joomla’s Web Asset Manager. Keep personalized pages out of shared HTML caches.

## Set up the guest panel

| Setting | What visitors see |
| --- | --- |
| Guest panel mode | **Offcanvas** slides in from the side. **Modal** opens in the center. |
| Login button display | An icon, a text label or both. The default user icon is inline SVG. Custom icon classes use your template’s styles. |
| Guest button label | Leave it empty to use Joomla’s translated login label. This also names the icon-only button for screen readers. |
| Account recovery | Show password reset and username reminder links independently. |
| Registration and Remember Me | These options also require registration to be allowed in Joomla or the System – Remember Me plugin to be enabled, respectively. |

Joomla handles authentication. Enabled plugins can provide additional buttons such as passkey sign-in. The module puts focus in the username field when the panel opens. Press **Esc** to dismiss it.

## Build the member menu

- **Appearance** — Choose regular or compact spacing. Select an avatar color or enter a custom color. Leave the image URL empty for each member’s initial. A configured image is shared by all members.
- **User Menu** — Control the display name beside the avatar, the username inside the menu and the profile link. Add custom links with a title, URL, optional icon class and opening target.
- **Redirects** — Leave the fields empty to return to the current page. For a specific destination, enter an internal path. Choose a publicly accessible page for logout.

For example, add a link called **Edit profile** with the URL `index.php?option=com_users&view=profile&layout=edit` and the icon class `icon-edit`. Use Joomla access controls on the destination page to restrict content.

## Upgrading from Pro

Back up the site and install the 3.0.0 ZIP **over the existing module**. Keeping the module installed preserves positions, menu assignments and custom links. The internal identifier remains `mod_jtloginmenu`.

The upgrade removes locally stored commercial activation details and moves the update feed to GitHub. No activation key or subscription is required. If the old server does not offer 3.0.0, upload the ZIP manually for this first upgrade. Clear caches and review any template overrides.

[Update feed](updates/update.xml) · [Changelog](updates/changelog.xml) · [Module source in the release ZIP](https://github.com/JoomTheme-Extensions/JTLoginMenu/releases/download/v3.0.0/mod_jtloginmenu-3.0.0.zip)

## Support

Tested with Joomla 6.2.2, PHP 8.4, Cassiopeia and Atum. When [reporting a problem](https://github.com/JoomTheme-Extensions/JTLoginMenu/issues), include your versions, site template, panel mode and steps to reproduce. Keep credentials and private account details out of public reports.

[GPL-3.0-or-later](LICENSE) · [JoomTheme Extensions](https://github.com/JoomTheme-Extensions)

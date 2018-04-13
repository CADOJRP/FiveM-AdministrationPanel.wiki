## Requirements
* MySQL Server
* PHP 7 or Newer
* BCMath Ext
* CURL Ext
* FOPEN URL Enabled
* Steam API Key
* Ability to run Cron Jobs

<br/>

## Website Installation
**Simple Installer (Not Enabled Yet)**
1. Upload the web files to your web server.
2. Visit `yoururl.com/installer` to begin your installation.
3. Setup a Cron job to run `http://yoururl.com/api/cron` every minute.

**Manual Installation**
1. Upload the web files to your web server.
2. Edit your `config.php` and enter all the appropriate fields.
3. Setup a Cron job to run `http://yoururl.com/api/cron` every minute.
4. Create an `installer.lock` file.

<br/>

## FiveM Installation
1. Drag the `staff` folder into your resource folder.
2. Add `start staff` in your server.cfg
3. Edit `server.lua` and replace `website` with your website in the format provided.
4. Ensure you have RCON setup.

<br/>

## Troubleshooting
**Website**
* The CSS files aren't loading and it looks like it's from the 90's.
  - Ensure your `domainname` variable in `config.php` is correct.
      - Most times people miss the protocol (HTTP/HTTPS) and or a slash at the end.
* When I kick/warn/ban people it says to fill out all the fields.
  - Ensure your Cron job is running.
* For errors not listed join our [Discord](https://discord.gg/EgWrfBy) for assistance.

**FiveM Resource**
* `Couldn't load resource staff`
  - Clear your server cache and restart.
* For errors not listed join our [Discord](https://discord.gg/EgWrfBy) for assistance.

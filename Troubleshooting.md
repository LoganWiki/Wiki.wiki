# Troubleshooting

## Common Errors

### Pterodactyl Panel

- **Error: "Failed to connect to the daemon"**
  **Solution:** This error usually occurs when the connection to the daemon is lost or the daemon is not running. To resolve this issue, follow these steps:
  1. SSH into your server.
  2. Restart the Pterodactyl daemon by running the following command:
     ```
     sudo service wings restart
     ```
  3. Wait for a few moments and try accessing the Panel again. The error should be resolved.

- **Error: "API Connection Failure"**
  **Solution:** If you encounter an API connection failure, it could be due to misconfiguration or issues with the API key. Follow these steps to resolve the issue:
  1. Log in to your Pterodactyl Panel.
  2. Navigate to the "Account" section and click on "API Credentials".
  3. Generate a new API key or regenerate the existing one.
  4. Update the API key in any external applications or scripts that are using it.
  5. Verify that the API key is correctly configured and try accessing the API again.

### CtrlPanel

- **Error: "Invalid credentials"**
  **Solution:** If you receive an "Invalid credentials" error while trying to log in to CtrlPanel, follow these steps to troubleshoot the issue:
  1. Double-check that you are using the correct username and password for your CtrlPanel account.
  2. If you are unsure about your password, you can reset it by clicking on the "Forgot password" link on the login page.
  3. Make sure that your keyboard settings are correct and that you are not accidentally entering incorrect characters.
  4. If the issue persists, try clearing your browser cache and cookies, and attempt to log in again.

- **Error: "Server not found"**
  **Solution:** If you encounter a "Server not found" error in CtrlPanel, try the following steps to resolve the issue:
  1. Ensure that the server you are trying to access is properly configured and running.
  2. Check that the server's IP address or hostname is correctly entered in CtrlPanel.
  3. Verify that the server is accessible from the network and that there are no network connectivity issues.
  4. If the issue persists, reach out to the support team for further assistance.

## Serious Errors

If you encounter any serious errors or require immediate assistance, we recommend joining our Discord server at [discord.gg/3jAvzfrwDC](https://discord.gg/3jAvzfrwDC) and spam pinging RugRat. RugRat is our dedicated support aka owner who can help you with complex issues and provide personalized assistance. (RugRat: I better run as far as I could!)

## EaglerCraft Users

If you are an EaglerCraft user, please follow the instructions below:

1. Go to your REPL and navigate to `bungee/plugins/EaglerXBungee/listener.yml`.
2. If desired, you can change your MOTD (Message of the Day) by modifying the appropriate section in the file. However, please ensure that you replace the default port (`8081`) with a different port number. This is because Docker exposes all ports or a range of ports from 7000 to 8000, and 8081 is commonly flagged.
3. Open `settings.yml`, located in the same directory (`bungee/plugins/EaglerXBungee/settings.yml`).
4. Locate the `websocket-time` parameter and set its value to a number higher than `99000` to prevent EaglerCraft from timing out.
5. Additionally, if you haven't done so already, navigate to your server's home directory (`home/container`) and find the `server.properties` file.
6. In the `server.properties` file, add a line called `online-mode=false` or change its value to `false` if the line already exists. This is necessary for EaglerCraft users.

If you continue to experience issues or need further assistance, please don't hesitate to reach out to us on our Discord server or contact us via email at `ash@logan-nodes.com`.

---

© 2023 LoganNodes Hosting Company. All rights reserved.
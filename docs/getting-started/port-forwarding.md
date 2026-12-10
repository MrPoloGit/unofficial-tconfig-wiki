# Port Forwarding

To let other players connect to your tConfig server over the internet, you need to forward Terraria's port through your router. Here's how to do it.

## 1. Find your Default Gateway

1. Open the Start Menu and search for `cmd` (on Windows XP, press Windows key + R, then type `cmd`).
2. In the Command Prompt window that opens, type `ipconfig` and press Enter.
3. Look through the output for a line like:
   ```text
   Default Gateway . . . . . . . . . : 192.168.1.1
   ```
4. Write down that number - it's your router's address on your local network. (`192.168.1.1` is just an example; yours may differ.)

## 2. Log in to your router

1. Open your browser and enter the Default Gateway address from step 1 into the address bar.
2. A window should pop up asking for a username and password. Usually this is `Admin` / `Password`, but if that doesn't work, try leaving the username blank and entering your router's password.
3. Once logged in, find the Port Forwarding section of your router's settings (the exact location varies by router).

## 3. Configure the forwarding rule

1. Look for a dropdown for the protocol, and set it to `TCP/UDP` (if it's already set to that, leave it alone).
2. Go back to the Command Prompt and run `ipconfig` again, this time looking for:
   ```text
   IPv4 Address. . . . . . . . . . . : [a number here]
   ```
3. Back in your router's configuration page, enter that number into the `Local IP` or `IPv4` field.
4. In the `Port` field, enter Terraria's default port, `7777`.
5. Click Save Changes.

## 4. Start your server

Start your server with port `7777`, and it should now be reachable from outside your network.

## See also

- [Install Guide](install-guide.md)

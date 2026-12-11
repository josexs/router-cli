# Router CLI

A command-line tool for managing compatible TP-Link routers directly from your terminal — without relying on the router's web interface.

It communicates with the router's local HTTP interface and currently targets the TP-Link firmware 1.5.x API.

> **Tested hardware:** TP-Link Archer AX55 v1.0 running firmware 1.5.12. Other AX3000 / Archer AX55 variants may behave differently. Compatibility with other models or firmware versions is not guaranteed.

## Features

- Inspect router status, network information, uptime and connected clients.
- View client connection details, including speed and signal information.
- Identify clients using Home Assistant's device registry.
- Export router and client information as JSON.
- Manage Wi-Fi radios, including guest networks.
- Rename connected devices.
- Block and unblock devices.
- Reboot the router.

Commands that change router configuration ask for confirmation before proceeding.

## Requirements

- Node.js 20 or later.
- A compatible TP-Link router reachable from the machine running the CLI.
- Router administrator credentials.

## Installation

Clone the repository and link the CLI globally:

```bash
git clone https://github.com/josexs/router-cli.git
cd router-cli
npm install
npm run link
```

The executable is then available as `router`.

## Configuration

Create the configuration directory and copy the example file:

```bash
mkdir -p ~/.router-cli
cp .env.example ~/.router-cli/.env
```

Edit `~/.router-cli/.env`:

```env
ROUTER_HOST=192.168.1.254
ROUTER_PASSWORD=your-router-admin-password
ROUTER_USERNAME=
```

Leave `ROUTER_USERNAME` empty if your router does not require a separate username.

Keep this file private. It contains your router administrator password in plain text. Never commit it or share it.

### Optional: Home Assistant integration

The `identify` command can match router clients against Home Assistant's device registry.

Add a Home Assistant URL and a long-lived access token to the same configuration file:

```env
HA_URL=https://your-home-assistant.example.com
HA_TOKEN=your-long-lived-access-token
```

## Commands

| Command | Description |
| --- | --- |
| `router status` | Show router status, network information, uptime, CPU/memory, Wi-Fi and client count. |
| `router clients` | List connected devices with connection speed and signal details. |
| `router identify` | Match client MAC addresses with Home Assistant devices. |
| `router export [--output file]` | Export router and client information as JSON. |
| `router wifi status` | Show the status of the Wi-Fi bands. |
| `router wifi on\|off --band <band>` | Enable or disable a Wi-Fi band. |
| `router rename <MAC> <name>` | Rename a connected device. |
| `router block <MAC>` | Add a device to the router's block list. |
| `router unblock <MAC>` | Remove a device from the block list. |
| `router reboot` | Restart the router. |

### Examples

```bash
# Show router status
router status

# List connected clients
router clients

# Match clients with Home Assistant
router identify

# Export client information
router export --output clients.json

# Rename a device (use underscores instead of spaces)
router rename E4-AE-E4-5A-E2-4B Living_Room_Camera

# Block or unblock a device
router block E4-AE-E4-5A-E2-4B
router unblock E4-AE-E4-5A-E2-4B

# Check Wi-Fi status
router wifi status

# Disable and re-enable a Wi-Fi band
router wifi off --band 2g
router wifi on --band guest5g

# Restart the router
router reboot
```

### Wi-Fi band aliases

| Alias | Network |
| --- | --- |
| `2g` | 2.4 GHz Wi-Fi |
| `5g` | 5 GHz Wi-Fi |
| `guest2g` | 2.4 GHz guest Wi-Fi |
| `guest5g` | 5 GHz guest Wi-Fi |

### Device names

The router only accepts letters, numbers, hyphens (`-`) and underscores (`_`) for device names. Spaces and accented characters are not supported.

```bash
# Valid
router rename E4-AE-E4-5A-E2-4B Living_Room_Camera

# Invalid: spaces are not accepted
router rename E4-AE-E4-5A-E2-4B "Living Room Camera"
```

## Safety notes

- **Login lockout:** the router may block login attempts for two hours after ten failed attempts. Double-check your credentials before connecting.
- **Blocking a device:** this removes the device's network access. Make sure you can identify the correct MAC address before running the command.
- **Configuration changes:** commands that modify router settings require interactive confirmation. The `-y/--yes` option is available for Wi-Fi and reboot operations when automation is intentional.
- **Credentials:** the local configuration file stores your router password in plain text. Protect it accordingly.

## How it works

The CLI talks to the router's local management interface and implements the authentication and request-signing flow used by the supported firmware. It does not use TP-Link's cloud service.

The implementation is based on observed behavior of the router's web interface. Firmware updates may change that interface and break compatibility.

## Project structure

```text
bin/router-cli.js   CLI commands, prompts and output formatting
src/tplink.js       TP-Link router client
src/ha.js           Home Assistant integration
.env.example        Configuration template
```

## License

MIT

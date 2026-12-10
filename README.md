# Tailscale + Nextcloud on DietPi Setup Guide

This guide documents a private, remote-access setup for Nextcloud running on a DietPi Raspberry Pi. It uses **Tailscale-only access with valid HTTPS**, avoiding public router port forwarding.

Replace these placeholders with your own values:

| Placeholder | Meaning |
|---|---|
| `dietpi-hostname` | The DietPi device hostname in Tailscale |
| `your-tailnet-name` | Your Tailscale tailnet name |
| `dietpi-hostname.your-tailnet-name.ts.net` | The exact Tailscale MagicDNS hostname for the DietPi |
| `192.168.1.50` | The DietPi LAN IP address |
| `192.168.1.0/24` | The local LAN subnet |
| `/var/www/nextcloud` | Nextcloud installation directory |
| `example.ddns.net` | Former public DDNS hostname, if applicable |

## Goal

The final setup provides:

- Nextcloud access from a phone and PC through Tailscale.
- Valid HTTPS using a Tailscale-provisioned Let’s Encrypt certificate.
- No public TCP 443 port forwarding.
- No public TCP 80 port forwarding.
- No public WireGuard UDP port forwarding.
- A smaller public attack surface.

The access URL is:

```text
https://dietpi-hostname.your-tailnet-name.ts.net/nextcloud
```

## Why Tailscale

Tailscale builds a private mesh network between approved devices. It uses WireGuard for the encrypted data tunnel and adds automatic identity management, device discovery, NAT traversal, DNS names, and optional HTTPS certificates.

For this setup, Tailscale was chosen over a manually configured WireGuard server because it normally requires no inbound router port forwarding. Tailscale can establish direct peer-to-peer connections using NAT traversal; when a direct connection is unavailable, it relays encrypted traffic through a DERP server.

### Security benefits

- No public HTTPS port needs to be exposed.
- No public HTTP port needs to be exposed.
- No public WireGuard UDP port needs to be exposed.
- Devices must be authorized in the Tailscale account.
- Traffic between Tailscale devices is end-to-end encrypted.
- Tailscale’s coordination service helps devices connect but cannot decrypt end-to-end traffic.
- Access can be restricted with Tailscale ACLs or grants.

### Trade-offs

- The Tailscale account becomes an important security boundary.
- Use a strong, unique password and enable two-factor authentication.
- Tailscale is a third-party coordination service.
- A Tailscale exit node should not be used at the same time as another full VPN service, such as NordVPN, because both may attempt to route all internet traffic.

## Devices used

| Device | Role |
|---|---|
| DietPi Raspberry Pi | Runs Nextcloud and Tailscale |
| Phone | Tailscale client for mobile access |
| PC | Tailscale client for desktop access |

## Initial requirements

Before starting:

- DietPi is installed and reachable on the LAN.
- Nextcloud is installed under `/var/www/nextcloud`.
- Apache is installed and serving Nextcloud.
- The DietPi has internet access.
- The phone and PC can install the Tailscale client.
- You have a Tailscale account.

## Install Tailscale on DietPi

Install Tailscale on the DietPi:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Start and enable the Tailscale daemon:

```bash
sudo systemctl enable --now tailscaled
```

Connect the DietPi to your Tailscale network:

```bash
sudo tailscale up
```

Follow the authentication link or QR code shown in the terminal.

Verify the connection:

```bash
tailscale status
```

Find the DietPi’s Tailscale IP address:

```bash
tailscale ip -4
```

## Install Tailscale on clients

Install the Tailscale application on the phone and PC.

Sign in with the same Tailscale account used on the DietPi.

Verify that all devices appear in the Tailscale admin console.

From the phone or PC, confirm that the DietPi is reachable by its Tailscale IP address:

```text
http://DIETPI-TAILSCALE-IP/nextcloud
```

At this stage, Nextcloud may show an “Access through untrusted domain” warning. That is expected until the exact Tailscale hostname is added to Nextcloud’s trusted domains.

## Enable MagicDNS

In the Tailscale admin console:

1. Open **DNS**.
2. Enable **MagicDNS**.
3. Save the changes.

MagicDNS gives each Tailscale device a stable private DNS name, such as:

```text
dietpi-hostname.your-tailnet-name.ts.net
```

This name resolves only inside the Tailscale network. It does not require a public DNS record or public port forwarding.

## Add the hostname to Nextcloud

Nextcloud maintains a list called `trusted_domains`. Any hostname used to access Nextcloud must be listed there.

First, view the current list:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:get trusted_domains
```

Example output:

```text
0 - localdomain
1 - example.ddns.net
2 - 192.168.1.50
```

Identify the next unused index. In the example above, the next available index is `3`.

Add the exact Tailscale hostname:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:set trusted_domains 3 --value=dietpi-hostname.your-tailnet-name.ts.net
```

Verify the change:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:get trusted_domains
```

The output should include:

```text
3 - dietpi-hostname.your-tailnet-name.ts.net
```

### Why this matters

Nextcloud uses `trusted_domains` as a security control against host-header poisoning. If someone sends a request claiming to come from an unexpected hostname, Nextcloud refuses to treat it as a trusted access path.

The hostname must match exactly:

- Correct spelling.
- Correct tailnet name.
- No trailing slash.
- No `/nextcloud` path included.
- Same capitalization.

For example, this is correct:

```text
dietpi-hostname.your-tailnet-name.ts.net
```

This is not correct for the trusted-domain entry:

```text
https://dietpi-hostname.your-tailnet-name.ts.net/nextcloud
```

## Enable Tailscale HTTPS certificates

In the Tailscale admin console:

1. Open **DNS**.
2. Confirm MagicDNS is enabled.
3. Enable **HTTPS Certificates**.
4. Save.

Tailscale can provision publicly trusted Let’s Encrypt certificates for `*.ts.net` hostnames.

Tailscale uses a DNS-01 certificate challenge. It proves control of the hostname by creating a DNS TXT record, rather than requiring Apache to listen on public TCP port 80 or TCP port 443.

## Generate the certificate

On the DietPi, generate a certificate for the exact MagicDNS hostname:

```bash
cd /tmp
sudo tailscale cert dietpi-hostname.your-tailnet-name.ts.net
```

This creates two files in the current directory:

```text
dietpi-hostname.your-tailnet-name.ts.net.crt
dietpi-hostname.your-tailnet-name.ts.net.key
```

The `.crt` file is the public TLS certificate.

The `.key` file is the private key.

## Copy the certificate files

Copy the certificate and private key into Apache’s expected locations:

```bash
sudo cp /tmp/dietpi-hostname.your-tailnet-name.ts.net.crt /etc/ssl/certs/
sudo cp /tmp/dietpi-hostname.your-tailnet-name.ts.net.key /etc/ssl/private/
```

Restrict permissions on the private key:

```bash
sudo chmod 600 /etc/ssl/private/dietpi-hostname.your-tailnet-name.ts.net.key
```

Verify that the files exist:

```bash
sudo ls -l /etc/ssl/certs/dietpi-hostname.your-tailnet-name.ts.net.crt
sudo ls -l /etc/ssl/private/dietpi-hostname.your-tailnet-name.ts.net.key
```

## Configure Apache HTTPS

Create an Apache virtual-host configuration:

```bash
sudo nano /etc/apache2/sites-available/nextcloud-tailscale.conf
```

Add the following configuration:

```apache
<VirtualHost *:443>
    ServerName dietpi-hostname.your-tailnet-name.ts.net

    DocumentRoot /var/www

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/dietpi-hostname.your-tailnet-name.ts.net.crt
    SSLCertificateKeyFile /etc/ssl/private/dietpi-hostname.your-tailnet-name.ts.net.key

    <Directory /var/www/nextcloud>
        Require all granted
        AllowOverride All
    </Directory>
</VirtualHost>
```

Important: replace every occurrence of:

```text
dietpi-hostname.your-tailnet-name.ts.net
```

with the **real** Tailscale MagicDNS hostname.

Do not leave the placeholder name in the configuration.

## Enable Apache SSL

Enable Apache’s SSL module:

```bash
sudo a2enmod ssl
```

Enable the new site:

```bash
sudo a2ensite nextcloud-tailscale
```

Test the Apache configuration:

```bash
sudo apachectl configtest
```

Expected result:

```text
Syntax OK
```

Reload Apache:

```bash
sudo systemctl reload apache2
```

## How the certificate fixed the warning

There were two separate warnings or problems:

1. Nextcloud showed **“Access through untrusted domain.”**
2. The browser showed an HTTPS certificate warning.

They are related but distinct.

### Nextcloud trusted-domain warning

Nextcloud checks the `Host` header sent by the browser.

When the phone or PC accessed:

```text
https://dietpi-hostname.your-tailnet-name.ts.net/nextcloud
```

Nextcloud received that hostname but did not find it in `trusted_domains`.

Therefore, Nextcloud showed:

```text
Access through untrusted domain
```

Adding the exact hostname fixed this:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:set trusted_domains 3 --value=dietpi-hostname.your-tailnet-name.ts.net
```

After that, Nextcloud recognized the hostname as an approved access path.

### Browser certificate warning

The browser warning was caused by HTTPS certificate validation.

When a browser connects to an HTTPS site, it checks:

1. Is the certificate valid?
2. Is it signed by a trusted certificate authority?
3. Does the certificate name match the hostname in the URL?
4. Has it expired?
5. Is the private key available to the web server?

Before the Tailscale certificate was installed, Apache did not have a valid certificate for:

```text
dietpi-hostname.your-tailnet-name.ts.net
```

So the browser could not verify that it was securely talking to the intended server. It showed an “untrusted” or certificate warning.

After running:

```bash
sudo tailscale cert dietpi-hostname.your-tailnet-name.ts.net
```

Tailscale obtained a publicly trusted Let’s Encrypt certificate for that exact hostname.

Apache was then configured with:

```apache
SSLCertificateFile /etc/ssl/certs/dietpi-hostname.your-tailnet-name.ts.net.crt
SSLCertificateKeyFile /etc/ssl/private/dietpi-hostname.your-tailnet-name.ts.net.key
```

Now Apache can complete a proper TLS handshake.

The browser sees:

- A certificate issued by Let’s Encrypt.
- A certificate valid for the exact `*.ts.net` hostname.
- A matching hostname in the URL.
- A valid, non-expired certificate.
- A server that possesses the matching private key.

Because those checks pass, the browser displays the normal padlock instead of a warning.

### Why the placeholder caused an Apache error

The initial Apache configuration used a placeholder such as:

```apache
SSLCertificateFile /etc/ssl/certs/dietpi-name.tailnet-name.ts.net.crt
```

But the real generated certificate had a different actual hostname, for example:

```text
real-dietpi-name.real-tailnet-name.ts.net.crt
```

Apache therefore reported:

```text
SSLCertificateFile: file '/etc/ssl/certs/dietpi-name.tailnet-name.ts.net.crt' does not exist or is empty
```

The fix was to replace every placeholder occurrence with the real Tailscale hostname:

```apache
SSLCertificateFile /etc/ssl/certs/real-dietpi-name.real-tailnet-name.ts.net.crt
SSLCertificateKeyFile /etc/ssl/private/real-dietpi-name.real-tailnet-name.ts.net.key
```

Then:

```bash
sudo apachectl configtest
```

returned:

```text
Syntax OK
```

## Verify HTTPS access

From the phone and PC, open:

```text
https://dietpi-hostname.your-tailnet-name.ts.net/nextcloud
```

Confirm that:

- The browser shows a normal padlock.
- There is no certificate warning.
- Nextcloud loads without an “Access through untrusted domain” warning.
- The URL uses HTTPS.
- The hostname is the exact Tailscale MagicDNS name.

## Firewall configuration

For a Tailscale-only setup, UFW should deny unsolicited public inbound traffic while allowing Tailscale traffic.

Set default policies:

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

Allow SSH only from the LAN:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
```

Allow traffic arriving through the Tailscale interface:

```bash
sudo ufw allow in on tailscale0
```

Enable or reload UFW:

```bash
sudo ufw enable
sudo ufw reload
```

Check the rules:

```bash
sudo ufw status verbose
```

### Do not add these rules

These are not needed for Tailscale-only access:

```bash
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp
sudo ufw allow 51820/udp
```

They would expose services to the public internet unnecessarily.

### Outbound access

Tailscale needs outbound access for:

- TCP 443, for coordination and DERP relay traffic.
- UDP traffic from local port 41641, for direct peer connections.
- UDP 3478, for STUN/NAT discovery.

With UFW’s default outbound policy set to `allow`, no additional outbound rules are needed.

## Router port forwarding

For Tailscale-only access, remove these public router forwarding rules if they exist:

| Public port | Protocol | Internal IP | Needed? | Action |
|---:|---|---|---:|---|
| 443 | TCP | `192.168.1.50` | No | Remove |
| 80 | TCP | `192.168.1.50` | No, if not using Let’s Encrypt HTTP-01 | Remove |
| 51820 or custom WireGuard port | UDP | `192.168.1.50` | No, if manual WireGuard is retired | Remove |
| 41641 | UDP | `192.168.1.50` | No | Do not forward |
| 3478 | UDP | `192.168.1.50` | No | Do not forward |

Tailscale normally does not require inbound port forwarding.

## Tailscale and other VPNs

Tailscale can sometimes coexist with commercial VPNs such as NordVPN, but conflicts are common.

| Situation | Expected behavior |
|---|---|
| Tailscale only | Works normally |
| NordVPN only | Works normally |
| Both on Android or iOS | Usually only one VPN can be active |
| Both on PC | May work, but NordVPN firewall or kill-switch rules can interfere |
| Tailscale exit node plus NordVPN | Usually conflicts because both route all internet traffic |

If both are needed on a PC:

- Disable NordVPN’s kill switch while testing.
- Use NordVPN split tunneling.
- Exclude Tailscale address ranges from NordVPN.
- Avoid using a Tailscale exit node at the same time.

## Useful commands

Check Tailscale status:

```bash
tailscale status
```

Check Tailscale IP address:

```bash
tailscale ip -4
```

Check network connectivity:

```bash
tailscale netcheck
```

Check Nextcloud trusted domains:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:get trusted_domains
```

Check Apache configuration:

```bash
sudo apachectl configtest
```

Reload Apache:

```bash
sudo systemctl reload apache2
```

Check UFW rules:

```bash
sudo ufw status verbose
```

## Troubleshooting

### Nextcloud still says untrusted domain

Verify that the exact hostname is in `trusted_domains`:

```bash
sudo -u www-data php /var/www/nextcloud/occ config:system:get trusted_domains
```

Ensure that:

- The hostname matches exactly.
- No trailing slash is included.
- The `/nextcloud` path is not included.
- The browser URL uses the same hostname.

### Browser still shows certificate warning

Verify that Apache is using the correct certificate:

```bash
sudo grep -nE 'ServerName|SSLCertificate' /etc/apache2/sites-enabled/nextcloud-tailscale.conf
```

Verify the certificate:

```bash
sudo openssl x509 -in /etc/ssl/certs/dietpi-hostname.your-tailnet-name.ts.net.crt -noout -subject -enddate
```

The certificate subject and URL hostname must match exactly.

### Apache says certificate does not exist

Check the actual filenames:

```bash
sudo find /etc/ssl -type f -name '*ts.net*' -ls
```

Update Apache’s `SSLCertificateFile` and `SSLCertificateKeyFile` paths to match the real filenames.

### Tailscale is connected but Nextcloud is unreachable

Check that Apache is running:

```bash
sudo systemctl status apache2
```

Check that UFW allows traffic on `tailscale0`:

```bash
sudo ufw status verbose
```

Check that the Nextcloud directory is accessible:

```bash
ls -ld /var/www/nextcloud
```

## Final state

The completed setup uses:

```text
https://dietpi-hostname.your-tailnet-name.ts.net/nextcloud
```

with:

- Tailscale enabled on the DietPi, phone, and PC.
- MagicDNS enabled.
- Tailscale HTTPS certificates enabled.
- A valid Let’s Encrypt certificate for the exact Tailscale hostname.
- The exact hostname added to Nextcloud’s `trusted_domains`.
- Apache serving HTTPS for that hostname.
- UFW allowing inbound traffic on `tailscale0`.
- No public TCP 443 forwarding.
- No public TCP 80 forwarding.
- No public WireGuard UDP forwarding.

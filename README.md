# SSH Remote Server Setup

This project documents how I set up a remote Linux server and configured SSH access with two separate SSH key pairs.

## Project Goal

The target outcome was:

- Provision a remote Linux server
- Create two SSH key pairs on my local machine
- Add both public keys to the server
- Confirm that I could log in with either private key
- Configure `~/.ssh/config` so I could connect with a short alias
- Optionally install `fail2ban` for basic SSH protection

## Server Details

Provider: `<your-provider>`

OS: `Ubuntu 24.04 LTS`

Username: `<your-server-user>`

Server IP: `<your-server-ip>`

SSH aliases:

- `my-remote-server-key1`
- `my-remote-server-key2`

## 1. Provision the Server

I created a small Linux VM on a cloud provider and made sure the following were in place:

- The server had a public IPv4 address
- Port `22` was allowed in the firewall or security group
- I had an initial way to access the machine, either through the provider console or a default SSH login

## 2. Generate Two SSH Key Pairs

On my local machine, I created two Ed25519 SSH key pairs:

```bash
ssh-keygen -t ed25519 -C "server-access-key-1" -f ~/.ssh/roadmap_server_key_1
ssh-keygen -t ed25519 -C "server-access-key-2" -f ~/.ssh/roadmap_server_key_2
```

This created:

- `~/.ssh/roadmap_server_key_1`
- `~/.ssh/roadmap_server_key_1.pub`
- `~/.ssh/roadmap_server_key_2`
- `~/.ssh/roadmap_server_key_2.pub`

## 3. Add Both Public Keys to the Server

After connecting to the server with the provider's initial access method, I prepared the SSH directory:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

Then I displayed each local public key:

```bash
cat ~/.ssh/roadmap_server_key_1.pub
cat ~/.ssh/roadmap_server_key_2.pub
```

I copied both public key values into the server's `~/.ssh/authorized_keys` file, one per line.

To confirm the keys were present on the server, I checked:

```bash
cat ~/.ssh/authorized_keys
```

## 4. Verify Login With Both Keys

I tested SSH access from my local machine with each private key.

Key 1:

```bash
ssh -i ~/.ssh/roadmap_server_key_1 <your-server-user>@<your-server-ip>
```

Key 2:

```bash
ssh -i ~/.ssh/roadmap_server_key_2 <your-server-user>@<your-server-ip>
```

Both commands connected successfully, confirming that both SSH key pairs worked.

## 5. Configure `~/.ssh/config`

To avoid typing the full command every time, I added two host entries to my local SSH config:

```sshconfig
Host my-remote-server-key1
    HostName <your-server-ip>
    User <your-server-user>
    IdentityFile ~/.ssh/roadmap_server_key_1
    IdentitiesOnly yes

Host my-remote-server-key2
    HostName <your-server-ip>
    User <your-server-user>
    IdentityFile ~/.ssh/roadmap_server_key_2
    IdentitiesOnly yes
```

After saving the file, I could connect with:

```bash
ssh my-remote-server-key1
ssh my-remote-server-key2
```

I used separate aliases so it was obvious which identity file was being used for each connection.

## 6. Optional SSH Hardening

I reviewed the SSH daemon configuration:

```bash
sudo nano /etc/ssh/sshd_config
```

The key settings I checked were:

```text
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin no
```

Then I restarted the SSH service:

```bash
sudo systemctl restart ssh
```

Before disabling password authentication, I made sure key-based access worked in a separate session so I would not lock myself out.

## 7. Stretch Goal: Install `fail2ban`

To help protect the server from brute-force login attempts, I installed `fail2ban`:

```bash
sudo apt update
sudo apt install -y fail2ban
```

Then I created a local configuration file:

```bash
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
```

After reviewing the SSH jail settings, I enabled and restarted the service:

```bash
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
sudo systemctl status fail2ban
```

I confirmed it was active with:

```bash
sudo fail2ban-client status
```

## Result

I successfully configured a remote Linux server so that I could log in with either of these commands:

```bash
ssh -i ~/.ssh/roadmap_server_key_1 <your-server-user>@<your-server-ip>
ssh -i ~/.ssh/roadmap_server_key_2 <your-server-user>@<your-server-ip>
```

I also configured SSH aliases so I could connect with:

```bash
ssh my-remote-server-key1
ssh my-remote-server-key2
```

## Notes

- Only the public keys were copied to the server
- The private keys stayed on my local machine
- No private keys were committed to the repository
- Before submitting, I need to replace placeholders such as `<your-provider>`, `<your-server-user>`, and `<your-server-ip>` with my real values

project url : https://roadmap.sh/projects/ssh-remote-server-setup
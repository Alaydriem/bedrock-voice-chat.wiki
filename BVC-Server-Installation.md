Bedrock Voice Chat utilizes dedicated server component that coordinates player state for all players and transmits message such as Audio packets, player positioning data, and more, and must be installed on a dedicated Linux or Windows computer that is publicly accessible.

> This document outlines the server requirements and details how to install BVC on a Linux server or Docker container. Partner with either our dedicated hosting program or a dedicated system administrator to help you harden your installation and protect it from malicious attacks.

## Bedrock Voice Chat as a Service

Don't want to host BVC on your own? Consider our hosted option, coming soon.

## Promoted Hosting Providers

The following cloud hosting providers provide cost-effective Linux servers for you to run BVC on. If you are looking for a hosting provider, please consider using one of the referral links provided.

- [DigitalOcean](https://m.do.co/c/15e066af535c)

Signing up with Digital Ocean will give you a $200 credit after your first $25 spend, which is nearly 8 months of hosting you can have for free on a 4GB/2vcpu basic node, perfect for servers that don't have many concurrent players online at the same time.

- [Hetzner](https://hetzner.cloud/?ref=StImwLqshuwn)

Hetzner provides a $25 signup credit which you can use immediately

## Recommended Server Sizing

Bedrock Voice chat is _primarily_ CPU bound -- performance issues can generally be solved by increasing the number of CPU cores as opposed to memory. I recommend having at least 2 vcpus for smaller servers, then scaling up from there.

## Linux/Windows Server General Installation

1. Download the bedrock voice chat server for your platform, and upload it to the `/opt/bvc` directory -- creating it if necessary.
2. Procure a domain name, and direct an A record to the IP address of your server. Consider Cloudflare as a free DNS provider, and namecheap as a domain registrar.
3. Procure a TLS certificate via CertBot, WinAcme, or any other ACME provider. 
4. In your directory where the server is downloaded to, create a config.hcl file with the following configuration. Be sure to replace any outlined values:

```
server {
    listen = "0.0.0.0"
    port = 443
    quic_port = 8443
    # This should be the public IP address of yor server
    public_addr = "127.0.0.1"
    tls {
        names = [
            # Outline any and all IP addresses you intend to use, along with any FQDN names you want to use to access BVC.
            # This should include the public IP of your server, and the domain name you want your end users to utilize
            "127.0.0.1",
            "10.57.2.4",
            "10.57.140.181",
            "your-fqdn.com"
        ]
        ips  = [
            # Repeat any IP addresses here
            "127.0.0.1",
            "10.57.2.4",
            "10.57.140.181"
        ]
        # Specify the directory you want BVC to store it's encryption certificates at. I recommend `/opt/bvc/certificates`
        certs_path = "/path/to/certificates/directory"
        # This is the path to your TLS certificate for your FQDN
        certificate = "/path/to/fqdn.com-chain.pem"
        # The path to your key file for your FQDN
        key = "/path/to/fqdn.com-key.pem"
    }

    minecraft {
        # Generate a random 32 byte alphanumeric string for your access Token
        access_token = "your-secret-server-side-token"
        # DO NOT CHANGE THIS VALUE
        client_id = "a17f9693-f01f-4d1d-ad12-1f179478375d"
        # THIS VALUE CAN BE ANYTHING, AND WILL BE DEPRECATED SOON
        client_secret = "azure-client-secret"
    }
}

log {
    level = "info"
    out = "stdout"
}

voice {
    broadcast_range = 32
    crouch_distance_multiplier = 1
    whisper_distance_multiplier = 0.5
}

database {
    scheme = "sqlite3"
    database = "/path/to/bvc.sqlite3"
}
```

5. Create a systemd file to manager the server to /etc/systemd/system/bedrock-voice-chat.service

```
[Unit]
Description=Bedrock Voice Chat Service
After=network.target

[Service]
Type=simple
ExecStart=/opt/bvc/bedrock-voice-chat-server server --config-file /opt/bvc/config.hcl
Restart=always
WorkingDirectory=/opt/bvc

KillSignal=SIGTERM
KillMode=mixed
TimeoutStopSec=5s
[Install]
WantedBy=multi-user.targe
```

And enable it via `systemctl enable bedrock-voice-chat`.

I recommend you also have a timer installed and synced to your BDS restart time.

```
[Unit]
Description=Timer to restart Bedrock Voice Chat at 9AM and 9PM CT daily

[Timer]
OnCalendar=*-*-* 14:00:00
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

> Restarting the server will kick any active clients. Clients can reconnect manually using the refresh button in the BVC client view
> BVC can run indefinitely, however it is recommended to periodically restart it.

Once BVC is running you can inspect the logs via journalctl -xf -u bedrock-voice-chat to ensure it's running, then connect to it from your client.

## Azure Client ID
Bedrock Voice Chat uses a single Microsoft OAuth2 client for authentication. In your server config you MUST use `a17f9693-f01f-4d1d-ad12-1f179478375d` to validate players.

Here are the permissions that will be requested.
<img width="1001" height="167" alt="Screenshot 2026-01-13 at 11 10 24" src="https://github.com/user-attachments/assets/9e60b5ea-4902-4516-b23b-b8a0e2db2154" />

## Player Allowlist

Bedrock Voice Chat by default has a deny-all approach - only users who BDS sends over can login and connect to voice chat. #64 will enable a cli tool to add users to the initial allow list. Until then, you can add users to the allow list by sending a POST request to your server with the player information:

Be sure to update your hostname, x-mc-access-token, and the player game as it is returned from Xbox Live services
```
curl  -X POST \
  'https://your.server.hostname.com/api/position' \
  --header 'Content-Type: application/json' \
  --header 'Accept: application/json' \
  --header 'X-MC-Access-Token: <your-x-mc-access-token>' \
  --data-raw '{
  "game": "minecraft",
  "players": [
    // Repeat this block for each player
    {
      "name": "Player1",
      "dimension": "overworld",
      "coordinates": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "orientation": {
        "x": 0,
        "y": 120
      },
      "deafen": false
    },
    {
      "name": "Player2",
      "dimension": "overworld",
      "coordinates": {
        "x": 0.0,
        "y": 0.0,
        "z": 0.0
      },
      "orientation": {
        "x": 0,
        "y": 120
      },
      "deafen": false
    },
  ]
}'
```
## Docker Installation
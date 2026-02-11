# Brief
Xenon's main egress traffic uses the [httpx](https://github.com/MythicC2Profiles/httpx) c2 profile. It is a c2 communication container for HTTP(S) with customizable traffic.

# Setup
Setting up a malleable HTTP(S) profile can be a bit confusing at first, but after you do it a couple of times the process is easy and repeatable.
First you must understand that each C2 profile (httpx, smb, etc) are containers that are installed separately from Xenon.

Okay, let's assume you installed Xenon and HTTPX container... What do you do next?

## Configure HTTPX Listeners
1. You will want to browse to Installed Services -> C2
2. Now go to "httpx" service and click on the paperclip📎icon -> edit `config.json`
<img width="2432" height="1257" alt="image" src="https://github.com/user-attachments/assets/9cb36b05-4972-4a25-a28b-2cba2f2c7658" />

You will see something like this:
```json
{
    "instances": [
        {
            "port": 82,
            "key_path": "privkey.pem",
            "cert_path": "fullchain.pem",
            "debug": false,
            "use_ssl": false,
            "payloads": {},
            "bind_ip": "0.0.0.0"
        }
    ]
}
```
3. Edit the JSON for your needs. Typically port 80 & 443 (ssl) like so:
```json
{
    "instances": [
        {
            "port": 80,
            "key_path": "privkey.pem",
            "cert_path": "fullchain.pem",
            "debug": false,
            "use_ssl": false,
            "payloads": {},
            "bind_ip": "0.0.0.0"
        },
        {
            "port": 443,
            "key_path": "privkey.pem",
            "cert_path": "fullchain.pem",
            "debug": false,
            "use_ssl": true,
            "payloads": {},
            "bind_ip": "0.0.0.0"
        }
    ]
}
```
And click Submit to change the configuration of the HTTPX container.
## Create Traffic Profile Instance Preset
The best way to use the HTTPX container is to create saved "instances", basically a preset profile. Then you can just select them when building a new Xenon payload.
1. In the same view go to "httpx" service and click on the floppy disk 💾 icon.
2a. You can modify the profile settings like `callback_domains`, `callback_interval`, etc.
2b. More importantly, this is where you upload your JSON or TOML malleable traffic profile.
<img width="2301" height="1175" alt="image" src="https://github.com/user-attachments/assets/70289dfc-eaa6-40e2-8e39-fcc3d53fe8ef" />
3. Click Create to save instance

### Profiles
There are a few JSON examples in the Xenon project [here](https://github.com/MythicAgents/Xenon/tree/main/malleable-profile-examples).
You can customize what `GET` and `POST` requests look like with uris, headers, message location, transformations (xor, append, prepend), etc.
This gives you fine grain control over the HTTP(S) traffic coming from the Xenon agent.

## Apply to Agent
Okay so you have an instance created for your traffic profile. Now you are ready to apply it to an agent.
1. Go through the Xenon build process until you reach "Select C2 Profiles to Include"
2. Make sure httpx is selected and click "Include Profile"
3. Then you will have a dropdown where you can select your preconfigured instance
<img width="2430" height="1258" alt="image" src="https://github.com/user-attachments/assets/c10fa1e8-a647-4158-883b-a6d90fe6984d" />
4. Double check everything looks good and create the payload!
# Brief
Xenon's main egress traffic uses the [httpx](https://github.com/MythicC2Profiles/httpx) c2 profile. It is a c2 communication container for HTTP(S) with customizable traffic.
> [!WARNING]
> You must understand these profiles allow you to customize traffic ONLY, not agent behavior like in Cobalt Strike.

# Setup
Setting up a malleable HTTP(S) profile can be a bit confusing at first, but after you do it a couple of times the process is easy and repeatable.
First you must understand that each C2 profile (httpx, smb, etc) are containers that are installed separately from Xenon.

Okay, let's assume you installed Xenon and HTTPX container... What do you do next?

## Configure HTTPX Listeners
1. You will want to browse to Installed Services -> C2
2. Now go to "httpx" service and click on the paperclip📎icon -> edit `config.json`
<img alt="image" src="https://github.com/user-attachments/assets/8901c7b5-be13-4c5b-b7cd-ebabc3d5a557" />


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
2. You can modify the profile settings like `callback_domains`, `callback_interval`, etc.
3. More importantly, this is where you upload your JSON or TOML malleable traffic profile.
<img alt="image" src="https://github.com/user-attachments/assets/70289dfc-eaa6-40e2-8e39-fcc3d53fe8ef" />
4. Click Create to save instance

## Profiles
There are a few JSON examples in the Xenon project [here](https://github.com/MythicAgents/Xenon/tree/main/malleable-profile-examples).
You can customize what `GET` and `POST` requests look like with uris, headers, message location, transformations (xor, netbios, append, prepend), etc.
This gives you fine grain control over the HTTP(S) traffic coming from the Xenon agent.

> [!WARNING]
> Some features of HTTPX are *not* currently supported in Xenon.
> If you try to use unsupported httpx features in your malleable profile config, it will either **not work** or **break stuff**.

Unsupported features:
* POST payload location (only body is supported)

### Multiple Callback Domains
This C2 Profile allows you to specify multiple callback domains, such as: `["https://redirector1.com", "https://redirector2.com:8443"]`.

### Domain Rotation
With multiple callback domains, you need to specify some way of rotating between them. This profile currently offers two options:
* `round-robin` - each request goes to the next domain in the list and circles back around
* `fail-over` - the first domain is used until it hits a certain number of failed messages, then it moves to the next one
* `random` - obvious

### Agent Configuration
Your agent configuration can be specified via either TOML or JSON files. These are uploaded with a payload's build and have their own `name`.
The `name` of this specification is how the C2 server keeps track of all the variations and makes sure that GET/POST requests are associated properly.

Full examples in JSON and TOML can be found on the examples sub-page.

#### Transforms

The agent configuration allows you to specify a series of transforms for what happens when a client sends a message to the server and when the server responds.
The current set of available transforms is as follows:

* base64 / base64url
* append / prepend
* xor
* netbios / netbiosu


#### Message Location

The last thing you have to configure as part of your agent configuration, and the most important, is the location of the message. This can be one of the following:

* cookie
* query
* header
* body

If you specify `cookie`, `query`, or `header`, then you also need to specify a `name` to go along with it.

#### Headers

You can also specify for the client and server messages any specific headers you want to set and their values

#### Parameters

For client messages, you can also specify a set of query parameters to include.

## Apply to Agent
Okay so you have an instance created for your traffic profile. Now you are ready to apply it to an agent.
1. Go through the Xenon build process until you reach "Select C2 Profiles to Include"
2. Make sure httpx is selected and click "Include Profile"
3. Then you will have a dropdown where you can select your preconfigured instance
<img alt="image" src="https://github.com/user-attachments/assets/c10fa1e8-a647-4158-883b-a6d90fe6984d" />
4. Double check everything looks good and create the payload!

## Resources
* [Tyche](https://github.com/Whispergate/Tyche) - Tyche is a Mythic HTTPX Profile Generator used to create Malleable C2 Profiles. 
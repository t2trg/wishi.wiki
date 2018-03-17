# Logistics
Time: March 17th & 18th, 9:00AM - late (London time)

Location: IETF meeting hotel (Hilton Metropole, London). Room "Sovereign"

Remote participation: https://jitsi.tools.ietf.org/t2trg-wishi-hackathon-ietf101

Etherpad: https://etherpad.tools.ietf.org/p/notes-t2trg-wishi-hackathon-ietf101

Hackathon official Meetecho: https://sandringham.conf.meetecho.com/q-meetecho/login.jsp?event=hackathon

# Rough time plan

## Saturday 17th

| time     |  activity          |
|----------|--------------------|
| 9:00     | Setting up things  |
| 11:00    | First demos of what existing things we have. Discussion on what things we can make work together |
| 12:00 -> | Hacking  ...       |
| 12:30    | Lunch (on-site, but may reduce activity temporarily) |
| early afternoon? | DNS-SD testing? |


## Sunday 18th

| time     |  activity          |
|----------|--------------------|
| 9:00     | Hacking continues  |
| 12:30    | lunch              |
| 15:00    | Wrap-up, demos, presentations |
| 16:00    | Hackathon ends     |


# Network

## Local Wi-Fi

SSID: WISHI

Password: WISHI123

IP: 10.10.0.0/22

# Resources
## Thing Directory
198.199.108.148:8080

# Tools used in Hackathon

## CoAP clients 
Copper CoAP client for Firefox: https://addons.mozilla.org/fi/firefox/addon/copper-270430/

Requires older version of Firefox: https://support.mozilla.org/en-US/kb/install-older-version-of-firefox

## LwM2M servers and clients

Leshan: https://www.eclipse.org/leshan/

(see more at https://github.com/t2trg/wishi/wiki/Implementations#oma-lightweightm2m)

## Validators

WoT TD validator: http://plugfest.thingweb.io/playground/

# Proto setups

## LwM2M WoT TD mapping proto

Idea: Make WoT servient interact with standard LwM2M client by generating WoT TD(s) out of LwM2M clients registered to LwM2M server. 

Leshan LwM2M server: `coap://[2001:67c:1230:100:1c0a:ab5:df8e:e977]`

Web interface: `http://[2001:67c:1230:100:1c0a:ab5:df8e:e977]:8080/`

Leshan Client: `coap://[2001:67c:1230:100:1c0a:ab5:df8e:e977]:51234`

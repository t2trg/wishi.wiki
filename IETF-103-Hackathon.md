# Logistics

TBD


# Resources

## Thing Directory

http://129.192.70.97:8080/ - Thingweb Directory hosted by Ericsson, accessible from Internet. TDs generated from LwM2M devices are registered here.

For debugging, snapshot of the output: http://129.192.70.97/tdir-log.txt

## LwM2M management server

Leshan LwM2M management server: `coap://129.192.70.97`

Web interface: http://129.192.70.97:8081/

Debug output: http://129.192.70.97/leshan-log.txt

# Tools used in Hackathon

## CoAP clients 
Copper CoAP client for Firefox: https://addons.mozilla.org/fi/firefox/addon/copper-270430/
Requires older version of Firefox: https://support.mozilla.org/en-US/kb/install-older-version-of-firefox

## LwM2M servers and clients

Leshan: https://www.eclipse.org/leshan/

(see more at https://github.com/t2trg/wishi/wiki/Implementations#oma-lightweightm2m)

## OCF Devices

TBD

## Validators

WoT TD validator: http://plugfest.thingweb.io/playground/

# Proto setups


## LwM2M WoT TD mapping proto

Idea: Make WoT servient interact with standard LwM2M client by generating WoT TD(s) out of LwM2M clients registered to LwM2M server. Annotate the TD with iotschema.org semantics.

See [resources above](#resources) for TDir and LwM2M MS addresses.

Leshan Client: TBD


## Some Exposed Things 

https://github.com/mjkoster/wot-plugfest/tree/master/wishi-103/TD

These are reachable over the internet except for the hue light, which is an example of a TD that can be used by node-wot
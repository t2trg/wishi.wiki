# Logistics

When: November 16th (9:00-22:00) and 17th (9:00-16:00), 2019.

Where: IETF venue

Room: TBD

Remote participation: https://meet.jit.si/t2trg-wishi-hackathon-ietf106

Notes: https://etherpad.tools.ietf.org/p/notes-t2trg-wishi-hackathon-ietf106

**Planned hacking topics**: see [hackathon planning page](https://github.com/t2trg/wishi/wiki/Preparation:-Hackathon-Planning#planned-hacking-topics)


# Proto setups

## YOUPI

YOUPI is a way to add information to a yang model in order to be able to parse
binary information and to convert it to another type like JSON or CBOR. It is
possible to add semantic information as well, so that JSON-LD is generated.

To play with this, you can see the [example.json][1] file which contains base64 encoded binary data and base64 encoded yang model. Please
refer to [device.yang][2] for yang file example.

Example invocation:

```sh
curl -u ietf:t2trg --basic https://youpi-demo.acklio.app:8443/process -d @./examples/youpi/example.json
```

After the hackathon a [draft][3] was made to describe the YOUPI format. It is still quite new, but anyone interested in the idea can contribute there by creating issue or proposing changes.

[1]: https://github.com/Acklio/wishi/blob/add-youpi-examples/examples/youpi/example.json
[2]: https://github.com/Acklio/wishi/blob/add-youpi-examples/examples/youpi/device.yang
[3]: https://github.com/Acklio/youpi-draft

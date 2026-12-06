<!-- regenerate: off -->

# The bp7.arpa Zone and SVCB Discovery for IPN Nodes

This individual Internet-Draft explores one option for BPv7 discovery.
A BP Agent derives an SVCB query from an IPN destination. The answer can
advertise the node itself or a relay that accepts bundles for it. The
draft proposes `tcpclv4` to advertise the transport and an optional
`bp-node-id` to identify the BP peer expected at each offered endpoint.

* [Editor's Copy](https://ekline.github.io/draft-dtn-ipn-arpa/#go.draft-ek-dtn-ipn-arpa.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-ek-dtn-ipn-arpa)
* [Individual Draft](https://datatracker.ietf.org/doc/html/draft-ek-dtn-ipn-arpa)
* [Compare Editor's Copy to Individual Draft](https://ekline.github.io/draft-dtn-ipn-arpa/#go.draft-ek-dtn-ipn-arpa.diff)


## Contributing

See the
[guidelines for contributions](https://github.com/ekline/draft-dtn-ipn-arpa/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).


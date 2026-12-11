# Lagoon

[![License](https://img.shields.io/badge/License-Free%20to%20use-blue.svg)](LICENSE)

Lagoon is a web console for Apache Kafka. Search messages, manage your clusters and catch problems early with built-in
alerting. Single sign-on, roles and an audit log keep every change secure and traceable. It ships as a single Docker image.

---

## Quick start

```bash
docker run -p 127.0.0.1:8080:8080 \
  -e LAGOON_CLUSTERS_0_NAME=production \
  -e LAGOON_CLUSTERS_0_BOOTSTRAPSERVERS=kafka:9092 \
  -e LAGOON_ACCESS_ANONYMOUSROLE=VIEWER \
  -e LAGOON_ALLOWEDHOSTS_0=localhost \
  ghcr.io/pinchbyte/lagoon
```

Without a login the console shows nothing, unless `LAGOON_ACCESS_ANONYMOUSROLE` opens it: `VIEWER` lets everyone who
can reach it read every message. Fine on your own machine: the port is only open on this machine (`127.0.0.1`), and
`LAGOON_ALLOWEDHOSTS_0=localhost` makes the console answer only to `localhost`, so a web page can't reach it through
another name (DNS rebinding); elsewhere, configure a login (see the [documentation](https://lagoon.pinchbyte.com/docs/)).

Open http://localhost:8080. To try it without a Kafka of your own, [Getting started](https://lagoon.pinchbyte.com/docs/getting-started/)
has a compose file with a Kafka and Lagoon to copy.

---

## Documentation

Everything else (configuration, roles and login, searching, formats and masking, alerting, Kubernetes and operations)
is in the documentation: https://lagoon.pinchbyte.com/docs/

## License

Lagoon is proprietary software, free for anyone to use, also commercially and in production; its source code is not
public. Some features may need a paid license later. The terms are in [LICENSE](LICENSE) (the Lagoon License).

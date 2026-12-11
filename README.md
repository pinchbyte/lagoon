# Lagoon

[![License](https://img.shields.io/badge/License-Free%20to%20use-blue.svg)](LICENSE)

Lagoon is a full-featured web console for Apache Kafka: search, inspect and manage your clusters from one place.
Role-based access, alerting and multi-cluster support, shipped as a single Docker image with no extra infrastructure.

## Quick start

```bash
docker run -p 127.0.0.1:8080:8080 \
  -e LAGOON_CLUSTERS_0_NAME=production \
  -e LAGOON_CLUSTERS_0_BOOTSTRAPSERVERS=kafka:9092 \
  -e LAGOON_ACCESS_ANONYMOUSROLE=VIEWER \
  -e LAGOON_ALLOWEDHOSTS_0=localhost \
  ghcr.io/pinchbyte/lagoon
```

Open http://localhost:8080.

This example is for local use only: it gives read access without a login. For any other setup, configure a login
(see the [documentation](https://lagoon.pinchbyte.com/docs/)).

No Kafka cluster at hand? [Getting started](https://lagoon.pinchbyte.com/docs/getting-started/) has a Compose file
with Kafka and Lagoon.

## Documentation

https://lagoon.pinchbyte.com/docs/

## License

Lagoon is proprietary software, free to use, including commercially and in production. See [LICENSE](LICENSE).

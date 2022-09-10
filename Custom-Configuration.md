Testcontainers .NET supports various configurations to set up your test environment. It automatically discovers the Docker environment and applies the configuration. Set or override the default values either with the Testcontainers [properties file][c7974896] (`~/testcontainers.properties`) or with environment variables. If you prefer to configure your test environment at runtime, set or override the configuration through the `TestcontainersSettings` class. The following configurations are available:

| Properties File         | Environment Variable                   | Description                                                                                     |
|-------------------------|----------------------------------------|-------------------------------------------------------------------------------------------------|
| `docker.config`         | `DOCKER_CONFIG`                        | The directory path that contains the Docker configuration (`config.json`) file.                 |
| `docker.host`           | `DOCKER_HOST`                          | The Docker daemon socket to connect to.                                                         |
| `docker.auth.config`    | `DOCKER_AUTH_CONFIG`                   | The Docker configuration file content (GitLab: [use statically-defined credentials][e18c0570]). |
| `docker.cert.path`      | `DOCKER_CERT_PATH`                     | The directory path that contains the client certificate (`{ca,cert,key}.pem`) files.            |
| `docker.tls`            | `DOCKER_TLS`                           | Enables TLS.                                                                                    |
| `docker.tls.verify`     | `DOCKER_TLS_VERIFY`                    | Enables TLS verify.                                                                             |
| `ryuk.disabled`         | `TESTCONTAINERS_RYUK_DISABLED`         | Disables Ryuk (resource reaper).                                                                |
| `ryuk.container.image`  | `TESTCONTAINERS_RYUK_CONTAINER_IMAGE`  | The Ryuk (resource reaper) Docker image.                                                        |
| `hub.image.name.prefix` | `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX` | The name to substitute the Docker Hub image name ([image name substitution][90988fee]).         |

[c7974896]: https://docs.oracle.com/cd/E23095_01/Platform.93/ATGProgGuide/html/s0204propertiesfileformat01.html
[e18c0570]: https://docs.gitlab.com/ee/ci/docker/using_docker_images.html#use-statically-defined-credentials
[90988fee]: https://www.testcontainers.org/features/image_name_substitution

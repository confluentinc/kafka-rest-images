# Docker images for Kafka Rest

This repo provides build files for [Kafka-Rest](https://docs.confluent.io/current/kafka-rest/index.html) Docker images.

## Properties

Properties are inherited from a top-level POM. Properties may be overridden on the command line (`-Ddocker.registry=testing.example.com:8080/`), or in a subproject's POM.

- *docker.skip-build*: (Optional) Set to `false` to include Docker images as part of build. Default is 'false'.
- *docker.skip-test*: (Optional) Set to `false` to include Docker image integration tests as part of the build. Requires Python 2.7, `tox`. Default is 'true'.
- *docker.registry*: (Optional) Specify a registry other than `placeholder/`. Used as `DOCKER_REGISTRY` during `docker build` and testing. Trailing `/` is required. Defaults to `placeholder/`.
- *docker.tag*: (Optional) Tag for built images. Used as `DOCKER_TAG` during `docker build` and testing. Defaults to the value of `project.version`.
- *docker.upstream-registry*: (Optional) Registry to pull base images from. Trailing `/` is required. Used as `DOCKER_UPSTREAM_REGISTRY` during `docker build`. Defaults to the value of `docker.registry`.
- *docker.upstream-tag*: (Optional) Use the given tag when pulling base images. Used as `DOCKER_UPSTREAM_TAG` during `docker build`. Defaults to the value of `docker.tag`.
- *docker.test-registry*: (Optional) Registry to pull test dependency images from. Trailing `/` is required. Used as `DOCKER_TEST_REGISTRY` during testing. Defaults to the value of `docker.upstream-registry`.
- *docker.test-tag*: (Optional) Use the given tag when pulling test dependency images. Used as `DOCKER_TEST_TAG` during testing. Defaults to the value of `docker.upstream-tag`.
- *docker.os_type*: (Optional) Specify which operating system to use as the base image by using the Dockerfile with this extension. Valid values are `ubi9`. Default value is `ubi9`.
- *CONFLUENT_PACKAGES_REPO*: (Required) The Confluent Platform RPM repository the image installs packages from, in the form `https://packages.confluent.io/rpm/<major>.<minor>`. Example: `https://packages.confluent.io/rpm/8.4`
- *CONFLUENT_VERSION*: (Required) The full Confluent Platform release version to install. It must match the branch you build. Example: `8.4.1`


## Building

This project builds Docker images with Maven. The image installs Confluent Platform packages from `packages.confluent.io`, and Maven needs Confluent's public Maven repository for the parent POMs.

In the commands below, replace `<version>` with the release you build (for example `8.4.1`) and `<major>.<minor>` with its first two parts (for example `8.4`).

### 1. Switch to a `-post` branch

Build from a release branch whose name ends in `-post`, for example `8.4.1-post`. These match released Confluent Platform versions whose packages are public.

**Do not** build from `master`, `8.x` or `7.x`. These are development branches, and their packages are not public, so the build fails.

If you already have the repository, switch branches:

```
git checkout <version>-post
```

Otherwise, clone it on that branch:

```
git clone --branch <version>-post https://github.com/confluentinc/kafka-rest-images.git
cd kafka-rest-images
```

### 2. Add Confluent's Maven repository to `~/.m2/settings.xml`

This repo's `pom.xml` inherits from `io.confluent:common-docker`, which is published only to `https://packages.confluent.io/maven/`. Add it to `~/.m2/settings.xml`:

```xml
<settings>
  <profiles>
    <profile>
      <id>confluent</id>
      <repositories>
        <repository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>confluent</id>
          <url>https://packages.confluent.io/maven/</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
  <activeProfiles>
    <activeProfile>confluent</activeProfile>
  </activeProfiles>
</settings>
```

### 3. On macOS with Docker Desktop, set `DOCKER_HOST`

Maven's Docker plugins look for the Docker daemon socket at `/var/run/docker.sock`, but Docker Desktop on macOS has it at `~/.docker/run/docker.sock`. When using Docker Desktop on macOS, set `DOCKER_HOST` before building:

```
export DOCKER_HOST="unix://${HOME}/.docker/run/docker.sock"
```

Without it, the build fails with `No <dockerHost> given, no DOCKER_HOST environment variable`.

### 4. Find the Maven profile that builds the image

Depending on the release, the image is built by one of two Maven profiles: `docker-fabric8` (newer releases) or `docker` (older releases). List the ones your branch has:

```
mvn help:all-profiles -N | grep -E 'Profile Id: docker(-fabric8)? ' | sort -u
```

`help:all-profiles` prints every profile defined in this POM and its parents. `-N` stops it from repeating the list for each module, and `grep` keeps only the two profiles that matter here.

- If `docker-fabric8` is listed, use it, even when `docker` is listed too. On those releases the `docker` profile no longer builds images: a build with it reports `BUILD SUCCESS` without creating any. Go to step 5.
- If only `docker` is listed (for example on `8.2.0-post`), use `docker`. On a Mac with Apple Silicon, a Maven build with this profile fails, so skip step 5 and go to [Building without Maven](#building-without-maven-apple-silicon-and-the-docker-profile).

### 5. Build the image

The build needs these settings:

- `CONFLUENT_PACKAGES_REPO` and `CONFLUENT_VERSION` tell the image build which Confluent Platform packages to install. Without them, the package install step inside `docker build` fails.
- `docker.upstream-registry=docker.io/` and `docker.upstream-tag` make the build pull its base image (for example `confluentinc/cp-base-java-micro:8.4.1`) from Docker Hub. Without them, the build looks for the base image in the `placeholder/` registry, which does not exist. Keep the trailing `/`.

With the `docker-fabric8` profile:

```
mvn clean package -P 'docker-fabric8,!docker' -DskipTests \
    -Ddocker.upstream-registry=docker.io/ \
    -Ddocker.upstream-tag=<version> \
    -DCONFLUENT_PACKAGES_REPO='https://packages.confluent.io/rpm/<major>.<minor>' \
    -DCONFLUENT_VERSION='<version>'
```

`!docker` turns the `docker` profile off. Some releases switch it on automatically when `DOCKER_HOST` is set, and it then runs an older plugin next to `docker-fabric8`.

With the `docker` profile, use the same command with `-Pdocker` in place of `-P 'docker-fabric8,!docker'`.

The image is tagged `placeholder/confluentinc/cp-kafka-rest:<version>-ubi9`. Set `-Ddocker.registry=<your-registry>/` to use a different prefix. To check that the image was built and contains the release you asked for, look for the Kafka REST jar of that version in it:

```
docker run --rm --entrypoint ls placeholder/confluentinc/cp-kafka-rest:<version>-ubi9 /usr/share/java/kafka-rest-lib/kafka-rest-<version>.jar
```

It prints the jar's path. If the image is missing, `docker run` fails with `Unable to find image`; if it holds a different release, `ls` fails with `No such file or directory`.

### Building without Maven (Apple Silicon and the `docker` profile)

The `docker` profile uses an older Maven plugin (`dockerfile-maven-plugin`) that does not run on Apple Silicon. A Maven build with it fails with `UnsatisfiedLinkError` and `missing compatible architecture (have 'i386,x86_64', need 'arm64e, arm64e.v1, arm64, arm64')`.

On branches where step 4 lists only `docker`, build the image with `docker build` instead. Maven is not needed, because the Dockerfile only copies files that are already in the repository. Run it from the repository root:

```
cd kafka-rest
docker build -f Dockerfile.ubi9 \
    --build-arg DOCKER_UPSTREAM_REGISTRY=docker.io/ \
    --build-arg DOCKER_UPSTREAM_TAG=<version> \
    --build-arg CONFLUENT_PACKAGES_REPO=https://packages.confluent.io/rpm/<major>.<minor> \
    --build-arg CONFLUENT_VERSION=<version> \
    --build-arg PROJECT_VERSION=<version> \
    --build-arg ARTIFACT_ID=cp-kafka-rest \
    -t placeholder/confluentinc/cp-kafka-rest:<version>-ubi9 .
```

Check the result with the `docker run` command at the end of step 5.

## License

Usage of this image is subject to the license terms of the software contained within. Please refer to Confluent's Docker images documentation [reference](https://docs.confluent.io/platform/current/installation/docker/image-reference.html) for further information. The software to extend and build the custom Docker images is available under the Apache 2.0 License.

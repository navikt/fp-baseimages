# Foreldrepenger Baseimage
Base docker image brukt i alle Foreldrepenger apper.

Vi bygger to [Chainguard OpenJDK JRE-images](chainguard/jre): `jre-25` (gjeldende LTS) og `jre-latest` (nyeste versjon).

## Bygg lokalt
```shell script
docker build -t jre25:lokal ./chainguard/jre
```
## Hvordan ta i bruk base image

### Java
```dockerfile
FROM ghcr.io/navikt/fp-baseimages/chainguard:jre-25
COPY <path-to-jar> app.jar
```
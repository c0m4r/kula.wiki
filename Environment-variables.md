Some settings can be overridden by environment variables.

These can be useful for [docker](https://hub.docker.com/r/c0m4r/kula), but also for quickly changing runtime settings without the use of config file.

- **KULA_DIRECTORY** - overrides storage.directory
- **KULA_LOGLEVEL** - overrides logging.level
- **KULA_LISTEN** - overrides web.listen
- **KULA_PORT** - overrides web.port
- **KULA_MOUNTS_DETECTION** - overrides collection.mounts_detection

Example:

```bash
export KULA_LOGLEVEL="debug"
export KULA_PORT=1234
./kula
```

Or in case of docker:

```bash
docker run --rm -it \
  -e KULA_LOGLEVEL="debug" \
  -e KULA_PORT=1234 \
  --name kula --pid host --network host \
  -v /proc:/proc:ro c0m4r/kula:latest
```
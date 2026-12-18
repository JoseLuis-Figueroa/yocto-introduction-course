# Build Notes

## Toolchain

The project uses the AArch64 GNU cross-toolchain with the `aarch64-linux-gnu-` prefix.

## Clean build and build log

Run these commands in Bash from the `hello-shared` directory. They capture the clean build, compiler version, and build status in `build.log`.

Without logs:
```bash
export CROSS_COMPILE=aarch64-linux-gnu-
make clean
make
```

With logs:
```bash
export CROSS_COMPILE=aarch64-linux-gnu-

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

## Verification commands

Run these commands in Bash from the `hello-shared` directory after the build. They check the target architectures, executable dependencies and runtime path, and the relevant symbols. The output is saved in `verification.txt`.

```bash
{
    printf '%s\n' '=== Artifact architectures ==='
    file hello libmessage.so

    printf '%s\n' '=== Executable dependencies and runtime path ==='
    "${CROSS_COMPILE}readelf" -d hello | grep -E 'NEEDED|RPATH|RUNPATH'

    printf '%s\n' '=== print_message in executable ==='
    "${CROSS_COMPILE}readelf" -Ws hello | grep print_message

    printf '%s\n' '=== print_message and printf in shared library ==='
    "${CROSS_COMPILE}readelf" -Ws libmessage.so | grep -E 'print_message|printf'

    printf '%s\n' '=== Shared library dependencies ==='
    "${CROSS_COMPILE}readelf" -d libmessage.so | grep NEEDED
} 2>&1 | tee verification.txt
```
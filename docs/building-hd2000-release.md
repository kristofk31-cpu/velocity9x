# Building the Intel HD 2000 Windows 98 package

The HD 2000 change is carried by `velocity9x-hd2000-0102.patch`. It adds PCI ID
`8086:0102` to the existing `intel-gma` family and selects the Sandy Bridge
GT1 pixel-shader thread limit. The source change is currently **unbuilt and
untested on an HD 2000**; do not treat the source patch as a working driver.

## Release workflow

The workflow `.github/workflows/build-hd2000-release.yml` builds the complete
`intel-gma` package and attaches a ZIP to an existing GitHub release. It can
run when a release is published or manually against an existing tag.

It intentionally uses a trusted self-hosted Windows x64 runner because the
Windows 98 DDK library is not included in this repository and must not be
committed to the public fork.

Configure the runner with these labels:

- `self-hosted`
- `windows`
- `x64`
- `velocity9x-build`

Install Open Watcom and set the machine environment variable `WATCOM` to its
root directory. Provide a licensed Windows 98 DDK installation with
`lib\win98\DIBENG.LIB`; set `V9X_DDK_ROOT` if it is not at `C:\98DDK`.

Then run **Build Intel HD 2000 release package** from GitHub Actions and enter
the existing release tag (the current test release uses `test`). On success,
the workflow attaches `velocity9x-intel-gma-<tag>.zip` to that release.

A successful compile is not hardware validation. The HD 2000 patch's own
decision record lists the remaining GT1/URB and 16-bit code-segment checks,
and the package still needs to be installed and tested on the actual hardware.

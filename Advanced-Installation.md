## Advanced Installation

The `bootstrap.sh` script supports several environment variables. You can automate script execution by setting any of the following environment variables.

Var | Description | Example Value
--- | --- | ---
`NX_STUDIO` | The ID of your [Studio Project](https://connect.nuxeo.com/).  | `my-studio-project`
`INSTALL_PACKAGES` | Flag to install packages during the image build. | `y` / `n`
`NX_VERSION` | Version of Nuxeo Server to use. Tip: use minor version to install a specific hotfix (e.g. `2025.13`) | `2025`
`NUXEO_PACKAGES` | A space-separated list of additional packages to install. | `nuxeo-drive nuxeo-api-playground`
`FQDN` | The fully-qualified domain name of the installation host.  | `localhost`
`STUDIO_USERNAME` | Your [Studio](https://connect.nuxeo.com/) username. | `username`
`CREDENTIALS` | Your [Studio](https://connect.nuxeo.com/) token.  It is **not advisable** to share this value.  Let the script prompt you for your credentials.  | `s3cret`
`NPD_BRANCH` | The branch of `nuxeo-presales-docker` (NPD) to use (useful when working on NPD) | `master`
`USE_FFMPEG` | Flag to install ffmpeg and its codecs in the custom image. Set to `n` for a faster build if you don't need video conversions. | `n`

You can also generate a shareable command line (which uses the above variables) so that others can run the same setup as you. You can use `info.sh` for this purpose.

### Examples

In this example, the studio project `my-studio-project` is prefilled, bootstrap will not request the value:

```bash
NX_STUDIO=my-studio-project bash -c "$(curl -fsSL https://raw.github.com/nuxeo-sandbox/nuxeo-presales-docker/master/bootstrap.sh)"
```

In this example, the ffmpeg install is skipped as well:

```bash
USE_FFMPEG=n NX_STUDIO=my-studio-project bash -c "$(curl -fsSL https://raw.github.com/nuxeo-sandbox/nuxeo-presales-docker/master/bootstrap.sh)"
```

---

Next: [[Commands|Commands]]

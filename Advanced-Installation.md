## Advanced Installation

The `bootstrap.sh` script supports several environment variables. You are also able to automate script execution by setting the following environment variables.

Var | Description | Example Value
--- | --- | ---
`NX_STUDIO` | The ID of your [Studio Project](https://connect.nuxeo.com/).  | `my-studio-project`
`NX_STUDIO_VER` | The specific version of your project you'd like to use. | `0.0.0-SNAPSHOT`
`INSTALL_PACKAGES` | Flag to install packages during the image build. | `true` / `false`
`NUXEO_PACKAGES` | A space-separated list of additional packages to install. | `nuxeo-drive`
`FQDN` | The fully-qualified domain name of the installation host.  | `localhost`
`STUDIO_USERNAME` | Your [Studio](https://connect.nuxeo.com/) username. | `username`
`CREDENTIALS` | Your [Studio](https://connect.nuxeo.com/) token.  It is **not advisable** to share this value.  Let the script prompt you for your credentials.  | `s3cret`

When `bootstrap.sh` completes, it displays a shareable command line with these values.

### Example

In this example, the environment variables are passed inline and will install `my-studio-project`:

```bash
FQDN=localhost NX_STUDIO=my-studio-project NX_STUDIO_VER=0.0.0-SNAPSHOT bash -c "$(curl -fsSL https://raw.github.com/nuxeo-sandbox/nuxeo-presales-docker/master/bootstrap.sh)"
```

---

Next: [[Commands|Commands]]

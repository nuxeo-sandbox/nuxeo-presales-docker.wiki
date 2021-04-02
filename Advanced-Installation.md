## Advanced Installation

The `bootstrap.sh` script understands several environment variables when running.  To make things easier, the shareable command is displayed at the end of your bootstrap process.  You are also able to automate script execution by setting the following environment variables.

| Key | Description | Example Value |
|-------------- | -------------- | -------------- |
| NX_STUDIO | The ID of your [Studio Project](https://connect.nuxeo.com/).  | my-studio-project |
| NX_STUDIO_VERSION | The specific version of your project you'd like to use. | 0.0.0-SNAPSHOT  |
| NUXEO_PACKAGES | A space-separated list of additional packages to install. | nuxeo-jsf-ui |
| FQDN | The fully-qualified domain name of the installation host.  | localhost  |
| IMAGE_TYPE | The upstream Nuxeo image type: LTS (use 'lts', all lowercase) or Cloud (use 'cloud', all lowercase).  | lts / cloud  |
| WEBUI | Install WebUI package? | y / n |
| STUDIO_USERNAME | Your [Studio](https://connect.nuxeo.com/) username. | username |
| CREDENTIALS | Your [Studio](https://connect.nuxeo.com/) credentials.  It is **not advisable** to share this value.  Let the script prompt you for your credentials.  | s3cret |

### Example

In this example, the environment variables are passed inline and will install `my-studio-project` with the Nuxeo Cloud image.

```bash
IMAGE_TYPE=cloud FQDN=localhost NX_STUDIO=my-studio-project NX_STUDIO_VER=0.0.0-SNAPSHOT WEBUI=y bash -c "$(curl -fsSL https://raw.github.com/nuxeo-sandbox/nuxeo-presales-docker/master/bootstrap.sh)"
```

---

Next: [[Commands|Commands]]

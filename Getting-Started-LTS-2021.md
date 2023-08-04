# Bootstrap

The easiest way to get started is to use the bootstrap script. Run the following
in a terminal:

```shell
bash -c "$(curl -fsSL https://raw.githubusercontent.com/nuxeo-sandbox/nuxeo-presales-docker/lts2021/bootstrap.sh)"
```

# Requirements

The requirements for the bootstrap process are as follows:

* A Nuxeo Online Services account - aka credentials for
  https://connect.nuxeo.com
* A token for Nuxeo Online Services
* Access to the private packages on https://packages.nuxeo.com
* Token Credentials for https://packages.nuxeo.com
* Nuxeo Studio Project ID

# Notes

## Nuxeo Online Services Account

If you do not have a Nuxeo Online Services account already, you may create an
account via the trial registration process available from
[here](https://www.nuxeo.com/downloads/). Hint: this is the account you use to
log into https://connect.nuxeo.com/ and/or https://nuxeo-sso.okta.com/

## Nuxeo Online Services Token

In order for your Nuxeo instance to be able to access your Nuxeo Studio project,
you need to provide a Nuxeo Online Services token. You can manage this
[here](https://connect.nuxeo.com/nuxeo/site/connect/tokens). There are
instructions [here](https://doc.nuxeo.com/n/NkW).

## Nuxeo Docker Image Token

In order to access the Nuxeo Docker image, you need access to the private
artifacts on https://packages.nuxeo.com. Access must be granted to your Nuxeo
Online Services account. If you haven't requested access yet, do so before
running the bootstrap script (contact your Nuxeo representative).

Once you have access to the private artifacts, you need to generate token
credentials:

* Go to https://packages.nuxeo.com/
* Use the "Sign In" link
* Go to https://packages.nuxeo.com/#user/usertoken

You may create tokens, access existing tokens, or reset the token here.  Your
"token name code" is your docker username and your "token pass code" is your
password.

## Nuxeo Studio Project ID

Your Nuxeo Studio Project ID is part of the URL you use the access the project
in Nuxeo Studio. For example:

https://connect.nuxeo.com/nuxeo/site/studio/ide?project=my-cool-project

The Nuxeo Studio Project ID is `my-cool-project` in this case.

## Script Steps

The script will first ask you for your Studio Project ID, version (default is
the snapshot 0.0.0), and configured hostname (default is 'localhost').

Next it will ask you for your credentials to access the private Docker image.
Enter the "token name code" and  "token pass code" generated previously.

The next prompts will ask for your Studio username and Studio token.

Note: If you are on a Mac, you have the option to save your token in your
Keychain.

Once you have entered all the required info, the necessary images will be
downloaded and/or built. This includes Nuxeo, Elasticsearch, MongoDB, and
Kibana. _This may consume a lot of bandwidth and may take a bit of time_. Please
be patient.  At the end of the script, additional instructions will be
displayed.

---

>See Also: [[Advanced Installation|Advanced-Installation]]

Next: [[Configure|Configure]]

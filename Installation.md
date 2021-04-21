This page will help you understand how to install your dev environment.

## Requirements

- Flutter SDK v2.0.0 or higher
- Openssl v1.1.1g or higher

## Before running the code

- To access some features you will need the SignetsAPI certificate, these files are encrypted. To decrypt them you will need to execute the `env_variables.sh` script (only available on the Google Drive of the club), then run:
```sh
chmod +x ./scripts/decrypt.sh
./scripts/decrypt.sh
```

## Run the code

- After cloning the repo, you will have to get the packages and generate the l10n classes. To do that run the following command:
```sh
flutter pub get
```


## Add environment variable for API_KEY
- To add the Google Maps API token and the GitHub API token, you need to rename the file `.env.template` into `.env`.
In the `.env` file, you need to paste the Google Maps API TOKEN and the GitHub API TOKEN.


#### To build the project in release you can refer to [this page](https://github.com/ApplETS/Notre-Dame/wiki/How-to-build-and-release-the-application-manually), Happy coding! 
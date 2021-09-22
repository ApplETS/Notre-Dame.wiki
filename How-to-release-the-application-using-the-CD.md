# Release the application using the CD

The pipeline will release the application when a release (not a prerelease) is published.

## Changelog

By default, the changelog used is stored in the folder `fastlane/metadata` of each platform, but you can configure it using the pipeline! 😄 

Like we said before, the deployment to the store is linked to the publication of a release, and so this is where you can customize the changelog for each language using this template:

```
## English version
Your English changelog here
## End english version

## French version
Your french changelog here
## End french version
```

And when the pipeline will run, it will pick the changelog for each language 🎉 
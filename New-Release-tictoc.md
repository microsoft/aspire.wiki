The following are the steps that need to be taken as part of a new release of .NET Aspire.

## Things to do _before_ release day

* Share steps with validation team on how to acquire the release candidate.
* Define who is writing the blog post for the announcement.
* Ensure the blog post author checks with area owners for features that should be mentioned.
* Start the process of updating the API Docs by using [this template](https://dev.azure.com/msft-skilling/Content/_workitems/create/User%20Story?templateId=39fb91e3-64a2-4c8a-83db-b2bdf3603dd3&ownerId=c4a28f90-17ae-4384-b514-7273392b082b)
* Ensure all features have been signed off in all compliance aspects (privacy, globalization, security, accessibility)

## Things to do on release day

* Generate NuGet API Tokens
* Ship packages to NuGet
    * ServiceDiscovery packages should be shipped with the dotnetframework NuGet org
    * Aspire.* packages should be shipped with the Aspire org token
* Submit a PR to update our supported policy to the [website repo](https://github.com/dotnet/website)
* ~~Submit a PR to update the templates in the relevant Visual Studio versions~~
* Submit a PR in the [dotnet-docker](https://github.com/dotnet/dotnet-docker) repo to update the dashboard Docker image. (Run `dotnet run --project ./eng/update-dependencies -- from-channel 8104 https://github.com/dotnet/aspire` to change it)
* Ship Blog Post
* Ship Api Docs
* Update the aka.ms/aspire/update link to point to latest package version update instructions (which is displayed on banner from the dashboard)
* Merge changes from internal branch (if applicable) and tag the release commit.
* Create a new GitHub release based on that tag.
* Promote the final build to the GA channel so `aspire update --self` works (To do this, run `darc add-build-to-channel --id <BuildID> --channel 'Aspire 9.x GA'`)
* Create a PR to update our https://github.com/dotnet/aspire-samples and https://github.com/dotnet/eshop repositories
* Push all packages to our public dotnet-public repo by queuing a build from [this pipeline](https://dev.azure.com/dnceng/internal/_build?definitionId=931)
* Send a PR into main branch to update Package Validation version to match the published version
* Publish VS Code extension to marketplace
  1. Download aspire-extension VSIX artifact 
  2. Follow [vsce tool publish instructions](https://code.visualstudio.com/api/working-with-extensions/publishing-extension#vsce)
    1. `vsce login microsoft-aspire`
    2. Create PAT and paste in
    3. Run `vsce publish --packagePath {downloadPath}`
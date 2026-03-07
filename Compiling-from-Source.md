## Prerequisites
- [.NET SDK][Dotnet] 10.0 or higher
- Install [Git] or download this repository [manually][RepoClone].

## Steps
### Compiling the CLI application
- Download this repository.
  - `git clone https://github.com/Kaoticz/Json2Sharp`
- Navigate to `Json2Sharp/Json2SharpApp`
  - `cd Json2Sharp/Json2SharpApp`
- Execute `dotnet publish`. Tweak the build with any [compilation flags][DotnetPublishOptions] you want.
  - Adding `-c Release` to your build is strongly encouraged as this will include compiler optimizations into your final binary.
  - For reference, this is the command used to generate the [official builds in this repository][RepoPublish], where `<rid>` is the [Runtime Identifier][DotnetRid].
    - `dotnet publish --self-contained -c Release -r <rid> -o ~/build/Json2Sharp_<rid>`

### Compiling the NuGet package
- Download this repository.
  - `git clone https://github.com/Kaoticz/Json2Sharp`
- Navigate to `Json2Sharp/Json2SharpLib`
  - `cd Json2Sharp/Json2SharpLib`
- Execute `dotnet build`. Tweak the build with any [compilation flags][DotnetBuildOptions] you want.
  - Reference: `dotnet build -p:PackageId=Json2Sharp -p:AssemblyName=Json2Sharp -c Release`
- Execute `dotnet pack`. Tweak the package with any [packaging flag][DotnetPackOptions] you want.
  - Reference: `dotnet pack --include-symbols -p:SymbolPackageFormat=snupkg -p:PackageId=Json2Sharp -p:AssemblyName=Json2Sharp -c Release -o ~/build`

[Dotnet]: https://dotnet.microsoft.com/en-us/download/dotnet
[Git]: https://git-scm.com/downloads
[Fontconfig]: https://www.freedesktop.org/wiki/Software/fontconfig/
[RepoClone]: https://github.com/Kaoticz/Json2Sharp/archive/refs/heads/main.zip
[RepoPublish]: https://github.com/Kaoticz/Json2Sharp/blob/main/.github/workflows/publish_release.yml
[DotnetPublishOptions]: https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-publish
[DotnetBuildOptions]: https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-build
[DotnetPackOptions]: https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-pack
[DotnetRid]: https://learn.microsoft.com/en-us/dotnet/core/rid-catalog
THIS IS A MINIMUM EFFORT FORK of the SDK just to workaround the Serilog old dependencies

Point your project at the local nupkg by adding a local feed:

1. use the checked-in package (or rebuild it, see below)

2. create Nuget.config in your project

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
    <packageSources>
        <add key="local-ipp" value="../QuickBooks-V3-DotNET-SDK/IPPDotNetDevKitCSV3/Code/artifacts/nupkg" />
    </packageSources>
</configuration>
```

3. Then in your csproj:

```
<PackageReference Include="IppDotNetSdkForQuickBooksApiV3" Version="14.7.1.1-css" />
```


## Rebuilding the package

The built package is checked in at `IPPDotNetDevKitCSV3/Code/artifacts/nupkg/`. To rebuild it after changing the SDK:

1. Install the .NET SDK (8.0 or later). The projects target `netstandard2.0`, so any recent SDK works.

2. From the repository root, build the packaging project in Release:

```
dotnet build IPPDotNetDevKitCSV3/Code/Intuit.Ipp.Nupkg/Intuit.Ipp.Nupkg.csproj -c Release
```

   (`./buid.sh` runs the same command and also copies the `.nupkg` to the repository root.)

   The package is written to `IPPDotNetDevKitCSV3/Code/artifacts/nupkg/IppDotNetSdkForQuickBooksApiV3.<version>.nupkg`.

3. Commit the new `.nupkg`. `.gitignore` tracks only `artifacts/nupkg/*.nupkg`, so `artifacts/bin` and `artifacts/obj` stay out of git.

```
git add IPPDotNetDevKitCSV3/Code/artifacts/nupkg
git commit -m "Rebuild nupkg"
```

### Changing the version

The version is set in `IPPDotNetDevKitCSV3/Code/Intuit.Ipp.Nupkg/Intuit.Ipp.Nupkg.csproj`:

```
<PackageVersionSuffix>css</PackageVersionSuffix>
<Version>14.7.1.1-$(PackageVersionSuffix)</Version>
```

Bump the version whenever you rebuild with changes, update the `PackageReference` in consuming projects to match, and delete the old `.nupkg` from `artifacts/nupkg`.

NuGet caches packages by id and version, so a rebuild that keeps the same version is not picked up by projects that already restored it. If you do rebuild without bumping the version, clear the cached copy first:

```
dotnet nuget locals all --clear
```

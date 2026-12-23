# NOMNOM Schema

The manifest items are JSON files that consist of two main models:
- Mod
- Artifact

Mod is the main manifest catlog item, which has Artifacts, that are versioned representations of the actual content for the game.

For Example:
- Mod Xyz.ExampleMod
    - Xyz.ExampleMod-1.11.0
    - Xyz.ExampleMod-1.10.1
    - Xyz.ExampleMod-1.9.9
 
Example in Json:

For The meaning of all data points, please read the schema explanation below this example.
```
{
  "id": "Xyz.ExampleMod",
  "displayName": "Example Mod",
  "description": "Example Mod",
  "tags": [
    "example"
  ],
  "urls": [
    {
      "name": "info",
      "url": "https://github.com/ExampleModder/ExampleMod"
    }
  ],
  "authors": [
    "ExampleModder"
  ],
  "githubOwner": "ExampleModder",
  "githubRepoName": "ExampleMod",
  "autoUpdateArtifacts": "True",
  "isAiAssisted": "False",
  "artifacts": [
    {
      "fileName": "ExampleMod.dll",
      "version": "1.0.0.0",
      "category": "release",
      "type": "plugin",
      "gameVersion": "0.34.2",
      "downloadUrl": "https://github.com/ExampleModder/ExampleMod/releases/1.0.0.0/ExampleMod.dll",
      "hash": "sha256:8beea1b9dfea10b55fcffa38c66ca4305157beaeb09b314d87fbfb8f8b99aae9",
      "dependencies": [
        {
          "id": "BepInEx.ConfigurationManager",
          "version": "18.4.1"
        }
      ],
      "incompatibilities": [
        {
          "id": "Xyz.ExampleMod2",
          "version": "1.2.3.4"
        }
      ]
    }
  ]
}
```

This structure allows forming the following relationships:
- Dependency Chains
- Incompatibility Flags
- Add-On-Mod Relationships (such as Voice Packs for WSO Yappinator, or Tacview Asset Packs for modded content, for example)

To contribute your own Mod Manifests, please see [HOW TO CONTRIBUTE MOD MANIFESTS](#how-to-contribute-mod-manifests)

To otherwise contribute to the project, please see [HOW TO CONTRIBUTE ANYTHING ELSE](#how-to-contribute-anything-else)

For a raw overview of the Schema, please check [Validation Schema.](../ValidationSchema.json)

For full detailed overview of the Schema, please continue reading.

## Mod Object Properties


### id

- REQUIRED
- Format: string
- IDEALLY, This should be the AssemblyName of the BepInEx Plugin DLL
- The name of your JSON file should also match the value of this property
- If the Mod is not a BepInEx Plugin, but rather a content or utility, it should conform to this structure:

    ```"ModAssemblyName.UniqueRelevantString"```

    e.g

    ```"NOBlackBox.VanillaTacviewAssetPack"```

### displayName

- REQUIRED
- Format: string
- This is the Human Readable Name of the Mod

### description

- REQUIRED
- Format: string
- This is a brief descritpion of what the Mod does

### tags

- Format: array of strings
- different tags, sucha as "QoL","Art","Aircraft","Terrain","Flavor","Server"

### urls

- REQUIRED
- Format: Array of Objects
```
name : category of the url. an "info" url is mandatory, other arbitrary category names can be added
url : the actual URL
```
- You can attach urls relevant to your mod or yourself as the author.


### authors

- Format: array of strings
- this should be a list of authors who created the Mod

### isClientOrServer

- Format: string, possible values: `Client`,`Server`,`Both`
- Whether the mod is Client Side, Server Side, or works in Both cases.
  - e.g. NOBlackBox works both on Clients and Servers 

### githubOwner

- REQUIRED IF:
     YOU WANT YOUR MOD MANIFEST TO BE AUTO-UPDATED BY NOMNOM
- Format: string
- the name of GitHub Account or GitHub Organization that owns the repository where Releases are published

### githubRepoName

- REQUIRED IF:
     YOU WANT YOUR MOD MANIFEST TO BE AUTO-UPDATED BY NOMNOM
- Format: string
- the name of GitHub repository where Releases are published

### autoUpdateArtifacts

- REQUIRED IF:
     YOU WANT YOUR MOD MANIFEST TO BE AUTO-UPDATED BY NOMNOM
- Format: string
- "True" if you want Auto Updates Enabled, "False" if Disabled

### isAiAssisted

- REQUIRED IF:
     YOUR MOD WAS CREATED WITH SUBSTANTIAL AI ASSISTANCE
- Format: string, possible values: `"True"`, `"False"`
- Declares whether the mod was created with substantial generative or agentic AI assistance for transparency, as mandated by the [Mod Submission Acceptance Policy (Section 1.2)](../README.md#1-source-code-availability-and-ai-assistance-declaration-mandate).
- If the mod was created without substantial AI assistance, specify `"False"` (or omit).
- **Compliance & Enforcement:** As outlined in the policy, failure to self-declare AI assistance may result in NOMNOM maintainers retroactively marking the mod as AI-assisted upon discovery of supporting evidence. Repeated failure to self-declare may lead to the mod being delisted and future submissions declined.

### releaseTagPrefix

- OPTIONAL
- Format: non-empty string
- Limits automatic discovery to release tags starting with this exact, case-sensitive prefix. The prefix is removed before parsing the remaining tag as a numeric version.
- For example, `"releaseTagPrefix": "NuclearUnits-v"` selects `NuclearUnits-v1.2.2` and records version `1.2.2`. Tags for other mods are ignored. The remainder must be a valid .NET version, such as `1.2.2`; do not append prerelease suffixes. GitHub's prerelease flag still determines the artifact category.
- When omitted, the updater retains its existing tag cleanup (`v`, `-pre` and `_IL2CPP`).

### releaseAssetName

- OPTIONAL
- Format: non-empty string
- Selects the release asset with this exact, case-sensitive filename instead of the first release asset. This is a literal filename, not a wildcard or regular expression.
- For example, `"releaseAssetName": "NuclearUnits.zip"` selects that file regardless of asset order. Use the same filename across this mod's releases; each release has its own download URL.
- If the named file is missing, the release is skipped with a warning. The updater does not fall back to another asset. Releases with no assets are also skipped.
- When omitted, the updater retains first-asset selection.

### downloadCountOffset

- OPTIONAL
- Format: non-negative integer
- Added to the download count NOMNOM reads from GitHub. Use it to keep downloads that GitHub no longer reports, for example after a release asset was replaced or deleted: GitHub starts a new asset's counter at zero.
- For example, a mod whose assets had 900 downloads before they were re-uploaded can set `"downloadCountOffset": 900`. Its download count is then 900 plus the downloads of its current assets.
- When omitted, the download count is the GitHub total alone.

### Shared release repository example

Each mod still has its own manifest, ID and independently versioned package. Multiple mods can share a GitHub publishing repository by configuring both selectors:

```json
{
  "githubOwner": "example-author",
  "githubRepoName": "NuclearOption-Releases",
  "autoUpdateArtifacts": "True",
  "releaseTagPrefix": "NuclearUnits-v",
  "releaseAssetName": "NuclearUnits.zip"
}
```

This is an excerpt, not a complete manifest. A second mod can point at the same repository with `"releaseTagPrefix": "NuclearSounds-v"` and `"releaseAssetName": "NuclearSounds.zip"`. Its releases and versions remain separate. Use distinct prefixes so a release cannot belong to multiple mods.

The generated artifact format is unchanged. Its version, filename, download URL, hash and download count come from the selected release/asset. Existing manifests need no changes. These selectors do not change source availability, licensing or other acceptance requirements.

## Artifact Object Properties

### type

- REQUIRED
- Format: string
- type of Mod. currently considering following types to be supported:
    - plugin: BepInEx Plugin
    - addOn: Add-On or extension for another Mod, such as a voice or texture pack etc.

### fileName

- REQUIRED
- Format: string
- name of the actual downloadable content file. Should be an archive, such as zip, rar, 7z.

### downloadUrl

- REQUIRED
- Format: string url
- download url to the latest release

### gameVersion

- REQUIRED
- Format: Version as string
- This is the latest game version the mod supports e.g. ```"0.32"```

### version

- REQUIRED
- Format: Version as string
- THIS MUST MATCH THE VERSION IN THE DLL IN ITS METADATA IF Artifact Type = MOD

### category

- REQUIRED
- Format: string
- This is the category if the release e.g. Release or Pre-Release
- This is to allow users to optionally download a perhaps Unstable Pre-Release, or get the latest stable version.

### hash

- REQUIRED
- Format: string
- This is the file hash of the github release file the downloadUrl is pointing at
- It can be acquired from the github release's page, looks something like "sha256:very long hex string"
- please include the full value, use the "copy to clipboard" button thats right beside it, and paste it into your manifest

### extends

- REQUIRED IF
    - CATEGORY IS addOn
- Format: Object
```
id : Mod id as string
version : Mod version as string
```
id must be the known Mod id of the mod this extends, as seen in the Manifest

version must be the minimum version this extension is compatible with

### dependencies

- REQUIRED IF
    - MOD HAS DEPENDENCIES
- Format: Array of Objects
```
id : Mod id as string
version : Mod version as string
```
id must be the known Mod id of the mod this depends on, as seen in the Manifest

version must be the minimum version this extension is compatible with

### incompatibilities

- REQUIRED IF
    - MOD IS KNOWN TO BE INCOMPATIBLE WITH OTHER MODS
- Format: Array of Objects
```
id : Mod id as string
version : Mod version as string
```
id must be the known Mod id of the mod this is incompatible with, as seen in the Manifest

version must be the latest known version this mod is incompatible with

## HOW TO CONTRIBUTE MOD MANIFESTS

Before you proceed, please ensure you familiarize yourself with the [manifest structure](#nomnom-schema), including [mod](#mod-object-properties) and [artifact](#artifact-object-properties) object properties.

1. Fork the repository
2. Create your own mod manifest(s) in the modManifests directory, based on the schema described above
3. Submit a Pull Request to ```main``` branch
4. Github Actions Workflow will validate the Schema and Content, then declare the Pull Request allowed to merge if successful
5. A Human will review and approve the merge if no additional issues found

## HOW TO CONTRIBUTE ANYTHING ELSE
1. Fork the repository (check fork all branches)
2. Check out the ```dev``` branch to make sure you are working on the correct branch
3. Submit a Pull Request WITH DETAILED EXPLANATION of your changes to the ```dev``` branch
4. Your Pull Request will be discussed and approved to merge if appropriate

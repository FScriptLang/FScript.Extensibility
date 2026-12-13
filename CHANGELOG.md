# Changelog

## [Unreleased]

## [3.0.1]

- Use the FSharp.Core version supplied by .NET SDK 11.0.101 to avoid assembly version warnings when compiling scripts with providers.
- Link agent development guidance to the organization Playbook.

**Full Changelog**: https://github.com/FScriptLang/FScript.Extensibility/compare/3.0.0...3.0.1

## [3.0.0]

- Replace provider spawning and awaiting APIs with cancellable asynchronous operations in SDK 3.
- Restrict NuGet publishing to the release environment and keep pull-request validation credential-free.
- Build and test the SDK with .NET 11 while preserving the netstandard2.1 library target and public API.
- Update repository metadata and future release links for FScriptLang while retaining Magnus Opera NuGet package identity.

**Full Changelog**: https://github.com/FScriptLang/FScript.Extensibility/compare/2.0.0...3.0.0

## [2.0.0]

- Publish NuGet releases through GitHub Actions trusted publishing.
- Add named generic opaque host types and scoped provider workers in the SDK 2.0 contract.

**Full Changelog**: https://github.com/MagnusOpera/FScript.Extensibility/compare/1.0.0...2.0.0

## [1.0.0]

- Provide stable extension contracts, attributed CLR types, typed function helpers, and opaque callback and task handles.

**Full Changelog**: https://github.com/MagnusOpera/FScript.Extensibility/compare/d32494b50c5f9ffb15d9327344775260eda8c54b...1.0.0


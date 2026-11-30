# Dignite.Abp.BlobManagement

Blob Management for ABP Framework (LGPL-3.0-only): the tenant's BLOB containers, managed. An **infrastructure module,
not an application**: a BLOB storing provider with a ledger. Business systems keep their bytes in it - as BLOBs under
a name, or as files by id, filed in directories - and the module writes a descriptor for each, from which come the
tenant's allocation, the usage figures and a page an administrator reads. It serves business systems and has no
business rules: a business system builds its own file UI, decides what its user may do, and calls the module as a
client - from its back end, and for its browser through a ticket or a link the module signs. The one thing a user
changes here is the directories of a container, by permissions put on the container. Hostable in an application's own
process or once as its own service. It is not a cloud drive: no personal drives, no sharing a file with someone
(ABP's File Management does that; this module does not compete with it).

The module was compared with the open-source storage services in its position (Supabase Storage, Nhost, Appwrite,
UploadThing and others) in [`dev-docs/peer-comparison.md`](dev-docs/peer-comparison.md) (2026-11-14), and changes in the
order decided there. Done: every file has a BLOB of its own - content is no longer shared between files; the bytes
go out through ASP.NET Core's `FileStreamResult`, with ranges; the anonymous addresses are rate-limited by ASP.NET
Core's limiter; an upload is buffered in memory up to 64 KB and in a temporary file beyond (blob-storing's
`BlobStreamBuffering.CopyToSeekableAsync`).
How a business system integrates is in
[`dev-docs/business-system-integration-decision.md`](dev-docs/business-system-integration-decision.md) (2026-11-14:
three layers of credentials - the client token, upload tickets and read links, public addresses; a file, not its
container, is public; `/blobs`), which replaces part of
[`dev-docs/positioning-decision.md`](dev-docs/positioning-decision.md) (2026-11-13: what the module
is for, who calls it, usage; the user-facing file API and restricted directories removed), which narrows
[`dev-docs/blob-management-decision.md`](dev-docs/blob-management-decision.md) (the redesign of 2026-11-12: one
edition, one kind of container, the names). What they kept of the storage tier was decided in
[`dev-docs/drive-decision.md`](dev-docs/drive-decision.md), which is history and keeps the names the module had then
(`Dignite.Drive.*`, Drive Pro); the plan it followed is
[issue #379](https://github.com/dignite-projects/abp-modules/issues/379). What a descriptor is today - hard-deleted,
saved over in place, the BLOB API and the file API as integration services - was decided in
[`dev-docs/design-review-decision.md`](dev-docs/design-review-decision.md) (2026-11-22), which amends the records above
where it says so at their tops.

**What is built**

- Storage: `FileDescriptor`, `FileDescriptorManager` (detect, hash, save, compensate) and
  `UseBlobManagementContainer`, with EF Core and MongoDB; the tenant allocation (`BlobManagementFeatures`,
  `BlobManagementUsageManager`); the container presets (`Use…Preset`; the images preset stores a JPEG as lossy
  WebP and a PNG as lossless WebP, upright, unless the PNG is small, 16-bit or animated - each by the container's
  declaration, which `FileDescriptorManager` reads on the upload to name the BLOB), and the startup checks (`BlobManagementContainerValidator`); containers are declared in code only, with
  `UseBlobManagementContainer` beside the storage provider, never in `appsettings.json` (removed 2026-11-21: a host
  cannot be without code anyway, since the provider is configured in code);
  `IBlobManagementBlobService` with its in-process implementation, and the provider (`BlobManagementBlobProvider`,
  `UseBlobManagement`); the BLOB API, an ABP integration service (`IBlobManagementBlobIntegrationService`,
  `BlobManagementBlobIntegrationController` at `integration-api/blob-management/blobs`,
  `BlobManagementBlobIntegrationService`, `BlobManagementClientChecker`) and its C# client proxies
  (`RemoteBlobManagementBlobService`); public reads with sizing at `/blobs` of the files marked public
  (`FileDescriptor.IsPublic`; `BlobManagementPublicController`, `BlobManagementPublicAppService`,
  `IBlobManagementPublicUrlBuilder`). The public read and the read with a link share `BlobManagementFileReadController`:
  conditional and range requests are ASP.NET Core's `FileStreamResult`'s - do not answer them by hand - except a
  matching `If-None-Match` and a `HEAD`, answered before the bytes are opened. The anonymous addresses - public reads,
  uploads, links - name ASP.NET Core rate limiting policies (`BlobManagementRateLimiting`,
  `BlobManagementRateLimiterPolicy`, `BlobManagementRateLimitingOptions`), registered by the HttpApi module and applied
  where the host runs `app.UseRateLimiter()` after routing.
- Files by id, for a business system: `IBlobManagementFileService` (list a place, one file, bytes, store, rename,
  move, mark public, delete; upload tickets and confirmation; read links) with its trusted in-process implementation
  (`BlobManagementFileService`), the file API behind it (`IBlobManagementFileIntegrationService`, `integration-api/blob-management/files`:
  an ABP integration service, for a granted client only) and the remote implementation
  (`RemoteBlobManagementFileService`); what a user with the management permission reads at the management page is
  `IBlobManagementFileAppService` (`api/blob-management/files`: list, one, bytes). A file stored by id, and one
  uploaded with a ticket, may ask for a box for its pictures (`ImageMaxWidth`, `ImageMaxHeight`: scaled down to fit,
  never cropped or enlarged, each side the smaller of the upload's and the container's): the save runs with a
  configuration of its own that falls back to the container's (`FileDescriptorManager.GetSaveConfiguration`), so the
  WebP contributors fit the picture in their one encode and the BLOB is named for what is stored; a container that
  does not resize gets the resize for that save before its `GZipContributor`, and one whose resize mode is not `Max`
  refuses the box (`BlobManagement:ImageSizeNotSupported`, checked when a ticket is issued too). The C# proxies
  list the file API's form fields one by one (`blobManagement-generate-proxy.json`): a field added to
  `CreateBlobManagementFileInput` is added there too.
- For the browser, signed with Data Protection (`BlobManagementTicketProtector`): the anonymous upload with a ticket
  (`BlobManagementUploadController`, `BlobManagementUploadAppService`, `api/blob-management/uploads/{ticket}`), whose
  file is pending until confirmed and deleted by `BlobManagementPendingFileCleanupWorker` if never; the anonymous read
  with a link (`BlobManagementReadLinkController`, `BlobManagementReadLinkAppService`, `BlobManagementReadLinkIssuer`,
  `api/blob-management/links/{link}`).
- Directories, for users: `DirectoryDescriptor` and `DirectoryManager` (in a container that sets `AllowDirectories`),
  `IBlobManagementDirectoryAppService` (list a level, one, create, rename, move, delete) under
  `api/blob-management/directories`, authorized by the container (`BlobManagementAccessService`);
  `IBlobManagementContainerAppService` under `/containers`; `DirectoryPathImporter` for an application that migrates
  its own file library in.
- Usage: `IBlobManagementUsageAppService` under `api/blob-management/usage` - the stored bytes of the tenant, each
  container, each user and each client - on the descriptor repository's usage queries; and, for the host only, each
  tenant (`GetTenantsAsync`, `BlobManagement.Containers.TenantUsages` defined for `MultiTenancySides.Host`), the one
  reading that crosses tenants ([`dev-docs/tenant-usage-decision.md`](dev-docs/tenant-usage-decision.md), 2026-11-20).
- `@dignite/ng.blob-management`: two pages behind `BlobManagement.Containers`, routed by `createRoutes()` and listed
  by `provideBlobManagementConfig()` as Blob Management > Usage and Files: the usage page (`blob-usage`: by container,
  user, client and, in the host, tenant, each read when asked for and again by its Refresh button) and the files page
  (`blob-management-files`: one container at a time - its directory tree with its operations, its files read-only).
  The parts are `blob-browser`, `blob-directory-tree`, `blob-file-list` and `blob-file-preview`; the proxies.
- The texts are in 25 cultures; the user documentation is in `docs/en/blob-management/`.

Released with the repository's lockstep version from `10.7.8` (2026-11-30, owner decision): its NuGet packages go to
NuGet.org like every other module's (`release.yml`). `@dignite/ng.blob-management` is packed and checked but not yet on
npmjs (first publish and a Trusted Publisher come first; then add it to the npm publish step and drop
`notOnNpmjsYet` in `verify-npm-single-copy.mjs`). Before that only pre-releases carried it (`-p:PackBlobManagement`, 2026-11-19, removed).

## Structure

One `.slnx` — `Dignite.Abp.BlobManagement.slnx`:

- **`src/`**

  | Project | Responsibility | Depends on |
  |---|---|---|
  | `Dignite.Abp.BlobStoring.BlobManagement` | The `IBlobProvider`: `BlobManagementBlobProvider`, `UseBlobManagement(...)`, `IBlobManagementPublicUrlBuilder` | `Volo.Abp.BlobStoring`, `Application.Contracts` |
  | `Dignite.Abp.BlobManagement.Domain.Shared` | Constants, error codes, resource names, the file type table, localization | ABP |
  | `Dignite.Abp.BlobManagement.Domain` | `FileDescriptor` and `DirectoryDescriptor`, their managers and repositories, the container configuration, presets, features, usage, the directory importer | `Domain.Shared`, `blob-storing/` (`Dignite.Abp.BlobStoring.Pipeline`, `.Imaging`, `.Imaging.SkiaSharp` - so SkiaSharp is a dependency of the module: the images preset stores JPEGs and PNGs as WebP) |
  | `Dignite.Abp.BlobManagement.Application.Contracts` | `IBlobManagementBlobService` (what the provider calls) and `IBlobManagementFileService` (what a business system's file library calls), the container, directory and usage service interfaces, DTOs, permission names | `Domain.Shared` |
  | `Dignite.Abp.BlobManagement.Application` | The in-process `IBlobManagementBlobService` and `IBlobManagementFileService`, the application services and their authorization, usage, public reads | `Domain`, `Application.Contracts`, `Volo.Abp.Users.Abstractions` (only for `IExternalUserLookupServiceProvider`, resolved optionally to name the users of the usage figures) |
  | `Dignite.Abp.BlobManagement.HttpApi` / `.HttpApi.Client` | BLOB API, file API, container, directory and usage APIs, public read / static proxies, incl. the remote `IBlobManagementBlobService` and `IBlobManagementFileService` | `Application.Contracts` |
  | `Dignite.Abp.BlobManagement.EntityFrameworkCore` / `.MongoDB` | `BlobManagementDbProperties.DbTablePrefix = "Blob"` (`BlobFileDescriptors`, `BlobDirectoryDescriptors`), `ConnectionStringName = "BlobManagement"`, `ConfigureBlobManagement()` | `Domain` |
  | `Dignite.Abp.BlobManagement.Installer` | ABP Studio / Suite install entry point, embeds `Dignite.Abp.BlobManagement.abpmdl` | `Volo.Abp.VirtualFileSystem` |

- **`test/`** — `TestBase` (`IsTestProject=false`, shared base classes), `Domain.Tests` / `Application.Tests`
  (provider-agnostic scenarios, abstract), `EntityFrameworkCore.Tests` (SQLite) and `MongoDB.Tests` (embedded mongod),
  which run those scenarios by project reference, `HttpApi.Tests` (a TestServer host that runs the module as a service
  and calls it over HTTP through the C# client proxies, as a client and as a user). The last three are the ones
  `dotnet test` and CI run.
- **`host/`** — demo host (`Dignite.Abp.BlobManagement.Host`), local development only, never packed:
  `dotnet run --project host/Dignite.Abp.BlobManagement.Host`. Its own `Directory.Build.props` /
  `Directory.Packages.props` opt it out of the repo-root central package management. It installs the module in-process
  (Application, HttpApi, EF Core; its containers are declared in `HostModule.ConfigureBlobStoring`); its migrations are in `Migrations/`. It is
  also where the C# client proxies come from - which is why it sets `ExposeIntegrationServices`, though a host that
  installs the module in process has no caller for the integration services: with the host running (`abp install-libs` in its folder first), run
  `abp generate-proxy -t csharp -u https://localhost:44352 -m blobManagement --without-contracts` in
  `src/Dignite.Abp.BlobManagement.HttpApi.Client`.
- **`angular/`** — one workspace that is both the Angular host app (`src/`) and the publishable
  `@dignite/ng.blob-management` library (`projects/blob-management`); npm only, not in the `.slnx`. The library has three
  entry points, as ABP's own libraries split them: the main one (`src/public-api.ts`: components, routes, services),
  `@dignite/ng.blob-management/config` (`provideBlobManagementConfig()`: the menu items, the route names and the
  policy names) and `@dignite/ng.blob-management/proxy` (the generated proxies, exported by name from the hand-written
  `proxy/src/public-api.ts` - a proxy that is generated anew has to be added there). `projects/dev-app` is the *source
  project* for generating the library's proxies, into `proxy/src/proxy/`:
  `abp generate-proxy -t ng -m blobManagement --source dev-app --target blob-management --entry-point proxy` (Host's
  root namespace is `Dignite.Abp.BlobManagement.Host`, which would leave the module's types under an extra
  `dignite/abp/blob-management` folder). ABP generates Angular proxies for application services only, so the
  integration services - the BLOB API and the file API - have none: a browser does not call them. Keep `Host` the first application in `angular.json`; the ABP Studio run profile generates the Host's own
  proxies without `--source`.

Namespace-mirrored files: `<Project>/<namespace path>/File.cs`, `<RootNamespace/>` empty (the test projects keep the
ABP layout). Package versions come from the root `Directory.Packages.props`; `blob-management/Directory.Build.props`
imports the root one, so the lockstep `<Version>` applies.

## What a change must not break

1. **Two ways in, one table, both an application's.** It saves a BLOB under a name (the provider,
   `api/blob-management/blobs/...`): the name is its address, unique among the container's files. Or it keeps a
   file by its id for its user (`IBlobManagementFileService`, `api/blob-management/files`): the name may repeat, and
   the file can be filed in a directory, renamed and moved. Both are `FileDescriptor` rows of any managed container;
   the difference is the file's (`IsAddressedByName`), not the container's. There is one kind of container - `Kind`
   does not come back.
2. **A file is its business system's; the module has no business rules.** No user stores, renames, moves or deletes
   a file through the module by a permission of theirs: an application's rules run in the application, before it
   calls. The BLOB API and the file API authorize *clients* by ABP's resource permission
   `BlobManagement.Container.Files` granted to the client (provider `C`, defined on the host side) on the container -
   ABP's own mechanism, not a list of this module's - and reject any token that carries a user id. Both are ABP
   integration services (`/integration-api/blob-management`): hidden unless the host exposes them
   (`ExposeIntegrationServices`), which a Blob Management running as its own service does and a host that installs it
   in process does not - and never a browser's to call. A user reads files only through the management page's own
   service (`IBlobManagementFileAppService`, `api/blob-management/files`: list, one, bytes), with the management
   permission, and changes none. A
   browser comes in only with what a granted client asked for on its behalf: an upload ticket or a read link, which
   the module alone signs and verifies (Data Protection; the keys never leave it) and which carry the tenant, the file
   and the user. A file uploaded with a ticket is pending until its business system confirms it. No bridging to
   business permission names, no tickets a business system signs itself, and no trusted way for an application to
   write directories past the permissions on them.
3. **A user's authorization is the container's, never an item's.** What a user may do with directories is the
   permission granted on that container - no module-wide permission changes directories; the management permission
   reads, and lets its holder see every tree - and it is the same for every directory in it: a listing asks
   the grant store once, for the container (`A_Listing_Should_Ask_The_Grant_Store_For_The_Container_Not_For_Each_Directory`).
   No directory has permissions of its own, no grants on a file, no owners, no creator's rights - `CreatorId` is who a
   file is counted for and gives nothing. A directory's visibility cannot be the module's to enforce: file listings
   are an application's call, which names no user. ABP's resource permissions answer one question about one
   resource, by design - do not build anything that needs them in bulk.
   Every usage query is the current tenant's (ABP's tenant filter), with one exception: usage by tenant, which
   `BlobManagementUsageManager` runs with `DataFilter.Disable<IMultiTenant>()` and which only the host may call -
   authorized by the host-side permission alone, never by a `CurrentTenant.Id == null` check beside another permission.
4. **Authorization lives in application services only** (`[Authorize]` on the class, `BlobManagementAccessService` and
   `BlobManagementClientChecker` in methods); domain services never check. The in-process `IBlobManagementBlobService`
   and `IBlobManagementFileService` are trusted and never exposed over HTTP. The services that
   authorize do not inherit from the trusted ones: they share the protected helpers of a base without public methods
   (`BlobManagementBlobServiceBase`, `BlobManagementFileServiceBase`), so a method added to a contract has to be
   written - and its caller authorized - in each (`BlobManagementServiceShape_Tests`).
5. **Directories exist only where the container allows them** (`AllowDirectories`, default `false`): every directory
   operation elsewhere fails with `BlobManagement:DirectoriesNotAllowed`, and a file there has no directory. A file
   addressed by name is never renamed or moved (`BlobManagement:FileAddressedByName`).
6. **Every BLOB has one `FileDescriptor`, and every descriptor its own BLOB.** Two files never share stored bytes, even
   when they hold the same content: no content dedup, no lock or key for it, no "is this BLOB still in use" - a BLOB is
   removed with its descriptor, after commit ([`dev-docs/peer-comparison.md`](dev-docs/peer-comparison.md) §1: no
   peer shares bytes between files, and sharing cost locks, two measures of usage and shared public addresses). A
   file's life is its business record's: a file kept by id is soft-deleted and keeps its BLOB, comes back with the
   record (`RestoreAsync`), and is deleted for good - row, then BLOB - only when its business system asks for it
   (`DeleteAsync(id, permanently: true)`), as it deletes the record for good. Nothing expires or is cleaned up on the
   module's own, but a file uploaded with a ticket and never confirmed, which no record refers to. A file saved under a
   name is deleted for good at once: ABP's `IBlobContainer` can neither restore one nor delete one for good. Directories
   are soft-deleted too, as ABP's own trees are, and their sibling names are checked in code, as written - there is
   no name key on a directory. Saving over a taken name replaces the content of its one row
   (`FileDescriptor.ReplaceContent`): the file keeps its id and its name key, which it holds for as long as it exists
   and by which - never by the name column, whose comparison is the database collation's - it is found; the BLOB it
   had is deleted after commit, and a BLOB written in a unit of work that then rolls back is deleted with it. Usage
   is computed from this table, in the current tenant, in one measure, **stored bytes**: the sizes of the descriptors,
   soft-deleted ones included - their bytes are still stored.
   The containers, the users and the clients each add up to the tenant, and the allocation - the tenant's only - is
   checked against it. A file's public address is its name when it is addressed by name, else its physical BLOB name,
   so renaming or moving never breaks a published link; it is that one file's, and answers while the file is
   confirmed and public (`IsPublic`, the business system's mark, never the container's).
7. **One installation per deployment environment.** Never two business hosts each installing the module behind one
   gateway.
8. **Business code depends on the provider package** (plus `Application.Contracts` if it keeps files by id through
   `IBlobManagementFileService`); the host picks `Dignite.Abp.BlobManagement.Application` (in-process) or
   `Dignite.Abp.BlobManagement.HttpApi.Client` (remote). The two behave alike for a caller, down to the user a file is
   counted for: the application's current user, which the remote services send since the client's token carries none.
9. **The dependency edge is `blob-management/` to `blob-storing/`, one way.** `blob-storing/` never learns of this
   module and its "what stays out" (no upload entry point, metadata, API, UI or permissions) is unchanged. Nothing
   here references `aspnetcore-mcp/` since the module's MCP tools were removed. See root `CLAUDE.md`, invariant 2.
10. **It stays a BLOB management module.** Personal drives, sharing a file with a user or by link, a trash - what makes
    a cloud drive - are not added here (a read link is not a share: a business system asks for it for its own user, and
    it lives minutes); an application that needs them has ABP's File Management. Neither is a file UI
    for end users - the management page reads - nor tools for an AI assistant: a business system contributes its own
    MCP tools, which know the record a file belongs to, and calls the file service from them.
11. **Names are contracts once published** (NuGet packages stable since `10.7.8`): the package IDs, `@dignite/ng.blob-management`, the
    permission and feature group `BlobManagement`, the permission names, the remote service name, `api/blob-management`, `integration-api/blob-management`,
    `/blobs` (the public read prefix, `BlobManagementPublicUrl.RoutePrefix`), the `Blob` table prefix and the
    `BlobManagement` connection string name, the Data Protection purposes of tickets and links, and the class a
    resource permission is granted on (its resource name is that type's
    full name: `Dignite.Abp.BlobManagement.BlobManagementContainer`). The names were weighed again on 2026-11-13 and
    stay: not File Management (ABP's module has that name, its routes and its permission group), not entities named
    after BLOBs (a descriptor describes its BLOB, it is not the BLOB), not the `Abp` table prefix (ABP reserves it for
    its core modules).

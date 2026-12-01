# Changelog

All notable changes to the packages released from this repository — the `blob-storing/`,
`notifications/`, `flex-fields/` and `blob-management/` modules, and the `aspnetcore-mcp/` and `openiddict/` trees — are documented in
this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) — with two deviations from the
classic scheme: every package in the repository shares **one lockstep version**, and `MAJOR.MINOR` is
the targeted **ABP Framework** `MAJOR.MINOR` while `PATCH` is this repository's own counter. See
[CONTRIBUTING.md → Versioning and releases](CONTRIBUTING.md#versioning-and-releases) for both.

Because releases are lockstep, a version may contain changes to only one module — the other modules'
packages are still republished at that version with unchanged content. Entries are grouped by module
so it stays clear which part of the repository actually moved.

## [Unreleased]

## [10.7.8] - 2026-11-30

### Added

- **blob-management: first stable release.** `Dignite.Abp.BlobManagement.*`, `Dignite.Abp.BlobStoring.BlobManagement`
  go to NuGet.org from this version on with every other module's packages. Until now only pre-releases
  (`10.7.7-preview.N`, on GitHub Packages) carried them, and `10.7.7` left them out. The release workflow packs and
  smoke-tests them on every channel; the packages are no longer opt-in (`-p:PackBlobManagement` is gone).
  `@dignite/ng.blob-management@10.7.8` was published to npm by hand, since a package has to exist before its Trusted
  Publisher can be set up (so it carries no provenance statement); from the next release the workflow publishes it. See [Blob Management](docs/en/blob-management/index.md). NuGet IDs are the same as in the
  pre-releases; the npm package is `@dignite/ng.blob-management`, no longer `@dignite-projects/ng.blob-management`.

## [10.7.7] - 2026-11-30

### Added

- **blob-management:** pre-releases now carry the Blob Management packages, so this org's projects can build against them
  from GitHub Packages (first: `10.7.7-preview.1`). A stable release still leaves them out until the module is complete.
  From `10.7.7-preview.2` this includes the Angular package, as `@dignite-projects/ng.blob-management` on GitHub
  Packages' npm registry.
- **blob-management (pre-releases only): a box for the pictures of one upload.** `ImageMaxWidth` and `ImageMaxHeight`
  on `CreateBlobManagementFileInput` (the form fields `imageMaxWidth` and `imageMaxHeight` of the file API) and on
  `CreateBlobManagementUploadTicketInput`, which keeps them in the ticket: a larger picture is scaled down to fit inside
  the box, keeping its aspect ratio - never cropped or enlarged - and each side is the smaller of the upload's and the
  container's. On the images preset the picture is fitted and stored as WebP in one encode; a container that resizes
  nothing resizes such an upload too, and one that crops, stretches or pads its pictures refuses the box
  (`BlobManagement:ImageSizeNotSupported`).

#### blob-storing

- **New package `Dignite.Abp.BlobStoring.Imaging.SkiaSharp`: JPEGs stored as WebP, and photos turned upright.**
  `container.StoreJpegAsWebp(quality: 85)`, after `AddAllowedContentTypesContributor` and before
  `AddImageResizeContributor`, stores a JPEG as a lossy WebP: turned upright by its EXIF orientation and, when the
  container's resize box fits pictures inside it (mode `Max`), shrunk into that box in the same decode, so a photo is
  encoded once. A JPEG that would still exceed WebP's 16383 pixels on a side, or whose header gives no size, is stored
  as a JPEG. GIF and WebP pass through. It runs behind the Imaging package's decode guard and fails with its
  `ImageProcessingFailed`. The module, `AbpBlobStoringImagingSkiaSharpModule`, brings ABP's SkiaSharp provider and
  changes it for the whole application: ABP 10.7.0's `SkiaSharpImageResizerContributor`, which ignores the EXIF
  orientation and stores a shrunk portrait photo on its side, is replaced by `UprightSkiaSharpImageResizerContributor`
  (ABP has fixed it on `rel-10.7` for a later release; the orientation part goes then), which also leaves an animated
  picture - an APNG, an animated WebP - as it is instead of keeping one frame, and `SkiaSharpResizerOptions` default
  to linear sampling between mipmap levels and quality 85 instead of nearest neighbour and 75 (your own `Configure`
  still wins). `ImageOrientation` turns a decoded picture upright for code that renders stored pictures. On Linux, also
  reference `SkiaSharp.NativeAssets.Linux`. `Dignite.Abp.BlobStoring.Imaging` itself still references no image library.
  See [SkiaSharp Image Contributors](docs/en/blob-storing/imaging-skiasharp.md).
- **PNGs stored as lossless WebP.** `container.StorePngAsWebp(minSizeInBytes: 65536)` (SkiaSharp package), after the
  allowed content types and before the metadata and resize contributors, stores a PNG as a lossless WebP - transparency
  and every visible pixel kept - turned upright and fitted into the resize box as a JPEG is. A PNG smaller than
  `minSizeInBytes`, with 16 bits per channel, or animated (an APNG) is stored as it is. 64 KB: lossless WebP is about 26%
  smaller than PNG, so from there a conversion saves about 16 KB, while a smaller PNG - an icon, a logo - stays a PNG
  (`10.7.7-preview.2` had 16 KB). See
  [Storing PNGs as WebP](docs/en/blob-storing/imaging-skiasharp.md#storing-pngs-as-webp).
- **A container can declare the type it stores content as.** `BlobContainerConfiguration.GetStoredContentType(mimeType, content)`
  (Pipeline package) returns what a converting contributor declared with `SetStoredContentType` - `image/webp` for
  `image/jpeg` once `StoreJpegAsWebp` is added, and for a PNG the rules of `StorePngAsWebp` convert - and the type itself
  otherwise, so an application that names its blobs or records their type can do it before the save. A contributor that
  converts only some content declares its rule as a condition, `SetStoredContentType(type, storedType, (configuration, content) => bool)`,
  over the header and length of the content about to be saved, and converts by the same declaration. A declaration from
  the configuration, not a result of the save. See
  [Saving Uploaded Files](docs/en/blob-storing/saving-uploaded-files.md#when-the-container-converts-the-content).
- **`ImageHeaderReader.IsAnimated(stream)`** says whether a picture is animated - an APNG, an animated WebP, a GIF of
  more than one image - from its structure, without decoding it.
- **`ImageHeaderReader.ReadExifOrientation(stream)`** returns a JPEG's, WebP's or TIFF's EXIF orientation (1-8) from the
  header, read where SkiaSharp reads it, and `ImageHeaderReader.SwapsSides(orientation)` says whether it is a quarter
  turn.
- **`BlobStreamBuffering.CopyToSeekableAsync`: a capped, seekable copy that spills to disk.** It keeps the content in
  memory up to `BlobStoringPipelineConsts.MemoryBufferThreshold` (64 KB, ASP.NET Core's own threshold for a form's
  files) and moves it to a temporary file beyond it, deleted when the copy is disposed (`FileOptions.DeleteOnClose`).
  The cap is unchanged: `ContentTooLarge` as soon as more than `maxBytes` have been read. `CopyToBufferAsync` still
  returns a `MemoryStream`. See [Custom Contributors](docs/en/blob-storing/custom-contributors.md#blobstreambuffering).
- **`BlobStreamBuffering.EnsureSeekableAsync(source, maxBytes, cancellationToken)`, for code outside a pipeline.** It
  returns `source` itself when it is already seekable, at its start and within `maxBytes`, and otherwise a
  `CopyToSeekableAsync` copy; the caller disposes the result when it is not `source`. The pipeline overload,
  `EnsureSeekableAsync(context, maxBytes)`, now goes through it.

### Changed

- **blob-management (pre-releases only): a file's life is its record's, and an overriding save keeps the file.** A
  file kept by id is soft-deleted and keeps its bytes: `IBlobManagementFileService.RestoreAsync(id)` takes it back, and
  `DeleteAsync(id, permanently: true)` (`?permanently=true` over HTTP) deletes it for good - as a business system
  soft-deletes, restores and deletes for good the record that refers to it. A file saved under a name is deleted for
  good at once. Saving a BLOB over a taken name replaces the content of its descriptor instead of writing a new one,
  so the file keeps its id. A BLOB is looked up by its name key, never by the name column, whose comparison followed
  the database's collation. A directory is soft-deleted and has no name key: sibling names are checked in code, as
  written. Usage counts soft-deleted files, and shows them apart (`DeletedBytes`, `DeletedFileCount`).
  **Migrate** (a project built on `10.7.7-preview.3` or earlier): soft-deleted descriptors of those versions have
  already lost their bytes - delete them (`DELETE FROM BlobFileDescriptors WHERE IsDeleted = 1`), then add a migration,
  which drops `BlobDirectoryDescriptors.NameKey` and its index. (A project built on `10.7.7-preview.4` or `-preview.5`,
  which dropped the three deletion columns: add a migration that puts back `IsDeleted`, `DeleterId` and
  `DeletionTime` on both tables and drops the directory's `NameKey`.) On MongoDB, drop the `NameKey` index of the
  directory collection. In code, `FileDescriptorManager.CreateAsync`, `UploadAsync` and `FindAsync` are
  `SaveBlobAsync`, `CreateFileAsync` and `FindBlobAsync`, which take `SaveBlobArgs` and `CreateFileArgs`;
  `IFileDescriptorRepository.FindByNameAsync` is `FindByNameKeyAsync`; `IDirectoryDescriptorRepository`'s
  `NameKeyExistsAsync` and `FindByNameKeyAsync` are gone, and `FindByNameAsync` finds a directory by its parent and
  name; `FileDescriptorManager.DeleteAsync` takes `permanently`, and `RestoreAsync` is new; and `@dignite/ng.blob-management` no longer
  exports `ObjectUrlService`, nor does its directory tree take `manage`.
- **blob-management (pre-releases only): the BLOB API and the file API are ABP integration services.** They moved
  from `api/blob-management/blobs` and `api/blob-management/files` to `integration-api/blob-management/blobs` and
  `integration-api/blob-management/files`, and are hidden unless the host exposes integration services - which a host
  that installs Blob Management in its own process has no reason to do. The file API now admits a granted client and
  no one else; what a holder of `BlobManagement.Containers` reads at the management page is a service of its own,
  `IBlobManagementFileAppService`, at `api/blob-management/files` (a list, one file, its bytes). **Migrate** (a
  project built on `10.7.7-preview.3` or earlier): a Blob Management that runs as its own service sets
  `AbpAspNetCoreMvcOptions.ExposeIntegrationServices = true`, and its gateway keeps `/integration-api/blob-management`
  for back ends; the applications take the new `Dignite.Abp.BlobManagement.HttpApi.Client`, whose proxies call the new
  paths - code that injects `IBlobManagementBlobService` or `IBlobManagementFileService` does not change. The contracts
  the API runs are `IBlobManagementBlobIntegrationService` and `IBlobManagementFileIntegrationService` (they were
  `IBlobManagementBlobAppService` and `IBlobManagementFileAppService`, a name the management page's reads now have).
  In `@dignite/ng.blob-management`, the proxies are imported from `@dignite/ng.blob-management/proxy` and
  `eBlobManagementPolicyNames` from `@dignite/ng.blob-management/config`; the proxies of the BLOB API and of the file
  API's writes are gone, since a browser cannot call them; and the menu text of the files page is the `Files` key of
  the `BlobManagement` resource (it was `Menu:Files`).
- **blob-management (pre-releases only): an upload ticket's size and types narrow the container's rules.** The upload
  runs the container's own contributors with the ticket's smaller size and the types both allow, instead of a check of
  its own beside them. A ticket whose types the container takes none of is refused when it is asked for
  (`Dignite.Abp.BlobStoring:ContentTypeNotAllowed`, 415), not at each upload; a type that is not `type/subtype` or
  `type/*` is a validation error (400). A directory that is not the container's - as the parent of a directory, the
  place of a listing or of a ticket - answers `BlobManagement:DirectoryNotFound` (404), as storing a file there already
  did, where it was ABP's not found.

#### blob-storing

- **The pipeline's own copies spill to disk.** `EnsureSeekableAsync` (the allowed content types, the image contributors)
  and `MaxSizeContributor` copy a stream with `CopyToSeekableAsync` instead of into memory, so an upload no longer holds
  its whole size in memory while the container's contributors run. The copy is still seekable and still assigned to
  `BlobPipelineContext.BlobStream`, which the pipeline disposes after the save; a contributor that took
  `context.BlobStream` to be a `MemoryStream` gets a `FileStream` for content past 64 KB. `MaxSizeInBytes` stays at most
  `Array.MaxLength`: the image contributors and `CopyToBufferAsync` still hold content in memory.
- **`MaxSizeContributor` keeps a stream that is already seekable at its start.** It checks the length and leaves the
  stream as it is, the way `EnsureSeekableAsync` does, instead of copying it: the contributors after it get the same
  seekable, length-aware stream either way. Any other stream is copied as before.

### Fixed

- **The pre-release npm packages that import their own secondary entry points could not be built by a consumer.**
  `@dignite-projects/ng.blob-management@10.7.7-preview.4` failed in the consumer's `ng build` with
  `Could not resolve "@dignite/ng.blob-management/config"` (and `/proxy`). The GitHub Packages copy of a package is
  renamed from `@dignite/ng.x` to `@dignite-projects/ng.x`, but its code kept importing its own entry points by the old
  name, which no installed package has: the primary entry imports `/config` and `/proxy`, the first of which it had not
  done before `10.7.7-preview.4`. `@dignite-projects/ng.notification-center` had the same defect in its `/config` entry,
  which imports the primary one. The pre-release rewrite (`build/rewrite-for-github-packages.mjs`) now rewrites the import specifiers
  that name the package itself in the `.mjs` and `.d.ts` files too, fails the release step when a subpath it rewrites is
  not in the package's `exports`, and fails when a string that names the package is left over. **Use `10.7.7-preview.5`**:
  GitHub Packages cannot overwrite a published version, so `preview.4` stays as it was published. The stable `@dignite/*`
  packages on npmjs are not rewritten and were not affected.

#### aspnetcore-mcp

- **A tool call whose arguments do not fit the tool is a `validation` error that names the argument, not "An internal
  error occurred during your request!".** Calling `campus_issue_document` with `template` for `templateName` came back as
  one sentence with no hint of what was missing; a client that adds the tool's schema to such an error (Claude Code does)
  could recover, one that does not (ChatGPT, claude.ai) had nothing to correct the call with. `Microsoft.Extensions.AI` binds
  and invokes a tool method in one call and throws an `ArgumentException` (parameter name `arguments`) for a missing
  required argument and a `JsonException` for a value that cannot be read as its parameter's type; the SDK (2.3.0 and
  `main`) answers either with "An error occurred invoking '*tool*'." and the error filter classified it `unknown`. The MCP
  specification (`2025-11-25`, `2026-07-28`; SEP-1303) makes input validation errors tool execution errors (`isError: true`,
  for the model to read) and keeps JSON-RPC protocol errors for requests malformed as a whole, so the filter now reports
  the binder's exception as an `AbpValidationException`: `kind: "validation"`, ABP's "Your request is not valid!", and one
  `validationErrors` entry per problem found by comparing the request with the tool's input schema, with the argument in
  `fields` (`templateName` is required, `template` is not a parameter of the tool, `left` must be an integer, `id` must be a
  GUID, `status` must be one of: Draft, Published, `booking.guests[1].age` must be an integer). The value that was sent and the
  exception text are not repeated, and the call is logged as a warning, as an invalid request is over HTTP. The comparison
  runs only after the binder has failed and is never stricter than the binder (a number written as a string still binds), so it
  cannot refuse a call that would have run; when it finds nothing to name, the call is still a `validation` error saying only
  that the arguments do not match the tool's input schema. The binder's exception is recognized by its type and by where it
  was thrown (the first frame outside the platform's own assemblies is `Microsoft.Extensions.AI.Abstractions`): an
  `ArgumentException` or a `JsonException` that a tool throws itself, whatever its parameter name, stays `unknown`. Resources
  and prompts are not covered: the error filter wraps tool calls only. See
  [Arguments That Do Not Fit the Tool](docs/en/aspnetcore-mcp/errors-and-unit-of-work.md#arguments-that-do-not-fit-the-tool).
- **A tool call's changes are committed before its result is sent, so a client that leaves at once no longer loses
  them.** The call took over the unit of work `AbpUnitOfWorkMiddleware` reserved for the request and only saved, as an MVC
  action's `AbpUowActionFilter` does, leaving the commit to the middleware at the end of the request. The result is one
  event of a Streamable HTTP response, and a client may close the stream as soon as it has read it: Codex CLI (0.160) does.
  The request was then aborted, the middleware's commit was cancelled with it (`An error occurred using a transaction`,
  then `An exception occurred, but response has already started!` in the log) and the transaction rolled back - after the
  client had been told the call succeeded. On a Campus host, a document Codex had just issued was missing, and its link
  answered 404; Claude Code, which reads the response to its end, never met it. Each tool call, resource read and prompt
  now begins a unit of work of its own (`requiresNew`) and completes it - saved and committed - before its result is
  written, the way a SignalR hub method has to, since ABP's middleware reserves no unit of work for a hub request either.
  A call the client cancels before its result is written is still rolled back. The middleware itself is now kept off
  the MCP endpoints (each endpoint's route is added to `AbpAspNetCoreUnitOfWorkOptions.IgnoredUrls`, up to its first
  route parameter), as it keeps itself off a hub request: the unit of work it reserved was begun anyway by the first
  repository call of the request - the permission check before the tool - with a transaction, and its commit still
  failed and was logged as an error each time a client left early. See
  [Unit of Work](docs/en/aspnetcore-mcp/errors-and-unit-of-work.md#unit-of-work).

#### blob-storing

- **The image resize contributor measures a photo as it is displayed.** It compared the box and the minimum with the
  stored size, so a photo stored sideways with a quarter-turn EXIF orientation was measured with its sides swapped: one
  taller than the box once upright was kept at full size, and one that fitted once upright was handed to the resizer,
  which turned it and could scale it up to the box. `MaxWidth`/`MaxHeight` and `MinWidth`/`MinHeight` now apply to the
  displayed size (the `ImageTooSmall` data reports it too); the decode guard still checks the stored size. This matches a
  provider that turns photos upright before resizing, such as `Dignite.Abp.BlobStoring.Imaging.SkiaSharp`'s; ABP 10.7's
  ImageSharp and Magick.NET providers resize the stored pixels, so with them a sideways photo's box is applied to its
  stored sides. A PNG's `eXIf` orientation is not read, since SkiaSharp does not apply it. See
  [Image Resize](docs/en/blob-storing/imaging.md#image-resize).

## [10.7.6] - 2026-11-09

### Added

#### openiddict

- **New top-level tree `openiddict/`, package `Dignite.Abp.OpenIddict.ClientIdMetadataDocuments`: an ABP +
  OpenIddict authorization server accepts OAuth Client ID Metadata Documents (CIMD), the client registration
  ChatGPT's and Claude's MCP connectors use.** A client whose
  `client_id` is an HTTPS URL is registered from the JSON document at that URL, with no pre-registration and no dynamic
  client registration; neither OpenIddict 7.7 nor ABP 10.7 supports it yet. Depend on
  `AbpOpenIddictClientIdMetadataDocumentsModule` and add the scopes a CIMD client may request to
  `AbpClientIdMetadataDocumentOptions.Scopes` (required; the application refuses to start without them). The document
  is fetched with SSRF guards (https only, no redirects, no proxy, only public addresses, 5 seconds, 5 KB), and the
  client is registered in OpenIddict's own store as a public PKCE client for as long as its `Cache-Control` says
  (5 minutes to 24 hours), named on the consent page with its redirect hosts. It gets an `rsrc:` permission, in both
  trailing-slash forms, for every resource the server registered with `RegisterResources`, so RFC 8707 resource
  indicators no longer fail as `ID2192`. The discovery document advertises `client_id_metadata_document_supported`
  and drops `private_key_jwt` (`RemovePrivateKeyJwtFromDiscovery`); `AllowedHosts` limits the client hosts; a
  background worker deletes expired registrations nothing refers to (`IsCleanupEnabled`). Pre-registered clients are
  untouched. The package is two OpenIddict event handlers, independent of `Dignite.Abp.AspNetCore.Mcp`, to be retired
  once OpenIddict supports CIMD. See
  [Client ID Metadata Documents](docs/en/openiddict/client-id-metadata-documents.md).

## [10.7.5] - 2026-11-09

### Added

#### blob-storing

- **`ImageMetadataStripContributor` removes the metadata that editing software piles into a JPEG or PNG, keeping
  every byte of the image.** A 1984 x 935 banner exported from Photoshop weighed 18 MB, of which the image was 0.9 MB:
  the rest was Extended XMP holding `photoshop:DocumentAncestors`, the ID of every document ever pasted or placed into
  it. `container.AddImageMetadataStripContributor()`, after the validation contributors and before
  `AddImageResizeContributor`, drops a JPEG's Extended XMP, Photoshop image resources (APP13) and comments, and a PNG's
  text chunks (`tEXt`, `zTXt`, `iTXt`) and `tIME`. The image data, the main XMP packet, EXIF, the ICC profile, the
  Adobe segment and anything after the image are copied as they are, so the pixels, colours and orientation are those
  saved. It decodes nothing and needs no imaging provider; other content, a file it cannot walk and an image with
  nothing to remove are stored unchanged. It keeps EXIF, GPS included: it is not a privacy filter. See
  [Image Metadata](docs/en/blob-storing/imaging.md#image-metadata).
- **`ImageHeaderReader` is public**, so code outside the pipeline that decodes a stored image (an endpoint that
  resizes on request) can bound it by the header first, as the decode guard does.

## [10.7.4] - 2026-11-06

### Added

#### aspnetcore-mcp

- **One MCP server at several endpoints, each showing only the modules it names.** An application whose modules have
  different audiences - a public calculation module next to an administration module for signed-in users - had to
  serve both at one `/mcp`, so an anonymous client listed the administration tools too and read their instructions on
  connect. `AbpMcpServerOptions.Endpoints` now adds endpoints of the same server (`new AbpMcpEndpointOptions("/site-mcp")
  { Modules = { "site" } }`), and `AbpMcpServerOptions.Modules` names what the default endpoint, at `RoutePattern`,
  serves. Each endpoint lists, calls, reads and gets only its own modules' tools, resources and prompts (another
  endpoint's fails as an unknown name), composes its instructions from its own opening `Instructions` and its modules'
  sections, runs its own `resources/list` contributors and applies its own `EndpointConventions`; the server's
  `EndpointConventions` and `Instructions` are now the default endpoint's only. An endpoint's `MaxRequestBodySize` falls
  back to the server's. With `AddAbpMcpAuthenticationDiscovery`, each endpoint's `401` points at its own RFC 9728
  document (`/.well-known/oauth-protected-resource/site-mcp`), a copy of the configured one whose `resource` names the
  endpoint, changed by the endpoint's `ConfigureResourceMetadata` - which also gives its challenge its own `scope`.
  Once any endpoint names a module, every module must be named by exactly one: the application refuses to start on a
  module no endpoint serves (it is not given to the default endpoint, which may be the public one), a module two
  endpoints serve, a name no module registered, an endpoint that names none, two endpoints at one route, or a split
  server whose transport is not stateless. A server with neither `Modules` nor `Endpoints` is unchanged: one endpoint
  that serves every module, and the SDK's transport options untouched. See
  [Several Endpoints](docs/en/aspnetcore-mcp/hosting.md#several-endpoints).

## [10.7.3] - 2026-11-06

### Fixed

#### flex-fields

- **A rich-text field keeps its links to an e-mail address or a phone number.** The CKEditor field's view sanitized
  its HTML with the default allowed schemes, `http` and `https` only, so a `mailto:` or `tel:` link lost its `href` and
  rendered as plain text. `mailto` and `tel` are now allowed; `javascript:` and `data:` are still removed.

## [10.7.2] - 2026-11-04

### Added

#### blob-storing

- **`MimeTypeDetector` recognizes web fonts from their bytes.** WOFF (`wOFF`) is `font/woff`, WOFF2 (`wOF2`) is
  `font/woff2`, TrueType (`00 01 00 00` or `true`) is `font/ttf` and OpenType with CFF outlines (`OTTO`) is
  `font/otf`; a font used to come out as `application/octet-stream`. Four bytes also occur at the start of text and of
  arbitrary binary content, so a signature is confirmed by the rest of the header: a WOFF or WOFF2 header needs the
  font's own `sfnt` version, a plausible table count, a zero reserved field and a length that holds the header, and a
  TrueType or OpenType header needs a plausible table count and a sensible table directory (printable ASCII tags,
  tables that start after the directory). The extensions `.woff`, `.woff2`, `.ttf` and `.otf` are known and always
  carry a signature, and the four font types are one kind, like the raster images. A font named `.png` or `.txt`, an
  executable named `.woff2`, and content that is not a font named `.ttf` are rejected with `ContentTypeMismatch`; a
  font in a file named with another font's extension is the type its bytes say (a WOFF2 file named `.woff` is
  `font/woff2`, an OpenType font with TrueType outlines named `.otf` is `font/ttf`). Font collections (`.ttc`) and
  Embedded OpenType are not recognized. **A container that took fonts only because it allowed unidentified content**
  (`AllowUnidentified`, or `application/octet-stream` on its list) **now rejects them, since their type is `font/*`:**
  add the font types (`font/woff2`, `font/woff`, `font/ttf`, `font/otf`, or `font/*`) to its `AllowedContentTypes`.
  See [Web Fonts](docs/en/blob-storing/mime-type-detection.md#web-fonts).

#### flex-fields

- **`@dignite/ng.flex-fields-ckeditor`: left, center and right alignment buttons in the `Full` (`ClassicEditor`)
  toolbar**, for fields whose `ContentFormat` is HTML. Alignment is stored as the Bootstrap classes `text-start`,
  `text-center` and `text-end` rather than an inline `text-align` style, which Angular's sanitizer would strip from
  the read-only view. Markdown fields and `Basic` mode are unchanged. A host that renders the stored HTML outside
  Bootstrap needs those three classes in its own stylesheet.
- **A field type declares its configuration keys, and a configuration is checked against them.** A field's
  `Configuration` is a dictionary, so a misspelled key (`Text.Multiline` for `Text.Mode`) was stored without a word
  and had no effect. `IFieldType.ConfigurationKeys` now lists the keys a field type understands, each a
  `FieldConfigurationKey` with its name, the kind and `Shape` of its value, its default, a description and whether it
  is required; the eight built-in field types and `CKEditor` declare theirs. `IFieldConfigurationValidator` checks a
  configuration against the declaration and refuses an unknown key (the message names the key and the field type and
  lists the valid keys), a value of the wrong kind (`"MultipleLine"` for the integer `Text.Mode`, plain strings for
  `Select.Options`) and a missing required key, and checks the inline fields of `Matrix` and `Table` against their own
  field types, refusing one whose field type is not registered. `Check` throws an `AbpValidationException` carrying
  every problem; `Validate` returns them as `ValidationResult`s. The messages are localized in English, Japanese,
  Simplified and Traditional Chinese. Like `CompositeFieldNesting`, the kernel does not call it: a host calls it where
  it accepts a field definition from a client, and the demo's `ProductFieldAppService` is the worked example, which also
  lists the declared keys in its field type listing. **On an update the host passes the stored configuration as
  `previous`**: a client that only renames a field sends the stored configuration back, and a key or an inline field
  that is exactly as stored is not checked again, so a definition saved before a key was declared can still be
  renamed. **Nothing changes for a host that does not call it, nor for a field type that declares nothing**:
  `ConfigurationKeys` is a default interface member that returns `null`, which means "not declared, not checked" (an
  empty list means "takes no configuration"), and reading a stored configuration is never validated. Only what the
  kernel's reader can read is accepted, so the numeric strings the Angular `Number` editor sends are accepted and an
  enum member given by name is not. A key's default is read from its configuration class rather than restated.
  `NumberConfiguration` gains `Placeholder` (`Number.Placeholder`), a key the
  Angular `Number` components have always written and read but the server did not name. See
  [Checking a Configuration](docs/en/flex-fields/field-types.md#checking-a-configuration).

### Changed

#### aspnetcore-mcp

- **Tool results no longer escape non-ASCII or markup characters.** A tool that returns a DTO has it written as JSON text, and the SDK's default encoder wrote every non-ASCII character and `<`, `>`, `&`, `'`, `"`, `+` and the backtick as `\uXXXX`: Chinese text came back as `\u5F00\u59CB` and HTML as `\u003Cdiv class=\u0022x\u0022\u003E`, several times longer than it is for the model that reads it. Tools registered through `AddAbpMcpModule` now use the new `AbpMcpServerOptions.SerializerOptions`, a copy of the SDK's `McpJsonUtilities.DefaultOptions` (so web naming, string enums and null handling are unchanged) with `JavaScriptEncoder.UnsafeRelaxedJsonEscaping` as its encoder. The text is JSON in a content block, never HTML, and the JSON-RPC message around it is still written, and escaped, by the SDK. The parsed result is identical, so a client that parses it needs no change; the only observable difference is the raw text. Some characters stay escaped: `"` and `\` inside a string, control characters, whitespace other than the ASCII space (the no-break space U+00A0 and the ideographic space U+3000 among them), U+2028, U+2029 and U+FEFF, private-use and unassigned code points, and every character outside the Basic Multilingual Plane (emoji, rare Chinese characters), which is written as a surrogate-pair escape. Prompts read their arguments with the same options; resources are given them too, but SDK 2.3.0 returns no DTO from a resource and converts its URI variables itself. `AddAbpMcpModule` now also calls `AddOptions()`, so the options resolve in a container assembled without a host. See [Tool Results as JSON](docs/en/aspnetcore-mcp/hosting.md#tool-results-as-json) for adding converters and for getting the SDK's escaping back.

## [10.7.1] - 2026-10-29

### Added

#### documentation

- **User documentation in `docs/`**, one tree in the [ABP Docs module](https://abp.io/docs/latest/modules/docs) format
  that ABP's own documentation uses: `docs/docs-langs.json`, `docs/en/docs-nav.json`, an overview at
  `docs/en/index.md` and a folder per module. Each module's design documents moved from `<module>/docs/` to
  `<module>/dev-docs/`, which the documentation does not include. The "Introducing Dignite ABP Notifications" article
  moved from `notifications/docs/articles/` to
  `docs/en/articles/2026-07-16-introducing-abp-notification-center/post.md`, and its links now point at this
  repository instead of the archived `dignite-projects/abp-notifications`.
- **BLOB Storing documentation** at `docs/en/blob-storing/`: an overview with the installation, container
  configuration, the recommended order, stored formats and error codes, a page per contributor (size limit, allowed
  content types, GZip, image resize and compress with the decode guard), MIME type detection, a complete upload
  example, and writing your own contributors. `blob-storing/README.md`, the packages' NuGet README, is shortened to an
  introduction, a quick start and a link to the documentation.
- **Notifications documentation** at `docs/en/notifications/`: an overview with the operation modes, packages and
  topologies, getting started, defining and publishing notifications, routing, the SignalR, email and push channels,
  writing your own notifier, the Notification Center (inbox, subscriptions, REST API, database tables), delivery
  guarantees, retention and personal data erasure, the MVC and Angular UIs, and split deployment with the definition
  store. `notifications/README.md`, the packages' NuGet README, is shortened to an introduction, the packages, a quick
  start and a link to the documentation. The retention example now uses the real default table prefix, `Notif`; the
  README's showed `Abp`.
- **FlexFields documentation** at `docs/en/flex-fields/`: an overview of the concepts and packages, getting started
  with EF Core (the three entities, the mapping, the field provider, the index manager, query executor and repository,
  saving, validating and querying), the eight built-in field types with their configuration keys and defaults,
  composite types, nesting and normalization, creating a field type, querying by field values, renaming and deleting
  fields, MongoDB, the Angular and MVC UIs, and the CKEditor field type. `flex-fields/README.md`, the packages' NuGet
  README, is shortened to an introduction, the packages, a quick start, development notes and a link to the
  documentation.
- **MCP Server documentation** at `docs/en/aspnetcore-mcp/`: an overview of why the shared server exists and how it
  works, contributing tools, resources and prompts from a module (namespaces, dynamic resources, why `AddTools<T>()`),
  hosting the server (options, authentication and RFC 9728 discovery, third-party tool libraries), and errors and the
  unit of work. `aspnetcore-mcp/README.md`, the package's NuGet README, is shortened to an introduction, two short
  examples and a link to the documentation.
- The npm package READMEs of `@dignite/ng.notification-center`, `@dignite/ng.flex-fields` and
  `@dignite/ng.flex-fields-ckeditor` link to the documentation; the notification-center one no longer pins its install
  command to `10.0.0-rc.3`. The design documents under `notifications/dev-docs/` and `flex-fields/dev-docs/` say in
  which release they were implemented, instead of still reading "to be implemented".

### Changed

#### aspnetcore-mcp

- **The MCP `401` challenge now names the scope.** `WWW-Authenticate` was `Bearer resource_metadata="…"` and is now `Bearer resource_metadata="…", scope="…"`, with the scopes the resource metadata advertises (`ProtectedResourceMetadata.ScopesSupported`, set in `AddAbpMcpAuthenticationDiscovery`). The MCP authorization specification has a client take its scopes from the challenge first and the metadata's `scopes_supported` second; some clients that found nothing in the challenge fell back to the authorization server's own list of every scope it knows and asked for all of them, which the server refused (`invalid_scope`, a 400 page at sign-in). Nothing changes for a host that advertises no scope, and a scope that is not a valid token is left out rather than escaped. No configuration is needed: a host that already sets `ScopesSupported` gets the scope in the challenge.
- **`ModelContextProtocol.AspNetCore` is 2.3.0** (was 2.1.0). It needs `Microsoft.Extensions.Hosting.Abstractions` 10.0.13, so that pin moves from 10.0.12 too. A project that pins `ModelContextProtocol.AspNetCore` itself (`Dignite.Vault.Extract.Mcp`'s repository pins 2.1.0) has to move to 2.3.0 with it: NuGet refuses a lower direct pin than the one this package requires.

#### shared build and dependencies

- **Pre-releases are no longer published to NuGet.org or npm.** From now on only stable versions reach the public
  registries. Every `-rc.N` / `-preview.N`, tagged or dispatched, goes to this org's GitHub Packages feeds only, for
  internal projects to test against: NuGet under the same package IDs, npm as `@dignite-projects/ng.*`. Each npm copy
  there has its `@dignite/*` dependencies rewritten to npm aliases (`"@dignite/ng.flex-fields":
  "npm:@dignite-projects/ng.flex-fields@<version>"`), because `flex-fields-ckeditor`'s exact dependency on
  `@dignite/ng.flex-fields` would otherwise point at a version npmjs does not have. A consuming project installs a
  pre-release through the same alias and keeps its `import`s unchanged. `build/resolve-npm-dist-tag.mjs` is removed:
  npmjs now only ever gets `latest`. The pre-releases already on NuGet.org and npm up to `10.0.0-rc.29` stay there.
  Setup for a consuming project: [CONTRIBUTING.md → Pre-releases](CONTRIBUTING.md#pre-releases-github-packages-only).

## [10.7.0] - 2026-10-15

The first stable release. It contains the same packages as `10.0.0-rc.29` plus the fixes below.

### Changed

#### shared build and dependencies

- **The version now says which ABP it is built on: `MAJOR.MINOR` is the ABP Framework `MAJOR.MINOR`, `PATCH` is
  this repository's own.** `10.7.x` targets ABP 10.7 (and therefore Angular 22); moving to ABP 10.8 will release
  `10.8.0`. Until now only `MAJOR` followed ABP, so the step from `10.0.0-rc.29` to `10.7.0` is a numbering change,
  not a jump in content, and `10.0.0` was never published. New features can arrive in a `PATCH`; breaking
  changes only ship when `MAJOR.MINOR` moves. CI's version check now fails when `<Version>` does not start with the
  `Volo.Abp.Core` `MAJOR.MINOR`, or when an Angular package's `@abp/ng.*` dependency is not a `~MAJOR.MINOR.x`
  range. See [CONTRIBUTING.md → Versioning and releases](CONTRIBUTING.md#versioning-and-releases).

### Fixed

#### notifications

- **The packages that reference ABP Identity now resolve `System.Security.Cryptography.Xml` and `.Pkcs` `10.0.13`,
  fixing five advisories published 2026-10-13.** `Volo.Abp.Identity.Domain` 10.7.0 pulls
  `Microsoft.AspNetCore.DataProtection` 10.0.11, which resolved both packages at 10.0.11 (affected up to 10.0.12:
  GHSA-r955-8q5j-3h83, GHSA-7hqp-7c5m-4vq6, GHSA-c399-9853-6jmj and GHSA-846f-f764-76mx high, GHSA-2fmv-rv2c-59x7
  moderate). Both are pinned in `Directory.Packages.props`, so they now show up as direct `>= 10.0.13` dependencies in
  the published nuspec of those packages (the audit flagged `Dignite.Abp.Notifications.Emailing.Identity` and
  `Dignite.NotificationCenter.Push.Identity`) and a consumer gets the patched versions without pinning them itself.
  The pins can go once ABP's own graph resolves 10.0.13 or later. CI's "Block vulnerable NuGet dependencies" step
  was failing on these from 2026-10-13.
- **The Angular Subscriptions settings tab no longer stays empty until an unrelated click.**
  `NotificationSubscriptionsComponent` loaded its rows on open, but the screen only showed them after something
  else refreshed the view. Angular 22 made `OnPush` the default, so the host layout's wrappers
  (`abp-router-outlet`, the LeptonX layouts) are `OnPush`, and a plain-field write in an HTTP callback never marks
  them for check. The rows now live in a signal (`groups` is a `Signal<NotificationSubscriptionGroup[]>`, read as
  `groups()` - it was a plain array property). The bell and the inbox were not affected: they mark the view for
  check after every response. The demo host's "Publish to subscribers" hint had the same flaw and got the same fix.
- **The Angular bell's dropdown, the inbox and the Subscriptions tab now follow a dark host theme.** Their component
  styles hardcoded light colours (`#fff` panel, `#ddd`/`#eee` borders, `#888` muted text, a fixed blue unread
  tint), so under a dark theme the bell's dropdown stayed a white panel while its text turned light, which read as
  washed out. They now use Bootstrap's tokens: the dropdown paints with `--bs-dropdown-*` through `.dropdown-menu`
  like the theme's other menus, muted text uses `--bs-secondary-color`, borders `--bs-border-color`, the unread
  tint `--bs-primary-rgb`. Bell items also get a hover background. A host that restyled `.abp-notification-dropdown`
  by overriding `background` or `border` keeps working - those declarations are simply no longer there to fight.
  The MVC bell already followed the theme through Bootstrap classes; its unread tint (bell and inbox) now uses
  `--bs-primary-rgb` too, and its items get the same hover background, so both UIs look alike.

### Removed

#### notifications

- **The `NotificationCenter` permission group and its three `NotificationCenter.Deliveries*` permissions are gone,
  together with `NotificationCenterErrorCodes`.** They were left behind when the per-recipient delivery state
  machine (retries, force-delivery) was cut before rc.3, and nothing checked them: they only put three checkboxes
  in the permission management UI that granted nothing. `NotificationCenterPermissions`,
  `NotificationCenterPermissionDefinitionProvider`, `NotificationCenterErrorCodes` and their `Permission:*` /
  `NotificationCenter:Delivery*` localization texts are removed. Grants stored under the old names are now orphan
  rows in `AbpPermissionGrants`; ABP ignores them, and they can be deleted at will. The README's sample
  `DbContext` also listed a `NotificationDeliveryRecord` set from the same era; it now lists `PushDevices`.

## [10.0.0-rc.29] - 2026-10-12

### Changed

#### shared build and dependencies

- Both Angular workspaces now build against Angular and Angular CLI `22.2.2` (from `22.0.8` / `22.0.9`),
  with `ng-packagr` `22.2.4`, `zone.js` `0.16.3` and updated build/test dependencies. Library Angular peer
  ranges remain `^22.0.0`; ABP remains `10.7.0`.
- Updated the centrally managed Microsoft runtime packages and EF Core Proxies to `10.0.12`, Polly to
  `8.8.0`, Markdig to `1.4.0`, Microsoft.NET.Test.Sdk to `18.10.1` and SourceLink to `10.0.401`.

#### blob-storing

- **Breaking - the module classes now follow ABP's `Abp<Module><Layer>Module` naming** (`AbpIdentityDomainModule`,
  `AbpBlobStoringMinioModule`). Only the C# class names change; namespaces, PackageIds, assembly names and project
  names are unchanged.
  - `DigniteAbpBlobStoringPipelineModule` → `AbpBlobStoringPipelineModule`
  - `DigniteAbpBlobStoringImagingModule` → `AbpBlobStoringImagingModule`

  **Migrate:** update the `[DependsOn(typeof(...))]` references (and any other use of the class) in your own modules to
  the new names; the `using` directives stay the same.

#### flex-fields

- **Breaking - the module classes now follow ABP's `Abp<Module><Layer>Module` naming.** Only the C# class names
  change; namespaces, PackageIds, assembly names and project names are unchanged.
  - `FlexFieldsAbstractionsModule` → `AbpFlexFieldsAbstractionsModule`
  - `FlexFieldsDomainSharedModule` → `AbpFlexFieldsDomainSharedModule`
  - `FlexFieldsDomainModule` → `AbpFlexFieldsDomainModule`
  - `FlexFieldsEntityFrameworkCoreModule` → `AbpFlexFieldsEntityFrameworkCoreModule`
  - `FlexFieldsMongoDbModule` → `AbpFlexFieldsMongoDbModule`
  - `FlexFieldsWebModule` → `AbpFlexFieldsWebModule`
  - `FlexFieldsCKEditorModule` → `AbpFlexFieldsCKEditorModule`
  - `FlexFieldsCKEditorWebModule` → `AbpFlexFieldsCKEditorWebModule`
  - `FlexFieldsInstallerModule` → `AbpFlexFieldsInstallerModule`

  **Migrate:** update the `[DependsOn(typeof(...))]` references (and any other use of the class) in your own modules to
  the new names; the `using` directives stay the same.

- **`@dignite/ng.flex-fields-ckeditor` moves to CKEditor 5 v49.** Its dependencies are now `ckeditor5` `^49.0.0`,
  `@ckeditor/ckeditor5-angular` `^12.0.0` and `@ckeditor/ckeditor5-integrations-common` `^3.2.0` (were `^48.0.0`,
  `^11.2.0`, `^2.4.0`), in step with the workspace that builds and tests it. An application still on CKEditor 48 would
  end up with two copies of `ckeditor5`, which CKEditor refuses to load (`ckeditor-duplicated-modules`) - upgrade
  the application's `ckeditor5` and `@ckeditor/ckeditor5-angular` together with this package.

#### notifications

- **The Notification Center module classes now follow ABP's `Abp<Module><Layer>Module` naming.** Only the C# class
  names change; namespaces, PackageIds, assembly names and project names (`Dignite.NotificationCenter.*`) are
  unchanged.
  - `NotificationCenterDomainSharedModule` → `AbpNotificationCenterDomainSharedModule`
  - `NotificationCenterDomainModule` → `AbpNotificationCenterDomainModule`
  - `NotificationCenterApplicationContractsModule` → `AbpNotificationCenterApplicationContractsModule`
  - `NotificationCenterApplicationModule` → `AbpNotificationCenterApplicationModule`
  - `NotificationCenterEntityFrameworkCoreModule` → `AbpNotificationCenterEntityFrameworkCoreModule`
  - `NotificationCenterMongoDbModule` → `AbpNotificationCenterMongoDbModule`
  - `NotificationCenterHttpApiModule` → `AbpNotificationCenterHttpApiModule`
  - `NotificationCenterHttpApiClientModule` → `AbpNotificationCenterHttpApiClientModule`
  - `NotificationCenterWebModule` → `AbpNotificationCenterWebModule`
  - `NotificationCenterPushModule` → `AbpNotificationCenterPushModule`
  - `NotificationCenterPushIdentityModule` → `AbpNotificationCenterPushIdentityModule`
  - `NotificationCenterInstallerModule` → `AbpNotificationCenterInstallerModule`

### Fixed

#### notifications

- Updated Angular workspace transitive dependencies including `hono`, `ip-address`, `proxy-addr`,
  `js-yaml` and `source-map-js`, and the demo host's transitive `moment` dependency to `2.31.0`.

## [10.0.0-rc.28] - 2026-10-12

### Added

#### blob-storing (was file-storing)

- **`Dignite.Abp.BlobStoring.Pipeline`** (`DigniteAbpBlobStoringPipelineModule`, namespace `Dignite.Abp.BlobStoring.Pipeline`):
  everyday `IBlobPipelineContributor`s for the BLOB content pipeline ABP 10.7.0 introduced. ABP ships the mechanism
  (`IBlobPipelineContributor`, `BlobContainerConfiguration.PipelineContributors`, run inside `IBlobContainer.SaveAsync` /
  `GetAsync`, in configuration order on save and in reverse on get) and no contributors; these are the ones that were
  `IFileHandler`s before, and GZip. Depends on `Volo.Abp.BlobStoring` and FileSignatures (MIT).
  - `MaxSizeContributor` - `AddMaxSizeContributor(c => c.MaxSizeInBytes = ...)`. Rejects larger content with
    `Dignite.Abp.BlobStoring:ContentTooLarge`, while the content is read: a seekable stream whose length is over the limit
    is rejected without reading, any other stream as soon as the copy passes it. The copy replaces the stream, so later
    contributors get a seekable stream with a known length.
  - `AllowedContentTypesContributor` - `AddAllowedContentTypesContributor(c => c.AllowedContentTypes = [...])`, with
    `AllowUnidentified`. Rejects content whose type, detected from the bytes, is not on the list
    (`Dignite.Abp.BlobStoring:ContentTypeNotAllowed`); entries are exact types or `type/*` wildcards.
  - `GZipContributor` - `AddGZipContributor(c => c.CompressionLevel = ...)`. Stores the content GZip-compressed and
    decompresses it on read. It is part of the stored format: do not add it to, or remove it from, a container that
    already has blobs.
  - `IMimeTypeDetector` / `MimeTypeDetector`: the MIME type from the content's signature (FileSignatures, which also
    looks inside archives, so an Office Open XML or OpenDocument file is not a plain ZIP), a text sniff for HTML, SVG and
    XML, and a policy that reconciles the result with the extension (`Dignite.Abp.BlobStoring:ContentTypeMismatch`).
    Replaceable with `[Dependency(ReplaceServices = true)]`. The README states what it does not protect against.
  - `BlobStreamBuffering` (public): capped buffering for contributors that need to re-read the content;
    `BlobStoringPipelineConsts.DefaultMaxBufferedBytes` (100 MB) bounds it when a container has no `MaxSize`. Every
    contributor that reads the content (`AllowedContentTypes`, `GZip`, the image contributors) enforces that cap,
    whether the stream is seekable or not; `MaxSize` is still recommended first because it also makes the stream
    seekable for the contributors after it.
- **`Dignite.Abp.BlobStoring.Imaging`** (`DigniteAbpBlobStoringImagingModule`, namespace `Dignite.Abp.BlobStoring.Imaging`):
  image contributors on ABP's provider-agnostic `Volo.Abp.Imaging.Abstractions`. It references no image library; the
  application adds one of ABP's providers (`Volo.Abp.Imaging.SkiaSharp`, `.ImageSharp` or `.MagickNet`).
  - `ImageResizeContributor` - `AddImageResizeContributor(c => ...)` with `MaxWidth`, `MaxHeight`, `MinWidth`,
    `MinHeight` and `Mode`. An image is resized only when its header dimensions exceed the box (an image that fits is
    stored byte for byte, never upscaled); a smaller source is rejected with
    `Dignite.Abp.BlobStoring.Imaging:ImageTooSmall`. Content that is not an image, and an image the provider does not
    support, pass through.
  - `ImageCompressContributor` - `AddImageCompressContributor()`. Re-encodes with ABP's `IImageCompressor`, keeping the
    original when the result is not smaller.
  - The image decode guard - `ConfigureImageDecodeGuard(g => ...)`, applied by both contributors before the provider
    decodes anything: `MaxSourceWidth` (8192), `MaxSourceHeight` (8192), `MaxSourcePixels` (50,000,000; about 200 MB of
    RGBA per decode in the worst case), `MaxDecompressionRatio` (100 pixels per stored byte) and `DecodeTimeout` (10 s).
    Dimensions are read from the header (PNG, JPEG, GIF, BMP, WebP, TIFF) without decoding. The timeout only
    interrupts a provider that observes the cancellation token while decoding (ImageSharp does; SkiaSharp and Magick.NET
    decode synchronously), so for those the dimension guard and the byte cap are the protections that apply.
  - Both contributors are one-way transforms, so they can be added to a container that already has blobs.
- Error codes are named, not numbered: `Dignite.Abp.BlobStoring:ContentTooLarge` / `ContentTypeMismatch` /
  `ContentTypeNotAllowed`, and `Dignite.Abp.BlobStoring.Imaging:ImageTooLarge` / `ImageTooSmall` / `ImageDecodeTimeout` /
  `ImageProcessingFailed`, each localized in English, Japanese, Simplified and Traditional Chinese. See the module's
  README for the contributor reference and
  [`blob-storing/docs/pipeline-contributors-decision.md`](blob-storing/docs/pipeline-contributors-decision.md) for why
  this replaces the old pipeline.

### Changed

- **Breaking - every NuGet package now targets ABP Framework 10.7.0 (was 10.5.0).** All `Volo.Abp.*` references in
  the root `Directory.Packages.props` and in both demo hosts moved to 10.7.0, so the packages' published
  dependencies are now `Volo.Abp.* >= 10.7.0`: a consuming host must be on ABP 10.7.0 or later. No source change was
  needed to compile against it. The Angular packages moved with it, in the next entry.
- **Breaking - every Angular package now targets `@abp/ng.*` 10.7.0, Angular 22 and TypeScript 6 (was `@abp/ng.*`
  10.5.0, Angular 21, TypeScript 5.9).** ABP 10.6 moved its Angular packages to Angular 22, so this is what matching
  the NuGet packages' ABP 10.7.0 takes. The published peer ranges are now `@abp/ng.*` `~10.7.0` and `@angular/*`
  `^22.0.0` in all three packages (`@dignite/ng.notification-center`, `@dignite/ng.flex-fields` and
  `@dignite/ng.flex-fields-ckeditor`): a consuming Angular host must be on Angular 22 and ABP 10.7. Both workspaces
  follow ABP 10.7.0's own Angular app template (`@angular/*` ~22.0, `@abp/ng.theme.lepton-x` ~5.7.0, `ng-packagr`
  ~22.0, TypeScript ~6.0.3). What else moved, and what deliberately did not:
  - `ng-zorro-antd` ~21.0.2 → ~21.3.1 in the flex-fields demo, the range `@abp/ng.components` 10.7.0 depends on, so the
    workspace still resolves one copy. It stays on the 21 line on Angular 22 for the same reason, and so does
    `@angular/cdk` (~21.2.0, whose peer range accepts Angular 22): `ng-zorro-antd` 21.3 depends on `@angular/cdk`
    `^21`, so a cdk 22 would sit beside it as a second copy. `@dignite/ng.flex-fields` keeps its `ng-zorro-antd`
    `^21.0.0` and `@angular/cdk` `~21.2.0` peers; its README now says to declare `~21.3.1` / `~21.2` for one copy.
  - `@ng-bootstrap/ng-bootstrap` (`~20.0.0` peer of `@dignite/ng.notification-center`) and `@swimlane/ngx-datatable`
    (22.0.0) do not move: `@abp/ng.theme.shared` 10.7.0 still depends on exactly those lines, whose peer ranges stop
    at Angular 21 and 20. Like ABP's own 10.7 template, the workspaces install them under Angular 22 with unmet-peer
    warnings; both build and pass their tests that way.
  - `@angular-eslint/*` stays on 21.4 with ESLint 8, as in ABP's 10.7 template: `@angular-eslint` 22 requires ESLint
    9+ and its flat config. `zone.js` stays on ~0.16.2, which Angular 22 accepts (`~0.15.0 || ~0.16.0`) and nothing
    in ABP 10.7 constrains. CKEditor (`ckeditor5` ^48, `@ckeditor/ckeditor5-angular` ^11.2) already accepts Angular
    22. Node: Angular 22 needs `^22.22.3 || ^24.15.0 || >=26`; the repository's `.nvmrc` (22.23.2) already meets it.
  - Angular's own v22 migrations were applied, each keeping v21 behaviour: every component now declares
    `ChangeDetectionStrategy.Eager`, because Angular 22 changed the default for components that declare none
    (ABP's upgrade guide lists stale loading states and lists as the symptom), and `strictTemplates: false` is now
    written out because it defaults to true. ABP's own Angular 22 upgrade guide (`abp-10-6-angular-22.md`, section
    "Updated Change Detection Behavior") calls `ChangeDetectionStrategy.Eager` a temporary compatibility measure
    for legacy components and recommends `signal()`, `toSignal()` or the `async` pipe for component state. Moving
    the libraries' components to signal-based state, so they can drop `Eager` and run under the new default, is a
    follow-up and not part of this change. TypeScript 6 changes two defaults the code was written against:
    `baseUrl` is deprecated (the workspaces' `paths` are now relative to their tsconfig, as in ABP's template) and
    `strict` defaults to true, so the root tsconfigs now set `"strict": false` explicitly. Beyond these, no library
    source changed.
- **The repository-wide security pins are gone, because ABP 10.7.0 resolves a patched version of each by itself.**
  `SQLitePCLRaw.*` 2.1.12 (GHSA-2m69-gcr7-jv3q): `Volo.Abp.EntityFrameworkCore.Sqlite` 10.7.0 brings
  `Microsoft.EntityFrameworkCore.Sqlite` 10.0.11, which depends on 2.1.12. Scriban 7.2.7 (GHSA-7jvp-hj45-2f2m, fixed in
  7.2.2): `Volo.Abp.TextTemplating.Scriban` 10.7.0 depends on Scriban 7.2.5. `Polly` stays at 8.6.3, still the version
  `Volo.Abp.PermissionManagement.Domain` 10.7.0 uses. The vulnerability gate in `ci.yml` / `release.yml` no longer
  allowlists GHSA-7jvp-hj45-2f2m, which no resolved Scriban is affected by any more.
- Demo hosts (`notifications/host/`, `flex-fields/demo/`; never published): `Volo.Abp.Studio.Client.AspNetCore`
  3.0.8 → 3.1.4, the newest release whose minimum `Volo.Abp.AspNetCore` (10.6.1) does not exceed 10.7.0 - none
  requires exactly 10.7.0 yet - and dependabot now ignores it from 3.1.5 on, until a release's ABP requirement is
  checked. LeptonX Lite 5.5.0 → 5.7.0, its release for ABP 10.7. Their inline security overrides are dropped for
  the same reason as the repository pins: MessagePack (Studio.Client 3.1.4 → MagicOnion 7.10.2 → 3.1.7),
  Microsoft.OpenApi (`Volo.Abp.Swashbuckle` 10.7.0 → Swashbuckle.AspNetCore 10.2.3 → 2.7.5), Scriban 7.2.5 and
  SQLitePCLRaw 2.1.12 are all past their advisories. Dependabot keeps ignoring Microsoft.OpenApi 3.x: Swashbuckle
  10.2.3 is still built against 2.x.
- **The vulnerability gate in `ci.yml` / `release.yml` now checks every advisory line.** Its regex only inspected the
  first advisory line of each package (and never matched a top-level package's row), so the three High
  SixLabors.ImageSharp 3.1.11 advisories reaching the earlier Imaging package through `Volo.Abp.Imaging.ImageSharp` 10.7.0
  went unseen. They are not allowlisted: the fixed releases (3.2.0, 4.1.3) require a Six Labors license key to build, so the
  package that reached them was replaced instead - `Dignite.Abp.BlobStoring.Imaging` (see blob-storing below) references only
  ABP's imaging abstractions, and nothing in the solution references ImageSharp any more.
- The four per-module NuGet package smoke-test scripts are now one, `build/smoke-test-nuget-packages.ps1 <artifacts>
  <version> -Module <name>`. Each module's package list and the types the generated consumer touches moved to
  `<module>/.github/scripts/nuget-surface.psd1`; `ci.yml` and `release.yml` call the shared script. The checks
  themselves are unchanged.

#### blob-storing (was file-storing)

- **Breaking - `file-storing/` is now `blob-storing/`, its packages are `Dignite.Abp.BlobStoring.*`, and the `IFileHandler`
  pipeline and `IFileStorer` are gone.** ABP 10.7.0's `IBlobPipelineContributor` is the same idea as `IFileHandler` (a
  per-container ordered list of steps over a stream), so the module keeps no pipeline of its own: it ships contributors for
  ABP's (see Added), and what used to wrap the container (`IFileStorer`, `StoredFileInfo`, `IBlobNameGenerator`) is now the
  calling application's. The module is pre-stable and the rename adopts ABP's own naming
  (`Dignite.Abp.BlobStoring.<Addition>`, as `Volo.Abp.BlobStoring.<Provider>`), so it falls under the one exception the
  repository's PackageId invariant allows - the same one `10.0.0-rc.24` used for the notifications packages - and is not a
  precedent for renaming after a layout change. Why, and the wrapper that lost:
  [`blob-storing/docs/pipeline-contributors-decision.md`](blob-storing/docs/pipeline-contributors-decision.md).
- The folder `file-storing/` is `blob-storing/`, and its solution is `blob-storing/Dignite.Abp.BlobStoring.slnx`, holding
  `src/Dignite.Abp.BlobStoring.Pipeline`, `src/Dignite.Abp.BlobStoring.Imaging` and a test project for each.
- Error codes: `Dignite.Abp.File:0001`-`0005` and `Dignite.Abp.FileStoring.Imaging:0001`-`0006` are replaced by the named
  codes under `Dignite.Abp.BlobStoring` and `Dignite.Abp.BlobStoring.Imaging` (table below). The Imaging package has a
  namespace of its own because ABP maps one code namespace to one localization resource.
- `IMimeTypeDetector.DetectAsync(Stream, string? fileName = null, CancellationToken = default)`: `fileName` is optional. A
  blob name without an extension gets no extension reconciliation; the content alone decides the type.
- The image decode guard's defaults are 8192 x 8192 pixels and 50,000,000 pixels in total (the handler's were 4096 x 4096
  and 16,000,000), because the old values rejected ordinary 24 MP camera originals.

  > **Migrate:** the old types are removed, not obsoleted. Update the packages, modules, namespaces and the container
  > configuration as below; code that called `IFileStorer` moves to the calling sequence at the end.
  >
  > | rc.27 | Now |
  > |---|---|
  > | package `Dignite.Abp.FileStoring`, `DigniteAbpFileStoringModule`, namespace `Dignite.Abp.FileStoring` | package `Dignite.Abp.BlobStoring.Pipeline`, `DigniteAbpBlobStoringPipelineModule`, namespace `Dignite.Abp.BlobStoring.Pipeline` |
  > | package `Dignite.Abp.FileStoring.Imaging`, `DigniteAbpFileStoringImagingModule`, namespace `Dignite.Abp.FileStoring.Imaging` | package `Dignite.Abp.BlobStoring.Imaging`, `DigniteAbpBlobStoringImagingModule`, namespace `Dignite.Abp.BlobStoring.Imaging`; **and add one of ABP's imaging providers explicitly** (`Volo.Abp.Imaging.SkiaSharp`, `.ImageSharp` or `.MagickNet`, with its module) - the package no longer brings ImageSharp |
  > | `AddFileSizeLimitHandler(h => h.MaxFileSize = 20)` (megabytes) | `AddMaxSizeContributor(c => c.MaxSizeInBytes = 20 * 1024 * 1024)` (bytes) |
  > | `AddFileTypeCheckHandler(h => h.AllowedFileTypeNames = [".pdf"])` (extensions) | `AddAllowedContentTypesContributor(c => c.AllowedContentTypes = ["application/pdf"])` - **content types now, matched against the detected content, not file extensions** |
  > | `AddImageResizeHandler(h => { h.ImageWidth = w; h.ImageHeight = h; h.ImageSizeMustBeLargerThanPreset = true; h.MaxImageWidth / MaxImageHeight / MaxPixelCount / MaxDecompressionRatio / DecodeTimeoutSeconds })` | `AddImageResizeContributor(c => { c.MaxWidth = w; c.MaxHeight = h; c.MinWidth = w; c.MinHeight = h; })` (the minimums only where `ImageSizeMustBeLargerThanPreset` was on) + `AddImageCompressContributor()` (the handler compressed after resizing) + `ConfigureImageDecodeGuard(g => { g.MaxSourceWidth; g.MaxSourceHeight; g.MaxSourcePixels; g.MaxDecompressionRatio; g.DecodeTimeout = TimeSpan.FromSeconds(n) })` |
  > | `IFileStorer.StoreAsync` / `DeleteAsync` | `IBlobContainer.SaveAsync` / `DeleteAsync`, with the caller-side sequence below |
  > | `StoredFileInfo` (`BlobName`, `Size`, `MimeType`, `Hash`) | the caller computes what its row needs: `IMimeTypeDetector.DetectAsync`, SHA-256, the length - of the *upload*, not of the bytes after a resize or GZip |
  > | `IBlobNameGenerator`, `RandomBlobNameGenerator`, `SetBlobNameGenerator<T>()` | the caller names its blobs (a GUID), and saves with `overrideExisting: false` |
  > | `ContainerNameValidator`, `FileConsts`, `ImageFormatHelper`, `FileHandlerContext` | removed |
  > | `Dignite.Abp.File:0001` (`FileTooLarge`) | `Dignite.Abp.BlobStoring:ContentTooLarge` |
  > | `Dignite.Abp.File:0002` (`InvalidImageType`) | `Dignite.Abp.BlobStoring:ContentTypeNotAllowed` |
  > | `Dignite.Abp.File:0003` (`MissingFileExtension`), `0004` (`Containers.NotFound`) | no replacement: an extension is no longer required, and there is no container-name check |
  > | `Dignite.Abp.File:0005` (`ContentTypeMismatch`) | `Dignite.Abp.BlobStoring:ContentTypeMismatch` |
  > | `Dignite.Abp.FileStoring.Imaging:0001` (`ImageSizeTooSmall`) | `Dignite.Abp.BlobStoring.Imaging:ImageTooSmall` |
  > | `...Imaging:0002` (`ImageResizeFailure`) | `Dignite.Abp.BlobStoring.Imaging:ImageProcessingFailed` |
  > | `...Imaging:0003` (`ImageTooLarge`) | `Dignite.Abp.BlobStoring.Imaging:ImageTooLarge` |
  > | `...Imaging:0004` (`ImageFormatNotSupported`), `0006` (`ImageResizeDimensionsTooLarge`) | no replacement: an image the provider does not support passes through unchanged; to forbid it, list the allowed types in `AddAllowedContentTypesContributor` |
  > | `...Imaging:0005` (`ImageDecodeTimeout`) | `Dignite.Abp.BlobStoring.Imaging:ImageDecodeTimeout` |
  >
  > Behaviour that changes with it:
  > - **A container without `AddMaxSizeContributor` is capped at `BlobStoringPipelineConsts.DefaultMaxBufferedBytes`
  >   (100 MB, as `IFileStorer`'s `FileConsts.DefaultMaxFileSizeInBytes` was) by every contributor that reads the content;
  >   a container with no contributor at all has no limit.** Add `AddMaxSizeContributor` with an explicit limit to every
  >   container that takes uploads.
  > - Put the contributors in the recommended order: `MaxSize`, `AllowedContentTypes`, image contributors, GZip.
  > - Nothing deletes a partially written blob after a failed save any more; deleting the blob when your own metadata
  >   write fails is still yours to do.
  >
  > The calling sequence that replaces `IFileStorer.StoreAsync` (see the README for the explanation):
  >
  > ```csharp
  > await using var content = await BlobStreamBuffering.CopyToBufferAsync(upload, maxBytes, cancellationToken);
  > var mimeType = await _mimeTypeDetector.DetectAsync(content, fileName, cancellationToken);
  > var hash = Convert.ToHexString(await SHA256.HashDataAsync(content, cancellationToken));
  > content.Position = 0;
  > var blobName = GuidGenerator.Create().ToString("N");
  > await _container.SaveAsync(blobName, content, overrideExisting: false, cancellationToken);   // the contributors run here
  > try { /* insert your metadata row: blobName, fileName, mimeType, content.Length, hash */ }
  > catch { await _container.DeleteAsync(blobName, CancellationToken.None); throw; }
  > ```

#### notifications

- `Dignite.Abp.Notifications.Emailing` no longer lists Scriban as a dependency of its own. The Scriban pin had put
  `Scriban >= 7.2.7` into its published dependency list; consumers now get 7.2.5 through `Volo.Abp.Emailing` 10.7.0.
- ABP 10.7's `GdprUserDataDeletionRequestedEto` carries a `TenantId`, and when the publisher sets it the event bus
  runs `GdprUserDataDeletionRequestedHandler` inside that tenant. The handler is unchanged: it still deletes the
  user's rows by user id in every tenant sharing the database, so it is not narrowed to the event's tenant.
- `Dignite.Abp.Notifications.Emailing.Identity` and `Dignite.NotificationCenter.Push.Identity` depend on
  `AbpIdentityDomainModule`, which in ABP 10.7 registers the Identity token providers and calls
  `AddDataProtection()`. A process loading either module now loads a Data Protection key ring at startup (and creates
  one when the store is empty), even if it never issues an Identity token.
- The notifications solution files are renamed from `Dignite.NotificationCenter.{slnx,abpsln,abpmdl}` to
  `Dignite.Abp.Notifications.{slnx,abpsln,abpmdl}`, matching the module's root package family. No package, project or
  namespace is renamed (`Dignite.NotificationCenter.Installer` keeps its name); the Installer package now ships
  `content/Dignite.Abp.Notifications.abpmdl`.
- The "Introducing the ABP Notification Center" article moved from `docs/en/articles/` to
  `notifications/docs/articles/`.

#### flex-fields

- The kernel maps no relationship between a host entity and its `FlexFieldIndexBase<TEntity>` rows; a host that adds
  one without a navigation on the host entity - the demo's `HasOne<Product>().WithMany()` for
  `ProductFlexFieldIndex` - sees ABP 10.7 stop updating the tracked host entity (concurrency stamp, modification
  audit, entity updated event) when only its index rows change. No change here; the demo is left as is.

### Removed

#### blob-storing (was file-storing)

- The NuGet packages `Dignite.Abp.FileStoring` and `Dignite.Abp.FileStoring.Imaging` are no longer published, starting with
  this version. Their replacements are `Dignite.Abp.BlobStoring.Pipeline` and `Dignite.Abp.BlobStoring.Imaging` (see
  Changed for the mapping). The IDs are retired, not reused for something else.
- The pipeline and its runner: `IFileHandler`, `FileHandlerContext`, `IFileStorer` / `FileStorer` and its typed-container
  extensions, `StoredFileInfo`.
- `IBlobNameGenerator`, `RandomBlobNameGenerator`, `SetBlobNameGenerator<T>()` / `GetBlobNameGeneratorType()` and
  `BlobContainerConfigurationNames.BlobNameGenerator`; `ContainerNameValidator`.
- The handlers and their configuration: `FileSizeLimitHandler`, `FileTypeCheckHandler`, `ImageResizeHandler`, with their
  `*Configuration` / `*ConfigurationNames` and `AddFileSizeLimitHandler` / `AddFileTypeCheckHandler` /
  `AddImageResizeHandler`.
- `FileConsts`, `FileErrorCodes`, `FileStoringImagingErrorCodes`, `ImageFormatHelper`, `FileStoringResource`.

### Fixed

#### notifications

- The two `*.TestBase` projects no longer get Fody and ConfigureAwait.Fody on a Release build, which logged "Could not
  find a FodyWeavers.xml" and wrote a stray `FodyWeavers.xml` into each folder. They set `IsTestProject` to false so
  `dotnet test` skips them, and that override (evaluated after the root `Directory.Build.props`) had re-enabled the
  weaver; the root file now decides from its own private test-tree property.
- The ABP Studio run profile (`host/etc/run-profiles/Default.abprun.json`) pointed the Angular app and the proxy
  generator at `../../angular`; both now resolve to `notifications/angular`.
- The NuGet package smoke test now also covers `Dignite.Abp.Notifications.Push`, `.Push.Expo`,
  `Dignite.NotificationCenter.Push` and `.Push.Identity`.

#### flex-fields

- The `Dignite.Abp.FlexFields.Installer` package now ships the module manifest (`content/Dignite.Abp.FlexFields.abpmdl`)
  instead of the demo application's: it listed only `Dignite.Abp.FlexFields.Demo` plus the demo template's ABP module
  imports, so ABP Studio saw the demo, not the module. It now lists the `src`, `test` and `demo` packages, as the
  notifications manifest does, and `Dignite.Abp.FlexFields.CKEditor` has the `.abppkg` it was missing.
- CI and the release workflow now run `Dignite.Abp.FlexFields.Web.Tests`; they were never run before.
- The NuGet package smoke test now also covers `Dignite.Abp.FlexFields.Web`, `.CKEditor` and `.CKEditor.Web`.
- The demo's `etc/scripts/initialize-solution.ps1` builds `Dignite.Abp.FlexFields.slnx` from the module root instead of
  running a bare `dotnet build` in a folder with no solution.

#### aspnetcore-mcp

- CI now uploads the `aspnetcore-mcp` coverage to Codecov (it was collected but never uploaded).

## [10.0.0-rc.27] - 2026-10-10

### Added

#### flex-fields

- `CKEDITOR_DISPLAY_CONTRIBUTORS` / `CKEditorDisplayContributor` (`@dignite/ng.flex-fields-ckeditor`): a multi provider
  through which the host rewrites the HTML the read-only view (`ff-ckeditor-view`) displays, the counterpart of
  `CKEDITOR_CONFIG_CONTRIBUTORS` for display. A contributor gets the HTML (a Markdown value already converted) and a
  context (the field and its content format) and returns the HTML to show; contributors run in registration order,
  once whenever the view's value or field changes, before Angular's sanitizer. With none registered nothing changes.
  See the package README for an example that prefixes stored relative image addresses with the API host.

## [10.0.0-rc.26] - 2026-10-10

### Added

#### flex-fields

- `CKEDITOR_CONFIG_CONTRIBUTORS` / `CKEditorConfigContributor` (`@dignite/ng.flex-fields-ckeditor`): a multi provider
  through which the host changes the CKEditor 5 configuration each `CKEditor` field's editor is created with — extra
  plugins, toolbar, any other `EditorConfig` option. A contributor gets the composed configuration and a context (the
  loaded `ckeditor5` package, the field, its mode and content format) and changes it in place or returns a
  replacement; contributors run in registration order, once per editor. With none registered nothing changes. See the
  package README for an example that shows stored relative image addresses from the API host while editing, keeping
  `getData()` relative.

## [10.0.0-rc.25] - 2026-10-10

### Added

#### file-storing

- `IFileStorer` (default `FileStorer`, transient) in `Dignite.Abp.FileStoring` — the runner of a container's
  `IFileHandler` pipeline, which until now existed only inside File Explorer's `FileDescriptorManager`.
  `StoreAsync(containerName, fileName, stream, cancellationToken)` validates the container name, copies the upload
  into a buffer capped at the container's size limit, detects the MIME type from the content, runs the handlers in
  their configured order, hashes the result with SHA-256, names it with the container's `IBlobNameGenerator` and saves
  it without overwriting, deleting a partially written blob again when the save fails. It returns
  `StoredFileInfo { BlobName, Size, MimeType, Hash }`, all describing the stored (post-handler) bytes.
  `DeleteAsync(containerName, blobName, cancellationToken)` removes a blob. `StoreAsync<TContainer>` /
  `DeleteAsync<TContainer>` extensions take a typed container. Content dedup and file metadata stay with the caller:
  store first, write your row, and call `DeleteAsync` if the row fails. See
  [`file-storing/docs/core-only-decision.md`](file-storing/docs/core-only-decision.md).
- `IMimeTypeDetector` (default `MimeTypeDetector`): MIME type from the content's signature, reconciled with the file
  extension. A file whose content contradicts its extension (an executable named `.png`, text named `.pdf`) is
  rejected with the new error code `Dignite.Abp.File:0005`; formats without a signature (text, CSV, JSON, SVG) fall
  back to the extension, unknown ones to `application/octet-stream`.
- `SetBlobNameGenerator<T>()` / `GetBlobNameGeneratorType()` and `BlobContainerConfigurationNames.BlobNameGenerator`
  (same `"BlobNameGenerator"` key) now live in core; they were part of `Dignite.FileExplorer.Domain`.
- `FileConsts.DefaultMaxFileSizeInBytes` (100 MB): the cap `IFileStorer` applies to a container without
  `AddFileSizeLimitHandler`.
- `FileHandlerContext.CancellationToken`, the store operation's token, as on ABP's `BlobPipelineContext`.

#### flex-fields

- `CKEditorUploadProvider` / `CKEDITOR_UPLOAD_PROVIDER` (`@dignite/ng.flex-fields-ckeditor`): the host registers how an
  inline image is uploaded (`upload(file, containerName)` resolving to the URL to embed). The package ships no
  implementation.

### Changed

#### file-storing

- **The MIME type comes from the content.** Under `IFileStorer`, `FileHandlerContext.MimeType` and
  `StoredFileInfo.MimeType` are detected from the bytes; the API takes no caller-supplied MIME type at all, and
  `FileTypeCheckHandler`'s extension check runs only after the extension has been checked against the content.
- **The size limit binds while copying.** `IFileStorer` stops reading an upload as soon as it passes the container's
  limit (and rejects a seekable stream whose length is over the limit before reading it), instead of buffering it
  whole and checking afterwards.
- `ImageResizeHandler` links the operation's cancellation token into its decode timeout and passes it to ABP's image
  resizer and compressor. A caller's cancellation now surfaces as `OperationCanceledException`, not as the
  decode-timeout error.
- `FileHandlerContext`'s constructor takes an optional trailing `CancellationToken` — source compatible, but code
  compiled against rc.24 must be recompiled.

#### flex-fields

- **Breaking — the CKEditor image upload target is the host's.** The adapter no longer posts to
  `POST /api/file-explorer/files` with apiName `FileExplorer`; `CKEditorUploadAdapter` takes the host's
  `CKEditorUploadProvider`. Without a registered `CKEDITOR_UPLOAD_PROVIDER` the upload-image button is omitted, as it
  already was for a field with no `CKEditor.ImagesContainerName`.

  > **Migrate:** a host that relied on the File Explorer upload registers a provider for its own file API
  > (`{ provide: CKEDITOR_UPLOAD_PROVIDER, useExisting: MyUploadProvider }`); see the package README.

### Removed

#### file-storing

- **File Explorer has left this repository.** `file-storing/` is now only the enhancement layer on ABP BlobStoring
  (`Dignite.Abp.FileStoring`, `Dignite.Abp.FileStoring.Imaging`). These packages are no longer published from here,
  starting with this version:
  - NuGet: `Dignite.FileExplorer.Domain.Shared`, `.Domain`, `.Application.Contracts`, `.Application`, `.HttpApi`,
    `.HttpApi.Client`, `.EntityFrameworkCore`, `.MongoDB`, `.Mcp`, `.Installer`.
  - npm: `@dignite/ng.file-explorer`.

  The file browser is the CMS media library; it moves to the [`site`](https://github.com/dignite-projects/site)
  repository as a Site feature, under the Site namespace (a new package identity, not a continuation of these IDs).
  An application that only needs files stored safely (attachments, uploads tied to its own entities) uses
  `IFileStorer` from core and keeps its own metadata. The demo host (`Dignite.FileExplorer.Web.Host`) and the
  module's Angular workspace are gone with it; the module's solution is `file-storing/Dignite.Abp.FileStoring.slnx`.

#### flex-fields

- The FileExplorer field type: NuGet `Dignite.Abp.FlexFields.FileExplorer` and `Dignite.Abp.FlexFields.FileExplorer.Web`,
  npm `@dignite/ng.flex-fields-file-explorer`. A media-picker field belongs with the media library and moves to the
  `site` repository with it. The flex-fields demo no longer seeds an `images` field.

## [10.0.0-rc.24] - 2026-10-09

### Added

#### notifications

- `NullNotificationPublisher` (Abstractions), the null default of `INotificationPublisher`, after ABP's `NullSmsSender`.
- `NotificationDefinitionsChangedEto` (`Dignite.Abp.Notifications.Domain.Shared`, wire name
  `Dignite.Abp.Notifications.NotificationDefinitionsChanged`), after ABP's `DynamicPermissionDefinitionsChangedEto`:
  the saver publishes the names of the definitions a save inserted or changed, through the distributed event bus in
  its unit of work (into the outbox when one is configured). Group-only changes and deletions publish nothing, as in
  ABP. Nothing in the module handles it; the dynamic store still reloads through the common stamp.
- `Dignite.Abp.Notifications.Domain.Shared` (`netstandard2.0;netstandard2.1;net10.0`): the record column sizes
  (`NotificationDefinitionRecordConsts`, `NotificationGroupDefinitionRecordConsts`, moved from the definition store)
  and the event above.
- `Dignite.Abp.Notifications.MongoDB` (`AbpNotificationsMongoDbModule`, namespace `Dignite.Abp.Notifications.MongoDB`):
  the definition store on MongoDB, after `Volo.Abp.PermissionManagement.MongoDB` and `Volo.Abp.FeatureManagement.MongoDB`
  — the EF Core package's counterpart for hosts whose Notification Center runs on `Dignite.NotificationCenter.MongoDB`.
  `NotificationDefinitionStoreMongoDbContext` (`[IgnoreMultiTenancy]`, connection string `NotificationCenter`) keeps the
  records in the `NotifDefinitionGroups` / `NotifDefinitions` collections with the EF Core tables' indexes (a unique
  `Name` on both, `GroupName` on the definitions), and `ConfigureNotificationDefinitionStore()` maps them into a host's
  own MongoDB context. The saver's unit of work is transactional, as in ABP, so MongoDB must run as a replica set.

### Changed

#### notifications

- **Breaking - the notifications packages follow ABP's package layout.** One `.Abstractions` package holds every
  contract and its null default (as `Volo.Abp.Authorization.Abstractions` does), the in-process implementation takes
  the plain name (as `Volo.Abp.BackgroundJobs` does), remote publishing lives in a `.Client` package (as
  `RemotePermissionChecker` lives in `Volo.Abp.AspNetCore.Mvc.Client(.Common)`), and the definition store is the feature's
  `.Domain.Shared` / `.Domain` / `.EntityFrameworkCore` (as `Volo.Abp.PermissionManagement.Domain` is):

  | rc.23 package | rc.24 package | rc.23 module | rc.24 module |
  |---|---|---|---|
  | `Dignite.Abp.Notifications` (contracts) | `Dignite.Abp.Notifications.Abstractions` | `AbpNotificationsModule` | `AbpNotificationsAbstractionsModule` |
  | `Dignite.Abp.Notifications.Distribution` | `Dignite.Abp.Notifications` (implementation) | `AbpNotificationsDistributionModule` | `AbpNotificationsModule` |
  | `Dignite.Abp.Notifications.Remote` | `Dignite.Abp.Notifications.Client` | `AbpNotificationsRemoteModule` | `AbpNotificationsClientModule` |
  | `Dignite.Abp.Notifications.DefinitionStore` | `Dignite.Abp.Notifications.Domain` + `Dignite.Abp.Notifications.Domain.Shared` | `AbpNotificationsDefinitionStoreModule` | `AbpNotificationsDomainModule` (+ `AbpNotificationsDomainSharedModule`) |
  | `Dignite.Abp.Notifications.DefinitionStore.EntityFrameworkCore` | `Dignite.Abp.Notifications.EntityFrameworkCore` | `AbpNotificationsDefinitionStoreEntityFrameworkCoreModule` | `AbpNotificationsEntityFrameworkCoreModule` |

  Everything Core held — the definition API and its static/dynamic stores, `NotificationRoutingOptions`, the channel
  resolver, `INotificationPublisher`, `INotificationStore`, `INotificationDistributor`, `INotificationPermissionChecker`,
  the info records, `NotificationEntityIdentifier`, the routing-name startup check — moved into Abstractions with the
  same `Dignite.Abp.Notifications` namespace, as did `NullNotificationStore` and `AlwaysGrantedNotificationPermissionChecker`
  from Distribution. `AbpNotificationsAbstractionsModule` now also depends on `AbpFeaturesModule` and runs Core's
  options validation. Abstractions keeps `netstandard2.0;netstandard2.1;net10.0`. The types moved assembly, so modules
  compiled against rc.23 must be recompiled.

  > **Migrate — business modules: `AbpNotificationsModule` changed meaning.** In rc.23 it was the contracts module a
  > business module depended on; in rc.24 it is the in-process implementation and brings the distributor, the
  > distribution job and both event handlers. A business module (for example an `*.Application` project that defines
  > and publishes notifications) changes its csproj reference from `Dignite.Abp.Notifications` to
  > `Dignite.Abp.Notifications.Abstractions` and its `[DependsOn(typeof(AbpNotificationsModule))]` to
  > `[DependsOn(typeof(AbpNotificationsAbstractionsModule))]`. Left as it is, the module still compiles and pulls the
  > implementation into every process that hosts it — in a publisher with `.Client` the local publisher then wins and
  > the publisher distributes its notifications itself instead of sending them to the notification service.

  **Migrate — hosts:**
  - Monolith (distributes in-process): replace `Dignite.Abp.Notifications.Distribution` with `Dignite.Abp.Notifications`
    and `AbpNotificationsDistributionModule` with `AbpNotificationsModule`. A host with `Dignite.NotificationCenter.Application`
    gets it from there.
  - Publisher of a split deployment: replace `Dignite.Abp.Notifications.Remote` with `Dignite.Abp.Notifications.Client`
    (`AbpNotificationsClientModule`, namespace `Dignite.Abp.Notifications.Client`), and
    `Dignite.Abp.Notifications.DefinitionStore.EntityFrameworkCore` with `Dignite.Abp.Notifications.EntityFrameworkCore`.
  - Notification service: `Dignite.Abp.Notifications.Distribution` → `Dignite.Abp.Notifications`,
    `Dignite.Abp.Notifications.DefinitionStore(.EntityFrameworkCore)` → `Dignite.Abp.Notifications.Domain` /
    `Dignite.Abp.Notifications.EntityFrameworkCore` (`AbpNotificationsEntityFrameworkCoreModule`).
  - Namespaces: `Dignite.Abp.Notifications.DefinitionStore` → `Dignite.Abp.Notifications` (the record entities,
    `NotificationDefinitionStoreOptions`, `NotificationDefinitionStoreDbProperties`, the saver, the dynamic store),
    `Dignite.Abp.Notifications.DefinitionStore.EntityFrameworkCore` → `Dignite.Abp.Notifications.EntityFrameworkCore`.
    `NotificationDefinitionStoreDbContext`, `ConfigureNotificationDefinitionStore()`, the `NotificationCenter`
    connection string name and the tables are unchanged. The record entities' CLR names change, so a host's EF model
    snapshot names them differently; the demo host's snapshot was updated and `dotnet ef migrations
    has-pending-model-changes` reports no change, so no migration is needed for the rename itself.

- **Breaking - `.Client` and the in-process implementation no longer exclude each other; the local publisher wins.**
  rc.23's Remote module failed the start when an `INotificationDistributor` was registered. `RemoteNotificationPublisher`
  now registers with `TryRegister` (it used `ReplaceServices`), as ABP's `HttpClientUserRoleFinder` yields to a local
  `UserRoleFinder`: with both packages installed, `DefaultNotificationPublisher` is resolved in either module order and
  the process distributes itself; with only `.Client`, `RemoteNotificationPublisher` is.
- **Breaking - a host without any publisher resolves `NullNotificationPublisher`** instead of failing on the first
  resolution of `INotificationPublisher`: each publish logs a warning naming the notification and returns. It is
  registered by `AbpNotificationsAbstractionsModule.PostConfigureServices` (`TryAdd`, after every module's own
  registrations), so the local and the remote publisher always win over it.
- **Breaking - `StaticNotificationDefinitionSaver` takes an `IDistributedEventBus`**, and
  `UpdateChangedNotificationsAsync` takes the `List<string>` that receives the names of the inserted and changed
  definitions (ABP's `StaticPermissionSaver` signature). Only subclasses of the saver are affected.

### Removed

#### notifications

- The package ids `Dignite.Abp.Notifications.Distribution`, `Dignite.Abp.Notifications.Remote`,
  `Dignite.Abp.Notifications.DefinitionStore` and `Dignite.Abp.Notifications.DefinitionStore.EntityFrameworkCore` (see
  the table above), the modules `AbpNotificationsDistributionModule`, `AbpNotificationsRemoteModule`,
  `AbpNotificationsDefinitionStoreModule`, `AbpNotificationsDefinitionStoreEntityFrameworkCoreModule`, and the startup
  check that made Remote and Distribution exclusive.

## [10.0.0-rc.23] - 2026-10-09

### Added

#### notifications

- **Split deployment: publish in one process, distribute in another.** The new `Dignite.Abp.Notifications.Remote`
  package replaces `INotificationPublisher` with `RemoteNotificationPublisher`, for a service whose inbox and channels
  live in a separate notification service. It checks that the definition exists, serializes the payload, resolves the
  channels with the local `INotificationChannelResolver` (the routing rules are configured where the business module
  runs) and publishes one `NotificationPublishRequestedEto` per notification — into the publisher's outbox when a unit
  of work is active, in the same transaction as the business change. The notification service handles it with
  `NotificationPublishRequestedHandler`: the publisher's notification id, tenant, payload JSON and channels are kept,
  small explicit fan-outs are distributed inline and the rest through the service's own job. Remote and Distribution
  in one process fail the start. See "Split deployment" in the notifications README.
- **`NotificationPublishRequestedEto`** (Abstractions, wire name `Dignite.Abp.Notifications.NotificationPublishRequested`):
  a flat, default-System.Text.Json POCO carrying the payload as `DataJson`, the recipients and the resolved channels.
  It implements `IMultiTenant`, so the receiving bus runs the handler in its tenant, host included. Abstractions now
  references `Volo.Abp.MultiTenancy.Abstractions`.
- `NotificationInfo.Channels` carries channels resolved by a publisher in another process; the distributor uses them
  as they are and asks neither the resolver nor the definition manager for routing.
- `NotificationStore.InsertNotificationAsync` skips a notification id it already holds, so a second run of the same
  distribution (a redelivered publish request, a retried job) does not fail on the primary key.
- **Definition catalog: `Dignite.Abp.Notifications.DefinitionStore` and
  `Dignite.Abp.Notifications.DefinitionStore.EntityFrameworkCore`.** A notification service that hosts no business
  module learns the publishers' definitions the way an ABP microservice learns other services' permissions: every
  process saves its static definitions to shared tables at startup (`StaticNotificationDefinitionSaver`, in the
  background with Polly retries), and a process with `NotificationDefinitionStoreOptions.IsDynamicNotificationStoreEnabled`
  reads them (`DynamicNotificationDefinitionStore`, reloaded within 30 seconds of a change through a common stamp in the
  distributed cache). Each part follows ABP's permission management domain, including the per-application hash that
  skips unchanged saves and the rule that a save deletes only what `DeletedNotifications` / `DeletedNotificationGroups`
  list, so services sharing the tables never delete each other's records. Display texts are stored by resource name
  (`L:Resource,Key`) and resolved in the reader, through ABP's external localization store when the resource is not
  registered there. The EF Core package maps `NotifDefinitionGroups` / `NotifDefinitions` on the `NotificationCenter`
  connection string (`[IgnoreMultiTenancy]`) and adds `ConfigureNotificationDefinitionStore()` for the host's migration
  DbContext; no migrations ship. The process that reads the store must also turn on ABP's
  `IsDynamicPermissionStoreEnabled` / `IsDynamicFeatureStoreEnabled` (not checked; see the README). A MongoDB
  implementation is a follow-up. The repository now pins `Polly` 8.6.3 (the version ABP 10.5's own stores use). See
  "Definition catalog" in the notifications README.
- `IStaticNotificationDefinitionStore` / `StaticNotificationDefinitionStore` (the providers' definitions, built once)
  and `IDynamicNotificationDefinitionStore` with its empty default `NullDynamicNotificationDefinitionStore` in Core,
  after ABP's static and dynamic feature definition stores.

### Changed

#### notifications

- **Breaking - the distribution pipeline moved out of `Dignite.Abp.Notifications` into the new
  `Dignite.Abp.Notifications.Distribution` package.** Every process that referenced Core registered the distribution
  job and the delivery event handler, so two services carrying business modules shared the job queue and both received
  every `NotificationDeliveryRequestedEto`. Core keeps what business modules use — definitions, routing, the
  `INotificationPublisher` contract, `NotificationInfo` and the other info records, the `INotificationStore` /
  `INotificationDistributor` / `INotificationPermissionChecker` contracts — with unchanged namespaces and package id, so
  modules compiled against rc.22 keep working. `DefaultNotificationPublisher`, `DefaultNotificationDistributor`,
  `NotificationDistributionJob(Args)`, `NotificationDeliveryRequestedHandler`, `NullNotificationStore`,
  `AlwaysGrantedNotificationPermissionChecker`, `NotificationSubscriptionManager` and `NotificationDistributionOptions`
  moved to Distribution (same `Dignite.Abp.Notifications` namespace), as did the unhosted-channel warning and the
  stateless no-channel startup check; Core keeps the check for rules naming undefined notifications.
  **`AbpNotificationsModule` no longer registers the delivery handler, the job or `NotificationDistributionOptions`**,
  and depends only on Abstractions and Features. **Migrate:** a host without the Notification Center adds
  `Dignite.Abp.Notifications.Distribution` and `[DependsOn(typeof(AbpNotificationsDistributionModule))]`; otherwise
  `INotificationPublisher` has no implementation. `Dignite.NotificationCenter.Application` depends on Distribution, so a
  host with the Notification Center gets it automatically. Test hosts that relied on Core's publisher add Distribution
  too.
- **Breaking - `NotificationInfo.Data` is now `NotificationInfo.DataJson`**, the discriminator-tagged JSON produced by
  `INotificationDataSerializer`. The publisher serializes once, at the publish boundary — an unregistered payload type
  now fails there, before anything is persisted or enqueued — and the string travels from there: the store writes and
  returns it unchanged, the distributor copies it onto every delivery event, and the job args round-trip through any
  serializer. A process that distributes no longer needs the payload's CLR type. `UserNotificationAppService`
  hydrates `UserNotificationDto.Data` through the tolerant `INotificationDataSerializer.Deserialize`, so the REST and C#
  client contracts are unchanged. `DefaultNotificationDistributor` and `NotificationStore` no longer take the
  serializer, and `NotificationStore.DeserializeDurableData` is gone. `DefaultNotificationPublisher` takes the new
  `NotificationDistributionDispatcher` (the inline-or-job decision it now shares with the remote-publish handler) and
  the serializer.
- **Breaking - the distribution job is named `Dignite.Abp.Notifications.Distribute`** (`[BackgroundJobName]`) instead of
  the args type's full name, so its queue is a stable contract of Distribution. Jobs still queued under the old name are
  not picked up after the upgrade; drain the queue first.
- `NullNotificationStore` and `AlwaysGrantedNotificationPermissionChecker` register with `TryRegister`: the packages
  that replace them depend on Core, not Distribution, so module order no longer guarantees that the replacement is
  registered last.
- **Breaking - `Dignite.Abp.Notifications.Identity` no longer depends on `Volo.Abp.Identity.Domain`; the host must be
  able to resolve ABP's `IUserRoleFinder`.** `IdentityNotificationPermissionChecker` used
  `IIdentityUserRepository` and `IUserClaimsPrincipalFactory<IdentityUser>`, which tied the package to the Identity
  database. It now asks `IUserRoleFinder` (`Volo.Abp.Identity.Domain.Shared`) for the recipient's role names, builds
  the principal ABP's permission providers read (`UserId`, one `Role` per role, and `TenantId` when a tenant is
  current) and calls `IPermissionChecker`. The package references `Volo.Abp.Authorization` and
  `Volo.Abp.Identity.Domain.Shared`; the package id, namespace, class name and `AbpNotificationsIdentityModule` are
  unchanged. **Migrate:** a monolith that already installs `Volo.Abp.Identity.Domain` needs nothing, it registers
  `UserRoleFinder`. A host without it must register an `IUserRoleFinder`, normally by installing an Identity
  `HttpApi.Client` package (`Volo.Abp.Identity.Pro.HttpApi.Client`, whose `HttpClientUserRoleFinder` calls the
  Identity service), and enable `IsDynamicPermissionStoreEnabled`. Installing the package no longer pulls in the
  Identity domain or needs the Identity database. A recipient that no longer exists is no longer rejected up front:
  it has no roles and is granted only what is granted to it directly.
- **Breaking - `INotificationDefinitionManager` is asynchronous**: `Get` / `GetOrNull` / `GetAll` / `GetGroups` /
  `GetGroupOrNull` become `GetAsync` / `GetOrNullAsync` / `GetAllAsync` / `GetGroupsAsync` / `GetGroupOrNullAsync`,
  because the manager now merges the definitions of this process with those of the definition catalog (static first,
  a dynamic definition or group only under a name no static one has, as ABP's `FeatureDefinitionManager`). Business
  modules' production code uses only the definition API and is unaffected; code that calls the manager — tests that
  assert a definition included — awaits the new methods. `NotificationDefinitionManager` is transient (it was a
  singleton) and no longer builds the definitions: a custom registry overrides
  `StaticNotificationDefinitionStore.CreateGroups` (or replaces `IStaticNotificationDefinitionStore`) instead of
  `NotificationDefinitionManager.CreateGroups`. The startup checks read the static definitions only.
  `UserNotificationAppService.MapToDto` and `TryResolveGroupFilter` become `MapToDtoAsync` and
  `ResolveGroupFilterAsync`, and `NotificationSubscriptionAppService.GetGroupOrNull` becomes `GetGroupOrNullAsync`.
- **Breaking - a remote publish request whose notification is unknown is refused, so the event inbox retries it.**
  `NotificationPublishRequestedHandler` looks the name up (its own definitions and the catalog) before writing anything
  and throws when it finds none: the definition carries the permission and feature requirements that apply at
  delivery, and until now such a request was distributed to no one and marked processed. The usual cause is a
  publisher whose definitions have not reached the catalog yet, which a retry outlives; configure the notification
  service with `AbpEventBusBoxesOptions.InboxProcessorFailurePolicy = RetryLater` (ABP's default `Retry` re-runs the
  event every period and holds back the events behind it). The handler's constructor takes an
  `INotificationDefinitionManager`.

## [10.0.0-rc.22] - 2026-10-09

### Added

#### notifications

- **Personal data erasure on `GdprUserDataDeletionRequestedEto`.** The Notification Center now depends on
  `Volo.Abp.Gdpr.Abstractions` and handles ABP's GDPR deletion event (`GdprUserDataDeletionRequestedHandler`): it
  deletes the user's inbox rows (read and unread), notification subscriptions and push devices, in every tenant.
  Rows are removed in bulk by user id alone, because before ABP 10.7 the event carries no tenant. The shared
  `Notification` payload is left to the host's retention job. Nothing in this repository publishes the event - the
  host needs a publisher; without one the handler never runs. See "Personal data erasure (GDPR)" in the notifications
  README.
- **Breaking - `INotificationStore.DeleteAllUserDataAsync(userId)`** erases the user's inbox rows and subscriptions in
  every tenant; custom `INotificationStore` implementations must add it (`NullNotificationStore` is a no-op).
  `PushDeviceManager.RemoveAllAsync(userId)` does the same for push devices. `NotificationStore` takes `IDataFilter` as
  a new constructor argument.

## [10.0.0-rc.21] - 2026-10-07

### Changed

#### notifications

- **Breaking - delivery channels are routed by the host, not fixed in the definition.**
  `NotificationDefinition.UseChannels(...)` / `GetChannelsOrNull()` and the `NotificationChannels` helper are
  gone. Routing lives in the new `NotificationRoutingOptions` (Core), which has two levels only: a rule per
  notification name (`ForNotification(name, channels...)`, `ForNotifications(names, channels...)`,
  `InboxOnly(names...)`) and a `Default` for notifications without a rule. A module adds defaults for its own
  notifications in `ConfigureServices`; the host module, configured last, overrides any of them - later writes win
  and a repeated rule for the same notification replaces the earlier one as a whole. Groups carry no routing.
  Core and Abstractions know no channel names (each notifier package keeps its own `XxxNotifier.ChannelName`).
  `Default` is never "every installed channel", so installing a notifier package cannot fan existing
  notifications out to a new channel; `InboxOnly` is the explicit rule that overrides `Default`.
  **Migrate** `.UseChannels("SignalR", "Email")` to
  `Configure<NotificationRoutingOptions>(o => o.ForNotification(name, "SignalR", "Email"))`.
- **`INotificationChannelResolver`** (Core) decides the channels for one notification; the default reads
  `NotificationRoutingOptions`. It is called once per notification, before recipients are batched, inside the
  notification's tenant scope, so a host can replace it for tenant- or severity-dependent routing. Per-user channel
  preferences are not part of it. `DefaultNotificationDistributor` takes it as a new constructor argument.
- **Startup validation of routing.** A rule for a notification no provider defines fails the start (catches typos); a
  channel no notifier in the process hosts logs a warning naming the channel and the notifications that use it
  (`NotificationRoutingOptions.RequireHostedChannels` makes it fail, for hosts that deliver every channel
  themselves); in stateless mode (`NullNotificationStore`) a notification that resolves to no channel fails at
  startup instead of at publish time.
- **Breaking - `INotificationsClient.ReceiveNotification` takes `SignalRNotificationMessage`**, not
  `NotificationPayload`. `NotificationPayload` stays as the in-process typed view the Email and Push notifiers
  render from, but it is no longer a wire contract. Clients that read the message by property name see the same
  fields; only `data` changes shape (see Fixed). The MessagePack hub protocol is not supported.

### Fixed

#### notifications

- **The SignalR push carried `"data": {}`.** The hub protocol serializes with its own System.Text.Json options,
  which do not know the polymorphic `NotificationData` converter, so clients received neither the `type`
  discriminator nor the content. The bundled MVC and Angular bells only use the push as a refresh prompt and were
  unaffected; in stateless forwarding mode, where the push is the only carrier of the payload, custom clients
  received nothing usable. `data` is now the raw discriminator-tagged JSON object
  (`{"type":"Dignite.Message","message":"..."}`), the same shape the REST inbox returns for
  `UserNotificationDto.Data`. A module-wide rule now covers this class of bug: a wire contract serialized by an
  engine the module does not configure never carries a live `NotificationData`.

## [10.0.0-rc.20] - 2026-10-07

### Added

#### notifications

- **Notification groups.** Every definition now belongs to a group, as ABP permissions do:
  `context.AddGroup(name, displayName).AddNotification(name, displayName)`. Duplicate group names, and duplicate
  definition names across groups, fail at startup. The inbox API gains a `GroupName` filter,
  `GET /api/notification-center/notifications/groups` (groups in definition order with their unread counts), and
  `GroupName` / `GroupDisplayName` on `UserNotificationDto` and `NotificationSubscriptionDto`; notifications whose
  definition no longer exists fall into a synthetic "Other" group. The subscription settings UI (MVC and Angular)
  lists definitions under group headings.
- **Inbox page** for MVC (`/NotificationCenter/Notifications`) and Angular (`NotificationInboxComponent`, served by
  `createRoutes()` and replaceable via `eNotificationCenterComponents.Notifications`): group tabs with unread
  counts, an all/unread filter, paging, per-item delete, and "mark all as read" / "clear read". It is reached from
  the bell, not the main menu.
- **The bell lists the ten most recent notifications, read and unread**, highlighting unread ones (the badge still
  counts only unread), with a "View all" link to the inbox page. Reading a notification no longer removes it from
  the bell.
- **Device push channel.** `Dignite.Abp.Notifications.Push` adds the `"Push"` channel: a definition says
  `UseChannels("Push")` and the notification reaches the recipient's phones. Which delivery service carries
  a message is decided per device - each registered device names the `IPushProvider` that issued its
  token - so one channel spans Expo, FCM and APNs. Devices come from a new `IPushDeviceStore` seam (a null
  store until something replaces it), content from an `INotificationPushContentProvider` chain built once
  per device culture, and every message carries the inbox keys (`notificationId`, `notificationName`,
  `entityTypeName`, `entityId`) as silent data. A device the provider reports dead is removed. Delivery
  stays best-effort: no retry, no delivery state. Core, the distributor and
  `NotificationDeliveryRequestedEto` are unchanged.
- **Expo Push Service provider.** `Dignite.Abp.Notifications.Push.Expo` sends through Expo's push API (one
  HTTP endpoint for iOS and Android, batches of 100), with `ExpoPushOptions.AccessToken` for Expo's
  enhanced push security. Only push tickets are read; receipts are not polled.
- **Push device registry in the Notification Center.** A new `PushDevice` aggregate (EF Core and MongoDB)
  records the phones each user can be pushed to, with `POST /api/notification-center/push-devices/register`
  and `/unregister` for the app (token in the body, never the URL). A registration takes the request culture
  as the device's language and the caller's `session_id` claim as its login session; a token registered to
  someone else - in any tenant - moves to the caller; a user keeps at most `PushDeviceOptions.MaxDevicesPerUser`
  devices (default 10), the least recently seen dropping out. `Dignite.NotificationCenter.Push` serves the
  push channel's devices from it.
- **Push follows the login session (optional).** `Dignite.NotificationCenter.Push.Identity` forgets a device
  whose ABP Identity session no longer exists instead of pushing to it - signed out, revoked, or cleaned up
  as inactive. Meaningful on hosts with Identity Pro session management; inert elsewhere.

### Changed

#### notifications

- **Breaking - definitions must be grouped.** Definition providers use `AddGroup(...).AddNotification(...)`; the
  top-level `context.Add` and the public `NotificationDefinition` constructor are gone (custom definition managers
  override `CreateGroups()` instead of `CreateDefinitions()`). `INotificationStore` gains include/exclude name
  filters on the inbox list/count methods and `GetUnreadCountsByNotificationNameAsync`, and implementations must
  populate `UserNotificationInfo.NotificationName`.
- **Schema change:** `UserNotification` carries a copy of `NotificationName` (new column plus a
  `(TenantId, UserId, NotificationName, State, CreationTime)` index on both providers), so group filtering and
  per-group unread counts stay single-table queries. EF Core hosts need a migration.
- `NotificationCultureResolver` (Abstractions) now holds the recipient-culture fallback that
  `EmailNotifier.ResolveCulture` used to implement privately, so the email and push notifiers share it;
  `EmailNotifier` switches cultures with ABP's `CultureHelper.Use`. Behaviour is unchanged.
- `LocalizableMessageNotificationData.Localize(IStringLocalizerFactory)` (Abstractions) is now the one
  rendering rule for localizable messages; the email and push content providers and the MVC inbox view
  component call it instead of each carrying a copy. Output is unchanged.
- **Core's delivery handler builds only the notifier for the delivery's channel.** It used to construct every
  channel's notifier, with its whole dependency graph, for every delivery event and keep one - so an email
  delivery also built the push and SignalR notifiers, and any one notifier failing to construct broke every
  channel. Each channel module now maps its channel to its notifier type in the new `NotificationNotifierOptions`
  (Abstractions), and the handler resolves just that type. A channel claimed by two types fails the application
  start instead of the first delivery. **Custom notifiers must register:**
  `Configure<NotificationNotifierOptions>(o => o.Notifiers.Add<TNotifier>(channelName))` - one exposed only as
  `INotificationNotifier` is no longer called. `INotificationNotifier` itself is unchanged.
- **A notifier that cannot be resolved no longer escapes the delivery handler.** A notifier whose construction
  fails, or that answers to a different name than the channel it is registered for, is now logged at Error (with
  the exception - building a notifier involves no recipient data) and the delivery dropped, as best-effort as a
  failed delivery, instead of throwing back into the event bus.
- **Schema change: every EF Core host needs a migration** for the new `{prefix}PushDevices` table (hosts own
  their migrations; this module ships none). Hosts that implement `INotificationCenterDbContext` or
  `INotificationCenterMongoDbContext` themselves must also add the new `PushDevices` property.

### Fixed

#### notifications

- **MVC bell mark-as-read and the subscription toggles did nothing.** `notification-center.js` called
  `dignite.abp.notificationCenter.*`, but ABP generates the proxies under `dignite.notificationCenter.*`.
- **MVC bell badge double-counted and missed pushes.** Each SignalR push added one to the server-rendered count,
  counting a notification twice when it arrived after the page rendered, and pushes missed while disconnected were
  never counted. The bell now re-reads `GET .../notifications/unread-count` after every push and on reconnect, as
  the Angular bell already did.

## [10.0.0-rc.19] - 2026-10-04

### Fixed

#### aspnetcore-mcp

- **A tool call's changes are now saved before its result is returned.** The only unit of work an MCP
  request had was the one `AbpUnitOfWorkMiddleware` completes after the whole pipeline - by which time
  the SDK had already written the tool's result to the response. A save that then failed (a unique index,
  a concurrency conflict) could not become an error result: the middleware threw into a started
  response and the client's connection was cut off. `AbpMcpUnitOfWorkFilter` now gives each tool call,
  resource read and prompt the unit-of-work handling `AbpUowActionFilter` gives an MVC action: it takes
  over the reserved unit of work, saves before returning, and rolls back on failure, so a failed save
  comes back as the call's structured error. Found by an end-to-end run against the Site host, where
  re-uploading a file whose earlier copy had been deleted hit `FileExplorer`'s MD5 unique index.
- **Failures reported as tool results are logged.** `McpToolErrorFilter` turns every exception into an
  error result, so nothing further up ever saw it: an unexpected failure reached the client as "an
  internal error occurred" and left no trace on the server. It now logs and notifies exactly as
  `AbpExceptionHandlingMiddleware` does for the HTTP API - level from the exception (business and
  validation errors as warnings), `ExcludeExceptionFromLoggerSelectors` honoured, `IExceptionNotifier`
  called.

## [10.0.0-rc.18] - 2026-10-04

### Added

#### aspnetcore-mcp

- **New top-level tree `aspnetcore-mcp/`, package `Dignite.Abp.AspNetCore.Mcp`.** Hosts the one
  Model Context Protocol server an ABP application can have and lets any number of modules contribute
  tools, resources and prompts to it. The C# MCP SDK keeps one server per service container, so
  everything that exists once per server - transport, the `/mcp` endpoint, ABP-permission filtering,
  one structured error envelope, server info and instructions - now lives here instead of in whichever
  feature module happened to configure it first. Each contributor claims a namespace with
  `AddAbpMcpModule(name, …)` (tool/prompt prefix `{name}_`, resource URI scheme), and the server
  refuses to start on any overlap: the SDK otherwise keeps the first of two same-named tools and drops
  the other silently. Tool classes are resolved from ABP's container on every call, so
  `[Dependency(ReplaceServices = true)]` works for them, which the SDK's own `WithTools<T>()` does not
  allow. The endpoint authorizes against the default policy and `AddAbpMcpAuthenticationDiscovery`
  takes over only the 401 challenge (RFC 9728), so ABP's dynamic claims are not discarded on MCP
  requests. Not a fourth module: it carries no domain model, and depending on it is not the
  cross-module reference the "three modules never reference each other" invariant guards against.
  Modules with dynamic resources contribute to `resources/list` through `IAbpMcpResourceListContributor`
  instead of the SDK's single `WithListResourcesHandler` slot. The endpoint carries a request-body limit
  (`AbpMcpServerOptions.MaxRequestBodySize`, 4 MB by default) that routing applies before the body is read,
  since a tool can only check its arguments once the whole request is already buffered.
  `AddAbpMcpAuthenticationDiscovery` wraps the host's `IAuthorizationMiddlewareResultHandler` with its
  lifetime intact and fails startup if a later registration replaces the wrapper; a second call only
  replaces the metadata, and the MCP scheme no longer forwards authentication to a `Bearer` scheme the host
  may not have (the SDK's default). Primitives registered outside any module can be admitted with
  `AbpMcpServerOptions.AllowUnownedPrimitives`, for third-party tool libraries.

#### file-storing

- **New package `Dignite.FileExplorer.Mcp`**: `file_explorer_*` MCP tools over the file explorer -
  list containers, list/create directories, list/get/upload/update/delete files - each calling the
  existing application services. Only containers the host lists in `FileExplorerMcpOptions.Containers`
  are reachable. Uploads are base64 and capped by `FileExplorerMcpOptions.MaxUploadSize` (5 MB); the module
  raises the MCP endpoint's request-body limit just enough to fit that, so a larger request is refused before
  it is read. A file looked up by id answers "not found" alike when it is missing, unreadable to the caller,
  or in a container not exposed to MCP, so probing ids reveals nothing. A listed container that cannot be
  read is left out of `file_explorer_list_containers` (and logged) instead of failing it for the others.

### Fixed

#### file-storing

- **`FileDescriptorAppService.GetListAsync` listed every user's files to a caller with no user id.** Without
  `Files.Management` it narrows the list to `CreatorId = CurrentUser.Id` - but for a principal authenticated
  without a user (a client-credentials token) that is `null`, and the repository reads a `null` creator as
  "no owner filter", returning all files in the container. Such a caller owns no files, so it now gets an
  empty list. Reachable over the REST API and, now, through `file_explorer_list_files`.
- **`DirectoryDescriptorAppService.GetListAsync`/`CreateAsync` threw a null dereference for a caller with no
  user id** (`CurrentUser.Id.Value`). Directories are per user, so such a caller is now refused with an
  authorization error carrying the new, localized code `Dignite.FileExplorer:Directory:0008`.
- **`FileDescriptorAppService.CreateAsync` accepted any `DirectoryId`.** Moving a file (`UpdateAsync`) already
  required the directory to exist and share the file's container, owner and tenant; creating one checked
  nothing, so a new file could be filed under another user's or another container's directory, or a directory
  that does not exist. Creation now applies the same check, before anything is written to blob storage, and
  answers `Dignite.FileExplorer:Directory:0002` (directory does not exist) like a move does.

### Changed

#### file-storing

- The file route prefix moved from a private constant on `FileDescriptorController` to
  `FileExplorerRemoteServiceConsts.FilesRoutePrefix`, so the HTTP API and the MCP tools build file URLs
  from one definition. The route itself is unchanged.

## [10.0.0-rc.17] - 2026-09-23

### Fixed

- **A tagged release could fail *after* publishing everything, purely because npmjs had not finished
  serving what it had just accepted.** `v10.0.0-rc.16` pushed all the NuGet packages and all five
  Angular packages successfully, then failed at "Verify published packages install as a single copy
  each" with `Couldn't find any versions for "@dignite/ng.flex-fields" that matches "^10.0.0-rc.16"` -
  and because "Create draft GitHub Release" is a later step in the same job, the release was left
  half-cut: every package public, no GitHub Release, no release notes, no attached artifacts. npmjs
  records a publish asynchronously: `npm publish` returns as soon as the tarball is accepted, printing
  "Your package is being processed and may take a few minutes to become available", while the version
  enters the packument a resolver reads some time later. For `@dignite/ng.flex-fields` that gap was
  126 seconds - `npm publish` printed `+ @dignite/ng.flex-fields@10.0.0-rc.16` at 00:23:04Z, npmjs's
  own timestamp for the version is 00:25:10Z - and `verify-npm-single-copy.mjs`'s `published` mode
  gave up at 00:24:59Z, twelve seconds early: five `yarn install` attempts spaced 10/20/30/40s apart,
  roughly 100 seconds of budget against a window npm itself describes in minutes. Enlarging that
  budget would not have been the fix, because retrying `yarn install` is the wrong instrument for
  this: yarn aborts on the first name it cannot resolve, so its exit code cannot distinguish "one of
  five is still propagating" from "the published set is broken", and each attempt spends a full
  resolution pass to learn nothing. `published` mode now polls the registry's own abbreviated
  packument for each of the five packages until every one serves the expected version - 15 minutes by
  default, `DIGNITE_NPM_PROPAGATION_TIMEOUT_SECONDS` to override - logging each package as it appears,
  and installs only then. Past that point a `yarn install` failure is about resolution, which is the
  only thing this check is qualified to judge; the three retries left are for a genuine transient such
  as a CDN edge lagging the packument just read, and a real duplicate fails identically on every
  attempt, so it cannot be retried away. A propagation timeout now says so in those words, to stop a
  future reader from re-diagnosing it as the duplicate of issue #211.

#### flex-fields

- **`@dignite/ng.flex-fields-ckeditor` and `@dignite/ng.flex-fields-file-explorer` now depend on their
  sibling packages at the exact release version instead of a `^` range.** Both declared
  `@dignite/ng.flex-fields` (and the file-explorer bolt-on also `@dignite/ng.file-explorer`) as
  `^10.0.0-rc.16`. Every `@dignite/ng.*` package ships from this repository at one lockstep version,
  from the same commit, so a range could never admit a second compatible version — only an *older*
  published sibling, which is exactly what Yarn Classic picks whenever npm's `latest` tag trails the
  newest version. That leaves two copies of `@dignite/ng.flex-fields` in a host, and because Angular DI
  keys off object identity, the module-scoped `FLEX_FIELD_TYPES` token becomes two distinct keys:
  `provideCKEditorFieldType()` registers into one while `FieldTypeResolver` reads the other, so every
  field type looks unregistered at runtime with nothing failing at install or build time. That is the
  actual root cause of issue #211, which the single-copy checks in `release.yml` had only been
  detecting. A host must now install every `@dignite/ng.*` package at the same version — which it
  already had to for them to work together. `verify-version-lockstep.ps1` requires the exact version
  for any `@dignite/*` dependency, so CI rejects a range reintroduced here.
- **`DateTimeViewComponent`, the read-only view for `DateTime` fields, ignored the field's
  `DateTime.InputMode` configuration and always rendered `value | shortDateTime`.** A field configured
  for `InputMode = Date` or `InputMode = Month` therefore showed a spurious time part in every
  read-only context — a bare field, or a `Table` column rendered through `ff-table-view`, which
  dispatches to this same component via `ff-flex-field-view`. The edit-mode counterpart,
  `DateTimeControlComponent`, already read `configuration['DateTime.InputMode']`, looked up the
  matching Angular `DatePipe` format string in `DATE_INPUT_MODE_FORMATS`, and formatted with it — the
  view component never did the same lookup despite receiving the same `field.configuration` on its
  `fields` input. `DateTimeViewComponent` now performs that lookup itself, injecting `DatePipe` the
  same way, and falls back to the `shortDateTime` pipe only when no `fields` input is bound or the
  configured mode isn't in the table, so existing usages that never pass `field.configuration` keep
  rendering exactly as before.

### Added

#### flex-fields

- **The `Select` field types now load their `ng-zorro-antd` stylesheet themselves, by bundle name,
  exactly the way `abp-tree` loads its own.** ng-zorro-antd ships no component styles, so `<nz-select>`
  had been rendering against whatever antd CSS a host happened to have declared. `SelectControlComponent`
  and `SelectSearchComponent` now ask for `ng-zorro-antd-select.css` once per application at init; a
  host serves it with a single `angular.json` `styles` entry —
  `node_modules/ng-zorro-antd/select/style/index.min.css`, `inject: false`,
  `bundleName: "ng-zorro-antd-select"` — and can switch the loading off with the new
  `DISABLE_FLEX_FIELDS_STYLE_LOADING_TOKEN` when it bundles that CSS another way. A host that has not
  declared the entry now gets one console error naming the missing file and quoting the entry to add,
  rather than a silently unstyled control. Shipping an aggregated stylesheet inside the package was
  considered and rejected on two counts: ng-zorro-antd declares `less` before `style` in its
  `./<component>/style/*` export, so a bare `@import 'ng-zorro-antd/select/style/index.min.css'`
  resolves to a non-existent `index.min.css.less` under the Angular CLI's stylesheet bundler, and
  freezing a copy of a peer dependency's CSS into this package's release cycle is not an acceptable
  substitute. The demo's dead `ng-zorro-antd-tree-select` entry went with it — nothing renders
  `nz-tree-select`. See the package README's new "Styles" section for the host-side contract. (#232)
- **`@dignite/ng.flex-fields-ckeditor` loads CKEditor 5's stylesheet the same way, through the same
  loader.** `FlexFieldsStyleLoader` is shared across the package family; each package declares its own
  bundle constant. The bolt-on used to `@import 'ckeditor5/ckeditor5.css'` from its control
  component's stylesheet, which ng-packagr inlined at build time: 241 KB of third-party CSS compiled
  into the published `fesm2022` bundle (471 KB, 522 `.ck-editor` rules) and, because a host registers
  the field type in its application config, shipped in that host's *initial* bundle whether or not a
  rich-text field was ever opened — while pinning the CSS to whatever `ckeditor5` version the package
  was built against, though the editor's own JavaScript comes from the host's installed copy via
  `await import('ckeditor5')`. `CKEditorControlComponent` now asks for the host's `ckeditor5` bundle at
  init: one `angular.json` `styles` entry — `node_modules/ckeditor5/dist/ckeditor5.css`,
  `inject: false`, `bundleName: "ckeditor5"`, exported as `CKEDITOR5_STYLE`. The bolt-on's bundle drops
  to 36 KB and this repo's demo from a 2.20 MB initial bundle to 1.98 MB (483 kB to 455 kB
  transferred), back under the 2 MB budget the build had been warning about. A host that has not
  declared the entry gets one console error naming the file and quoting the entry, instead of an editor
  that silently renders as blank/collapsed space. `DISABLE_FLEX_FIELDS_STYLE_LOADING_TOKEN` is
  family-wide: `true` silences every bundle loaded through this service, in every
  `@dignite/ng.flex-fields*` package. (#232)

### Security

#### notifications

- **`Dignite.Abp.Notifications.Emailing` now requires Scriban `>= 7.2.7`, lifting the vulnerable 7.2.1
  that ABP 10.5.0 resolves.** The package reaches Scriban through `Volo.Abp.Emailing` →
  `Volo.Abp.TextTemplating.Scriban` 10.5.0, which resolves Scriban 7.2.1 — affected by the
  high-severity advisory GHSA-7jvp-hj45-2f2m. The root `Directory.Packages.props` now pins Scriban
  7.2.7, and central transitive pinning promotes it into this package's own published dependency list,
  so consumers restoring `Dignite.Abp.Notifications.Emailing` resolve the patched version too, not just
  this repository's builds. The pin goes once ABP rolls forward past the advisory on its own.

## [10.0.0-rc.16] - 2026-09-05

### Fixed

- **The single "install with Yarn Classic and check for a duplicate" verification
  `build/verify-npm-single-copy.mjs` performs for issue #211 ran only after both Angular publish
  steps in `release.yml`**, so a real duplicate reaching consumers would be reported only once the
  damage was already done - the same failure shape `v10.0.0-rc.14`'s own post-publish crash exposed:
  the check runs at all, but by the time it can fail, everything is already live on npmjs and GitHub
  Packages, and a failure there can only skip the draft GitHub Release, not stop a bad publish.
  `verify-npm-single-copy.mjs` now supports two modes. `packed` installs the five tarballs the
  workflow's own `npm pack` steps already produce, pointing each `@dignite/*` dependency at its
  tarball with a `file:` path instead of a registry range - Yarn Classic resolves a `file:`
  dependency's version from the tarball's own `package.json` and reconciles it against every other
  edge in the graph exactly as it would a registry-resolved copy, so it exercises the same
  duplicate-vs-dedupe logic without anything published yet. A new "Verify packed Angular packages
  install as a single copy each" step runs this immediately after the last pack step, with no `if:`
  guard, so both a `workflow_dispatch` preview build and a tagged release get the real gate.
  `published` is the previous behavior, kept as a lighter step after the npm publish - it still
  catches what a local tarball cannot, such as a dist-tag pointing at the wrong version, but a
  failure there is no longer the only line of defense.

- **The new `packed` mode above failed outright the first time it ran against a version that had
  never been published anywhere** (`Couldn't find any versions for "@dignite/ng.file-explorer" that
  matches "^10.0.0-rc.16"`), because it only pointed the *top-level* dependency at each tarball's
  `file:` path - a sibling package's *own* packed `package.json` (e.g.
  `flex-fields-file-explorer` depending on `flex-fields`) still declares that edge as a plain semver
  range, and Yarn Classic resolves a `file:` request and a semver-range request for the same package
  name as two independent lookups rather than reusing one to satisfy the other. It went to the npm
  registry for the range and failed, since nothing at that version exists there yet - exactly the
  case this check exists to run before. `verify-npm-single-copy.mjs`'s `packed` mode now also sets
  `resolutions` to the same five `file:` paths, forcing every occurrence of a name in the tree onto
  the local tarball regardless of what range asked for it. This doesn't weaken the check:
  `verify-version-lockstep.ps1` already rejects a drifted internal range before this step ever runs,
  so every internal `@dignite/*` range is already `^<the current version>` by the time `packed` mode
  installs.

- **This repository's own `flex-fields/angular` and `file-storing/angular` demo apps were themselves
  carrying the exact `ng-zorro-antd` duplicate `6f039ef` documented as an accepted cost of
  `@abp/ng.components` pinning that package at `~21.0.0-next.1` (i.e. `<21.1.0`): `21.3.3` at each
  workspace root, declared there only for the demo's own use, and `21.0.2` nested under
  `node_modules/@abp/ng.components/node_modules` - two module-scoped `NZ_CONFIG`/`NzConfigService`
  tokens, so a root-level `provideNzConfig()`/`provideNzI18n()` never reached the copy
  `@abp/ng.components`'s own controls (e.g. `abp-tree`) resolve.** That duplication is inherent to
  `@dignite/ng.flex-fields`'s and `@dignite/ng.file-explorer`'s published `^21.0.0` peer range - a
  real downstream host may need `21.3.x` for reasons the packages can't rule out, which is why that
  peer range is untouched - but nothing required these two *demo* apps to actually be such a host:
  they exist to exercise the published packages, not to prove a wide peer range works. `ng-zorro-antd`
  is now narrowed to `~21.0.2` in both `flex-fields/angular/package.json` and
  `file-storing/angular/package.json` - inside `@abp/ng.components`'s ceiling, and the same version
  that was already nested - which collapses both workspaces back to a single copy. Both demo apps'
  production builds (`yarn build:prod`) pass unchanged at the older version. A new
  `build/check-angular-package-duplicates.mjs`, wired into `ci.yml` immediately after each of the
  three Angular workspaces' `yarn install --frozen-lockfile` steps, generalizes
  `verify-npm-single-copy.mjs`'s duplicate check from the five `@dignite/*` packages it covers to any
  bare-or-scoped target list - `ng-zorro-antd` and `@angular/cdk` for now, the latter reaching these
  same packages by the same `@abp/ng.components` route even though no version conflict currently
  splits it. `notifications/angular` is checked too even though it declares neither package itself:
  it depends on `@abp/ng.components`, which pulls both in transitively, so it is exposed to the same
  failure mode the moment something else in that workspace narrows either range. Like its sibling
  script, a target that matches nothing installed fails the run rather than passing vacuously - a
  typo'd target or a check pointed at the wrong `node_modules` is otherwise indistinguishable from a
  clean tree.

### Added

#### flex-fields

- **Two new built-in field types, `Matrix` and `Table` — the first *composite* ones, whose
  configuration declares whole field definitions inline.** `Matrix` is a repeatable list of
  polymorphic blocks (the admin declares named block types up front, each with its own sub-fields);
  `Table` is a homogeneous grid over one shared column schema. Both were written and proven in
  Dignite.Site's `Dignite.FlexFields.Site` and are ported here **with the wire format unchanged** —
  registration keys `Matrix`/`Table`, configuration keys `Matrix.BlockTypes`/`Table.Columns`, and
  camelCase `{blockTypeName, values}` / `{values}` value arrays — so fields already stored against
  the Site implementation keep working as-is. They ship as built-ins rather than a bolt-on package
  because, unlike `FileExplorer` or `CKEditor`, they depend on nothing outside the kernel's own
  vocabulary; what made them worth moving is that the two contracts below have to be answerable
  without knowing either concrete type.
  - `Dignite.Abp.FlexFields.Abstractions` gains `MatrixFieldType`/`TableFieldType` and their
    configuration types, plus four kernel contracts they share: **`ICompositeFieldType`**
    (`GetInlineFields`, so a host can ask "does this type contain other fields, and which" without
    naming a concrete type — an interface rather than an `IsComposite` bool, because every caller
    that asks also has to walk those fields), **`INormalizesValue`** (`Normalize`, the canonical wire
    shape — deliberately *not* folded into `Validate`, which returns only errors and never the parsed
    value, so a value with the wrong key casing would otherwise validate cleanly and then be stored
    verbatim and be unreadable to every camelCase reader downstream), **`InlineFieldDefinition`**
    (one inline field; carries `Required`, which a `FlexFieldData` cannot), and
    **`CompositeFieldNesting`** (`MaxDepth = 3` and the bounded measurement that enforces it — a
    configuration is a tree of unbounded depth and every reader of it recurses, so it is capped once
    on write instead of guarded in each reader).
  - `Dignite.Abp.FlexFields.Web` gains `Views/Shared/FlexFields/Matrix.cshtml` and `Table.cshtml`,
    which recurse through the existing `<flex-field-view>` dispatch for each sub-field rather than
    re-implementing rendering per type. No `Search/` partials: both types have
    `IndexValueType == null` — a list of composite objects has no typed index column to decompose
    into — so neither can be marked `Searchable`.
  - `@dignite/ng.flex-fields` gains the matching config / control / view components
    (`ff-matrix-config|control|view`, `ff-table-config|control|view`), registered in
    `BUILT_IN_FIELD_TYPES`, so an existing `provideFlexFields()` call already covers them.
    `FieldTypeDefinition` gains an optional **`composite`** flag, which Matrix and Table set and the
    config editors use to stop offering composite types once the nesting limit is reached; the
    server's `CompositeFieldNesting` remains the authority, that mirror is a courtesy.
  - Neither contract is invoked by the kernel — a host calls them, and the demo now shows both:
    `ProductAppService` normalizes the value bag before validating and saving, and
    `ProductFieldAppService` refuses a too-deeply-nested configuration on create and update.
  - **Localization moved with them**: the `FieldType:Matrix`/`FieldType:Table`, `Matrix:*`, `Table:*`
    and `Validate:Matrix:*`/`Validate:Table:*` texts now live in the `FlexFields` resource
    (`Dignite.Abp.FlexFields.Abstractions`) instead of Site's own `FlexFieldsSite` resource, in all
    four shipped cultures (`en`, `ja`, `zh-Hans`, `zh-Hant`). Three general validation keys the
    Angular side's shared error-message helper needs came along with them: **`Validate:MinValue`**,
    **`Validate:MaxValue`** and **`Validate:MaxLength`**.

## [10.0.0-rc.15] - 2026-09-05

### Fixed

- **The post-publish "Verify published packages install as a single copy each" step crashed on the
  same `${NODE_AUTH_TOKEN}` placeholder that had broken every yarn command earlier in the job**, so
  the `v10.0.0-rc.14` run failed *after* it had already published all 33 NuGet packages and all five
  Angular packages: the draft GitHub Release was never created, and the single-copy check the step
  exists for never actually ran. `v10.0.0-rc.13`'s fix moved `actions/setup-node`'s `registry-url`
  onto a second `setup-node` call placed past the last yarn command in the job - but this step runs
  *after* publishing, and therefore after that second call, whose generated `.npmrc` stays exported
  as `$NPM_CONFIG_USERCONFIG` for every remaining step. Yarn Classic expands every env-var
  placeholder in its resolved config on every invocation and throws when one is unset, and nothing
  sets `NODE_AUTH_TOKEN` (npm Trusted Publishing does not use it). The step now runs with an empty
  `NPM_CONFIG_USERCONFIG` of its own, which is all it needs: it installs published, public packages
  from npmjs and authenticates nothing. Verified by hand against the published `10.0.0-rc.14` set -
  Yarn Classic resolves exactly one copy of each of the five packages.

- **`@dignite/ng.flex-fields` and `@dignite/ng.file-explorer` imported `@abp/ng.components/tree` while
  declaring `@abp/ng.components` a peer dependency, so on any install that does not resolve peers the
  package was simply absent and the published bundles carried an import that resolved to nothing.** It
  surfaced downstream as `Could not resolve "@abp/ng.components/tree"` against both packages' `fesm2022`
  output while bundling `@dignite/ng.site` - at which point both were already published. A peer
  dependency is a claim that *the consumer already has this*, and `@abp/ng.components` is not something
  an ABP Angular host is guaranteed to have: neither `@abp/ng.core` nor `@abp/ng.theme.shared` depends
  on it, only feature packages such as `@abp/ng.identity` and `@abp/ng.setting-management` do. So a host
  that used neither had no reason to have it, and `--legacy-peer-deps` - which this repository's own
  workspaces and every known downstream need, because `@abp/ng.theme.shared`'s `@swimlane/ngx-datatable`
  caps its Angular peer at 20 - guaranteed it would not be installed even where the peer was declared.
  It is now a real `dependency` of both packages, listed in each `ng-package.json`'s
  `allowedNonPeerDependencies` so ng-packagr accepts a bundled non-peer edge as deliberate. The rule
  this restores: a package belongs in `peerDependencies` only when the consumer is guaranteed to have
  it already; otherwise it is a `dependency`.

  `ng-zorro-antd` and `@angular/cdk` reach these packages by the same single route - through
  `@abp/ng.components`, which depends on `ng-zorro-antd`, which depends on `@angular/cdk` - and by that
  rule they are irregular in the same way. They are **deliberately left as peers**. `@abp/ng.components`
  pins `ng-zorro-antd` at `~21.0.0-next.1`, that is `<21.1.0`, while these packages declare `^21.0.0`
  and current hosts run `21.3.3`; there is no version that satisfies both, so a resolver settles it by
  installing both copies. That is already the state of this repository's own workspaces - `21.3.3` at
  the root, `21.0.2` nested under `@abp/ng.components` - and it is a consequence of that upstream pin,
  not of how these packages declare anything. Two copies of ng-zorro are two module-scoped
  `NZ_CONFIG` / `NzConfigService` injection tokens, the identity split described for
  `@dignite/ng.flex-fields` in [#211](https://github.com/dignite-projects/abp-modules/issues/211):
  `provideNzConfig()` and `provideNzI18n()` at the root configure the copy these packages' own controls
  use, and not the one ABP's `abp-tree` sees. Moving them to `dependencies` would not merge the copies,
  only move the choice of the root one away from the host - so the host keeps it, and both READMEs now
  state that these two must be declared by the consumer and what a range wider than `<21.1.0` costs.
  `@abp/ng.components` had no such conflict - one range, one source - which is what makes moving that
  one a pure gain.

## [10.0.0-rc.14] - 2026-09-04

### Fixed

- **Every tag-triggered release since the npm Trusted Publishing migration (`v10.0.0-rc.12` and
  `v10.0.0-rc.13`, twice for the latter) crashed inside `release.yml` before the job ever published
  anything to NuGet.org or npm.** The job's "Setup Node.js" step set `registry-url` (needed for the
  later OIDC-based npm publish steps), which makes `actions/setup-node@v7` write an
  `//registry.npmjs.org/:_authToken=${NODE_AUTH_TOKEN}` placeholder into a generated `.npmrc`.
  Nothing in the job has set `NODE_AUTH_TOKEN` since npm publishing became OIDC-based — npm's own
  Trusted Publishing doesn't use it at all — but Yarn Classic (1.x, used by all three Angular
  workspaces) eagerly substitutes every env-var placeholder in its resolved config on **every**
  invocation, not just registry-touching ones, and throws when one is unset. A first fix dropped the
  `cache: yarn` step option that was triggering this during its internal `yarn cache dir` probe; that
  only moved the crash to the next yarn command Setup Node's cache change didn't touch — the job's
  very first real `yarn install` — because the placeholder-bearing `.npmrc` stays active for every
  step for the rest of the job, not just the one that wrote it. The actual fix moves `registry-url`
  off the early "Setup Node.js" step entirely, onto a second `actions/setup-node@v7` call added right
  after the last yarn command in the job (before the GitHub Packages and npmjs publish steps that
  need it) — so no yarn command ever sees that `.npmrc` in the first place. `ci.yml`'s
  identical-looking "Setup Node.js" step never hit any of this because it never sets `registry-url`.
- **`release.yml`'s "Publish pre-release Angular packages to GitHub Packages" step had no `--tag`
  on its `npm publish` call**, and npm refuses to publish a pre-release version (every version this
  repository has ever shipped so far) without one explicitly stated. Unlike the crash above, this
  one only broke once the job got far enough to actually reach it. Added the same
  `--tag '${{ steps.channel.outputs.npm-tag }}'` the sibling npmjs-publishing step already used.
- **The GitHub Packages pre-release step appended its own registry/auth lines to the same
  `.npmrc` `actions/setup-node`'s `registry-url` wrote for npmjs.org OIDC** (`$NPM_CONFIG_USERCONFIG`,
  read by "Publish tagged Angular packages to npm" later in the same job) — corrupting npm's parsing
  of that shared file and breaking OIDC's registry detection there with a garbled `ENEEDAUTH` error
  quoting both registries concatenated together. The GitHub Packages step now writes its auth to its
  own scratch file, passed via `--userconfig` on just its own `npm publish` calls, leaving the
  OIDC-relevant file untouched for the rest of the job.

- **The two Angular adapter packages declared their intra-repo siblings at a stale range, so
  consumers could end up with two copies of `@dignite/ng.flex-fields` and no working field types.**
  `flex-fields-ckeditor` and `flex-fields-file-explorer` both still asked for `^10.0.0-rc.4` while
  every package in the repository shipped `10.0.0-rc.13`. That range admits an older sibling, so a
  resolver is free to satisfy it with one rather than deduplicating against the copy already at the
  root — and Yarn Classic does exactly that whenever npm's `latest` tag sits on an older version
  than the newest published one, which is the case today (`latest` is `10.0.0-rc.11`, `next` is
  `10.0.0-rc.13`). The result is not wasted bytes: Angular DI keys off object identity and
  `FLEX_FIELD_TYPES` is a module-scoped `InjectionToken`, so two copies are two distinct DI keys —
  `provideCKEditorFieldType()` registers into one while `FieldTypeResolver` reads the other, and
  every field type appears unregistered at runtime with nothing having failed at install or build
  time. All three ranges now track the release version, and
  `.github/scripts/verify-version-lockstep.ps1` — already the release's version-lockstep gate —
  additionally fails the release if any `@dignite/*` dependency or peer dependency of a published
  Angular package names anything other than the version being released, so this cannot drift again.
  Note that clearing the duplicate for consumers still on `latest` also needs the `latest` dist-tag
  moved off `10.0.0-rc.11`. See [#211](https://github.com/dignite-projects/abp-modules/issues/211).
- **`release.yml` now verifies, after publishing, that a Yarn Classic install of the just-released
  packages resolves exactly one copy of each.** The packed-tarball smoke tests already in the
  workflow install with **npm**, which deduplicates; all three Angular workspaces here and every
  known downstream use **Yarn Classic**, which does not. That gap is what let the duplicate above
  reach consumers with every existing check passing. `build/verify-npm-single-copy.mjs` closes it by
  checking the *resolved* outcome rather than the manifests — so a duplicate arriving by some other
  route (a transitive `@dignite/*` edge, a dist-tag that makes a caret resolve backwards) is caught
  too. It runs after the npm publish step, since it resolves real versions from npmjs that do not
  exist until then; a failure therefore cannot un-publish anything, it stops the draft GitHub Release
  and reports that the just-published set does not install cleanly.
- **A pre-release now also takes npm's `latest` dist-tag, for as long as no stable release exists.**
  `release.yml` published every pre-release under `next` alone and reserved `latest` for a stable
  version — of which there is none yet on the 10.x line. `latest` was therefore left wherever it
  happened to land before that convention took hold (`10.0.0-rc.11`, while `10.0.0-rc.13` was the
  newest published), so a bare `npm install @dignite/ng.flex-fields` handed out a version two releases
  behind, and Yarn Classic resolved intra-repo ranges backwards onto it — the second of the three
  conditions behind [#211](https://github.com/dignite-projects/abp-modules/issues/211). The tag had
  been corrected by hand, but the workflow would have re-created the gap at the next pre-release.
  `build/resolve-npm-dist-tag.mjs` now decides it: a stable version always takes `latest`, and a
  pre-release takes it too **only while the registry holds no stable release of these packages**,
  falling back to `next` from the moment one exists. Reading the registry rather than flipping a flag
  means the rule retires itself when `10.0.0` ships, instead of silently moving consumers off a stable
  release onto a later `10.1.0-rc.1`. The `channel` output is unchanged and still means "is this a
  pre-release" for the GitHub Packages mirror and the draft Release's own flag.

#### flex-fields

- **`@dignite/ng.flex-fields`' `ng-zorro-antd` peer range rejected every release after `21.0.x`.** It
  was `~21.0.0-next.1`, which expands to `>=21.0.0-next.1 <21.1.0-0` — so `21.1.0` and everything
  since, up to the current `21.3.3`, failed the peer. Under npm 7+ that is an `ERESOLVE` install
  error rather than a warning; Yarn Classic downgrades it to a warning, which is why it had not
  surfaced. The range dated from when `21.0.0-next.x` was the newest thing published and was never
  revisited after `21.0.0` went stable. It is now `^21.0.0`, matching how `.github/dependabot.yml`
  already reasons about this package (its major tracks Angular's, so majors are ignored and the
  `21.x` line is meant to be tracked). `flex-fields/angular`'s own dependency moves to `^21.3.3`
  alongside it, so the workspace develops against a version the library claims to support — it had
  been pinned to the same capped range and stuck on `21.0.2` while `file-storing/angular` was already
  on `21.3.3`. See [#220](https://github.com/dignite-projects/abp-modules/issues/220).

- **`CKEditorControlComponent`'s theme bridge now resolves against `<body>` as well as `<html>`.** A
  custom property's `var()` references are resolved against the element the property is declared on,
  not against wherever it is eventually consumed, so the bridge's `:root` declarations could only
  ever see theme variables set on `<html>`. A host that marks its dark theme on `<body>` instead —
  `data-bs-theme="dark"` on the body element, say — left the bridge resolving the light values, and
  the editor stayed light while the rest of the page went dark. Both blocks are now declared on
  `:root, body`, so either placement works. Coverage is unchanged: CKEditor's UI, including the
  balloon/dropdown wrapper it appends directly under `<body>`, is entirely inside the body subtree.
- **The `Select` and `Tree` field controls’ dropdown panels now follow a dark host.** Both painted
  their panel with `var(--lpx-content-bg, #fff)`, but `--lpx-content-bg` is a **full** LeptonX token
  (`@volosoft/ngx-lepton-x`: `#f0f4f7` light, `#121212` dark). LeptonX **Lite** — `@volo/ngx-lepton-x.lite`,
  which `@abp/ng.theme.lepton-x` wraps — never defines it: it ships 11 `--lpx-*` tokens and this is
  not one of them. The chain therefore fell straight through to the literal `#fff` and the panel
  stayed white in every theme, while the options’ own `color: var(--bs-body-color)` did follow the
  host — light grey text on white, unreadable. Both now fall back to `--bs-secondary-bg` first
  (`#e9ecef` light, `#343a40` dark in Lite), the Bootstrap 5.3 “one step off the body surface” token
  that every Bootstrap-based theme defines at `:root` and redefines under `[data-bs-theme=dark]` —
  the same chain shape `flex-fields-ckeditor` already uses for `--ck-color-base-foreground`. Light
  mode moves from pure white to `#e9ecef`.
- **The `Select` field's multi-select tags were near-illegible in a dark host.** ng-zorro hardcodes
  the tag's entire chrome — `background: #f5f5f5`, `border: 1px solid #f0f0f0`, and
  `rgba(0, 0, 0, 0.45)` on the remove icon — while the tag's label does follow the host, because this
  file already sets `color: inherit` on `.ant-select`. The result in dark mode was a light label on a
  near-white chip with an invisible “×”. All three now map to `--bs-secondary-bg`,
  `--bs-border-color` and `--bs-secondary-color`.

- **The `Tree` field gave no feedback about which node was selected in single-select mode.**
  `abp-tree` marks selection with a `.selected` class of its own — it renders
  `<div [class.selected]="isNodeSelected(node)">` as the node wrapper's direct child — and never binds
  `nzSelectedKeys`, so ng-zorro's `.ant-tree-node-selected` is never applied at all, and `abp-tree`
  attaches no styling to `.selected`. Clicking a node therefore changed nothing on screen, and
  reopening a saved value gave no indication of which node it held. (Multi-select was unaffected: it
  renders a checkbox per node.) The selected node now takes the same `--lpx-brand` / white treatment
  as the `Select` field's chosen option. Node hover, which neither package had touched and which
  ng-zorro paints `#f5f5f5`, now uses `--bs-secondary-bg`.

- **The `Tree` field's search dropdown had a hardcoded `rgba(0, 0, 0, 0.12)` border**, invisible
  against the dark panel. Now `--bs-border-color`, like every other Bootstrap-based control.
- **The `Tree` field's node editor (`ff-tree-config`, the “Nodes” panel in field configuration)
  carried no styles of its own**, so every ng-zorro default came through unmodified — all of it
  hardcoded light-mode. Hovering a node painted a `#f5f5f5` bar under text that follows the host
  (`abp-tree` sets `.ant-tree { color: inherit }`), so in a dark host the row went light-on-white and
  the label disappeared; the post-click “active” node did the same. `.ant-tree`'s own opaque
  `background: #fff` was there too, which would have shown the whole editor as a white box in a
  genuinely dark host. Hover and active now use `--bs-secondary-bg` and the tree background is
  transparent, matching what the `Tree` picker already did.

- **A selected option in the `Select` field's dropdown rendered white text on the panel background
  once the mouse left it.** The rule meant to give selected options a `--lpx-brand` fill carried
  `!important` on its colour but not on its background, while the `.ant-select-item` rule below it
  zeroes every option background with `!important` — and `!important` beats specificity, so the
  background never applied and the white text always did. It was invisible for as long as the panel
  was `#fff` and became merely illegible once the panel started following `--bs-secondary-bg`. The
  hover rule has `!important` on both halves, which is why hovering a selected option looked correct
  and moving off it did not. Selected options now take no colour of their own and read exactly like
  unselected ones, with ant-design's own checkmark as the indicator: in a multi-select several
  options are selected at once, and filling each of their rows competes with the hover state rather
  than adding information.
## [10.0.0-rc.13] - 2026-09-03

### Added

- **`build/check-angular-package-deps.mjs`, a CI gate that fails when a built library imports a
  package its own `package.json` does not declare.** ng-packagr marks every bare specifier it does
  not bundle as an external but never checks that the external is declared, so a library could
  publish a bundle asking for a package it never named — nothing failed at build time, nothing
  failed at `npm install`, and the consumer met an unresolvable specifier the first time they built
  their own app. The existing `smoke-test-angular-package.mjs` cannot see this class of defect: it
  seeds the throwaway consumer with the demo app's dependency list, so every undeclared package is
  already installed before the compile it verifies. All five libraries were failing this check when
  it was written.

### Changed

- npmjs publishing switched from a long-lived `NPM_TOKEN` secret to npm Trusted Publishing (OIDC);
  each of the five Angular packages now has its own Trusted Publisher configured on npmjs.com.
  `@dignite/ng.flex-fields-ckeditor` is published to npmjs on tagged releases for the first time.
- The GitHub Packages pre-release npm mirror now tolerates re-runs at an unchanged version,
  treating "already published" as a skip instead of failing the step.
- **Dependencies a consumer cannot already have moved from `peerDependencies` to `dependencies`.**
  Every ABP 10.5 + Angular 21 host is forced to set `legacy-peer-deps` — `@abp/ng.theme.shared`
  pins `@swimlane/ngx-datatable@~22.0.0`, whose Angular peer range stops at 20 — and under that
  flag npm does not install peer dependencies at all. A peer the host does not already have is
  therefore an unresolvable import discovered at the consumer's build, with nothing in
  `npm install` to warn them. The evidence that the peer model never worked here: all five known
  consumers (`site`, `vault-extract`, and this repository's own three demo apps) had hand-copied
  the same peer lists into their own `package.json`, at three different `ng-zorro-antd` ranges.
  Moved to `dependencies`: `ckeditor5`, `@ckeditor/ckeditor5-angular`, `marked` and
  `@dignite/ng.flex-fields` in `@dignite/ng.flex-fields-ckeditor`; `@dignite/ng.flex-fields` and
  `@dignite/ng.file-explorer` in `@dignite/ng.flex-fields-file-explorer`; `@microsoft/signalr` in
  `@dignite/ng.notification-center`. Packages an ABP Angular host has by construction
  (`@angular/*`, `rxjs`, `@abp/ng.*`) or through ABP's own dependency tree (`@ngx-validate/core`,
  `ng-zorro-antd`, `@angular/cdk`, `@ng-bootstrap/ng-bootstrap`, `@swimlane/ngx-datatable`) stay
  peer dependencies: there the declaration states the tested range without risking a second copy
  of a singleton in the consumer's tree. Consumers that were carrying those packages by hand can
  drop them; consumers that were not no longer have to discover them.

### Fixed

- **Every Angular package imported at least one package it did not declare.**
  `@ngx-validate/core` in `@dignite/ng.flex-fields`, `@dignite/ng.flex-fields-ckeditor` and
  `@dignite/ng.flex-fields-file-explorer`; `rxjs` in `@dignite/ng.flex-fields-ckeditor` and
  `@dignite/ng.notification-center`; `@swimlane/ngx-datatable` in `@dignite/ng.file-explorer`; and
  `@ckeditor/ckeditor5-integrations-common`, whose `EditorRelaxedConstructor` appears in
  `@dignite/ng.flex-fields-ckeditor`'s published `.d.ts`, so a consumer compiling without
  `skipLibCheck` needed it resolvable. All now declared; the new dependency check keeps them so.
- **`flex-fields-ckeditor` was built and published by `release.yml` but never built by `ci.yml`**,
  so a pull request that broke the CKEditor adapter stayed green until tag time. CI now builds it
  alongside the other libraries.

#### flex-fields

- **`CKEditorControlComponent` now follows the host theme, including dark mode.** CKEditor 5 ships a
  single stock light palette (`--ck-color-base-background`/`-foreground`/`-border`/`-text` in its own
  `:root`); the control set none of them, so in a dark-themed host the editor stayed light unless the
  host added its own bridge (only `site` had one). The control now maps those four tokens, plus the
  two hardcoded toolbar-button hover/active fills, to the host's theme variables — a LeptonX token
  when present, falling back to the Bootstrap 5.3 token every ABP Angular theme ships, then to
  CKEditor's stock literal — so a host on full LeptonX (`@volosoft/ngx-lepton-x`) or on a plain
  Bootstrap 5.3 dark theme no longer needs a `--ck-color-base-*` bridge of its own. Two limits are
  worth knowing. The editor's main chrome — toolbar, balloon and dropdown panels, list and input
  surfaces — is `var()`-derived from those four tokens and re-themes with them, but roughly 60 other
  `--ck-color-*` tokens are hardcoded literals in `ckeditor5.css` and stay light regardless. And
  LeptonX **Lite** (`@volo/ngx-lepton-x.lite`, which `@abp/ng.theme.lepton-x` wraps) ships no dark
  theme at all — one fixed look, no theme-switching code in the package — and pins `--lpx-card-bg` to
  a constant `#ffffff`, so on Lite the editor stays white, matching Lite's own white cards. A host
  hand-rolling a dark mode on top of Lite has to override `--lpx-card-bg` itself.

## [10.0.0-rc.11] - 2026-08-31

### Fixed

#### flex-fields

- **`NumberControlComponent` no longer changes its control's value type when it truncates.** Typing more
  decimal places than `Number.Decimals` allows made `onInput` write the truncated value back as a
  **string**, while every other keystroke leaves Angular's own `NumberValueAccessor` value — a number — in
  place. A consumer serializing the form straight to JSON therefore sent `"1.23"` where its contract said
  number, but only for the values that overflowed the configured precision, which made it look
  intermittent. The truncated value is now patched as a number; a non-finite result (an empty or
  lone-sign integer part) still falls back to the raw string rather than silently becoming `0`.

## [10.0.0-rc.7] - 2026-08-30

> `10.0.0-rc.6` also exists on NuGet.org with identical package contents — that release run failed
> at the npm publishing step (the `NPM_TOKEN` granular access token had no package/scope
> permissions), so none of the four public Angular packages were ever published under it. `rc.7`'s
> own tagged run (and `rc.11`'s) also failed at that step, this time because the replacement token
> still required a 2FA one-time password — so no `10.0.0-rc.*` Angular package after
> `@dignite/ng.notification-center@10.0.0-rc.3` reached npmjs from CI. The `rc.11` tarballs are
> published manually out-of-band, and CI moves to npm Trusted Publishing going forward.

### Changed

#### flex-fields

- **Breaking: `IFlexField.Description` no longer has a length cap.** `FlexFieldConsts.MaxDescriptionLength`
  (256 characters) is removed; the EF Core column now maps to the provider's unbounded text type instead
  of a fixed-width one. `Description` is sometimes used as free-form prompt text for an AI rather than a
  short blurb, which routinely exceeded the previous cap. Hosts add their own migration to widen the
  column next time they touch the model.

#### file-storing

- `Dignite.FileExplorer.HttpApi.Client` now registers `AddStaticHttpClientProxies` instead of the unused
  dynamic `AddHttpClientProxies` path — the generated `ClientProxies/` code already shipped but wasn't
  being used.

#### notifications

- `Dignite.NotificationCenter.HttpApi.Client` switches from dynamic to static proxies
  (`AddStaticHttpClientProxies`), gaining generated `ClientProxies/` code and a new
  `NotificationCenterRemoteServiceConsts` type (mirroring `FileExplorerRemoteServiceConsts`) so the
  controllers' `RemoteService`/`Area` names and the client module's `RemoteServiceName` reference one
  constant instead of matching hardcoded strings by hand.

### Fixed

#### flex-fields

- CKEditor's editable content now themes correctly in dark mode — `--ck-content-font-color` is
  repointed at the same base-text token the control already sets, instead of inheriting CKEditor 5's
  own light-mode default.
- The Select field type's dropdown options are now readable in dark mode — an ng-zorro CSS specificity
  tie was leaving idle (non-hover, non-selected) options on ng-zorro's own light-mode colors regardless
  of theme.
- The Tree field type's picker (inline control and search dropdown) no longer paints an opaque white
  background in dark mode.
- `ConfigureAwait.Fody` is now actually applied to the CKEditor and FileExplorer integration projects —
  see file-storing below for why this matters.

#### file-storing

- `ConfigureAwait.Fody` is now actually applied to the core and file-explorer projects — they were
  missing the per-project `FodyWeavers.xml` opt-in file the repo-wide convention requires, so
  `.ConfigureAwait(false)` wasn't being woven into their `await`s. A host running these modules on a
  `SynchronizationContext` (WPF/WinForms/Blazor Server/classic ASP.NET) could previously deadlock.

## [10.0.0-rc.5] - 2026-08-17

### Added

#### flex-fields

- **New Angular package `@dignite/ng.flex-fields`.** The Angular half of FlexFields, migrated from
  `Dignite.Abp.DynamicForms`' `@dignite-ng/expand.dynamic-form` in the `dignite-abp` repository and
  renamed in step with the C# naming map. Ships config / control / view / search components for all
  six field types, the `FieldTypeResolver` registry, and `provideFlexFields()`.
  - The six **registration keys** (`Text`, `Number`, `DateTime`, `Select`, `Boolean`, `Tree`) and
    every configuration key are stored values, not class names, and match the server byte-for-byte —
    a test asserts each one. These were renamed once more during development, from the pre-rename
    `Dignite.Abp.DynamicForms` stragglers (`TextEdit`/`NumericEdit`/`DateEdit`/`Switch`/`TreeView`) to
    align with the C# type names, before this package's first release — see `flex-fields/CLAUDE.md`
    for the full mapping.
  - Registering a field type is now a typed `InjectionToken` multi-provider instead of a bare
    `'MERGED_FORM_CONFIG'` string token that the library never provided and a `forRoot()` that
    silently discarded its argument. Several packages can register independently, and a later
    registration overrides a built-in of the same name.
  - Components are standalone; the `dynamic-form` NgModule is gone.
  - The stale embedded copy of the FileExplorer API proxy was dropped — it was dead code, and it
    coupled two modules that are meant to be independently installable.
  - The tree designer's value suggestion is now an optional `FLEX_FIELD_SLUG_GENERATOR` token with a
    plain slug default, rather than a hard-wired `pinyin-pro` dependency in a general-purpose module.
  - `DateTime` still has no search component, as before. Known gap, not a regression.
  - `Dignite.Abp.FlexFields.Abstractions`'s `FlexFields` localization resource gains two keys the
    migrated tree designer's node-key validator needs: `Validate:InvalidNodeValue`,
    `Validate:NodeValueAlreadyExists` (en/ja/zh-Hans/zh-Hant).
- **New `Dignite.Abp.FlexFields.Web` package.** `<flex-field-view>`/`<flex-field-search>` TagHelpers
  plus default views for the six built-in field types — the server-side (Razor) counterpart to the
  Angular library's `<ff-flex-field-view>`/`<ff-flex-field-search>`. Zero-IO by design: TagHelpers
  render an already-resolved `FlexFieldValue`, the same way the kernel has no application service of
  its own to look one up with, so assembling it is the host's job. No config/control TagHelpers —
  display and search only. `<flex-field-search>` renders inputs only; turning what gets submitted into
  a `FlexFieldQueryCondition` stays the host's job, same as the Angular library.
- **New `Dignite.Abp.FlexFields.FileExplorer.Web` package.** The FileExplorer bolt-on field type's own
  view — file name/size/MIME type/link, read straight out of the value the Angular picker already
  denormalized at pick time. No IO, no reference to `Dignite.FileExplorer`, and no search partial
  (`FileExplorerFieldType.IndexValueType` is `null`). Depending on it alone pulls in both the field
  type and `Dignite.Abp.FlexFields.Web`.

### Changed

- **Repository merged.** `dignite-projects/abp-file-storing` and `dignite-projects/abp-notifications`
  are now developed and released together from `dignite-projects/abp-modules`, as `file-storing/`
  and `notifications/`. **No PackageId, root namespace, or `AssemblyVersion` changed** — this is
  transparent to NuGet and npm consumers. Both modules' full commit histories are preserved.
- **Versioning is now lockstep across both modules** (previously each repository versioned
  independently): one `<Version>` in the root `Directory.Build.props`, one `v*` tag, one release
  pipeline covering all 25 NuGet packages and both Angular packages.
- `PackageProjectUrl` / `RepositoryUrl` and both Angular packages' `homepage` / `repository.url` now
  point at `dignite-projects/abp-modules`.

#### file-storing

- The Angular package `@dignite-ng/expand.file-explorer` jumps from `10.0.0-rc.1` to the lockstep
  version, catching it up to the .NET packages it ships alongside.
- **Breaking: the Angular package is renamed `@dignite-ng/expand.file-explorer` →
  `@dignite/ng.file-explorer`**, matching `@dignite/ng.notification-center` and
  `@dignite/ng.flex-fields` so all three npm packages share one convention. Both entry points move
  (`@dignite/ng.file-explorer` and `@dignite/ng.file-explorer/config`); nothing else about the
  package changed. Update your imports and `package.json`. The old name is not deprecated-with-a-
  shim, it simply stops receiving updates — acceptable because the only versions ever published
  under it are `10.0.0-rc.*` pre-releases.

---

> **History before the merge.** The releases below were published from the standalone
> `dignite-projects/abp-notifications` repository and cover the **`notifications/` module only**.
> The `file-storing/` module had not published a release at the time of the merge, so it has no
> entries before this point.

## [10.0.0-rc.3] - 2026-07-23

> This pre-stable line explored a much larger feature surface (per-recipient delivery reliability with leases /
> retries / dead-lettering / force-delivery, per-user delivery preferences + quiet hours, large-audience broadcast
> orchestration, payload schema-versioning + upcasters, opt-in definition payload/entity contracts, a replaceable
> batch eligibility evaluator + trusted-recipient bypass API, distribution metrics, a prepared multi-job
> fan-out, and a scheduled retention/lifecycle-cleanup worker + options) and then **cut all of it before release**
> as over-engineering for a best-effort in-app notification module. None of it shipped, so it is not documented as removed below. The module's positioning is deliberately
> "best-effort in-app notifications": delivery is fire-once (the inbox row is authoritative), and distributed-systems
> machinery (delivery reliability/retries, broadcast jobs, schema-evolution upcasters) is intentionally absent.

### Added

- MongoDB integration with ABP's distributed event outbox and inbox through `UseNotificationCenterMongoDbOutbox()`,
  using ABP-compatible event-box collections with query indexes and sharing atomic commit/rollback tests with EF
  Core. The transactional outbox requires a transaction-capable MongoDB 4.0+ replica set and transactional ABP
  units of work.
- Scoped subscription application/REST contracts that round-trip the stable entity type and ID, while retaining the
  name-only methods as definition-wide compatibility wrappers. MVC and Angular subscription UIs submit the complete
  scope.
- Tolerant notification-data reads: `INotificationDataSerializer.Deserialize(json)` returns a safe
  `UnsupportedNotificationData` placeholder for unknown or malformed payloads instead of throwing, so one bad
  historical row cannot fail a whole inbox page. MVC and Angular render it with a localized fallback. (A
  strict-vs-tolerant read-mode switch existed briefly pre-release; it was cut because every real read boundary
  already chose tolerant, so strict mode had no caller. Not documented as removed below, per the note above.)
- A bounded recipient pipeline: `INotificationStore.GetSubscriptionUserIdsAsync` keyset paging plus bounded inbox
  multi-insert. Explicit fan-outs above `NotificationDistributionOptions.DirectDistributionUserThreshold` run on a
  single background job whose distributor batches recipients internally (`RecipientBatchSize`).

### Changed

- **Breaking NotificationCenter package-family rename before 10.0.0 stable.** The optional Notification Center
  packages, namespaces, and module class names now use `Dignite.NotificationCenter*` instead of
  `Dignite.Abp.NotificationCenter*`. This is a naming-only change with no functional behavior change.
- **Breaking application/domain API alignment before 10.0.0 stable.** Current-user inbox services are now
  `IUserNotificationAppService` / `UserNotificationAppService`, and `GetCountAsync` is `GetNotificationCountAsync`.
  Pass-through manager interfaces and `UserNotificationManager` were removed; application reads now use
  `INotificationStore` while the concrete `NotificationSubscriptionManager` owns validated subscription mutation.
  REST routes are unchanged.
- **Breaking options split before 10.0.0 stable.** The catch-all `NotificationOptions` type was replaced by
  `NotificationDefinitionRegistration` (provider registration) and `NotificationDistributionOptions` (inline/background
  threshold + `RecipientBatchSize`, capped by `MaxBatchSize` = 10,000, validated on startup). Custom constructors
  and `IOptions<T>` consumers must adopt the responsible option type and be recompiled; no database migration.
- **Breaking notifier contract.** `INotificationNotifier` is the sole channel execution contract: `Name` plus
  cancellation-aware single-recipient `DeliverAsync`. Delivery is best-effort — `DeliverAsync` returns `Task`
  (no result type); a notifier skips a recipient by returning, and a throw is logged and dropped by the Core
  handler, not retried. The Core-owned distributed-event handler adapts transport, so channel plugins do not
  implement an event-handler interface.
- **Breaking distributed-event contract.** The default distributor publishes single-recipient/channel
  `NotificationDeliveryRequestedEto` (wire name `Dignite.Abp.Notifications.NotificationDeliveryRequested`) instead of
  the legacy batched aggregate event. Quiesce publication, drain old aggregate events, upgrade consumers, then producers.
- **Breaking distributed-event payload envelope.** `NotificationDeliveryRequestedEto.Data` (a live, abstract
  `NotificationData`) is replaced by `DataJson`: the payload pre-serialized as discriminator-tagged JSON via
  `INotificationDataSerializer` at the distributor publish boundary and hydrated at the notifier boundary
  (`NotificationPayload.FromRequest(request, dataSerializer)`; both built-in notifiers inject the serializer). ABP's
  event bus — including the transactional outbox/inbox — serializes ETOs with plain System.Text.Json and no
  app-level options, so an abstract member cannot round-trip the box; a pre-serialized string survives any transport
  and stays readable for non-.NET consumers. Recompile channel plugins and rebuild custom notifiers against the new
  member. The rename is deliberate: pre-upgrade outbox rows (whose `Data` was written lossily) drain as a null
  payload under the new contract instead of poisoning the sender with a type mismatch.
- **Breaking pre-stable naming cleanup.** The single-recipient payload type `NotificationDelivery` (added in
  10.0.0-preview.2) is renamed to `NotificationPayload`, and its factory `FromWorkItem` to `FromRequest`, so the
  "delivery" vocabulary names only the act while the payload type reads as content. The delivery event's wire name is
  normalized from `Dignite.Abp.Notifications.NotificationDeliveryWork` to
  `Dignite.Abp.Notifications.NotificationDeliveryRequested` to match its `NotificationDeliveryRequestedEto` contract
  name. Recompile channel plugins/remote consumers and drain any in-flight events on the old wire name before upgrading.
- **Breaking for MongoDB context implementers.** `INotificationCenterMongoDbContext` extends ABP's `IHasEventInbox`
  and `IHasEventOutbox`. Consumer-owned implementations must expose and model the two ABP event collections and
  configure both boxes against their custom context. Notification business records require no backfill or rename.
- **Breaking behavior for callers.** An explicit `userIds` array no longer bypasses a notification definition's
  permission and feature requirements: `PublishAsync` filters explicit and subscription-derived recipients through
  the same `INotificationDefinitionManager.IsAvailableAsync` check, in the notification's tenant or host context.
- **Breaking behavior for direct distributor callers.** `NotificationInfo.TenantId` is authoritative for
  subscription lookup, eligibility, persistence, and event/outbox publication. `null` always means host and never
  falls back to an ambient tenant, so tenant-side callers of `INotificationDistributor` must set it explicitly.
- Subscription-driven distribution treats a definition-wide subscription as a fallback for every entity and combines
  it with an exact entity subscription without delivering twice to the same user. Subscription uniqueness uses
  non-null, ordinal identity keys across EF Core and MongoDB; existing databases need a host-owned backfill and
  index migration as documented in the README.

### Fixed

- Hosts routing the distributed event bus through ABP's transactional outbox (`UseNotificationCenterEfCoreOutbox()`
  / `UseNotificationCenterMongoDbOutbox()`) could never deliver to SignalR or email: draining
  `NotificationDeliveryRequestedEto` from the box threw `System.NotSupportedException` on the abstract `Data`
  member (ABP deserializes outbox/inbox payloads with plain System.Text.Json), and the write side had already
  dropped the derived payload fields. Fixed by the `DataJson` envelope above; the shared outbox contract tests now
  drain both event boxes and assert the concrete payload survives. ([#118](https://github.com/dignite-projects/abp-notifications/issues/118))
- Notification definition names and `NotificationData` discriminators use explicit ordinal, case-sensitive
  registration and lookup. Conflicting registrations fail during application startup with both providers or CLR
  mappings identified instead of silently replacing an earlier value. Definition providers are discovered across
  module assemblies and duplicate registrations of the same provider execute once.
- Consistent explicit-recipient semantics across inline and background distribution: `null` resolves subscriptions,
  an empty list is a no-op, and duplicate explicit user IDs are normalized before threshold selection, persistence,
  and channel delivery.
- `NotificationDistributionJob` had two public `ExecuteAsync` overloads, so ABP's `BackgroundJobExecuter` (which
  resolves a job's execute method by name via reflection) threw `AmbiguousMatchException` for every
  background-dispatched distribution — any publish without explicit `userIds` (subscription-driven notifications,
  or a large explicit fan-out) silently failed while the triggering AppService call still returned 200/204. The
  second overload is renamed to `ExecuteWithCancellationAsync`. Fixing that exposed the job never opening a Unit of
  Work, so `NotificationStore.GetSubscriptionUserIdsAsync` threw `ObjectDisposedException` on the `DbContext`; the
  job now wraps distribution in `UnitOfWorkManager.Begin(requiresNew: true)` so the notification insert, inbox
  rows, and outbox event write commit atomically.

## [10.0.0-rc.2] - 2026-07-16

### Changed

- Renamed the Angular package to `@dignite/ng.notification-center`, making the UI framework
  explicit and leaving room for parallel React or other client packages.
- Clarified that npm requires every package to have a `latest` dist-tag, so a package whose first
  public version is a pre-release temporarily exposes that version as both `next` and `latest`.

## [10.0.0-rc.1] - 2026-07-16

### Added

- Added CI coverage for the Angular library and production demo build.
- Added isolated consumption smoke tests for all 15 packed NuGet packages and both Angular package
  entry points.

### Changed

- Synchronized the Angular package version with the NuGet release version.
- Renamed the Angular package to `@dignite/abp-notification-center` so all Dignite npm packages
  share the `@dignite` organization scope.
- Tagged pre-releases are now published publicly to NuGet.org and npm in addition to the existing
  GitHub Packages preview feed.
- Replaced the long-lived NuGet API key with NuGet.org Trusted Publishing and a short-lived OIDC
  credential issued to the tagged release workflow.
- Expanded the README with package installation commands, a compatibility table, and migration
  guidance for legacy 3.x consumers.

## [10.0.0-preview.2] - 2026-07-10

> `MAJOR` tracks the targeted ABP Framework version, so a breaking change to this module's own
> contracts arrives in a `MINOR` bump. Entries below marked **Breaking** require action when
> upgrading.

### Added

- Added `Dignite.Abp.Notifications.Emailing.Identity`, an optional ABP Identity-backed
  `IEmailNotificationAddressResolver` for the Emailing notifier.
- `NotificationDeliveryRequestedEto` and `NotificationDelivery` now carry the notification's `EntityTypeName` and
  `EntityId`, so a notifier can identify the business entity a notification is about without depending on
  Core.
- Added `NotificationEmailContentProvider<TData>`, a base class that narrows `NotificationData` once so an
  implementer cannot forget the type guard and accidentally claim every notification.
- Email address resolvers can now return an optional recipient culture; email content is built inside that culture
  and falls back to `NotificationEmailOptions.DefaultCulture`.

### Changed

- Changed email address resolution to use `EmailNotificationAddressResolveContext`, making
  `TenantId` explicit to local and remote resolver implementations.
- **Breaking.** `NotificationEntityIdentifier` now takes `(string entityTypeName, string entityId)` instead of
  `(Type entityType, object entityId)` — pass a short, stable name such as `"Demo.Order"`. Persisted
  `EntityTypeName` values are therefore no longer `Type.FullName`, so subscription rows and
  `NotificationCenterWebOptions.EntityLinkResolvers` keys written in the old format stop matching.
- **Breaking.** `IEmailNotificationAddressResolver` gained an `Order` member, and `GetEmailOrNullAsync` returns
  `Task<EmailNotificationAddress?>` rather than `Task<string?>`. Resolvers now form an ordered chain in which the
  first non-null address wins.
- **Breaking.** `IdentityEmailNotificationAddressResolver` no longer declares `[Dependency(ReplaceServices = true)]`.
  It joins the chain at `NotificationEmailProviderOrders.BuiltInFallback`, so an application resolver composes with
  it rather than displacing it.
- **Breaking.** Renamed `NotificationEmailContentProviderOrders` to `NotificationEmailProviderOrders`, which now
  orders both the content-provider and the address-resolver chains.
- **Breaking.** `NotificationEmailBuildContext`'s constructor gained a `cultureName` parameter.
- Documented that atomic persist-and-publish, and deduplication of a redelivered event, require the host to enable
  ABP's transactional outbox — `UseNotificationCenterEfCoreOutbox()` on EF Core. The MongoDB provider wires neither.
  No behaviour changed; the previous comments and README described a guarantee that was conditional.

### Fixed

- `EmailNotifier` no longer aborts the whole delivery when a recipient's culture name cannot be parsed. It falls
  back to `NotificationEmailOptions.DefaultCulture` and then to the ambient culture, logging a warning for each
  rejected value. Previously a single malformed per-user language setting threw out of the event handler, so every
  recipient after it received nothing and a redelivery re-mailed the ones before it. As part of this,
  `NotificationEmailBuildContext.CultureName` now accepts the empty string, which is the invariant culture.

### Removed

- **Breaking.** Removed `NullEmailNotificationAddressResolver` — an empty resolver chain already resolves no
  address.

## [10.0.0-preview.1] - 2026-07-09

### Added

- Initial public release: an event-driven, pluggable notification framework for ABP Framework
  (`core/`), plus an optional Notification Center providing a persistent inbox, subscriptions,
  read/unread state, and a REST API, with MVC and Angular UI libraries
  (`notification-center/`).
- Dual persistence support (EF Core and MongoDB) behind a shared `INotificationStore` abstraction.
- Real-time push (SignalR) and email notifiers.
- Optional permission gating for notification definitions via ABP Identity.

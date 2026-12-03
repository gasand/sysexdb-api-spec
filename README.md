# SysexDB API specification

This repository holds the public specification of the [SysexDB.com](https://www.sysexdb.com) API:
an HTTP API for MIDI software (librarians, editors, MIDI monitors) that wants to read the SysexDB
catalog and, with the user's permission, work with that user's SysEx files.

> **Status: live.** The API is in production at `https://www.sysexdb.com/api/v1`. The first three
> releases described below are available; what is listed under "Later" is planned. The SysexDB
> website code is not in this repository; only the specification is.

## What the API offers

**First release**

- **Catalog, read-only**: manufacturers (with their MIDI Manufacturer ID), devices, public SysEx
  files with their metadata and a byte-level analysis (Manufacturer ID, Model ID, number of
  messages, checksum).
- **Acting on behalf of a user** (OAuth 2.0): the user's profile, the list of their SysEx files
  (public and private), their private storage usage, and downloading SysEx files.

**Second release**

- **Uploading, editing, publishing and deleting** the user's SysEx files from an app, with the
  same rules as the website: a description is required, a private file needs the user to confirm
  that the private storage is not a backup, a public file cannot go back to private, and an app
  changes only the files of its user. The SysexDB staff sees which app uploaded each file.

**Third release**

- **Standard MIDI Files** (`.mid`), stored and downloaded exactly as uploaded. A MIDI file may
  contain only SysEx messages and meta events (track names, tempo): files with notes or other
  MIDI events are refused. Every SysEx file has a `fileFormat` (`syx` or `mid`); the analysis
  covers the SysEx messages of the file, and `GET /sysex/{sysexId}/content?format=syx` downloads
  only those, one after the other.

**Later**

- Recognising an instrument from its Identity Reply (`F0 7E <channel> 06 02 ... F7`).
- Message templates for editors.

## Design principles

- **REST and JSON**, `camelCase` field names, dates in UTC (ISO 8601).
- **Stable addresses**: everything lives under `/api/v1/`. Once published, a `v1` endpoint never
  changes in an incompatible way: fields can be added, not removed or redefined.
- **Same rules as the website**: the API exposes what a user can do on sysexdb.com, nothing more.
- **Errors** as Problem Details ([RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)).
- **Every app is registered**: calls without a user carry the `client_id` assigned by the SysexDB staff in the `SysexDB-Client-Id` header.

## Authentication

SysexDB uses OAuth 2.0 for public clients: desktop and command-line apps, often open source, that
cannot keep a secret.

- **Device authorization grant** ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)), the main
  flow: the app shows a short code, the user opens `https://www.sysexdb.com/activate`, logs in and
  approves.
- **Authorization code with PKCE** and a loopback redirect
  ([RFC 8252](https://www.rfc-editor.org/rfc/rfc8252)), for apps that prefer to open the browser
  and receive the answer directly.

Apps never ask for the user's SysexDB password.

| Endpoint | Use |
|---|---|
| `POST /connect/device` | device flow: get a `device_code` and a `user_code` |
| `https://www.sysexdb.com/activate` | the page where the user types the code and approves |
| `GET /connect/authorize` | authorization code flow: the consent page (PKCE with `S256` required) |
| `POST /connect/token` | exchange a device code, an authorization code or a refresh token for tokens |
| `POST /connect/revoke` | revoke a token, for example when the user logs out of the app |

Access tokens last one hour. A refresh token is always issued, even without the `offline_access`
scope: it lasts 90 days and changes at every use. Users see and disconnect their apps on the
"Connected apps" page of their account; changing the password disconnects all apps.

Scopes:

| Scope | Allows |
|---|---|
| *(none)* | reading the public catalog |
| `profile` | user name and profile address |
| `sysex.read` | listing and downloading the user's own SysEx files, including private ones; downloading public ones |
| `sysex.write` | uploading SysEx files for the user, public or private, and editing, publishing or deleting the ones they uploaded |

Downloading the bytes of a SysEx file always requires a user token with `sysex.read`, just as the
website requires a login.

## The specification

[`openapi.yaml`](openapi.yaml) is the OpenAPI description of the API. It is generated from the
server code and copied here at every change. It describes the read-only catalog and the endpoints
that act for a user.

## Example client, with source code

[SyxLibEd.Next](https://github.com/gasand/syxlibed-next) is a small Windows program (C#, .NET)
that uses this API exactly as any external app would: it signs in with the device flow, searches
the catalog, lists and downloads SysEx files, and sends them to a MIDI port. Its source code is
public under the MIT license, so you can read how each call is made or copy the parts you need:
the OAuth device flow, token refresh and revocation, and the API calls are in two folders that
do not depend on the user interface.

## Data licensing and terms

- **Catalog facts** (manufacturers, MIDI IDs, devices, types, dates, counters, byte analysis):
  [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **SysEx descriptions**: each one carries its licence in `descriptionLicense`, either `CC-BY-SA-4.0`
  (written by their author since December 2026) or `LicenseRef-SysexDB-Terms` (older ones: show them
  with the file, do not republish them apart from SysexDB).
- **SysEx files**: uploaded by the users as they are; SysexDB grants no licence on them.

Full text: https://www.sysexdb.com/developers/data-license. Using the API means accepting the
API terms of use: https://www.sysexdb.com/developers/terms.

## Getting a `client_id`

Every app needs its own `client_id`, assigned by the SysexDB staff. To ask for one, write to us
through the [contact form](https://www.sysexdb.com/contact) on the website or by email at
[info@sysexdb.com](mailto:info@sysexdb.com). In the request, state clearly:

- **the name of your program**;
- **a link where we can see it**: its website, its source repository or its download page;
- in a few words, what it will do with the API.

A `client_id` is not issued to unknown projects or to requests without a specific project: we need
to be able to see what the program is before registering it.

To try the API before asking, look at the [example client](#example-client-with-source-code).

## Feedback

Issues and pull requests on this specification are welcome.

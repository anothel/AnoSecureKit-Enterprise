# SPDX-License-Identifier: LicenseRef-AnoSecureKit-Enterprise-Proprietary

# Enterprise OpenSSL Profile Installation

AnoSecureKit Enterprise currently exposes an installable CMake package only for
the verified OpenSSL delivery profile. The P3-06 AnoCrypto-C profile is a
build-tree engineering-parity path and intentionally produces no install/export
or customer package.

## Build and install

```sh
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Release \
  -DANOSECUREKIT_ENTERPRISE_CRYPTO_BACKEND=openssl
cmake --build build --config Release --parallel
cmake --install build --config Release --prefix /path/to/prefix
```

A bundled OpenSSL-profile install contains both packages:

```text
find_package(anosecurekit 0.4 CONFIG REQUIRED)
find_package(anosecurekitEnterprise 0.1 CONFIG REQUIRED)

target_link_libraries(app PRIVATE anosecurekit::enterprise)
```

The Enterprise config loads the Community package first and exports the target:

```text
anosecurekit::enterprise
```

The package records:

```text
ANOSECUREKIT_ENTERPRISE_PACKAGE_VERSION
ANOSECUREKIT_ENTERPRISE_PACKAGE_BACKEND_PROFILE
```

The installed public headers are limited to `enterprise.hpp` and
`provider_runtime.hpp`. The private provider runtime contract under `detail/`
is not part of the customer API or installed package.

## Verification

With tests enabled, run:

```sh
cmake --build build --target enterprise-package-check
```

The check stages an install, verifies licenses/notices and both CMake package
configs, configures an independent consumer with `find_package()`, links
`anosecurekit::enterprise`, executes SHA-256 through the Community surface, and
checks Enterprise runtime/profile information.

## Internal SDK integration checklist

### H1 — Trusted installation and readiness

- [ ] Obtain the expected archive name, SHA-256, source revision, and profile
  from an independently trusted delivery record. Verify the selected archive
  with tools from a trusted checkout or installation before using its contents.
  Keep the verification receipt with the exact artifact identity and provenance.
  An adjacent checksum, manifest, or helper inventory can check consistency but
  cannot establish publisher or executable trust.
- [ ] Use operator-provisioned build, extraction, and installation directories
  protected against writes by untrusted accounts. Protect the paths used for
  CMake and runtime loader resolution. Before invoking an installed verifier
  adapter, obtain its expected helper SHA-256 from a separately trusted
  installation receipt for the host architecture. CMake does not audit host
  ACLs. Follow the existing verification and deferred bootstrap requirements.
  [Release evidence verifier policy](RELEASE_EVIDENCE_VERIFIER_POLICY.md#tool-selection-and-capability) ·
  [Delivery verification](DELIVERY_VERIFICATION.md)
- [ ] Resolve `anosecurekit::enterprise` and its Community dependency from the
  selected installed packages. Confirm the resolved CMake configs, headers,
  linked libraries, and actual loaded runtime against the trusted installation.
  Record paths, versions, and digests for the selected binaries, including the
  loaded OpenSSL Crypto library when dynamically linked. For static linkage,
  record the linked library identity and the resulting executable identity.
  Reject missing or mismatched installations and disable implicit source-tree
  or build-tree fallback.
- [ ] Use Enterprise `0.1.0` with exact Community `0.4.0` and the `openssl`
  profile. If the existing non-bundled mode is selected, verify the separately
  installed Community package against the same boundary. Community requires
  OpenSSL `3.0` or newer within its supported `3.x` line, with the `Crypto`
  component. Match the actual OpenSSL version, source, and ABI to the selected
  configuration and its evidence. Do not assume Community `0.4.1` verification
  APIs. The AnoCrypto-C profile remains build-tree only. [OpenSSL profile support
  policy](OPENSSL_PROFILE_SUPPORT_POLICY.md) · [Supported configuration
  matrix](SUPPORTED_CONFIGURATION_MATRIX.md)
- [ ] Keep admission closed until identity checks pass, `initialize_backend()`
  returns `backend_runtime_status::ready`, and `backend_profile_ready()` is
  true. Confirm the expected profile and record `current_backend_runtime()`.
  Its OpenSSL profile reports the Community provider identity. Confirm the
  actual OpenSSL library path and version separately through host evidence.

### H2 — Application-owned data lifecycle

- [ ] Give each operation its own context and private provisional output. The
  caller owns key and password sourcing, access, use, lifetime, and disposal as
  well as selection of the associated data (AAD) expected for each request.
  Keep credentials and plaintext out of logs. `SKP1` uses password bytes exactly
  as supplied.
- [ ] For `SKT1`, treat a successful one-shot decrypt as authenticated. For
  streaming decrypt, keep all bytes returned by `packet_decryptor::update()` in
  private memory until `finalize()` authenticates the packet successfully. Do
  not consume, persist, or release provisional plaintext before that point.
- [ ] For `SKF1` (key) and `SKP1` (password), use a fresh output path in a
  private directory. The path open overloads refuse existing destinations and
  commit their temporary file only after full authentication. Treat that fresh
  output as provisional until the application commits it. The stream open
  overloads can write plaintext from earlier records before later authentication
  or I/O fails. Direct those writes to a private caller-owned sink.
- [ ] Publish authenticated output only after the full operation succeeds and
  the application successfully commits it. Keep encryption output private until
  the operation completes and the application commits it, too. On authentication,
  framing, I/O, or commit failure, or on cancellation before commit, discard
  provisional output and preserve the input and the previously published result.
  The caller owns cancellation, including ordering it against commit, and uses
  fresh contexts and provisional output for retry. The SDK provides no automatic
  rollback of caller-owned output or guarantee of physical erasure.

### H3 — SDK lifecycle management

1. Close request admission so no new operation can enter.
2. Drain active operations under the host's completion and cancellation policy.
3. Join the workers and ensure they can no longer access the SDK.
4. Destroy any remaining SDK contexts. Worker-owned contexts may be destroyed
   as part of worker exit.
5. Call `shutdown_backend()` after all SDK use has ended.
6. To restart, call `initialize_backend()` again and repeat the readiness checks.
   Use fresh contexts for subsequent operations and reopen admission only when
   ready.

The host must synchronize admission, worker and context ownership, and lifecycle
calls. Serialize initialization and shutdown and exclude concurrent SDK use
during either transition. For the installed OpenSSL profile, shutdown is a no-op
provided for lifecycle compatibility. The host remains responsible for enforcing
admission and draining work. Shutdown does not invalidate contexts or unload or
clean up process-wide OpenSSL state.

### H4 — Host integration acceptance

Record evidence for the actual host. Leave each unconfirmed value `UNKNOWN`.

| Required record | Host value |
|---|---|
| Host repository and exact commit, process entrypoint | `UNKNOWN` |
| Operating system and version, architecture, and filesystem used for provisional output and commit | `UNKNOWN` |
| Compiler and ABI, C/C++ runtime and standard library, build configuration and linkage | `UNKNOWN` |
| Install prefix, archive and verification receipt, CMake target and linked library identities | `UNKNOWN` |
| Runtime loader, resolution paths, and actual SDK and OpenSSL binary identities | `UNKNOWN` |
| Responsible integration owner and worker ownership | `UNKNOWN` |
| Key, password, and AAD sources and ownership | `UNKNOWN` |
| Provisional sink, publication and discard policy, and preservation of prior output | `UNKNOWN` |
| Cancellation and deadline policy, worker drain and shutdown policy, and restart policy | `UNKNOWN` |

- [ ] Record independent delivery verification and native configuration, compile,
  link, and execution evidence from the exact selected trusted archive after
  extraction.
  Record the actual library and runtime identities and show that missing or
  mismatched trust evidence blocks use before any delivered helper executes.
- [ ] Record actual host evidence for startup admission, successful byte-for-byte
  recovery and commit, failure or cancellation after partial output with no
  publication, preservation of prior output, and orderly shutdown and restart
  with fresh contexts. Include the host's handling of wrong credentials or AAD,
  invalid tags, truncation, and sink failure. Record results for H1–H4 as `PASS`,
  `FAIL`, or `NOT_RUN` against the relevant evidence.

The existing synthetic consumer links against a staged build install. It covers
package and profile readiness, `SKT1` authentication and caller discard,
`SKF1`/`SKP1` path and stream handling, and test-owned worker drain and restart.
[Installed consumer source](../tests/package/consumer/main.cpp)

Archive inventory and checksum checks establish structural integrity within
the delivery.
Independent trust, native execution of the selected delivery, and qualification
of the actual host (D01–D06) require separate evidence. Windows preflight failed
at the recorded baseline and produced no Windows archive for qualification. Q9
still requires the selected original archive and exact library identity and
digest. The bootstrap deferral and separate release authorization requirements
still apply.

## AnoCrypto-C profile restriction

P3-06 completes the current primitive and Community-format parity checkpoint,
but the AnoCrypto-C profile remains non-installable. CMake install rules,
package exports and delivery/CPack targets are not produced for this profile.

This restriction remains until all of the following are true:

- the exact dependency provenance and package digest are approved;
- the proprietary adapter and complete capability contract pass all gates;
- Community API/format parity and cross-platform no-OpenSSL linkage gates pass;
- hosted platform qualification and review complete;
- trusted signing and attestation evidence is verified;
- legal, security and support transition is approved;
- external customer release is explicitly authorized.

A successful build-tree parity test is never a customer-delivery package.

The reintegration validation used AnoCrypto-C development revision
`c101c9655f881044c14d8efbc20ea94a2e84f30b` for compatibility only. Its Linux
installed-package smoke test fails because its exported CMake target references
`Threads::Threads` without loading that dependency. This repository does not
work around that package defect in production configuration.

## Customer delivery archive gate

For the bundled OpenSSL profile, run:

```sh
cmake --build build --target enterprise-delivery-check
```

The output directory contains CPack ZIP/TGZ install archives, a Community
source-offer ZIP, delivery metadata, an SPDX 2.3 SBOM, and `SHA256SUMS.txt`. See
`docs/DELIVERY_VERIFICATION.md` for the verification contract.

## Release preflight

For the bundled OpenSSL profile, run the complete local release gate with:

```sh
cmake --build build --config Release --target enterprise-release-preflight --parallel 4
```

CTest parallelism is controlled by the positive integer cache variable
`ANOSECUREKIT_ENTERPRISE_TEST_PARALLEL_LEVEL`.

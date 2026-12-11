# Security Summary

**Reviewed Files**: 26
**Issues Resolved**: 11

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Unvalidated External Links | `app/src/main/java/com/example/ui/components/GroundingSourcesRow.kt`, `CodeBotCoachTab.kt`, `LinuxTerminalAndGuideTabs.kt`, `StudyVideosTab.kt` | 88, 317, 787, 253, 305 | External links and AI search sources were opened directly via `Intent(Intent.ACTION_VIEW, Uri.parse(...))` without validating schemes or blocking local/private network hosts, and some handlers lacked `ActivityNotFoundException` protection. | High | Fixed | Routed every external URL through `SecurityGuard.openSafeExternalUrl`, enforcing `https://` strictly, blocking userinfo (`user:pass@`), loopback/RFC1918/link-local hosts, adding `CATEGORY_BROWSABLE`, and safely handling missing browser errors. |
| Cleartext HTTP Grounding & Local Links | `app/src/main/java/com/example/data/ai/FirebaseAiMentorService.kt` | 485 | Web grounding extraction accepted both `https://` and unencrypted `http://` URLs without verifying public-host constraints or sanitizing source titles. | Medium | Fixed | Enforced `SecurityGuard.isSafeExternalHttpsUrl` and sanitized grounding source URIs and titles via `SecurityGuard.sanitizeSingleLineText`. |
| Unbounded Office Archive Decompression & Path Traversal | `app/src/main/java/com/example/ui/viewmodel/StudyFileViewModel.kt`, `SecurityGuard.kt` | 389 (ViewModel), 186 (Guard) | Inline ZIP parsing of `.docx`/`.pptx`/`.xlsx` documents lacked entry path traversal checks, total decompressed byte caps across entries, total entry count limits, and `<!DOCTYPE>` stripping. | High | Fixed | Replaced inline parsing with `SecurityGuard.extractSafeOfficeXmlText`, enforcing Zip-Slip rejection (`..`, leading `/`/`\`, null bytes), `MAX_ZIP_ENTRIES = 256`, `MAX_SINGLE_ZIP_ENTRY_BYTES = 1 MB`, `MAX_TOTAL_ZIP_DECOMPRESSED_BYTES = 4 MB`, and `<!DOCTYPE>` removal. |
| Missing Attachment URI Scheme Validation & Log Disclosure | `app/src/main/java/com/example/ui/viewmodel/StudyFileViewModel.kt` | 265, 300, 358, 563 | File/image/PDF pickers processed incoming `Uri` objects without checking scheme allowlists, logged raw `uri=$uri` values on `PdfRenderer` fallback, and did not sanitize provider `DISPLAY_NAME` metadata. | Medium | Fixed | Added `SecurityGuard.isSafeContentOrPickerUri` (`content` / `android.resource` only), sanitized display names, clarified combined media size limits, and removed raw URIs from log messages. |
| Cleartext / User-CA Network Trust Configuration | `app/src/main/res/xml/network_security_config.xml`, `app/src/main/AndroidManifest.xml` | 1–6 (XML), 19 (Manifest) | No explicit `networkSecurityConfig` restricted trust to system root CAs alongside `usesCleartextTraffic="false"`. | Medium | Fixed | Added `network_security_config.xml` with `cleartextTrafficPermitted="false"` trusting `<certificates src="system" />` exclusively and wired it in `AndroidManifest.xml`. |
| Unsanitized Query Parameters & Email Header Inputs | `app/src/main/java/com/example/ui/screens/StudyVideosTab.kt`, `RoboticsAndSupportTab.kt` | 253, 342, 410, 532 | YouTube search query buttons interpolated unencoded query parameters, and personal/technical support forms fed unsanitized text and unguarded `mailto:` intents. | Medium | Fixed | Encoded YouTube search queries with `Uri.encode`, sanitized contact name/handle/message via `SecurityGuard`, and dispatched email intents through `SecurityGuard.openSafeMailto`. |
| Unicode Bidi Spoofing & Control Characters | `app/src/main/java/com/example/data/ai/FirebaseAiMentorService.kt`, `CertificateScreen.kt`, `CertificatePdfExporter.kt` | 716 (Service), 346 (Screen) | Chat inputs, topic focus fields, certificate names, and PDF export fields did not strip Unicode Bidirectional override characters (`U+202A–U+202E`, `U+2066–U+2069`). | Medium | Fixed | Updated `SecurityGuard.sanitizeMultilineText` and `SecurityGuard.sanitizeSingleLineText` to strip all Bidi override and control characters and applied them across AI inputs, certificate previews, and PDF exports. |
| Internal Error Detail Exposure in UI State | `AiMentorViewModel.kt`, `QuizViewModel.kt`, `CodeLinuxViewModel.kt`, `StudyFileViewModel.kt`, `CertificateScreen.kt`, `GoogleCredentialHelper.kt`, `VoiceReaderManager.kt` | Catch blocks across ViewModels & Helpers | Catch blocks surfaced raw `e.localizedMessage` or exception class names directly in user-facing UI banners, risking exposure of internal stack traces or package details. | Low | Fixed | Routed exception formatting through `SecurityGuard.safeUserFacingError` and scrubbed TTS diagnostic fallback messages to show clean Arabic guidance only. |
| Virtual Linux Parser Crash & Unbounded Recursion | `app/src/main/java/com/example/data/sandbox/VirtualLinuxEngine.kt` | 115, 738 | `unquote()` crashed with `StringIndexOutOfBoundsException` on single-character quote tokens (`"` or `'`), and chained `sudo` commands had no recursion depth limit or input/history bounds. | Medium | Fixed | Guarded `unquote()` for `t.length >= 2`, capped `executeInternal` recursion at depth 8, bounded command inputs to 2,048 characters, and capped command history to 200 entries. |
| Google Certificate Identity Fingerprint & Auth Integrity | `app/src/main/java/com/example/security/GoogleCredentialHelper.kt` | 88 | Certificate verification hashes hashed raw rotating JWT ID tokens instead of a canonical subject identifier and lacked email format validation. | Medium | Fixed | Verified email validity via `SecurityGuard.isValidEmail`, sanitized `displayName`, and derived verification fingerprints from canonical domain-separated lowercase email hashes (`CodeShield-Cert-Subject-v1`). |
| Null PDF Document Handling & TTS Model Resolution | `app/src/main/java/com/example/ui/components/CertificatePdfExporter.kt`, `GeminiHumanVoiceSynthesizer.kt` | 212 (PDF), 312 & 527 (TTS) | PDF print adapter silently succeeded without closing/failing when `pdfDocument == null`, and studio speech synthesis attempted unprioritized model aliases before `gemini-3.1-flash-tts-preview`. | Low | Fixed | Reported write errors cleanly via `callback.onWriteFailed(...)` when `pdfDocument == null`, prioritized `gemini-3.1-flash-tts-preview` first with transient single-retry recovery, and added smooth PCM tail fade-out. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| Firebase App Check | `app/src/main/java/com/example/security/AppCheckInitializer.kt` | Validates debug token UUID format, persists debug secrets with synchronous `.commit()`, configures Debug or reCAPTCHA Enterprise providers before `setContent`, and handles attestation cleanly. |
| API Keys & Secrets | `.env.example`, `app/build.gradle.kts`, `app/google-services.json` | No Gemini API keys or hardcoded third-party secrets in Kotlin source or `.env.example`; cloud AI runs exclusively through `Firebase.ai` with App Check attestation. |
| Manifest & Backup Posture | `app/src/main/AndroidManifest.xml`, `app/src/main/res/xml/network_security_config.xml` | Disables device backups (`allowBackup="false"`), disables cleartext traffic (`usesCleartextTraffic="false"`), restricts CA trust to system certificates, and follows least-privilege permissions (`INTERNET`, `RECORD_AUDIO`, `ACCESS_NETWORK_STATE`). |
| Voice & AI Safety Boundaries | `app/src/main/java/com/example/data/ai/FirebaseAiMentorService.kt`, `VoiceReaderManager.kt` | Enforces ethical cybersecurity teaching strictly within isolated lab boundaries (`10.10.20.50` / `lab-webapp.local`), limits input sizes, filters only verified female voices, and avoids exposing user file URIs in logs. |
| Command & Network Lab Validation | `app/src/main/java/com/example/ui/viewmodel/NetworkLabViewModel.kt`, `YouTubeUrlParser.kt` | Strictly validates hostnames and IPv4 addresses before simulated Cisco CLI / server operations, and restricts YouTube parsing to official `youtube.com` / `youtu.be` video IDs. |

---

## PoC Verification

### 1. External URL Validation & Private Network Host Blocking
#### Summary
| Field | Value |
|---|---|
| Issue Type | Unvalidated External URL Intent Launch |
| Impact | High |
| Affected Files | `GroundingSourcesRow.kt`, `CodeBotCoachTab.kt`, `LinuxTerminalAndGuideTabs.kt`, `StudyVideosTab.kt`, `FirebaseAiMentorService.kt:485`, `SecurityGuard.kt:65` |
| Test Scenario | Supply `http://example.com/docs`, `javascript:alert(1)`, `file:///etc/passwd`, `intent://scan/#Intent;end`, `https://user:secret@evil.com/login`, and `https://169.254.169.254/latest/meta-data/` |

#### How It Was Fixed
Added `SecurityGuard.isSafeExternalHttpsUrl` and `SecurityGuard.openSafeExternalUrl` so every external navigation attempt strictly checks `https://`, rejects embedded userinfo, rejects private/loopback/link-local hosts, adds `Intent.CATEGORY_BROWSABLE`, and safely handles missing browser exceptions.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Malicious URL arrives at `SecurityGuard.openSafeExternalUrl(context, rawUrl)` or `extractGroundingSources()` | Input enters validation |
| 2 | `SecurityGuard.isSafeExternalHttpsUrl()` (`SecurityGuard.kt:65–79`) checks scheme, `rawUserInfo`, and `isPrivateOrLocalHost(host)` | Scheme/host rejected before creating any `Intent` |
| 3 | `openSafeExternalUrl()` aborts and displays a user-safe toast; `extractGroundingSources()` drops the source | **Handled Safely** (Verified by `SecurityHardeningTest`) |

### 2. Office XML ZIP Bomb, Zip Slip & DOCTYPE Protection
#### Summary
| Field | Value |
|---|---|
| Issue Type | Unbounded Decompression & Archive Path Traversal |
| Impact | High |
| Affected Files | `StudyFileViewModel.kt:389`, `SecurityGuard.kt:186` |
| Test Scenario | Archive containing a traversal entry `../../etc/document.xml` plus an oversized ~2.5 MB `word/document.xml` carrying `<!DOCTYPE foo SYSTEM "http://169.254.169.254/">` |

#### How It Was Fixed
Replaced inline ZIP reading with `SecurityGuard.extractSafeOfficeXmlText`, enforcing `isSafeZipEntryPath`, a 256-entry limit, a 1 MB per-entry decompression cap, a 4 MB total archive cap, and `<!DOCTYPE ...>` removal.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | ZIP bytes pass from `StudyFileViewModel.attachAnyFileUri` to `SecurityGuard.extractSafeOfficeXmlText(zipBytes)` | Archive inspection begins |
| 2 | `SecurityGuard.isSafeZipEntryPath("../../etc/document.xml")` (`SecurityGuard.kt:174`) detects `".."` | Malicious entry skipped cleanly |
| 3 | `word/document.xml` read loop enforces `MAX_SINGLE_ZIP_ENTRY_BYTES` (`1 MB`), `MAX_TOTAL_ZIP_DECOMPRESSED_BYTES` (`4 MB`), and strips `<!DOCTYPE>` (`SecurityGuard.kt:215–230`) | **Handled Safely** (Verified by `SecurityHardeningTest`) |

### 3. Virtual Linux Quote Crash & Unbounded Sudo Recursion DoS
#### Summary
| Field | Value |
|---|---|
| Issue Type | Parser Bounds Crash & Unbounded Recursion |
| Impact | Medium |
| Affected File | `app/src/main/java/com/example/data/sandbox/VirtualLinuxEngine.kt:115, 738` |
| Test Scenario | Execute `echo "` (lone quote token) and `"sudo ".repeat(15) + "whoami"` (15-level nested command) |

#### How It Was Fixed
Updated `unquote()` to require `t.length >= 2` before substring slicing, and added a recursion guard (`depth > 8`) in `executeInternal()`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | `echo "` token arrives at `unquote("\"")` (`VirtualLinuxEngine.kt:738`) | Length check `t.length >= 2` prevents negative range slice |
| 2 | `"sudo ".repeat(15) + "whoami"` increments `depth` through `executeInternal(cmd, depth + 1)` | Stops cleanly at `depth > 8` (`VirtualLinuxEngine.kt:116`) |
| 3 | Returns structured `ExecOutput` without throwing `StringIndexOutOfBoundsException` or `StackOverflowError` | **Handled Safely** (Verified by `SecurityHardeningTest`) |

### 4. Bidi Override Character Injection & Internal Error Scrubbing
#### Summary
| Field | Value |
|---|---|
| Issue Type | Text Direction Spoofing & Internal Exception Exposure |
| Impact | Medium |
| Affected Files | `SecurityGuard.kt:41, 254`, `FirebaseAiMentorService.kt:716`, `CertificateScreen.kt:265` |
| Test Scenario | Submit `"Hello\u0000\u0007\u202E\u2066World\u202C\u2069\nLine2"` to `sanitizeChatInput`, and pass `"java.lang.NullPointerException at com.example.InternalClass"` to `safeUserFacingError` |

#### How It Was Fixed
Unified input sanitization and error formatting in `SecurityGuard` to strip control and Unicode Bidi characters (`U+202A–U+202E`, `U+2066–U+2069`) and replace raw Java/Android internal exception strings with clean Arabic fallback messages.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Control and Bidi characters arrive at `FirebaseAiMentorService.sanitizeChatInput` | Routed to `SecurityGuard.sanitizeMultilineText` |
| 2 | `BIDI_AND_CONTROL_REGEX` strips `\u0000`, `\u0007`, `\u202E`, `\u2066`, `\u202C`, `\u2069` | Text normalized cleanly |
| 3 | Raw Java trace enters `SecurityGuard.safeUserFacingError` (`SecurityGuard.kt:254`) and matches `"java."` | **Handled Safely** (Verified by `SecurityHardeningTest`) |

#### Conclusion
**Fix Verified** — Full Android debug compilation succeeded (`compile_applet`), and all 46 JUnit tests across `SecurityHardeningTest`, `VoiceReaderTest`, `NetworkLabTest`, `AswanPrayerTimesTest`, `StudyFileTest`, `CurriculumIntegrityTest`, `FeaturesVerificationTest`, and `ExampleUnitTest` executed via `gradle :app:testDebugUnitTest` and passed.

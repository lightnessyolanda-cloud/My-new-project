# Security Summary

**Reviewed Files**: 23
**Issues Resolved**: 2

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Cloud Backup of Private Local Data | `app/src/main/res/xml/backup_rules.xml`, `app/src/main/res/xml/data_extraction_rules.xml` | 1 | Default empty backup rules allowed Android Auto Backup to include local SQLite notes and personal budget transactions in cloud backups. | Medium | Fixed | Explicitly excluded `everyday_hub.db` (plus WAL/SHM files) and `everyday_hub_prefs.preferences_pb` from cloud backup while preserving local device-to-device transfer rules. |
| Cleartext Network Policy | `app/src/main/AndroidManifest.xml` | 17 | `android:usesCleartextTraffic` was not explicitly set to `false` on the `<application>` tag. | Low | Fixed | Explicitly set `android:usesCleartextTraffic="false"` so all network traffic (such as Frankfurter currency API calls) strictly uses HTTPS. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| API Keys & Credentials | `/.env.example`, `app/src/main/java/com/example/data/ai/AiRepository.kt`, `app/src/main/java/com/example/data/remote/CurrencyApiService.kt` | Zero hardcoded API keys or client secrets; currency rates use the public no-key Frankfurter HTTPS endpoint, and AI features use an offline sample repository without embedded keys. |
| Database Queries | `app/src/main/java/com/example/data/local/Daos.kt` | All SQLite operations use compile-time checked Room `@Query` annotations with bound parameters (`:id`, `:base`, `:deckId`), eliminating raw SQL concatenation. |
| Broadcasts & Notifications | `app/src/main/AndroidManifest.xml`, `app/src/main/java/com/example/notifications/ReminderScheduler.kt` | `ReminderReceiver` is marked `android:exported="false"`, and `PendingIntent` instances use `FLAG_IMMUTABLE` so external apps cannot spoof or mutate reminder broadcasts. |
| Network Logging | `app/src/main/java/com/example/data/remote/CurrencyApiService.kt` | `OkHttpClient` is configured without body/header logging interceptors, preventing accidental logcat leakage. |
| Permissions | `app/src/main/AndroidManifest.xml` | Follows least-privilege permissions (`INTERNET`, `ACCESS_NETWORK_STATE`, and runtime-requested `POST_NOTIFICATIONS` only when reminders are enabled). |

## PoC Verification

### Cloud Backup Exclusion for Private Notes & Budget Database

#### Summary
| Field | Value |
|---|---|
| Issue Type | Unintended Cloud Backup of Local Financial & Personal Data |
| Impact | Medium |
| Affected File | `app/src/main/res/xml/backup_rules.xml:1`, `app/src/main/res/xml/data_extraction_rules.xml:1` |
| Test Scenario | Android Auto Backup service inspects `backup_rules.xml` / `data_extraction_rules.xml` during scheduled cloud backup of app databases and DataStore files. |

#### How It Was Fixed
Added explicit `<exclude domain="database" path="everyday_hub.db" />` (and WAL/SHM journal files) plus `<exclude domain="file" path="datastore/everyday_hub_prefs.preferences_pb" />` inside both `<full-backup-content>` and `<cloud-backup>`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | `AndroidManifest.xml` directs BackupManager to `@xml/backup_rules` (API < 31) and `@xml/data_extraction_rules` (API 31+). | Rules loaded by OS |
| 2 | BackupManager evaluates `everyday_hub.db` and `everyday_hub_prefs.preferences_pb` against `<cloud-backup>` / `<full-backup-content>`. | Matches `<exclude>` entries |
| 3 | Final result | **Handled Safely** (excluded from cloud backup) |

#### Conclusion
**Fix Verified** - Private notes, reminders, and budget records remain confined to the user's device during automatic cloud backup runs.

### Cleartext Traffic Restriction

#### Summary
| Field | Value |
|---|---|
| Issue Type | Missing Explicit Cleartext Traffic Prohibition |
| Impact | Low |
| Affected File | `app/src/main/AndroidManifest.xml:17` |
| Test Scenario | Any component or library attempting an unencrypted `http://` request on Android. |

#### How It Was Fixed
Added `android:usesCleartextTraffic="false"` to the `<application>` element in `AndroidManifest.xml`, reinforcing the `https://api.frankfurter.app/` endpoint in `CurrencyApiService.kt`.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Outbound HTTP client opens a connection inside the app process. | OS checks application network security policy |
| 2 | `AndroidManifest.xml:17` enforces `usesCleartextTraffic="false"`. | Non-HTTPS connections blocked by Android network stack |
| 3 | Final result | **Handled Safely** (HTTPS enforced) |

#### Conclusion
**Fix Verified** - Unencrypted HTTP requests are blocked across all Android API levels supported by the app.

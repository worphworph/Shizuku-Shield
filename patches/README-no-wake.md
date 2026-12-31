# Upstream candidate: optional client wake restriction

Base: official v13.6.0, commit 2650830c5b099ae0dd34fedf614d4f592ca05d65.
Not an APK, not a replacement for the installed app. No changes to the API
submodule, permission declarations, identifiers, launcher, client apps, starter,
signing, or build workflow. Intended for upstream review and signed distribution
by upstream only.

Settings → Startup → Don't wake closed apps. Enabled and persisted on the server
only; unavailable when the server is stopped or does not implement the new IPC.
Default false for new and existing configuration. OFF does not query processes.
The manager retains original delivery (including its startup recovery path).
Client deliveries use an exact provider-host process/UID/package snapshot, not
just package UID. This handles shared UID and named provider processes. If a
snapshot cannot be obtained, ON skips delivery; no retry/polling/waking fallback.
No changes to normal authorization, attachApplication, IPC or running services.
No explicit force-stop recovery for client delivery when ON.

**Limitations:** Android provides no atomic existing-only provider acquisition
through the original getContentProviderExternal API; process death after observation,
even after a second check, can still start a provider. An in-flight old-mode delivery
cannot be cancelled by the switch. The manager is deliberately exempt; operations
initiated by clients (including explicit shell/user-service requests) retain their
existing semantics. A separate-process provider not already running is skipped; a
client that needs that provider must start it itself. The existing observers are
unchanged, so fresh delivery depends on Android emitting process events; no new
guarantee of immediate delivery is made. Reflection of the ordinary read-only
getRunningAppProcesses method is needed because the pinned hidden-api stub lacks
the signature; denied/incomplete results conservatively skip delivery.
No device test or Android release build was performed.

Regression commands (standalone Java policy compilation, not Android build):
  python3 tests/check_wake_integration.py
  mkdir -p /tmp/shizuku-policy-test
  javac -d /tmp/shizuku-policy-test server/src/main/java/rikka/shizuku/server/ClientWakePolicy.java tests/ClientWakePolicyTest.java
  java -cp /tmp/shizuku-policy-test rikka.shizuku.server.ClientWakePolicyTest

Future authorized instrumented tests on Android 11:
- Manager-only GET and SET succeed, unauthorized clients fail with SecurityException.
- Old config without field loads OFF; ON restart persistence; false-to-true and
  true-to-false transitions, server unavailable disables switch.
- Startup with several stopped clients, active client and shared-UID/split-process
  fixtures; confirm no provider acquisition or temporary power exemption for stopped
  clients, active normal client still obtains binder, manager remains reachable.
- Start clients normally using their own activities, verify original permissions
  and binder operations; force stop then verify no client restart from Shizuku.
- Simulate dead provider after snapshot; skip force-stop retry in ON, original
  path in OFF; observe/document unavoidable Android process-death race.
- Compare OFF with unmodified upstream, including launcher and ongoing operations.

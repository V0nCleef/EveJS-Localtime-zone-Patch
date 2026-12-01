# EveJS 261130.2 stock Native candidate

This is a held Localtime 0.1.6 candidate, not a published release or a completed
actual-client qualification. It targets the unchanged EVE 24.02 client build
3724492. All previously declared EveJS versions and exact source hashes remain.

Stock 261130.2 removes synchronous account-flush bookkeeping from the handshake.
The signed-function builder, authentication wire format, Placebo representation,
packet sender, codec and framing contracts retain their reviewed shape. The
new LF-normalized handshake SHA-256 is:
`c9c35b26438d26e455f10898bad5c67907510543908a760c1e781ae89894036a`.

Unmodified 0.1.5 refuses this changed source and attaches no hooks. This candidate
adds only the exact reviewed stock hash to the allowlist. It does not weaken
the source guard or change packet delivery. Upstream's expanded staff-health
client source stays intact inside the native login expression.

Focused stock checks cover real codec/framing, authentication/SSO, failed-login
controls, encrypted delivery, native health-payload preservation, loader
attachment and drift refusal. Exact client login/clock bytecode runs in copied
build-3724492 interpreters with transport and UI doubles, including independent
interpreter contexts, timezone/DST cases and repeated reconnect cleanup.

The newly coordinated GridCheck build and its instrumented-source admission
are pending. No new GridCheck hash is admitted by this stock-only checkpoint.
The next visual pass requires the explicitly allocated copied server/client
fixture and desktop slot. No real game client has been launched for these
checks, and no played installation, shared assets or services are changed.

Linux/Proton runtime qualification remains unclaimed. Docker is outside this
package's existing Native backend declaration. Private references and test
fixtures are excluded from the package.

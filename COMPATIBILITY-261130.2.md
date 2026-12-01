# EveJS 261130.2 Native candidate

This is a held Localtime 0.1.6 candidate, not a published release or a completed
actual-client qualification. It targets the unchanged EVE 24.02 client build
3724492. All previously declared EveJS versions and exact source hashes remain.

Stock 261130.2 removes synchronous account-flush bookkeeping from the handshake.
The signed-function builder, authentication wire format, Placebo representation,
packet sender, codec and framing contracts retain their reviewed shape. The
new LF-normalized handshake SHA-256 is:
`c9c35b26438d26e455f10898bad5c67907510543908a760c1e781ae89894036a`.

Unmodified 0.1.5 refuses this changed source and attaches no hooks. This candidate
adds the exact reviewed stock and pinned GridCheck hashes to the allowlist. It does not weaken
the source guard or change packet delivery. Upstream's expanded staff-health
client source stays intact inside the native login expression.

Focused stock checks cover real codec/framing, authentication/SSO, failed-login
controls, encrypted delivery, native health-payload preservation, loader
attachment and drift refusal. Exact client login/clock bytecode runs in copied
build-3724492 interpreters with transport and UI doubles, including independent
interpreter contexts, timezone/DST cases and repeated reconnect cleanup.

GridCheck revision `5f14f80b04416d47d8194ba80dde91b101938f69` adds only the
two reviewed optional client-agent v1 hooks. Their application reverses exactly.
The resulting LF-normalized handshake SHA-256 is:
`f23c18b67ba382d4beb31a8cb88b4e73f1c94d33634895b40bcf966d8a9e9daa`.
Other instrumentation stays unreviewed and rejected.

An isolated Windows Node 26.13.1 server with a fresh synthetic database passes
GridCheck login/undock (3/3 expectations). Five actual localhost TCP/Placebo
logins receive the exact candidate companion bytes and retain native SSO;
three reconnects on one synthetic connection leave a second connection open.
That transport probe inspects the delivered Python payload without executing
it. The private server shuts down cleanly and releases its assigned ports.

Rendered clock/hovered tooltip, normal Calendar interaction and real copied
profile isolation still require an explicitly coordinated desktop/client slot.
No real game client has been launched for these checks, and no played
installation, shared assets or shared services are changed.

Linux/Proton runtime qualification remains unclaimed. Docker is outside this
package's existing Native backend declaration. Private references and test
fixtures are excluded from the package.

# Classic EveJS 261223.2 Native

Localtime 0.1.7 adds an advisory EveJS version declaration.
It targets the unchanged EVE 24.02 Windows client build 3724492. All eight
previous declarations and all exact-source admissions are retained.

Stock 261223.2's handshake is byte-identical after LF normalization to reviewed
stock 261130.2. Its SHA-256 is:
`c9c35b26438d26e455f10898bad5c67907510543908a760c1e781ae89894036a`.
Released Localtime 0.1.6 already admits this source and delivers its clock.
No new handshake hash, hook or clock behavior is introduced by this candidate.

The upstream marshal encoder now supports Python integers beyond int64. Native
codec checks cover original-field preservation through the Localtime wrapper.
Framing, protocol metadata, native SSO and the upstream staff-health payload
retain their reviewed contracts. The release notes require rebuilding game
data for the engine update; this mod does not perform that migration.

Focused proof passes 63 candidate fixture checks: current and older native
login paths, large-integer packet preservation, exact copied client bytecode,
clock/timezone/DST/disconnect controls, server-zone independence and archive
guards. Released 0.1.6 independently passes ten native checks on 261223.2.
Copied client bytecode uses UI/service doubles and loads no game executable.

The existing optional GridCheck client-agent v1 source admission is retained.
Pure offline patch planning can verify its unchanged hash; that is not a new
GridCheck runtime qualification. No live GridCheck, shared ports, engines,
game worlds, visible clients or launcher files are used or changed.

Changes are the version declaration, diagnostic version labels and
public documentation. Client clock/DST and disconnect behavior remain intact.
Native is the only declared backend. No new Linux/Proton, Docker, real-profile,
rendered UI or distinct-host timezone runtime claim is made. Classic 261223.1
is not separately qualified by the 261223.2 archive.

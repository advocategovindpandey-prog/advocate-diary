ADVOCATE DIARY — SYNC / NEVER-ZERO UPDATE

Files:
1. master.html       — Master app
2. admin.html / index.html — Admin app (अपने GitHub में जो नाम पहले से है वही रखें)
3. user.html         — User app
4. firestore.rules   — Firestore Security Rules

Changes:
- A temporarily missing/partial Firestore snapshot no longer removes a group member's previously received cases from the app's source list/cache.
- Cached team documents are merged even when some other owner's documents arrive in the same snapshot.
- A selected-group filter with an empty selection object no longer hides all shared cases.
- Only explicit del:true tombstones remove a previously displayed shared case.
- Master conflict inbox subscribes to Master group plus every Admin group listed in the Master account list.
- Resolving a conflict uses a Firestore transaction and checks the server version before applying the chosen copy.
- Permission-denied errors are no longer incorrectly reported as version conflicts; queued offline changes are retained for retry.
- Firestore read/update permission for a shared case depends on group membership and the case's sh flag, not on the reader's own shareOn flag.
- Master may create/read/resolve conflicts in any Admin group.

Important behavior:
- Ordinary group edits are saved directly, without owner approval.
- A real concurrent version collision is stored in the conflict inbox. Master can choose the incoming copy or keep the server copy. Choosing the incoming copy publishes it as a new version to the group.
- A stale offline change is not silently allowed to overwrite a newer server version.

Deployment:
1. Download and keep a backup of the currently deployed three HTML files and Firestore Rules.
2. Replace the hosted files with master.html, the Admin file (admin.html or index.html—whichever your existing GitHub page uses), and user.html. Keep the existing filenames/URLs.
3. Firebase Console > Firestore Database > Rules: replace the full rules text with firestore.rules and Publish.
4. Do not delete existing Firestore documents.
5. Test first with one Master, one Admin, and two Users in that Admin group:
   - create a case from Master and verify both Users can see it;
   - edit that case from User A and verify User B/Admin/Master receive the update;
   - edit offline, reconnect, and verify it syncs;
   - create a simultaneous edit conflict and verify Master can resolve it.

Validation:
- Inline JavaScript syntax check passed for all three HTML files.
- Firestore rules were reviewed statically, but were not published or tested against the live Firebase project / Rules Emulator in this environment.
- Back up data before publishing and perform the test sequence above before full rollout.

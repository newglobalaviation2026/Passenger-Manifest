# Global Aviation Passenger Manifest V1.2
Firebase web app (project e-project-aviation), no local manifest storage.
## Activation (shared project; do not overwrite existing rules)
1. In Firebase Authentication ensure Email/Password is enabled. Create the dedicated admin account with email manifest-admin@globalaviation.invalid and a privately chosen password. The login alias admin maps to this email. Existing GA users may sign in with their own email.
2. In Firestore create pm_access/{Authentication UID} with string field role = admin (or crew for authorized staff). Never enable client writes to this collection.
3. Review and merge firestore-manifest.rules.txt inside the existing /databases/{database}/documents match. Do not replace existing rules or permit broad overlapping wildcard matches. These prototype rules have not been compiled or emulator-tested. Verify the complete merged rules and test admin, crew, unauthenticated and revoked accounts before use.
4. Admin can manage pilots, aircraft and all manifests. Crew can read pilot/aircraft master data and manage only their own manifest records. Signature images are accessible to authorized users and are embedded in generated manifests; they are not cryptographic signatures or proof of approval. Only upload signatures with consent. Max signature file 180 KB, max 30 passengers per manifest. No anonymous access.
5. Publish index.html via GitHub Pages after backend activation. Test with fictitious data first. Use real names and signatures only after security review. Existing local V1.1 data is not automatically migrated.
## Testing
JavaScript module syntax checked. Live Firebase database, existing rules, auth configuration, and Firestore edition were not accessible from the coding environment. These must be verified before use.

# Security Specification — BK FRIENDLY

## 1. Data Invariants
1. Students can only create a `users/{userId}` document for their own `uid` with `role == "student"` and cannot escalate `role` to `"counselor"`.
2. Students can only create, read, and list `consultations` where `studentUid == request.auth.uid`, and must start with `status == "Menunggu"` and empty `counselorNotes`.
3. Only verified authorized Guru BK accounts (`isAdmin()`) can read all `consultations`, update `status` / `counselorNotes`, delete `consultations`, list `users`, or create/update/delete `materials`.
4. `reflection_entries` are strictly private to the owning student (`studentUid == request.auth.uid`); neither other students nor visitors can read or list them.
5. `materials` contain zero PII and are readable publicly while writable strictly by `isAdmin()`.
6. All document IDs match `^[a-zA-Z0-9_\-]+$` (<= 128 chars), all strings enforce explicit length bounds, and all `createdAt` / `updatedAt` timestamps must match `request.time`.

## 2. Adversarial Test Payloads ("Dirty Dozen")
1. Student tries to create `users/{uid}` with `role: "counselor"` -> DENIED.
2. Student tries to update own `users/{uid}` changing `role` from `"student"` to `"counselor"` -> DENIED.
3. Student tries to read or list another student's `users/{otherUid}` -> DENIED.
4. Unauthenticated user tries to read or list `consultations` -> DENIED.
5. Student A tries to read `consultations/{docOwnedByB}` -> DENIED.
6. Student tries to create a consultation with `studentUid` set to another UID -> DENIED.
7. Student tries to create a consultation directly with `status: "Selesai"` or pre-filled `counselorNotes` -> DENIED.
8. Student tries to update `status` or `counselorNotes` on their own consultation -> DENIED.
9. Student tries to inject a shadow field (`isVerified: true`) into `consultations` or `users` -> DENIED.
10. Unverified email account matching admin email tries to access `isAdmin()` routes -> DENIED.
11. Student tries to create, update, or delete `materials` -> DENIED.
12. Student A tries to read, list, or delete Student B's `reflection_entries` -> DENIED.

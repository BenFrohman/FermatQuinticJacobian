# Official CI kernel certificate: run 47090248630 on commit ca7f1e7f

`kernel-certificate-run47090248630.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15709244100) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/FermatQuinticJacobian/actions/runs/47090248630 (conclusion: success)
- Commit: ca7f1e7f2fb3271d9357a1dcb4186a1a9c08a415 (main, "Merge pull request #7 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 04:51 CT (10:51 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: e3ff8062888c501bf34cdc6564a00a1a27d4791b99d9e52d5612d2f23f3e51a2

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at ca7f1e7f are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.22.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 3 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43954457900) are unchanged and kept as history.

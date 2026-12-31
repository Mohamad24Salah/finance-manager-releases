# محافظتي — ملفات التحديث

المستودع ده مش مستودع كود. فيه حاجتين بس:

- `manifest.json` — ملف صغير بيقول للبرنامج إيه أحدث نسخة، ورابط الباكدج، وبصمته (SHA-256).
- `Mahfazati-installer-<version>.zip` — نفس الباكدج اللي بيتنزّل ويتثبت.

الاتنين بيترفعوا لوحدهم من بناء الـCI على مستودع الكود. البرنامج بيقرا الملف ده
ويتحقق من البصمة قبل ما يفك الباكدج، ومايحمّلش من أي مكان تاني.

This repository holds the published program package and its version manifest, written by
the CI build of the private source repository. It carries no source code.

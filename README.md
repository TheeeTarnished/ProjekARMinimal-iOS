# ProjekARMinimal – iOS build

Projek AR minimal Unity 6 (AR Foundation + ARKit): AR Session, XR Origin, AR Plane Manager, AR Point Cloud Manager.

Build iOS dibuat di Windows (Unity → projek Xcode), lalu dikompilasi di Mac cloud GitHub Actions:

1. Projek Xcode diunggah sebagai asset `Build_iOS.tar.gz` di release `source`.
2. Workflow **Build unsigned IPA** (`.github/workflows/build-ipa.yml`) mengompilasinya tanpa tanda tangan.
3. Hasilnya, `ProjekARMinimal.ipa`, ada di release `ipa`.
4. `.ipa` ditandatangani dan dipasang ke iPhone dari Windows dengan Sideloadly (Apple ID gratis, berlaku 7 hari).

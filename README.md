# ePahichan Sign for C++ and Qt

Sign a PDF from a C++ or Qt app with the certificate on the person's phone. The download under Releases holds the headers and the library for 64-bit Linux (glibc 2.31 or later) and 64-bit Windows.

```cpp
#include "EpahichanSigner.h"

auto* signer = new EpahichanSigner("My app", linkFilePath);
QObject::connect(signer, &EpahichanSigner::route, this, showQrCode);
QObject::connect(signer, &EpahichanSigner::finished, this, saveSignedPdf);
signer->sign(pdf);
```

Plain C++ uses `epahichan_sign.hpp`.

Documentation: https://developers.epahichan.com

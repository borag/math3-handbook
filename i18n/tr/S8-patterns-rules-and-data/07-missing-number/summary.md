---
title: Özet
source: content/S8-patterns-rules-and-data/07-missing-number/summary.md
source_hash: "5c25fcbd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Kim'in terazisi, bir kefede bir torba ve 7 küp, öbür kefede 15 küp ile $\square + 7 = 15$ denklemini verdi. Torbada 8 küp vardı.
- Denklem, iki tarafın aynı sayı olduğunu söyler. Kutu bilinmeyendir ve bir harf de olabilir.
- Tek adımda, diğer tarafa ters adımı uygulayın (@prop:mbx-one-step). Sonra sayıyı kutunun yerine koyarak kontrol edin.
- Eşittir işareti “ile aynı sayıdır” demektir, “cevap şudur” demek değildir.
- Dengede duran bir terazi, iki tarafa da aynı şeyi yaptığınızda dengede kalır (@prop:mbx-level). Bu, bilinmeyen iki tarafta da olduğunda da işe yarar.
- İki adımda önce dıştaki adımı geri alın: en son yapılan adım, ilk geri alınan adımdır.
- $a \times \square + b = c$ denkleminde kutuya yalnızca tek bir sayı uyar (@prop:mbx-one-answer).
- Geri alamadığınızda tahmin edin, kontrol edin ve tahmini düzeltin. Çok küçük çıkan bir sonuç, daha büyük bir tahmin ister.
- Bir hikâye için bilinmeyeni seçin, bir şerit çizin, denklemi yazın, çözün ve cevabı hikâyede kontrol edin.

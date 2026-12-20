---
title: Sonraki adım
source: content/F4-formal-mathematics/99-back/04-f4-where-next.md
source_hash: "28602f36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık matematiği Lean'de çekirdeğin kontrol edeceği biçimde ifade edebilir, Mathlib'in neleri zaten bildiğini bulabilir, aradaki adımları ispatlayabilir ve büyük bir kütüphaneyi ve araçlarını okuyabilirsiniz. A1'in bir bölümünü tanımlardan rank-sıfırlık teoremine kadar biçimselleştirdiniz. Bu beceriler üç yol açar.

## F7 Tip Teorisi

Bu kitap Lean'in kurallarını bir kullanıcının karşılaştığı biçimde kullandı. F7 bu kuralları biçimsel sistemler olarak ifade eder: lambda hesabı, Curry-Howard karşılığı, System F ve evrenleriyle birlikte tümevarımsal yapılar hesabı. Bu kitabın güvenilerek kabul ettiği, normalleşme gibi olguları bu sistemler için ispatlar ve Bölüm 3'teki çekirdeğin metateorisini inceler. F7 için F2 Mantık da gerekir.

## F24 Büyük Ölçekli Biçimselleştirme

Bölüm 10 son yirmi yılın büyük projelerini, Bölüm 11 bu el kitabının kütüphanesini anlattı. F24 ikisini de sürdürür. Milyonlarca satırlık bir kütüphaneye uyum sağlayan tanımların nasıl tasarlanacağını ve blueprint ile nasıl plan yapılacağını öğretir. Ayrıca Liquid Tensor Experiment'in, PFR projesinin ve FLT projesinin neler öğrettiğini anlatır.

## Her cildin Lean'i

Bu el kitabının sonraki her cildinde Lean bağları vardır: metindeki bir önerme, math3-lean içindeki bir bildirime bağlanır. Çalıştığınız ciltlerin Lean kodunu okuyun ve `lean=true` olan alıştırmaları, Kısım 11.5'teki gibi, math3-lean'in bir kopyasında yapın. A3 Gruplar ve A4 Halkalar, Bölüm 4'teki cebirsel hiyerarşiyi kullanır. A2 İleri Doğrusal Cebir, Bölüm 9'u, onun ikinci ispatındaki bölüm uzayıyla sürdürür.

## Daha sonra

Bildiğiniz bir cildin bir bölümünü alın ve Bölüm 9'daki gibi biçimselleştirin. Önermeleri planlayın, `sorry` ile ifade edin, her önermeyi kitapla karşılaştırın, sonra ispatlayın. Gereken bir olgu Mathlib'de yoksa onu en genel biçimiyle ispatlayın ve Kısım 10.6'daki gibi küçük bir pull request ile Mathlib'e getirin. Lean'in Zulip sohbeti soru sormak ve yardıma ihtiyacı olan bir proje bulmak için doğru yerdir.

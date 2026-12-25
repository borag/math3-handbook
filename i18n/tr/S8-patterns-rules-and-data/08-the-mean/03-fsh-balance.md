---
title: Ortalamanın üstünde ve altında
source: content/S8-patterns-rules-and-data/08-the-mean/03-fsh-balance.md
source_hash: "c0a16851"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:fsh-gaps içindeki 7, 3, 6 ve 4 kulelerine ve ortalama 5'e bir kez daha bakın. Kim'in kulesi ortalamanın 2 üstünde, Mai'nin kulesi 1 üstünde. Birlikte ortalamanın 3 küp üstündedirler. Eren'in kulesi ortalamanın 2 altında, Sam'in kulesi 1 altında. Birlikte 3 küp altındadırlar. Ortalamanın üstündeki miktar, altındaki miktarla aynıdır.

::: figure fig:fsh-gaps {fig=s8-fsh-gaps width=0.66}
7, 3, 6 ve 4 kuleleri ve ortalamaları 5. Çizginin üstünde: $2 + 1 = 3$ küp. Çizginin altında, kesikli çizgiyle: $2 + 1 = 3$ boş yer.
:::

::: proposition prop:fsh-balance (Üstteki alttakine eşittir)
Herhangi bir sayı listesinde, sayıların ortalamanın üstünde kaldığı miktarların toplamı, sayıların ortalamanın altında kaldığı miktarların toplamına eşittir.
:::

::: proof (Neden işe yarar)
Kuleleri eşitlediğinizde çizginin üstündeki küpler yer değiştiren küplerdir, çizginin altındaki boş yerler de onların gideceği yerlerdir. Yer değiştiren her küp bir boş yeri doldurur. Sonunda çizginin üstünde küp, altında boş yer kalmaz. Demek ki çizginin üstünde kaç küp varsa, altında o kadar boş yer vardır.
:::

Ortalamanın bir denge noktası olmasının nedeni budur. @fig:fsh-seesaw içindeki gibi bir cetvelin 3, 4, 6 ve 7 noktalarına birer ağırlık koyun. Cetvel, ortalama olan 5 noktasındaki bir kamanın üzerinde dengede durur. 6 ve 7'deki ağırlıklar 5'in sırasıyla 1 ve 2 birim sağındadır, 4 ve 3'teki ağırlıklar ise 1 ve 2 birim solundadır.

::: figure fig:fsh-seesaw {fig=s8-fsh-seesaw width=1}
Bir cetvelin 3, 4, 6 ve 7 noktalarında ağırlıklar duruyor. Cetvel, ortalamaları olan 5 noktasındaki bir kamanın üzerinde dengede durur.
:::

Bu kural, ortalamanın hiçbir zaman en büyük sayıdan büyük, en küçük sayıdan küçük olmadığını da söyler. Bütün sayılar ortalamanın altında olsaydı, onları dengelemek için üstünde hiçbir şey olmazdı.

::: example ex:fsh-estimate (Önce ortalamayı tahmin edin)
48, 52, 47 ve 53 sayılarının hepsi 50'ye yakındır. 50'yi kuralla kontrol edin: 48, 2 eksik; 52, 2 fazla; 47, 3 eksik; 53, 3 fazladır. Üstteki ve alttaki miktarların ikisi de 5'tir, bu yüzden ortalama 50'dir. Kontrol edin: $48 + 52 + 47 + 53 = 200$ ve $200 \div 4 = 50$.
:::

::: pitfall pit:fsh-middle (Ortalama, en küçük ile en büyüğün ortası değildir)
Eren, 1, 2, 3 ve 10 için ortalamanın 1 ile 10'un tam ortasında olduğunu, yani 5.5 olduğunu söylüyor. Ama toplam 16'dır ve $16 \div 4 = 4$. Yalnızca en küçük ve en büyük sayı değil, bütün sayılar hesaba katılır.
:::

::: check chk:fsh-balance
1. 4, 9, 5 ve 6 sayılarının ortalaması 6'dır. “Üstteki alttakine eşittir” kuralını kontrol edin.
2. Bir cetvelin 2, 5 ve 8 noktalarında ağırlıklar duruyor. Cetvel nerede dengede durur?
3. 3, 5 ve 6 sayılarının ortalaması 7 olabilir mi? Toplama yapmadan açıklayın.
:::

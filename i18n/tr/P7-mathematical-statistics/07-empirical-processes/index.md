---
title: "Ampirik süreçler, Glivenko-Cantelli ve Donsker sınıfları"
source: content/P7-mathematical-statistics/07-empirical-processes/index.md
source_hash: "0ada50f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:dnkc-two-samples, büyüklüğü $50$ olan iki örneklemi ve onların [[empirical-distribution-function|ampirik dağılım fonksiyonlarını]] gösteriyor. En büyük uzaklık $14/50$'dir. Aynı dağılımdan alınan iki örneklem birbirinden bu kadar farklı olabilir mi? Bu bölüm en büyük uzaklığın dağılımını bulur. Sonsuz sayıda ortalamanın hatalarını tek bir rastgele fonksiyon, yani [[empirical-process|ampirik süreç]] olarak ele alır.

::: figure fig:dnkc-two-samples {fig=p7-dnkc-two-samples width=0.8}
Her biri $50$ değerlik iki simüle edilmiş örneklem; biri $N(0, 1)$'den (düz çizgi), öteki $N(0.4, 1)$'den (kesikli) alınmıştır. Basamaklar bunların ampirik dağılım fonksiyonlarıdır. Kalın düşey çizgi, en büyük uzaklık olan $14/50 = 0.28$'i işaretler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- parantezlerle ya da örtme sayılarıyla bir düzgün büyük sayılar yasası ispatlamak;
- rastgele fonksiyonların zayıf yakınsamasını ölçütle ispatlamak;
- bir sınıfın Donsker sınıfı olduğunu göstermek;
- iki örneklemin en büyük uzaklığının kesin dağılımını ve limit dağılımını hesaplamak;
- fonksiyonel delta yöntemiyle kantillerin limit dağılımlarını bulmak;
- ölçütünde köşeler ya da sıçramalar olan bir M-kestiricinin limit dağılımını ya da hızını bulmak.

## Ön koşullar

Bölüm 5: @thm:mzes-argmax. P2: @thm:desc-glivenko-cantelli, @thm:desc-dkw, @eq:perm-kolmogorov, @pit:perm-ks-estimated. P3: @thm:indep-kolmogorov-extension, @prop:slaw-iid-truncation, @def:wconv-weak, @thm:wconv-portmanteau, @thm:lind-multivariate. P8: @def:rmn-covering, @prop:rmn-packing, @prop:rmn-volume, @thm:vcu-symmetrization, @prop:vcu-tail, @prop:vcu-linear, @thm:vcu-covering, @eq:chn-exponential, @ex:chn-processes, @thm:chn-continuity. D1: @thm:reflection-principle.

Bölüm 5'teki gibi $G_n f = \sqrt n \, (P_n f - P f)$'dir. $F$ harfi, metnin ona dağılım fonksiyonu dediği yerler dışında, Kısım 7.2-7.4, 7.7 ve 7.8'de bir zarftır. Öteki kısımlarda bir dağılım fonksiyonudur. $K$ Kolmogorov'un dağılım fonksiyonu, $C$ ise bir sabittir.

Programlar `examples/P7/empproc/` klasöründedir.

---
title: Çoklu erişim ve yayın kanalları
source: content/P5-information-theory/12-multiuser-channels/index.md
source_hash: "3a90ea26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kişi sizinle aynı anda konuşuyor. İkisini de anlayabilir misiniz? İki kişi sizi dinliyor, biri yakında, öteki uzakta. Her birine kendine ait bir şey söyleyebilir misiniz? Şimdiye kadar bir kanalın bir göndericisi ve bir alıcısı vardı. Bu bölüm üçüncü bir taraf ekliyor.

En küçük örnekte, @fig:mbch-adder içindeki gibi, toplanan iki bit vardır.

::: figure fig:mbch-adder {fig=p5-mbch-adder width=1.0}
İki gönderici ve bir alıcı. Her gönderici bir bit verir ve alıcı toplamı görür. Hilesiz bitler için 0, 1 ve 2 toplamlarının olasılıkları $\frac14$, $\frac12$ ve $\frac14$'tür. İki bit yalnızca 1 toplamı için bilinmez.
:::

Neyin olanaklı olduğunu artık tek bir sayı betimlemez. Bir gönderici daha hızlı konuşursa öteki yavaşlamak zorunda kalabilir. Cevap, oran çiftlerinden oluşan bir küme, yani düzlemde bir bölgedir. İki gönderici için bu bölgeyi belleksiz her kanal için buluruz. İki alıcı için, biri ötekinin duyduğunun gürültülü bir kopyasını duyuyorsa buluruz.

Araçlar Bölüm 7-10 içindekilerdir: rastgele kodlar, tipik kelimeler ve Fano eşitsizliği. Yeni olanlar, hataların bir yerine üç kez sayılması, bulutlar hâlindeki kod kelimeleri ve gürültülü bitlerin entropisi üzerine bir lemmadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki göndericili bir kanal için üç sınırı hesaplamak ve kanalın beşgenini çizmek;
- iki gönderici için kodlama teoremini ve karşıtı ispatlamak;
- normal gürültülü iki göndericinin bölgesini bulmak ve onları birbiri ardınca çözmek;
- bir yayın kanalının bozunmuş olup olmadığını söylemek;
- bir süperpozisyon kodu kurmak ve iki oranını hesaplamak;
- Bayan Gerber lemmasını ispatlamak ve onu iki ikili simetrik kanal için kullanmak;
- üç taraflı hangi bölgelerin bilinmediğini söylemek.

## Ön koşullar

Bölüm 1: @lem:entr-gibbs, @thm:entr-chain-rule, @thm:entr-conditioning. Bölüm 2: @ex:mutu-two-bits, @eq:mutu-star, @eq:mutu-conditional-forms, @eq:mutu-independent-condition, @thm:mutu-chain-rule, @prop:mutu-continuous, @thm:mutu-data-processing. Bölüm 7: @prop:cpty-examples. Bölüm 8: @thm:cnvs-fano, @thm:cnvs-feedback. Bölüm 9: @def:ccth-jointly-typical, @thm:ccth-joint-aep, @rem:ccth-many. Bölüm 10: @sec:gchn-channel, @lem:gchn-levels, @lem:gchn-output, @thm:gchn-coding, @lem:gchn-product-bound, @eq:gchn-sign-sum, @eq:gchn-normal-divergence, @eq:gchn-epi, @exr:gchn-time-slots. P1: @thm:union-bound, @thm:markov-inequality, @thm:chebyshev-inequality, @thm:clt-mgf. N1: @thm:intermediate-value, @prop:convex-second-derivative, @prop:jensen-finite. N3: @thm:cpt-heine-borel, @thm:mcont-compact-image.

$\log$ fonksiyonunun tabanı 2'dir, $\ln$ ise doğal logaritmadır. $[0, 1]$ içindeki bir $p$ sayısı için ikili entropiyi $h(p)$ ile gösteririz; yoğunluğu olan bir $X$ rastgele değişkeni için $h(X)$ onun diferansiyel entropisidir. İki sayı için, @eq:mutu-star içindeki gibi, $a * b = a (1 - b) + (1 - a) b$'dir. $C(t) = \frac12 \log(1 + t)$ fonksiyonu @sec:mbch-gaussian-mac ve @sec:mbch-open kısımlarında geçer. $P$ ve $N$ harfleri orada güçlerdir. Büyük $U$, bir kod kurmaya yardım eden ve gönderilmeyen bir harftir. Küçük bir $u^n$ ya da $x^n$, $n$ harfli bir kelimedir.

Programlar `examples/P5/networks/` içindedir.

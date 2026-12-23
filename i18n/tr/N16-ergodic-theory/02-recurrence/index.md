---
title: "Poincaré tekrarlaması"
source: content/N16-ergodic-theory/02-recurrence/index.md
source_hash: "c3224a65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$124 \times 124$ piksellik bir resim alın ve $(i, j)$ pikselini, iki sayı da $124$ modülünde alınmak üzere $(2i + j, \, i + j)$'ye taşıyın. İki adım sonra resim şeritlere ayrılmıştır (@fig:prc-opening), beş adım sonra ise gürültüye benzer. Devam edin; $15$ adım sonra resim, piksel piksel, geri gelir. Resim neden geri gelmek zorundadır ve pikseller nokta olduğunda bundan geriye ne kalır?

::: figure fig:prc-opening {fig=n16-prc-opening width=0.95}
$124 \times 124$ piksellik bir resim, kedi dönüşümü altında, $0$, $1$, $2$, $5$, $10$ ve $15$. adımlarda.
:::

Cevap tek bir düşünce gerektirir: uzayın ölçüsü sonludur, dolayısıyla ölçüleri eşit olan yeterince çok küme kesişmek zorundadır. Poincaré bunu 1890'da üç cismin hareketi üzerine çalışmasında kullandı [@poincare1890]. Ölçüsü olmayan kompakt bir uzayda da aynı anda birçok dönüş buluruz ve bunlarla aritmetik diziler üzerine van der Waerden teoremini elde ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümenin hemen hemen her noktasının o kümeye sonsuz kez geri döndüğünü ispatlamak;
- bir kümeye ortalama dönüş zamanını hesaplamak;
- yüksekliği verilen bir Rokhlin kulesi kurmak;
- bir kümenin kendisiyle kesiştiği zamana bir sınır bulmak;
- van der Waerden teoremini, kaydırmanın bir minimal kümesiyle ispatlamak;
- bir dönüşümü korunumlu bir kısma ve kayıplı bir kısma ayırmak;
- bir dönüş zamanının dağılımını ve bir aramayla van der Waerden sayılarını hesaplamak.

## Ön koşullar

Bölüm 1'den sistemlere (@def:mps-system), standart uzaylara (@def:mps-standard), ergodik sistemlere (@def:mps-ergodic, @thm:mps-ergodic-forms) ve @thm:mps-rotation, @prop:mps-doubling ve @prop:mps-bernoulli-ergodic örneklerine ihtiyacınız var. N6'dan ölçülerin sürekliliğine (@thm:salg-continuity) ve monoton yakınsaklığa (@thm:mct-monotone) ihtiyacınız var. Kısım 2.6, N10'un minimal kümelerini (@def:erg-minimal-set) ve kaydırmasını (@def:symb-shift) kullanır.

Küme, ölçülebilir küme demektir ve $T^{-n}A$, $T^n x \in A$ olan $x$'lerin kümesidir. Bir dönüşüme tersinir demeden önce sıfır ölçülü bir küme dışarıda bırakılabilir.

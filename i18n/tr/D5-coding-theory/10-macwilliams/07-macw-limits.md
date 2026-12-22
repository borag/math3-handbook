---
title: "Ağırlıkların ötesinde"
source: content/D5-coding-theory/10-macwilliams/07-macw-limits.md
source_hash: "35d20bf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam bir ağırlık sayacının $\mathbb{F}_q$'nun her harfi için bir değişkeni vardır; ortak bir ağırlık sayacı ise iki koddan alınan kelime ikililerini sayar. İkisinin de, aynı ispatla, @eq:macw-identity gibi özdeşlikleri vardır [@macwilliams1977]. P. Delsarte, $0, 1, \dots, n$ uzaklığındaki kelime ikililerini, $K_k(i)$'lerin yerinde başka sayılar bulunan genel bir ilişki şemaları teorisine yerleştirdi [@delsarte1973].

Lean'de Mathlib'de toplamsal karakterler `AddChar` olarak vardır ve @prop:macw-character-sum önermesinin ifadesi `AddChar.sum_eq_zero_iff_ne_zero`'dur. $\mathbb{Z}/n$ için `ZMod.stdAddChar` vardır. İki toplamın sırasını değiştirmek `Finset.sum_comm`'dur. Aralık 2026'da orada ağırlık sayaçları ve Krawtchouk polinomları bulamadık.

Bu bölüm Gleason teoremini ve asimptotik sınırları ispatlamadı. Halkalar üzerindeki kodları ve yarı tanımlı programlardan gelen sınırları da ele almadı.

## Rastgele değişken olarak ağırlıklar {#sec:macw-link-p1 link=P1}

Bir kod kelimesini eşit olasılıklarla seçin. Ağırlığı bir rastgele değişkendir ve $r$ mertebeli [[moment|momenti]] $\sum_i i^r A_i / |C|$'dir. Dual kodun, ağırlığı en çok $r$ olan sıfırdan farklı kelimesi yoksa, @prop:macw-pless gereğince ilk $r$ moment, parametreleri $n$ ve $1 - 1/q$ olan bir [[binomial-distribution|binom dağılımınınkilerdir]].

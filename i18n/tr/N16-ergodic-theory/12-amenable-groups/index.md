---
title: "Amenabl grupların etkileri ve Følner dizileri"
source: content/N16-ergodic-theory/12-amenable-groups/index.md
source_hash: "f8291538"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir dönüşümün bir öncesi ve bir sonrası vardır. Birbiriyle değişmeli iki dönüşüm bir zamanlar ızgarası verir; daha büyük bir grup ise hiçbir doğal sırası olmayan bir zamanlar kümesi verir. Yine de zaman üzerinden ortalama alabilir miyiz? Grubun sınırı küçük olan sonlu kümeleri varsa alabiliriz. @fig:flr-opening içinde bu özellik yalnızca karelerde vardır. Hangi grupların böyle kümeleri vardır ve onların etkileri için hangi teoremler doğrudur?

::: figure fig:flr-opening {fig=n16-flr-opening width=0.95 panels=2}
Bir adım attığımızda dışarı çıkan noktalar. Solda: ızgarada, kenarı $8$ olan ve $1$ sağa kaydırılan bir kare. Burada $64$ noktanın $8$'i dışarı çıkar. Sağda: serbest grupta en çok $3$ harfli kelimeler, $a$ harfiyle çarpılmış. Burada $53$ noktanın $27$'si dışarı çıkar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Følner dizileri bulmak ve amenabl grubun üç tanımının aynı şeyi söylediğini ispatlamak;
- birçok grup için amenabl olup olmadıklarına karar vermek;
- amenabl grupların etkileri için değişmez ölçüler bulmak ve ortalama ergodik teoremi ispatlamak;
- $\mathbb{Z}^d$'nin küpleri için noktasal teoremi ispatlamak ve onun geçersiz olduğu bir aralık dizisi göstermek;
- Ledrappier'nin etkisiyle ve bir grubun yuvarlarıyla hesap yapmak.

## Ön koşullar

Bölüm 1, 3 ve 5'e, her şeyden önce ortalama ergodik teoreme (@thm:bkh-von-neumann), Bölüm 4'ten de @lem:wmx-pi-dense sonucuna ihtiyacınız var. N6'dan Banach ve Tarski paradoksuna (@def:riem-paradoxical), Vitali örtü lemmasına (@thm:ldiff-vitali-lemma) ve Riesz'in ölçüler üzerine teoremine (@thm:rmk-riesz) ihtiyacınız var. N7'den Banach limitlerine (@thm:hahn-banach-limit-exists) ve kesin ayırmaya (@thm:hahn-separation-strict) ihtiyacınız var. P1'den Borel ve Cantelli lemmalarına (@thm:borel-cantelli-second), P3'ten de koşullu beklenen değerlere (@thm:cexp-l2-projection) ihtiyacınız var. @sec:flr-beyond kısmının sonu Bölüm 8'deki entropiyi kullanır.

Gruplar sayılabilirdir. $g \in \Gamma$ ve $F, K \subseteq \Gamma$ için $gF = \{ gx : x \in F \}$, $FK = \{ xy : x \in F, y \in K \}$ ve $F^{-1} = \{ x^{-1} : x \in F \}$ yazarız. $F$'nin nokta sayısı $\lvert F \rvert$'dir. $[0, n)$ gibi aralıklar tam sayı kümeleri anlamına gelir.

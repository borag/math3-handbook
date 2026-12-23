---
title: "Bağlantı: bir Cantor kümesi"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/09-padl-link-g1.md
source_hash: "003a0d45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım ileriye, G1 Topoloji'ye bakar. Sonraki bölümler ona bağlı değildir.

## Bir Cantor kümesi olarak 2-adik tam sayılar {#sec:padl-link-cantor link=G1}

$C \subset [0, 1]$ Cantor kümesi, $3$ tabanında yalnızca $0$ ve $2$ basamaklarını içeren bir açılımı olan sayılardan oluşur. $C$'deki her sayının böyle tam olarak bir açılımı vardır (N3, @prop:cpt-cantor-digits). $\mathbb{Z}_2$'nin bir elemanı da iki basamağın bir dizisidir.

::: proposition prop:padl-cantor ($\mathbb{Z}_2$ halkası ve Cantor kümesi) {lean="none: the homeomorphism of the 2-adic integers with the Cantor set needs the digit expansion, which Mathlib does not have"}
Şu dönüşüm bir homeomorfizmadır:
$$ h \colon \mathbb{Z}_2 \to C , \qquad \sum_{i \geq 0} a_i2^i \mapsto \sum_{i \geq 0} \frac{2a_i}{3^{i + 1}} \qquad (a_i \in \{0, 1\}) $$ {#eq:padl-cantor}
:::

::: proof
@thm:padl-expansion ve @prop:cpt-cantor-digits gereğince dönüşüm birebir örtendir. $x, y \in \mathbb{Z}_2$ için $\lvert x - y \rvert_2 \leq 2^{-k}$ olsun. O zaman ilk $k$ basamak aynıdır ve $\lvert h(x) - h(y) \rvert \leq \sum_{i \geq k} 2 \cdot 3^{-i - 1} = 3^{-k}$ olur. Demek ki $h$ süreklidir. $\mathbb{Z}_2$ kompakt olduğundan (@prop:padl-compact) ters dönüşüm de süreklidir (@thm:mcont-compact-bijection).
:::

İlk basamak $x$'in çift sayı mı tek sayı mı olduğunu belirler; $C$'de ise sol ve sağ üçte bir arasında seçim yapar (@fig:padl-cantor).

::: figure fig:padl-cantor {fig=t2-padl-cantor width=0.95}
$C$'nin kuruluşunda üç adım. Her aralık, $h$'nin ona gönderdiği $\mathbb{Z}_2$ elemanlarının $2$, $4$ ya da $8$ modülündeki sınıfını taşır.
:::

G1, bu tür dizi uzaylarını sonlu uzayların çarpımları olarak inceler.

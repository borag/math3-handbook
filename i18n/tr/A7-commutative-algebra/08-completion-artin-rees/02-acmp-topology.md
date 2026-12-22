---
title: "Filtrasyonlar ve adik topoloji"
source: content/A7-commutative-algebra/08-completion-artin-rees/02-acmp-topology.md
source_hash: "402fe9b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölüm boyunca $A$, $1$ elemanı olan değişmeli bir halka, $I$, $A$'nın bir ideali, $M$ ise bir $A$-modülüdür. $I^0 = A$ yazarız. $n$ büyüdükçe $I^nM$ alt modülleri küçülür. İki elemana, farkları büyük bir $n$ için $I^nM$ içinde olduğunda yakın deriz.

::: definition def:acmp-filtration (Filtrasyon)
Bir $A$-modülü $M$'nin bir filtrasyonu, alt modüllerden oluşan bir $M = M_0 \supseteq M_1 \supseteq M_2 \supseteq \cdots$ zinciridir. Her $n \ge 0$ için $I M_n \subseteq M_{n+1}$ olduğunda bu bir $I$-filtrasyonudur.
:::

::: lean def:acmp-filtration
:::

$I$'nın kuvvetleri $M_n = I^nM$ filtrasyonunu verir. Bir $N \subseteq M$ alt modülünün bu türden iki filtrasyonu vardır: kendi $I^nN$ kuvvetleri ve indüklenen $N \cap I^nM$ filtrasyonu. İkisi de $I$-filtrasyonudur ve $I^nN \subseteq N \cap I^nM$ olur. Birbirlerinden ne kadar uzak olabilecekleri @sec:acmp-artin-rees kısmının konusudur.

## Bir filtrasyondan bir topoloji

$(M_n)$, $M$'nin bir filtrasyonu olsun. Bir $U \subseteq M$ alt kümesi, her $x \in U$ için $x + M_n \subseteq U$ olan bir $n$ varsa açıktır. Bu, $M$ üzerinde bir topoloji tanımlar. Her $x + M_n$ yan kümesi açıktır, çünkü $y \in x + M_n$ olması $y + M_n = x + M_n$ olmasını gerektirir. Tümleyeni $M_n$'nin yan kümelerinin bir birleşimidir, dolayısıyla yan küme kapalıdır da. $(x + M_n) + (y + M_n) \subseteq x + y + M_n$ olduğundan toplama süreklidir.

::: definition def:acmp-adic-topology ($I$-adik topoloji)
Bir $A$-modülü $M$ üzerindeki **$I$-adik topoloji** ($I$-adic topology), $M_n = I^nM$ filtrasyonunun verdiği topolojidir. $M = A$ için bu, $A$ halkasının $I$-adik topolojisidir.
:::

::: lean def:acmp-adic-topology
:::

$A$ içinde çarpma da süreklidir: $(x + I^n)(y + I^n) \subseteq xy + I^n$. $A \times M \to M$ dönüşümü aynı nedenle süreklidir. @fig:acmp-filtration, $0$'ın $I^nM$ komşuluklarını gösterir.

::: figure fig:acmp-filtration {fig=a7-acmp-filtration width=0.6}
$0$ çevresinde küçülen diskler olarak çizilen $M \supseteq IM \supseteq I^2M \supseteq I^3M$ alt modülleri. Noktalar, $M = \mathbb{Z}$ ve $I = (5)$ için, tam sayılardır. $125$ sayısı $0$'a $25$'ten, $25$ ise $5$'ten daha yakındır.
:::

$A = \mathbb{Z}$ ve $I = (10)$ için $9, 99, 999, \dots$ sayıları $-1$'e yakınsar, çünkü $10^n - 1 - (-1) = 10^n \in I^n$ olur. $I = (x)$ ile $k[x]$ içinde $1 + x + \dots + x^{n-1}$ toplamları $(1 - x)(1 + x + \dots + x^{n-1}) = 1 - x^n$ eşitliğini sağlar. Demek ki $1 - x$'in, $k[x]$'in içermediği bir tersine yaklaşırlar. Sıradaki kısım eksik limitleri ekler.

Bir limit, ancak sıfırdan farklı hiçbir eleman $0$'a her mertebeden yakın değilse biriciktir. $K = \bigcap_{n} M_n$ olsun. $x$ ve $y$ farklı ve $x - y \notin K$ ise bir $n$ için $x - y \notin M_n$ olur ve $x + M_n$ ile $y + M_n$ açık kümeleri ayrıktır. $x - y \in K$ ise $x$'i içeren her açık küme $y$'yi içerir. Demek ki topoloji, ancak ve ancak şu koşul geçerli ise Hausdorff'tur:
$$ \bigcap_{n \ge 0} M_n = 0 . $$ {#eq:acmp-hausdorff}
$I$-adik topoloji için bu, $\bigcap_n I^nM = 0$ koşuludur ve @sec:acmp-krull-intersection bunun ne zaman geçerli olduğunu söyler. $I = (3)$ için $\mathbb{Z}/6$ içinde geçerli değildir; orada her $n \ge 1$ için $I^n = I$ olur. $I = A \ne 0$ için de geçerli değildir; orada açık kümeler yalnızca $\emptyset$ ve $A$'dır.

## Kararlı filtrasyonlar

::: definition def:acmp-stable (Kararlı $I$-filtrasyonu)
$(M_n)$, $M$'nin bir $I$-filtrasyonu olsun. Her $n \ge c$ için $I M_n = M_{n+1}$ olan bir $c \ge 0$ varsa buna **kararlı $I$-filtrasyonu** (stable $I$-filtration) denir.
:::

::: lean def:acmp-stable
:::

O zaman her $n \ge 0$ için $M_{n+c} = I^nM_c$ olur. $(I^nM)$ filtrasyonu $c = 0$ ile kararlıdır. $I = (2)$ ile $\mathbb{Z}$ içinde $\mathbb{Z}, \mathbb{Z}, \mathbb{Z}, (2), (4), (8), \dots$ zinciri $c = 2$ ile kararlıdır. $M_n = \mathbb{Z}$ sabit zinciri, kararlı olmayan bir $I$-filtrasyonudur ve topolojisinin yalnızca iki açık kümesi vardır.

::: proposition prop:acmp-same-topology (Kararlı filtrasyonlar aynı topolojiyi verir)
$(M_n)$ ve $(M'_n)$, bir $A$-modülü $M$'nin iki kararlı $I$-filtrasyonu olsun. O zaman şu koşulu sağlayan bir $c \ge 0$ vardır:
$$ M_{n+c} \subseteq M'_n \qquad \text{ve} \qquad M'_{n+c} \subseteq M_n \qquad \text{şu değerlerin her biri için: } n \ge 0 . $$ {#eq:acmp-bounded}
Demek ki iki filtrasyon da $M$'nin $I$-adik topolojisini tanımlar.
:::

::: proof
Her $n \ge c$ için $I M_n = M_{n+1}$ ve $I M'_n = M'_{n+1}$ olacak biçimde $c$ seçin. Her $n$ için $I M'_n \subseteq M'_{n+1}$ ve $M'_0 = M$ olduğundan tümevarım $I^nM \subseteq M'_n$ verir. Demek ki $M_{n+c} = I^nM_c \subseteq I^nM \subseteq M'_n$ olur. Öteki kapsama simetri gereğince geçerlidir. @eq:acmp-bounded gereğince her $M'_n$ bir $M_m$'yi içerir ve tersine, dolayısıyla açık kümeler aynıdır. İki filtrasyondan biri $(I^nM)$ olabilir.
:::

::: lean prop:acmp-same-topology
:::

Filtrasyonlar, indisin sınırlı bir kaymasıyla farklılaşır ve bu, topolojilerin eşitliğinden daha güçlüdür. $I = (2)$ ile $\mathbb{Z}$ içinde $M_n = (4^n)$ zinciri $I$-adik topolojiyi verir, ama hiçbir $c$, her $n$ için $(2^{n+c}) \subseteq (4^n)$ koşulunu sağlamaz.

::: check chk:acmp-topology
1. $I = (3)$ ile $\mathbb{Z}$ içinde $27$, $30$ ve $80$'den hangisi $-1$'e en yakındır?
2. $\mathbb{Z}$ içinde $M_n = (4^n)$ olan $(M_n)$'nin bir $(2)$-filtrasyonu olmadığını gösterin.
3. $I^2 = 0$ olsun. $A$'nın $I$-adik topolojisinin açık kümelerini betimleyin.
:::

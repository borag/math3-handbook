---
title: "Hasse değişmezi"
source: content/T5-local-fields/11-hilbert-symbol/06-lqfm-hasse.md
source_hash: "a221f0bc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_2$ üzerinde rank ve diskriminant bir formun sınıfını belirlemez. $\langle 1, 1, 1 \rangle$ ve $\langle 1, -1, -1 \rangle$ formlarının ikisinin de rankı $3$, diskriminantı $1$'dir. İkincisi izotroptur, birincisi değildir. Bir değişmez daha gerekir ve onu Hilbert sembolü verir.

Bundan sonra $K$, karakteristiği $2$ olmayan bir yerel cisimdir.

::: theorem thm:lqfm-hasse-invariant (Sembollerin çarpımı) {lean="none: the proof needs the chain lemma, which this library has not stated yet"}
$\langle a_1, \dots, a_n \rangle$ ve $\langle b_1, \dots, b_n \rangle$, karakteristiği $2$ olmayan bir $K$ yerel cismi üzerinde denk formlar olsun. O zaman
$$ \prod_{i < j}(a_i, a_j) = \prod_{i < j}(b_i, b_j) . $$ {#eq:lqfm-hasse}
:::

::: definition def:lqfm-hasse (Hasse değişmezi)
$Q \cong \langle a_1, \dots, a_n \rangle$, karakteristiği $2$ olmayan bir $K$ yerel cismi üzerinde dejenere olmayan bir kuadratik form olsun. $Q$'nun **Hasse değişmezi** (Hasse invariant) şu işarettir:
$$ \varepsilon(Q) = \prod_{i < j}(a_i, a_j) . $$ {#eq:lqfm-epsilon}
$n = 1$ için çarpım boştur ve $\varepsilon(Q) = 1$'dir.
:::

::: proof of=thm:lqfm-hasse-invariant
@lem:lqfm-chain gereğince, bir zincirin bir adımı kadar farklı olan iki formu karşılaştırmak yeterlidir. Sembol simetrik olduğundan, iki elemanın yerini değiştirirsek @eq:lqfm-hasse eşitliğindeki çarpım değişmez. Demek ki değişen elemanları ilk konumlara koyabiliriz.

Bir eleman bir kareyle çarpılarak değişirse hiçbir sembol değişmez. Şimdi $\langle a_1, a_2 \rangle \cong \langle b_1, b_2 \rangle$ olsun ve iki formda da öteki elemanlar $c_3, \dots, c_n$ olsun. $c = c_3 \cdots c_n$ koyuyoruz. @thm:lqfm-symbol gereğince
$$ \prod_{i < j}(a_i, a_j) = (a_1, a_2) \cdot (a_1a_2, c) \cdot \prod_{3 \leq i < j}(c_i, c_j) , $$
ve aynısı öteki form için de geçerlidir. Son çarpan iki çarpımda da aynıdır. Ortadaki çarpan da aynıdır, çünkü $a_1a_2$ ve $b_1b_2$'nin ikisi de rankı $2$ olan formun diskriminantıdır. Birinci çarpan ancak ve ancak $\langle a_1, a_2 \rangle$, $1$'i temsil ediyorsa $1$'dir. Bu yalnızca formun sınıfına bağlıdır. Demek ki $(a_1, a_2) = (b_1, b_2)$'dir.
:::

::: lean def:lqfm-hasse
:::

Ortadaki çarpan çift çarpımsal kuralı gerektirir. @pit:lqfm-any-field içindeki, $\mathbb{Q}$ üzerindeki işaretle ispat orada bozulur.

::: example ex:lqfm-hasse-values (Birkaç Hasse değişmezi)
1. Her $K$ üzerinde $\varepsilon(H) = (1, -1) = 1$'dir.
2. $\langle 1, 1, 1 \rangle$ için bütün semboller $1$'dir. $\langle 1, -1, -1 \rangle$ için yalnızca $(-1, -1)$ sembolü $-1$ olabilir. $\mathbb{Q}_2$ üzerinde bu $-1$'dir. Demek ki bu kısmın başındaki iki formun değişmezleri farklıdır.
3. $p$ tek sayı olmak üzere $\mathbb{Q}_p$ üzerinde her birim form için $\varepsilon = 1$'dir, çünkü iki birimin sembolü $1$'dir.
4. $\mathbb{Q}_2$ üzerinde @fig:lqfm-chain içindeki zincire bakın. Birinci form için $\varepsilon = 1$'dir. $\langle 2, 3, 6 \rangle$ için semboller $(2, 3) = -1$, $(2, 6) = -1$ ve $(3, 6) = 1$'dir ve çarpımları $1$'dir. $\langle 5, 30, 6 \rangle$ için bunlar $(5, 30) = -1$, $(5, 6) = -1$ ve $(30, 6) = 1$'dir. Tek tek semboller değişir, çarpım ise değişmez.
:::

## Hesap kuralları

Bir ortogonal toplamın değişmezi, değişmezlerin çarpımı değildir. Diskriminantlardan gelen bir düzeltme vardır.

::: proposition prop:lqfm-hasse-rules (Toplamlar ve katlar) {lean="none: the proof needs the invariance of the Hasse invariant, which this library has not stated yet"}
$Q$ ve $Q'$, $K$ üzerinde dejenere olmayan formlar, $Q$'nun rankı $n$ ve $c \in K^\times$ olsun. O zaman
$$ \varepsilon(Q \perp Q') = \varepsilon(Q)\,\varepsilon(Q')\,\bigl( d(Q), d(Q') \bigr) , $$ {#eq:lqfm-hasse-sum}
$$ d(cQ) = c^n d(Q) , \qquad \varepsilon(cQ) = \varepsilon(Q) \cdot (c, -1)^{\frac{n(n - 1)}2} \cdot \bigl( c, d(Q) \bigr)^{n - 1} . $$ {#eq:lqfm-hasse-scale}
:::

::: proof
$Q = \langle a_1, \dots, a_n \rangle$ ve $Q' = \langle b_1, \dots, b_m \rangle$ olsun. $Q \perp Q'$'nün eleman çiftleri, $Q$'daki çiftler, $Q'$'deki çiftler ve karışık çiftlerdir. Karışık $(a_i, b_j)$ sembollerinin çarpımı $(a_1 \cdots a_n, b_1 \cdots b_m)$'dir. Bu, birinci kuraldır.

$cQ = \langle ca_1, \dots, ca_n \rangle$ için $(c, c) = (c, -1)$ ile $(ca_i, ca_j) = (c, c)(c, a_ia_j)(a_i, a_j)$'dir. $\frac{n(n - 1)}2$ çift vardır. Bütün $a_ia_j$'lerin çarpımında her $a_i$, $n - 1$ kez ortaya çıkar.
:::

::: example ex:lqfm-remove-one (Bir değişkeni ayırmak)
$Q \cong \langle a \rangle \perp Q'$ olsun. O zaman $d(Q') = a\,d(Q)$'dur ve birinci kural gereğince
$$ \varepsilon(Q') = \varepsilon(Q) \cdot \bigl( a, a\,d(Q) \bigr) . $$ {#eq:lqfm-remove-one}
Demek ki $Q'$'nün değişmezleri yalnızca $a$'ya ve $Q$'nun değişmezlerine bağlıdır. Aynı biçimde $H$'nin bir kopyasını çıkarabiliriz. $Q \cong H \perp Q'$'den $d(Q') = -d(Q)$ ve $\varepsilon(Q') = \varepsilon(Q) \cdot \bigl( -1, -d(Q) \bigr)$ elde ederiz.
:::

::: example ex:lqfm-multiple (Bir form ve onun katı)
$\mathbb{Q}_2$ üzerindeki $Q = \langle 1, 1, 3 \rangle$ formu için $d = 3$ ve $\varepsilon = 1$'dir. $3Q \cong \langle 3, 3, 1 \rangle$ için kural $d(3Q) = 3^3 \cdot 3 = 1$ ve $\varepsilon(3Q) = 1 \cdot (3, -1)^3 \cdot (3, 3)^2 = -1$ verir. Bu, doğrudan bulunan $(3, 3) = (3, -1) = -1$ değeriyle uyuşur. Demek ki $3Q$, $Q$'ya denk değildir. $\langle 1, 1, 1 \rangle$'e de denk değildir, çünkü bu form için $d = 1$ ve $\varepsilon = 1$'dir.
:::

::: pitfall pit:lqfm-conventions (İki gösterim kuralı)
Bazı kitaplar çarpımı, $(a_i, a_i)$ sembolleriyle birlikte, bütün $i \leq j$'ler üzerinden alır. Bunun için $\tilde\varepsilon(Q)$ yazalım. İki değişmez arasında $(-1, d(Q))$ çarpanı vardır. Biz Serre'i izliyor ve $i < j$ alıyoruz [@serre1973, Bölüm IV]. Bir kitaptan bir formül kullanmadan önce $\mathbb{Q}_2$ üzerinde $\langle -1 \rangle$'e bakın. $i < j$ ile değişmezi $1$, $i \leq j$ ile $-1$'dir. @exr:lqfm-other-convention, bu bölümün sonuçlarını öteki kuralla yazar.
:::

::: check chk:lqfm-hasse
1. $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$ üzerinde $\langle 1, 3, 5, 7 \rangle$'nin $d$ ve $\varepsilon$ değerlerini hesaplayın.
2. $m = 1, 2, 3, 4$ için $\mathbb{Q}_2$ üzerinde $\varepsilon(H^m)$'yi bulun.
3. $n$ tek sayı olsun. $K^\times/K^{\times 2}$'de $d(cQ) = 1$ olan tam olarak bir $c$ sınıfı olduğunu gösterin.
:::

---
title: Dilim rankı
source: content/D7-extremal-combinatorics/09-polynomial-method/04-capm-slice-rank.md
source_hash: "f30a8501"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki değişkenden üç değişkene

$A$ ve $B$ sonlu kümeleri üzerinde iki değişkenli bir $M(x, y)$ fonksiyonu bir matristir. Rankı ancak ve ancak $r$ tane $u(x) \, g(y)$ çarpımının toplamı ise en çok $r$'dir. Bu, bir kümenin büyüklüğünü sınırlamanın bir yolunu verir. $M$, satırları ve sütunları $A$'da olan ve köşegeninde hiç 0 bulunmayan bir köşegen matris ise rankı $\lvert A \rvert$ olur. $M$'yi az sayıda çarpımın toplamı olarak da yazabilirsek $A$ küçüktür.

$\mathbb{F}_3^n$ içindeki doğrular için iki değil üç noktamız vardır, bu yüzden üç değişkenli fonksiyonlar için bir ranka ihtiyacımız var. Bir çarpımda değişkenlerden yalnızca birini ayırırız.

::: definition def:capm-slice-rank (Dilim rankı)
$A$, $B$ ve $C$ sonlu kümeler, $F$ de bir cisim olsun. *Dilim*, $A \times B \times C$ üzerinde tanımlı, değerleri $F$'de olan ve şu üç biçimden birine sahip olan bir fonksiyondur:
$$ u(x) \, g(y, z) , \qquad u(y) \, g(x, z) , \qquad u(z) \, g(x, y) . $$
Bir $T : A \times B \times C \to F$ fonksiyonu için, $T$ fonksiyonu $r$ dilimin toplamı olacak şekildeki en küçük $r \ge 0$ sayısına $T$'nin **dilim rankı** (slice rank) denir. Sıfır fonksiyonunun dilim rankı, boş toplam olarak, 0'dır.
:::

@fig:capm-slice-rank üç biçimin katmanlarını gösterir.

::: figure fig:capm-slice-rank {fig=d7-capm-slice-rank width=1}
$\lvert A \rvert = \lvert B \rvert = \lvert C \rvert = 3$ olmak üzere $A \times B \times C$ üzerinde bir fonksiyon, 27 sayıdan oluşan bir küp olarak. Birinci biçimdeki bir dilimde $x$'in sabit olduğu üç katman, aynı $g(y, z)$ tablosunun katlarıdır. İkinci ve üçüncü biçimin böyle katmanları $y$ ve $z$ içindir.
:::

Dilim rankı en çok $\lvert A \rvert$ olur, çünkü
$$ T(x, y, z) = \sum_{a \in A} \delta_a(x) \, T(a, y, z) , $$ {#eq:capm-trivial-slices}
burada $\delta_a(x)$, $x = a$ için 1, diğer durumlarda 0'dır. Aynı şekilde en çok $\lvert B \rvert$ ve en çok $\lvert C \rvert$ olur. $T$'yi daha küçük $A' \subseteq A$, $B' \subseteq B$, $C' \subseteq C$ kümelerine kısıtlarsak her dilim yine bir dilim olarak kalır. Bu yüzden dilim rankı artmaz.

::: example ex:capm-exactly-one (Dilim rankı 2 olan bir fonksiyon)
$\{0, 1\}^3$ üzerindeki $T(x, y, z)$, $x, y, z$ sayılarından tek biri 1 ise 1, diğer durumlarda 0 olsun. Kümeler iki elemanlı olduğundan dilim rankı en çok 2'dir. 0 değildir. 1 olduğunu varsayalım, örneğin $T(x, y, z) = u(x) \, g(y, z)$ olsun. O zaman $T(1, 0, 0) = 1$ eşitliği $u(1) \ne 0$ verir, $T(0, 1, 0) = 1$ eşitliği de $g(1, 0) \ne 0$ verir. Buradan $T(1, 1, 0) = u(1) \, g(1, 0) \ne 0$ bulunur. Ama $T(1, 1, 0) = 0$. Fonksiyon simetriktir, bu yüzden diğer iki biçim de aynı nedenle olanaksızdır. Dilim rankı 2'dir.
:::

::: pitfall pit:capm-tensor-rank (Dilim rankı, üç fonksiyonun çarpımlarının sayısı değildir)
$\lvert A \rvert = m$ olsun ve $A \times A \times A$ üzerindeki $T(x, y, z)$, $y = z$ için 1, diğer durumlarda 0 olsun. Bu fonksiyon $x$'e bağlı değildir, bu yüzden bir tane $1 \cdot g(y, z)$ dilimidir ve dilim rankı 1'dir. Ama $T$, $r$ tane $u(x) \, v(y) \, w(z)$ çarpımının toplamı ise $x$'i sabit tutarız ve birim matrisi $r$ tane $v(y) \, w(z)$ çarpımının toplamı olarak elde ederiz. Demek ki $r \ge m$. Bir dilim, iki değişkenli keyfî bir fonksiyon içerebilir.
:::

## Köşegen fonksiyonlar

Köşegeninde 0 bulunmayan bir köşegen matrisin rankı tamdır. Dilim rankı için de aynısı doğrudur, ama ispat bir adım daha gerektirir. Bütün $A \to F$ fonksiyonlarının vektör uzayını $F^A$ ile gösteririz. $v \in F^A$ vektörünün *desteği*, $v(x) \ne 0$ olan bütün $x \in A$ elemanlarının kümesidir.

::: lemma lem:capm-support (Desteği büyük olan bir vektör)
$A$ sonlu bir küme, $V$ de $F^A$'nın $d$ boyutlu bir alt uzayı olsun. O zaman $V$, desteği en az $d$ elemanlı olan bir vektör içerir.
:::

::: proof
$v \in V$ vektörünün $S$ desteği olabildiğince çok elemanlı olsun ve $\lvert S \rvert < d$ olduğunu varsayalım. Bir fonksiyonu $S$'ye kısıtlayan $V \to F^S$ doğrusal dönüşümü birebir değildir, çünkü $\dim F^S = \lvert S \rvert < d$. Bu yüzden $V$'de, bütün $x \in S$ için $w(x) = 0$ olan bir $w \ne 0$ vardır. $v + w$ vektörü $S$ üzerinde $v$'ye, $S$ dışında $w$'ye eşittir. Bu yüzden desteği $S$'yi ve en az bir elemanı daha içerir. Bu, $v$'nin seçimiyle çelişir.
:::

::: lemma lem:capm-diagonal (Köşegen fonksiyonların dilim rankı tamdır)
$A$ sonlu bir küme, $F$ bir cisim ve $T : A \times A \times A \to F$ şu koşulu sağlayan bir fonksiyon olsun:
$$ T(x, y, z) \ne 0 \iff x = y = z . $$
O zaman $T$'nin dilim rankı $\lvert A \rvert$ olur.
:::

Plan şudur: $x$ üzerinden, birinci biçimdeki bütün dilimleri yok eden ağırlıklarla bir toplam alırız. Geriye $y$ ve $z$'ye bağlı bir matris kalır. Bu matris köşegendir ve ağırlıklar, köşegen elemanlarının birçoğu 0'dan farklı olacak şekilde seçilir.

::: proof
@eq:capm-trivial-slices gereğince dilim rankı en çok $\lvert A \rvert$ olur. Daha küçük olduğunu varsayalım. O zaman
$$ T(x, y, z) = \sum_{i=1}^{a} u_i(x) \, f_i(y, z) + \sum_{j=1}^{b} v_j(y) \, g_j(x, z) + \sum_{k=1}^{c} w_k(z) \, h_k(x, y) $$
yazılabilir ve $a + b + c < \lvert A \rvert$ olur. $V$, $\sum_{x \in A} \lambda(x) \, u_i(x) = 0$ eşitliğini $i = 1, \dots, a$ için sağlayan bütün $\lambda \in F^A$ vektörlerinin uzayı olsun. Bunlar $a$ tane doğrusal denklemdir, bu yüzden $\dim V \ge \lvert A \rvert - a$. @lem:capm-support gereğince, desteği en az $\lvert A \rvert - a$ elemanlı olan bir $\lambda \in V$ vardır.

$M(y, z) = \sum_{x \in A} \lambda(x) \, T(x, y, z)$ matrisini ele alalım. $y \ne z$ için bütün terimler 0'dır. $y = z$ için yalnızca $x = y$ olan terim kalır, bu yüzden $M(y, y) = \lambda(y) \, T(y, y, y)$. Bu değer ancak ve ancak $y$, $\lambda$'nın desteğinde ise 0'dan farklıdır. Demek ki $M$, rankı en az $\lvert A \rvert - a$ olan bir köşegen matristir.

Öte yandan, $T$ için yazdığımız toplamı yerine koyalım. $\lambda \in V$ olduğundan birinci grup 0 verir. Buradan şu elde edilir:
$$ M(y, z) = \sum_{j=1}^{b} v_j(y) \Big( \sum_{x \in A} \lambda(x) \, g_j(x, z) \Big) + \sum_{k=1}^{c} w_k(z) \Big( \sum_{x \in A} \lambda(x) \, h_k(x, y) \Big) . $$
Bu, $y$'nin bir fonksiyonu ile $z$'nin bir fonksiyonunun çarpımı biçimindeki $b + c$ çarpımın toplamıdır, bu yüzden $M$'nin rankı en çok $b + c$ olur. Dolayısıyla $\lvert A \rvert - a \le b + c$ bulunur, bu bir çelişkidir.
:::

Lemma, dilim rankı için bir sınırı bir kümenin büyüklüğü için bir sınıra dönüştürür. $\mathbb{F}_3^n$ üzerinde öyle bir $T$ fonksiyonuna ihtiyacımız var ki her $A$ cap kümesine kısıtlaması ancak ve ancak köşegen üzerinde sıfırdan farklı olsun ve kendisi az sayıda dilimin toplamı olsun. Sonraki kısım böyle bir fonksiyon bulur. İspata bu simetrik biçimi T. Tao, Mayıs 2016'daki bir yazısında verdi [@tao2016slice].

::: check chk:capm-slice-rank
1. Sonlu ve boş olmayan bir $A$ kümesindeki bütün $x, y, z$ için $T(x, y, z) = 1$ olsun. Dilim rankı kaçtır?
2. $V \subseteq \mathbb{R}^3$, $v_1 + v_2 + v_3 = 0$ koşulunu sağlayan bütün $(v_1, v_2, v_3)$ vektörlerinin düzlemi olsun. $V$'de hangi destekler ortaya çıkar? $V$, sıfırdan farklı koordinatlarının sayısı $\dim V$'den fazla olan bir vektör içerir mi?
3. @lem:capm-diagonal ispatı $T(x, x, x) \ne 0$ olduğunu nerede, $T$'nin köşegen dışında 0 olduğunu nerede kullanır?
:::

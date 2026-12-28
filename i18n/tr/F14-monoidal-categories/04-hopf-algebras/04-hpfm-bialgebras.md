---
title: Bicebirler
source: content/F14-monoidal-categories/04-hopf-algebras/04-hpfm-bialgebras.md
source_hash: "dab92ac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K[G]$ grup cebiri hem bir cebir hem bir kocebirdir. İki yapı birbirine uyar, çünkü $\Delta(gh) = gh \otimes gh = \Delta(g) \Delta(h)$'dir. “Uymak” genel olarak ne anlama gelmelidir?

## Aynı şey olan iki koşul

$A$ bir cebir olsun. O zaman $A \otimes A$, $(a \otimes b)(a' \otimes b') = aa' \otimes bb'$ ile bir cebirdir (@thm:tnsm-algebra). $C$ bir kocebir olsun. O zaman $C \otimes C$ şunlarla bir kocebirdir:
$$ \Delta(c \otimes d) = \sum (c_1 \otimes d_1) \otimes (c_2 \otimes d_2) , \qquad \varepsilon(c \otimes d) = \varepsilon(c) \varepsilon(d) , $$ {#eq:hpfm-tensor-coalgebra}
ve yasalar her çarpanda geçerlidir. Demek ki koçarpımın bir cebir dönüşümü olmasını ya da çarpımın bir kocebir dönüşümü olmasını isteyebiliriz.

::: proposition prop:hpfm-bialgebra (Cebir dönüşümleri ve kocebir dönüşümleri)
$H$ vektör uzayı bir $(H, \mu, \eta)$ cebiri ve bir $(H, \Delta, \varepsilon)$ kocebiri olsun. O zaman $\Delta$ ve $\varepsilon$, ancak ve ancak $\mu$ ve $\eta$ kocebir morfizmaları ise cebir homomorfizmalarıdır.
:::

::: proof
Birinci koşulu açık yazın. $\Delta$ ve $\varepsilon$ dönüşümleri, ancak ve ancak bütün $x, y \in H$ için şu eşitlikler geçerliyse çarpımları ve birimleri korur:
$$ \sum (xy)_1 \otimes (xy)_2 = \sum x_1 y_1 \otimes x_2 y_2 , \qquad \Delta(1) = 1 \otimes 1 , $$ {#eq:hpfm-bialgebra-product}
$$ \varepsilon(xy) = \varepsilon(x) \varepsilon(y) , \qquad \varepsilon(1) = 1 . $$ {#eq:hpfm-bialgebra-counit}
Şimdi ikinci koşulu açık yazın. @eq:hpfm-tensor-coalgebra gereğince $\mu \colon H \otimes H \to H$ dönüşümü, ancak ve ancak @eq:hpfm-bialgebra-product içindeki birinci eşitlik geçerliyse koçarpımları, ancak ve ancak @eq:hpfm-bialgebra-counit içindeki birinci eşitlik geçerliyse kobirimleri korur. $K$ cismi $\Delta(1) = 1 \otimes 1$ ve $\varepsilon(1) = 1$ ile bir kocebirdir. Dolayısıyla $\eta$, ancak ve ancak öbür iki eşitlik geçerliyse bir kocebir morfizmasıdır. Her iki koşul da aynı dört eşitliktir.
:::

::: definition def:hpfm-bialgebra (Bicebir)
$K$ üzerinde bir **bicebir** (bialgebra), @eq:hpfm-bialgebra-product ve @eq:hpfm-bialgebra-counit içindeki dört eşitliği sağlayan bir cebir yapısı ve bir kocebir yapısı olan bir vektör uzayıdır. Bir bicebir dönüşümü, hem cebir homomorfizması hem kocebir morfizması olan bir doğrusal dönüşümdür.
:::

@fig:hpfm-bialgebra içindeki birinci aksiyomda bir çaprazlama vardır: $\sigma$ simetrisi. Bu yüzden resimlerin her simetrik monoidal kategoride bir anlamı vardır ve @sec:hpfm-hopf-monoids bunu kullanır.

::: figure fig:hpfm-bialgebra {fig=f14-hpfm-bialgebra width=0.95}
Bir bicebirin dört aksiyomu. Solda: önce çarpıp sonra ayırmak; önce her iki çarpanı ayırıp, ortadaki iki ipin yerlerini değiştirip sonra iki kez çarpmakla aynıdır. Sağda: birimler ve kobirimler $\Delta$ ve $\mu$'nün içinden geçer ve ardından bir kobirim gelen bir birim boş resimdir.
:::

::: example ex:hpfm-bialgebras (Dört bicebir)
1. *Monoid cebirleri.* Bir $M$ monoidi için $K[M]$ cebiri, $\Delta(m) = m \otimes m$ ve $\varepsilon(m) = 1$ ile bir bicebirdir. Dört eşitlik $M$ tabanı üzerinde geçerlidir.
2. *Fonksiyonlar.* Sonlu bir $M$ monoidi için bütün $f \colon M \to K$ fonksiyonlarının $K^M$ cebiri, $\Delta(f)(m, n) = f(mn)$ ve $\varepsilon(f) = f(1)$ ile bir bicebirdir (@exr:hpfm-functions). Burada $K^M \otimes K^M$'yi $M \times M$ üzerindeki fonksiyonlar olarak okuruz.
3. *Tensör cebiri.* Bir $V$ vektör uzayından bir cebire giden bir doğrusal dönüşüm, $T(V)$ üzerinde tam olarak bir homomorfizmaya genişler (@thm:talg-universal). Demek ki şu koşulları sağlayan $\Delta \colon T(V) \to T(V) \otimes T(V)$ ve $\varepsilon \colon T(V) \to K$ homomorfizmaları vardır:
$$ \Delta(v) = v \otimes 1 + 1 \otimes v , \qquad \varepsilon(v) = 0 \qquad \text{şunlar için: } v \in V . $$
@eq:hpfm-comonoid içindeki her yasanın iki yanı da homomorfizmadır, dolayısıyla onları $V$ üzerinde karşılaştırmak yeterlidir. Kobirleşme yasası için her ikisi de $v \otimes 1 \otimes 1 + 1 \otimes v \otimes 1 + 1 \otimes 1 \otimes v$ verir.
4. *Polinomlar.* Aynı formüller $S(V)$ simetrik cebirini bir bicebir yapar, çünkü $\Delta(v)$ elemanları birbiriyle değişmelidir. $V = K$ için bu, $\Delta(x) = x \otimes 1 + 1 \otimes x$ ile $K[x]$'tir.
:::

$K[x] \otimes K[x] \cong K[x, y]$ içinde koçarpım $f(x)$'i $f(x + y)$'ye gönderir. $x \otimes 1$ ile $1 \otimes x$ değişmeli olduğundan binom teoremi şunu verir:
$$ \Delta(x^n) = \sum_{i = 0}^n \binom{n}{i} \, x^i \otimes x^{n - i} . $$ {#eq:hpfm-binomial-coproduct}
Karakteristik 0'da $n!$'ye bölün. $d_n = x^n / n!$ elemanları, @ex:hpfm-coalgebras örneğindeki bölünmüş kuvvetlerin kuralını sağlar.

::: example ex:hpfm-cube (Bir küpün koçarpımı)
@eq:hpfm-binomial-coproduct gereğince $\mathbb{Q}$ üzerinde $\Delta(x^3) = x^3 \otimes 1 + 3 x^2 \otimes x + 3 x \otimes x^2 + 1 \otimes x^3$'tür. 3 elemanlı bir cisim üzerinde ortadaki iki terim 0'dır ve $\Delta(x^3) = x^3 \otimes 1 + 1 \otimes x^3$ olur. Demek ki orada $x^3$, $x$ ile aynı kuralı sağlar.
:::

## İlkel elemanlar

Bir grubun $g$ elemanlarının ve $V$'nin $v$ elemanlarının koçarpımları en basit iki koçarpımdır: $g \otimes g$ ve $v \otimes 1 + 1 \otimes v$.

::: definition def:hpfm-primitive (İlkel eleman)
$C$, seçilmiş bir grup benzeri 1 elemanı olan bir kocebir olsun, örneğin birimiyle birlikte bir bicebir. $C$ gibi bir **kocebirin ilkel elemanı** (primitive element of a coalgebra), $\Delta(x) = x \otimes 1 + 1 \otimes x$ olan bir $x$ elemanıdır. Bu elemanların kümesi $P(C)$'dir.
:::

::: proposition prop:hpfm-primitive (Grup benzeri ve ilkel elemanlar)
$H$ bir bicebir olsun.

1. $G(H)$ kümesi 1'i içerir ve çarpım altında kapalıdır, dolayısıyla bir monoiddir.
2. $P(H)$ kümesi bir alt uzaydır. $x, y \in P(H)$ ise $xy - yx \in P(H)$ olur. Her $x \in P(H)$ için $\varepsilon(x) = 0$'dır.
:::

::: proof
1. $\Delta(1) = 1 \otimes 1$ ve $\varepsilon(1) = 1$'dir. $g, h \in G(H)$ için $\Delta(gh) = (g \otimes g)(h \otimes h) = gh \otimes gh$ ve $\varepsilon(gh) = 1$ elde ederiz.
2. Koşul $x$'e göre doğrusaldır, dolayısıyla $P(H)$ bir alt uzaydır. İlkel $x$ ve $y$ için
$$ \Delta(xy) = (x \otimes 1 + 1 \otimes x)(y \otimes 1 + 1 \otimes y) = xy \otimes 1 + x \otimes y + y \otimes x + 1 \otimes xy . $$
Ortadaki iki terim $x$ ve $y$'ye göre simetriktir, dolayısıyla $\Delta(xy) - \Delta(yx)$ içinde birbirini götürür. Son iddia için $\Delta(x)$'e $\varepsilon \otimes 1$'i uygulayın. Kobirim yasası $x = \varepsilon(x) 1 + x$ verir.
:::

$xy - yx$ işlemi bir Lie cebirinin parantezidir ve $P(H)$ bir Lie cebiridir. Polinomlar için $P(H)$ ne kadar büyüktür? Bir $f \in K[x]$ polinomu, ancak ve ancak $f(x + y) = f(x) + f(y)$ ise ilkeldir.

::: proposition prop:hpfm-primitive-polynomials (İlkel polinomlar)
$K$'nin karakteristiği 0 ise $P(K[x])$, $K x$ doğrusudur. $K$'nin karakteristiği $p > 0$ ise $P(K[x])$'in tabanı $x, x^p, x^{p^2}, \dots$'dir.
:::

::: proof
$f = \sum_n a_n x^n$ ilkel olsun. @eq:hpfm-binomial-coproduct gereğince $\Delta(f)$ içinde $x^i \otimes x^{n - i}$'nin katsayısı $\binom{n}{i} a_n$'dir. $f \otimes 1 + 1 \otimes f$ içinde bu katsayı $0 < i < n$ için 0'dır. $1 \otimes 1$ için iki katsayı $a_0$ ve $2 a_0$'dır. Demek ki $f$, ancak ve ancak şu koşullar sağlanırsa ilkeldir:
$$ a_0 = 0 \quad \text{ve} \quad \binom{n}{i} a_n = 0 \text{, burada eşitlik } K \text{ içindedir ve } 0 < i < n . $$
Karakteristik 0'da bu, $n \ge 2$ için $a_n = 0$ verir ve $a_1$ serbesttir.

Karakteristik $p$'de, bütün $0 < i < n$ için $p$'nin $\binom{n}{i}$'yi böldüğü $n \ge 1$ sayılarını bulmalıyız. $n = p$ için bu geçerlidir, çünkü $p$, $p! = \binom{p}{i} \, i! \, (p - i)!$'i böler, ama son iki çarpanı bölmez. Demek ki $K[x, y]$ içinde $(x + y)^p = x^p + y^p$ olur ve bunu yineleyerek $(x + y)^{p^k} = x^{p^k} + y^{p^k}$ elde edilir. Dolayısıyla bütün $n = p^k$ sayılarına izin vardır. Şimdi $m > 1$ ve $p \nmid m$ olmak üzere $n = p^k m$ olsun. O zaman $(x + 1)^n = (x^{p^k} + 1)^m$ içinde $x^{p^k}$'nin katsayısı $m \neq 0$'dır ve $0 < p^k < n$'dir. Demek ki $n$'ye izin yoktur.
:::

::: pitfall pit:hpfm-bialgebra (Bazı cebirlerin uyan bir koçarpımı yoktur)
Bir bicebirde $\varepsilon$, $K$'ye giden bir cebir homomorfizmasıdır. $n \ge 2$ için $M_n(K)$ matris cebirinin böyle bir homomorfizması yoktur, dolayısıyla hiçbir $\Delta$ için bicebir değildir (@exr:hpfm-matrices). @ex:hpfm-coalgebras örneğindeki, matrisler üzerindeki koçarpım çarpıma uymaz.
:::

::: check chk:hpfm-bialgebras
1. Bir bicebirin hangi aksiyomları 1'in grup benzeri olduğunu söyler?
2. $x$ ve $y$ ilkel olmak üzere, $K[x, y]$ içinde $\Delta(xy)$'yi hesaplayın.
3. Hem grup benzeri hem ilkel olan bütün elemanları bulun.
:::

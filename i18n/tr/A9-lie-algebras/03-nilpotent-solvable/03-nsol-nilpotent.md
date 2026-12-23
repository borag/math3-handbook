---
title: "Nilpotent Lie cebirleri"
source: content/A9-lie-algebras/03-nilpotent-solvable/03-nsol-nilpotent.md
source_hash: "f71d6b2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Parantezi yinelemenin ikinci yolu, her adımda bütün $L$ ile parantez alır.

::: definition def:nsol-lower-central (Bir Lie cebirinin alt merkezî serisi)
$L$ bir Lie cebiri olsun. $L^0 = L$ ve $i \ge 0$ için $L^{i+1} = [L, L^i]$ alın. $L = L^0 \supseteq L^1 \supseteq L^2 \supseteq \dots$ zincirine, $L$ için, **cebirin alt merkezî serisi** (lower central series of an algebra) denir.
:::

::: lean def:nsol-lower-central
:::

Türetilmiş seride olduğu gibi, her $L^i$ bir idealdir ve zincir aşağı iner. A3, bir grubun alt merkezî serisini $\gamma_1(G) = G$, $\gamma_{i+1}(G) = [G, \gamma_i(G)]$ olarak yazar (@def:solv-lower-central). Demek ki $L^i$, $\gamma_{i+1}(G)$'ye karşılık gelir; bizim indisimiz, [@humphreys1972, Kısım 3.2] kaynağında ve Mathlib'de olduğu gibi $0$'dan başlar. @fig:nsol-lower-central-n4 içindeki resim, $\mathfrak{n}_4$'ün @ex:nsol-n4-lower örneğindeki serisini gösterir.

::: figure fig:nsol-lower-central-n4 {fig=a9-nsol-lower-central-n4 width=0.9}
$\mathfrak{n}_4$'ün alt merkezî serisi, $4 \times 4$ bir matrisin köşegeninin yukarısındaki hücrelerden oluşan bir basamak biçiminde. $L^i$ terimi, düzeyi en az $i + 1$ olan hücrelerin gerdiği uzaydır; dolayısıyla $L^0, L^1, L^2, L^3$ terimlerinin sırasıyla $6$, $3$, $1$ ve $0$ hücresi vardır.
:::

::: definition def:nsol-nilpotent (Nilpotent Lie cebiri)
Bir $L$ Lie cebirine, bir $n \ge 0$ için $L^n = 0$ ise **nilpotent Lie cebiri** (nilpotent Lie algebra) denir.
:::

::: lean def:nsol-nilpotent
:::

Demek ki bütün $[x_1, [x_2, [\dots, [x_n, y] \dots]]]$ parantezleri sıfır olduğunda $L$ nilpotenttir. A3, bir merkezî serisi olan gruba nilpotent der (@def:solv-nilpotent). Aynı biçimde, $L$ ancak ve ancak $[L, L_i] \subseteq L_{i+1}$ koşulunu sağlayan bir $L = L_0 \supseteq L_1 \supseteq \dots \supseteq L_n = 0$ idealler zinciri varsa nilpotenttir. Böyle bir zincir varsa tümevarımla $L^i \subseteq L_i$ olur ve alt merkezî seri böyle bir zincirdir.

::: example ex:nsol-nilpotent-examples (Nilpotent olanlar ve olmayanlar)
1. Değişmeli bir Lie cebiri için $L^1 = 0$'dır, dolayısıyla cebir nilpotenttir.
2. $\mathfrak{n}_n$'de düzey kuralı $L^i \subseteq N_{i+1}$ verir ve $N_n = 0$'dır. Demek ki $\mathfrak{n}_n$ nilpotenttir ve $L^{n-1} = 0$'dır. $n = 3$ için bu, $[E_{12}, E_{23}] = E_{13}$ ve $E_{13}$ merkezî olmak üzere, Bölüm 1'deki Heisenberg cebiridir.
3. Tabanı $E_{11}, E_{22}, E_{12}$ olan $L = \mathfrak{b}_2$'yi alın. Parantezler $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{12}] = -E_{12}$ ve $[E_{11}, E_{22}] = 0$'dır. Demek ki $L^1 = k E_{12}$ ve yine $L^2 = [L, k E_{12}] = k E_{12}$'dir. Alt merkezî seri $k E_{12}$'de kalır ve $\mathfrak{b}_2$ nilpotent değildir. Türetilmiş serisi $\mathfrak{b}_2, k E_{12}, 0$'dır, dolayısıyla cebir çözülebilirdir.
4. Aynı biçimde $n \ge 2$ için $[\mathfrak{b}_n, \mathfrak{n}_n] = \mathfrak{n}_n$'dir, çünkü $i < j$ için $[E_{ii}, E_{ij}] = E_{ij}$'dir. Demek ki $n \ge 2$ için $\mathfrak{b}_n$ nilpotent değildir.
:::

::: algorithm alg:nsol-lower-central (Matrislerden oluşan bir Lie cebirinin alt merkezî serisi)
Girdi: gerdikleri $L$ uzayı bir Lie cebiri olan, $\mathfrak{gl}_n(\mathbb{Q})$'daki $x_1, \dots, x_m$ matrisleri. Çıktı: $0$ olan ya da kendinden önceki terime eşit olan ilk terime kadar $L^0, L^1, \dots$'in boyutları.

1. $x_j$'leri satır indirgemeyle $L$'nin bir $A$ tabanına indirgeyin ve $B = A$ alın.
2. $A$'daki bütün $a$'lar ve $B$'deki bütün $b$'ler için $[a, b]$ parantezlerini oluşturun ve bunları satır indirgemeyle $[L, L^i]$'nin bir $B'$ tabanına indirgeyin.
3. $|B'|$ sayısını kaydedin. $B'$ boşsa ya da $|B'| = |B|$ ise durun. Değilse $B$'nin yerine $B'$ koyun ve adım 2'ye gidin.
:::

Önceki gibi, boyutların eşit olması serinin oradan sonra değişmediği anlamına gelir ve o zaman $L$ nilpotent değildir.

```go file=examples/A9/series/series.go region=lower-central
l := Basis(ls)
cur := l
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(l, cur) // L^(i+1) = [L, L^i]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break
    }
    cur = next
}
```

Sıradaki önerme A3, @prop:solv-nilpotent-solvable önermesini izler.

::: proposition prop:nsol-nilpotent-solvable (Nilpotent cebirler çözülebilirdir)
$L$ bir Lie cebiri olsun. O zaman her $i$ için $L^{(i)} \subseteq L^i$ olur. Demek ki her nilpotent Lie cebiri çözülebilirdir.
:::

::: proof
$i = 0$ için iki taraf da $L$'dir. $L^{(i)} \subseteq L^i$ ise $L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L, L^i] = L^{i+1}$ olur. $L^n = 0$ ise $L^{(n)} = 0$ olur.
:::

::: lean prop:nsol-nilpotent-solvable
:::

Karşıtı doğru değildir: $\mathfrak{b}_2$ çözülebilirdir ve nilpotent değildir. @fig:nsol-series-table içindeki tablo, $\mathfrak{b}_n$ ve $\mathfrak{n}_n$ için iki seriyi de listeler. $\mathfrak{n}_n$'nin türetilmiş serisi $N_1, N_2, N_4, N_8, \dots$ terimlerinden geçer. Gerçekten $[N_a, N_a] = N_{2a}$'dır, çünkü düzeyi en az $2a$ olan her $E_{ij}$ birimi, $N_a$'daki iki birimin parantezi olan $[E_{i,i+a}, E_{i+a,j}]$'dir. Demek ki bu seri, $N_1, N_2, N_3, \dots$ alt merkezî serisinden çok daha hızlı iner.

::: figure fig:nsol-series-table {fig=a9-nsol-series-table width=0.95}
$n = 3, 4, 5, 6$ için $\mathfrak{b}_n$ ve $\mathfrak{n}_n$'nin iki serisinin, @alg:nsol-derived-series ve @alg:nsol-lower-central ile hesaplanan boyutları. Gölgeli bir hücre $0$ ile biter, dolayısıyla çözülebilir ya da nilpotent bir cebire aittir. $\mathfrak{b}_n$'nin alt merkezî serisi, boyutu $n(n-1)/2$ olan $\mathfrak{n}_n$'de durur.
:::

::: proposition prop:nsol-center (Nilpotent bir cebirin merkezi)
$L$ bir Lie cebiri olsun.

1. $L$ nilpotent ve $L \ne 0$ ise $Z(L) \ne 0$ olur.
2. $L/Z(L)$ nilpotent ise $L$ nilpotenttir.
:::

::: proof
1. $L^n = 0$ olsun ve $m$, $L^m \ne 0$ olan en büyük indis olsun. O zaman $[L, L^m] = L^{m+1} = 0$ olur, dolayısıyla $L^m$'nin her elemanı merkezîdir ve $0 \ne L^m \subseteq Z(L)$ olur.
2. $\pi \colon L \to L/Z(L)$ bölüm dönüşümü olsun. @prop:nsol-solvable-closed önermesinin 2. maddesindeki gibi, her $i$ için $\pi(L^i) = (L/Z(L))^i$ olur. $(L/Z(L))^n = 0$ ise $L^n \subseteq Z(L)$ ve $L^{n+1} = [L, L^n] \subseteq [L, Z(L)] = 0$ olur.
:::

::: lean prop:nsol-center
:::

1\. madde çözülebilir cebirler için geçerli değildir. $[x, y] = y$ olan cebirde bir $ax + by$ elemanı $x$ ile yalnızca $b = 0$ ise, $y$ ile yalnızca $a = 0$ ise değişmelidir. Demek ki merkez $0$'dır.

Nilpotent bir $L$'de her $\operatorname{ad} x$, $L$ üzerinde nilpotent bir operatördür, çünkü $(\operatorname{ad} x)^n y \in L^n$'dir.

::: definition def:nsol-ad-nilpotent (Ad-nilpotent eleman)
Bir $L$ Lie cebirinin bir $x$ elemanına, $\operatorname{ad} x \colon L \to L$ nilpotent bir operatör ise (A2, @def:minp-nilpotent) **ad-nilpotent eleman** (ad-nilpotent element) denir.
:::

::: lean def:nsol-ad-nilpotent
:::

$\mathfrak{b}_2$'de $E_{12}$ elemanı ad-nilpotenttir, çünkü $\operatorname{ad} E_{12}$, $E_{11}$ ve $E_{22}$'yi $E_{12}$'nin katlarına, $E_{12}$'yi ise $0$'a götürür. $E_{11}$ elemanı ad-nilpotent değildir, çünkü $\operatorname{ad} E_{11}$, $E_{12}$'yi sabit bırakır. Matrisler için nilpotent olmak ad-nilpotent olmayı gerektirir.

::: lemma lem:nsol-ad-of-nilpotent (Nilpotent bir matrisin adjointi)
$x \in \mathfrak{gl}(V)$, $x^n = 0$ olan nilpotent bir operatör olsun. O zaman $\mathfrak{gl}(V)$ üzerinde $(\operatorname{ad} x)^{2n - 1} = 0$ olur. Demek ki $x$, $\mathfrak{gl}(V)$'nin ve $\mathfrak{gl}(V)$'nin onu içeren her alt cebirinin bir ad-nilpotent elemanıdır.
:::

::: proof
$\lambda$ ve $\rho$, $\mathfrak{gl}(V)$ üzerindeki $\lambda(y) = xy$ ve $\rho(y) = yx$ dönüşümleri olsun. $x(yx) = (xy)x$ olduğundan bunlar birbiriyle değişmelidir ve $\operatorname{ad} x = \lambda - \rho$'dur. Ayrıca $\lambda^n(y) = x^n y = 0$ ve $\rho^n(y) = y x^n = 0$ olur. $\lambda$ ve $\rho$ birbiriyle değişmeli olduğundan binom açılımı geçerlidir:

$$
(\operatorname{ad} x)^{2n-1} = \sum_{i=0}^{2n-1} \binom{2n-1}{i} (-1)^{2n-1-i} \lambda^i \rho^{2n-1-i}.
$$

Her terimde $i \ge n$ ya da $2n - 1 - i \ge n$'dir, dolayısıyla her terim $0$'dır. $x$'i içeren bir $K$ alt cebiri $\operatorname{ad} x$ altında değişmezdir ve $\operatorname{ad}_K x$ onun kısıtlamasıdır.
:::

::: lean lem:nsol-ad-of-nilpotent
:::

::: example ex:nsol-ad-e12 ($2n - 1$ sınırına ulaşılır)
$\mathfrak{gl}_2$'de $x = E_{12}$ alın; böylece $x^2 = 0$ ve $n = 2$'dir. $\operatorname{ad} x$'i $E_{21}$'e üç kez uygulayın:

$$
E_{21} \mapsto [E_{12}, E_{21}] = E_{11} - E_{22} \mapsto [E_{12}, E_{11} - E_{22}] = -2E_{12} \mapsto [E_{12}, -2E_{12}] = 0.
$$

Demek ki karakteristik $2$ değilken $(\operatorname{ad} x)^2 \ne 0$'dır ve, lemmanın $2n - 1 = 3$ ile söylediği gibi, $(\operatorname{ad} x)^3 = 0$'dır.
:::

Lemmanın karşıtı doğru değildir. $\mathfrak{gl}(V)$'nin $I$ birim elemanı için $\operatorname{ad} I = 0$'dır, ama $V \ne 0$ için $I$ nilpotent değildir.

::: check chk:nsol-nilpotent
1. Tabanı $x, y$ olan ve $[x, y] = y$ koşulunu sağlayan cebirin alt merkezî serisini bulun. Cebir nilpotent midir?
2. $E_{11} - E_{22}$, $\mathfrak{b}_2$'nin bir ad-nilpotent elemanı mıdır?
3. $\mathfrak{gl}_2$'nin ad-nilpotent olan ama nilpotent olmayan bir elemanını verin.
:::

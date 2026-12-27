---
title: "Frobenius ve Verschiebung"
source: content/T5-local-fields/09-witt-vectors/04-lwit-frobenius.md
source_hash: "4340a598"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x$'in hayalet bileşenleri bir dizi oluşturur. Onu bir konum kaydırırsak ne olur? Sağa kaydırma da sola kaydırma da $W(A)$ üzerindeki işlemlerden gelir.

::: definition def:lwit-verschiebung (Verschiebung)
**Verschiebung** şu dönüşümdür:
$$ V: W(A) \to W(A) , \qquad V(x_0, x_1, x_2, \ldots) = (0, x_0, x_1, \ldots) . $$ {#eq:lwit-verschiebung}
:::

::: lean def:lwit-verschiebung
:::

Sözcük Almancadır ve “kaydırma” demektir. Şunlar geçerlidir:
$$ w_0(Vx) = 0 , \qquad w_n(Vx) = \sum_{i = 1}^{n} p^ix_{i - 1}^{p^{n - i}} = p\,w_{n - 1}(x) \quad (n \geq 1) . $$ {#eq:lwit-ghost-v}
Sola kaydırma için $w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1})$ olan $f_n$ polinomları gerekir.

::: lemma lem:lwit-frobenius (Frobenius'un polinomları) {lean="none: Mathlib has the Frobenius polynomials, but not their uniqueness and their first terms"}
Şunu sağlayan tam olarak bir $f_n \in \mathbb{Z}[X_0, \dots, X_{n + 1}]$, $n \geq 0$, polinom dizisi vardır:
$$ w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1}) \qquad \text{bütün değerler için: } n \geq 0 . $$ {#eq:lwit-frobenius-polynomials}
$f_0 = X_0^p + pX_1$'dir ve bütün $n$'ler için $f_n \equiv X_n^p \pmod p$'dir.
:::

::: proof
$R = \mathbb{Z}[X_0, X_1, \ldots]$ olsun ve $\varphi(X_i) = X_i^p$ olan $\varphi$ homomorfizmasını alalım. $u_n = w_{n + 1}(X_0, \dots, X_{n + 1})$ için @eq:lwit-recursion indirgeme bağıntısı $p^{n + 1}$ modülünde, dolayısıyla $p^n$ modülünde de $u_n \equiv \varphi(u_{n - 1})$ verir. Buradan @lem:lwit-dwork ile $f_n$'ler elde edilir. @thm:lwit-integral teoremindeki gibi, $f_n$'de yalnızca $X_0, \dots, X_{n + 1}$ bulunur.

@eq:lwit-recursion gereğince $p^{n + 1}$ modülünde $w_n(f_0, \dots, f_n) = w_{n + 1}(X_0, \dots, X_{n + 1}) \equiv w_n(X_0^p, \dots, X_n^p)$'dir. $i < n$ için $p$ modülünde $f_i \equiv X_i^p$ olduğunu varsayın. O zaman @lem:lwit-congruence gereğince $i < n$ için $p^{n + 1}$ modülünde $p^if_i^{p^{n - i}} \equiv p^i(X_i^p)^{p^{n - i}}$'dir. Kalan terimler $p^{n + 1}$ modülünde $p^nf_n \equiv p^nX_n^p$ verir ve böylece $p$ modülünde $f_n \equiv X_n^p$ olur.
:::

$F(x) = (f_0(x), f_1(x), \ldots)$ olan $F: W(A) \to W(A)$ dönüşümüne $W(A)$'nın *Frobenius'u* denir. Demek ki $w_n(Fx) = w_{n + 1}(x)$'tir. $a \in A$ için şunu yazıyoruz:
$$ [a] = (a, 0, 0, \ldots) \in W(A) , \qquad w_n([a]) = a^{p^n} . $$ {#eq:lwit-teichmuller}
$W(\mathbb{F}_p) = \mathbb{Z}_p$ için bunun Teichmüller temsilcisi olduğunu daha sonra göreceğiz.

::: proposition prop:lwit-frobenius (F, V ve [a] için kurallar) {lean="none: this library has stated only two of the rules in part 2"}
$A$ bir halka, $x, y \in W(A)$ ve $a, b \in A$ olsun.

1. $F$ bir halka homomorfizmasıdır, $V$ ise toplamsal grupların bir homomorfizmasıdır. İkisi de her $h$ halka homomorfizması için $W(h)$ ile değişmelidir.
2. $F(Vx) = px$, $V(F(x)y) = x\,V(y)$ ve $V(x)V(y) = p\,V(xy)$'dir.
3. $[ab] = [a][b]$, $F([a]) = [a^p]$ ve $[a]\,(x_0, x_1, x_2, \ldots) = (ax_0, \, a^px_1, \, a^{p^2}x_2, \ldots)$'dir.
4. Her $n \geq 1$ için $x = (x_0, \dots, x_{n - 1}, 0, 0, \ldots) + V^n(x_n, x_{n + 1}, \ldots)$'dir ve şu geçerlidir:
$$ x = [x_0] + V[x_1] + \dots + V^{n - 1}[x_{n - 1}] + V^n(x_n, x_{n + 1}, \ldots) . $$ {#eq:lwit-expansion}
5. $pA = 0$ olsun. O zaman $F(x) = (x_0^p, x_1^p, x_2^p, \ldots)$ ve $FV = VF = p$'dir. Demek ki şu geçerlidir:
$$ px = (0, x_0^p, x_1^p, x_2^p, \ldots) . $$ {#eq:lwit-times-p}
:::

::: proof
$F$ ve $V$ dönüşümleri, bileşenlerin tam sayı katsayılı polinomlarıyla verilir, dolayısıyla $W(h)$ ile değişmelidirler. @thm:lwit-ring teoreminin ispatındaki gibi, 1-4. maddeleri, $x$ ve $y$'nin bileşenleri ile $a, b$ elemanlarının değişken olduğu, $\mathbb{Z}$ üzerindeki bir $A$ polinom halkası için ispatlamak yeterlidir. Orada $w$ birebirdir ve iki tarafın hayalet bileşenlerini karşılaştırıyoruz.

$F$ için $w_n(Fx) = w_{n + 1}(x)$'tir ve $w_{n + 1}$ bir homomorfizmadır. $V$ için @eq:lwit-ghost-v eşitliğine bakın: sağ taraf $x$'e göre toplamsaldır. Bu, 1. maddeyi verir.

2\. maddede $w_n(FVx) = w_{n + 1}(Vx) = p\,w_n(x)$'tir. $V(F(x)y)$'nin ve $x\,V(y)$'nin hayalet bileşenleri $n = 0$ için $0$'dır, $n \geq 1$ için ise ikisi de $p\,w_n(x)w_{n - 1}(y)$'dir. $x$ yerine $Vx$ koyarak $V(x)V(y) = V(F(Vx)y) = V(pxy) = p\,V(xy)$ elde ederiz.

3\. maddede $w_n([a][b]) = a^{p^n}b^{p^n}$ ve $w_n(F[a]) = a^{p^{n + 1}}$'dir. Son formül şundan dolayı geçerlidir:
$$ a^{p^n}\sum_{i = 0}^{n} p^ix_i^{p^{n - i}} = \sum_{i = 0}^{n} p^i\big(a^{p^i}x_i\big)^{p^{n - i}} . $$

4\. maddede $x'$ birinci, $V^nx''$ ikinci vektör olsun. $m < n$ için $w_m(x') = w_m(x)$ ve $w_m(V^nx'') = 0$'dır. $m \geq n$ için $w_m(x') = \sum_{i < n} p^ix_i^{p^{m - i}}$ ve $w_m(V^nx'') = p^nw_{m - n}(x'') = \sum_{i = n}^{m} p^ix_i^{p^{m - i}}$'dir. Toplam $w_m(x)$'tir. Bunu $n = 1$ ile tekrar tekrar uyguluyor ve @eq:lwit-expansion eşitliğini elde ediyoruz.

5\. maddede $F$ için formül, $p$ modülünde $f_n \equiv X_n^p$ olmasından çıkar. $F(Vx)$ ve $V(Fx)$ vektörlerinin ikisinin de bileşenleri $0, x_0^p, x_1^p, \ldots$'dir ve 2. madde gereğince bu vektörler $px$'tir.
:::

@fig:lwit-frobenius iki dönüşümü, $p$ karakteristiğinde bileşenler üzerinde gösterir.

::: figure fig:lwit-frobenius {fig=t5-lwit-frobenius width=0.95}
$pA = 0$ olan bir halka için dönüşümler. Solda: $V$ her bileşeni bir konum sağa taşır ve ilk konuma $0$ koyar. Ortada: $F$ her bileşenin $p$-inci kuvvetini alır ve konumunu korur. Sağda: ikisi birlikte, hangi sırayla olursa olsun, $p$ ile çarpmadır.
:::

::: example ex:lwit-two-minus-one ($\mathbb{F}_2$ üzerinde 2 ve -1 vektörleri)
$W(\mathbb{F}_2)$'de $F$ birim dönüşümdür, çünkü $\mathbb{F}_2$'de $a^2 = a$'dır. Demek ki @eq:lwit-times-p, $2x = V(x)$ olduğunu söyler. $x = 1$ için bu şudur:
$$ 2 = (0, 1, 0, 0, \ldots) . $$
$y = -1 = (y_0, y_1, \ldots)$ olsun. O zaman $y = 1 + 2y = [1] + V(y)$'dir ve @prop:lwit-frobenius önermesinin 4. maddesi gereğince sağ taraf $(1, y_0, y_1, \ldots)$'dir. Bileşenleri karşılaştırıyoruz: $y_0 = 1$ ve $y_{i + 1} = y_i$. Demek ki şu geçerlidir:
$$ -1 = (1, 1, 1, \ldots) . $$
Bu, $\mathbb{Z}_2$'deki $-1 = 1 + 2 + 4 + \cdots$ ile uyuşur. Burada $-1 \neq [-1]$ olduğuna dikkat edin, çünkü $[-1] = [1] = 1$'dir.
:::

::: pitfall pit:lwit-minus (p = 2 için işaret)
Tek sayı olan $p$ için $W(A)$'da $-x = (-x_0, -x_1, \ldots)$ ve $-[a] = [-a]$'dır. $p = 2$ için iki kural da genel olarak yanlıştır. $W(\mathbb{Z})$'de $[-1]$'in hayalet bileşenleri $-1, 1, 1, 1, \ldots$, $-1$'inkiler ise $-1, -1, -1, \ldots$'dir.
:::

::: pitfall pit:lwit-vf (VF = p ne zaman geçerlidir?)
$FV = p$ her $A$ halkası için geçerlidir. Ama $VF = p$ yalnızca $pA = 0$ ise geçerlidir. Gerçekten, $VF(1) = V(1) = (0, 1, 0, \ldots)$'in ilk bileşeni $0$'dır, $p = p \cdot 1$'in ilk bileşeni ise $w_0(p) = p$'dir.
:::

## $V^nW(A)$ idealleri

@eq:lwit-expansion gereğince $V^nW(A)$'daki vektörler, $x_0 = \dots = x_{n - 1} = 0$ olanlardır. Bu, $W(A) \to W_n(A)$'nın çekirdeğidir. Demek ki
$$ W(A) \supseteq VW(A) \supseteq V^2W(A) \supseteq \cdots , \qquad W(A)/V^nW(A) \cong W_n(A) $$ {#eq:lwit-ideals}
kesişimi $0$ olan bir idealler zinciridir. $V^nW(A)/V^{n + 1}W(A)$ bölümü, $V^nx \mapsto x_0$ ile, $A$'nın toplamsal grubuna izomorftur. @fig:lwit-ring zinciri gösterir.

::: figure fig:lwit-ring {fig=t5-lwit-ring width=0.95}
$n = 0, 1, 2, 3$ için iç içe kutular olarak $V^nW(A)$ idealleri. Her adımın bölümü, toplamsal bir grup olarak $A$'dır. Ayraçlar, $W_1(A) = A$, $W_2(A)$ ve $W_3(A)$ halkalarını $W(A)$'nın bölümleri olarak gösterir.
:::

$V^nW(A)/V^{n + 1}W(A)$ bölümü üzerinde $x \in W(A)$ ile çarpma, genel olarak $x_0$ ile çarpma değildir. $x\,V^n(y) = V^n(F^n(x)y)$'den, bunun $w_n(x)$ ile çarpma olduğunu görürüz; $pA = 0$ ise $w_n(x)$, $x_0^{p^n}$'dir.

@eq:lwit-expansion diliyle her vektör $x = \sum_{i \geq 0} V^i[x_i]$'dir. Toplam sonsuzdur ve şu demektir: her $n$ için $x$ ile $i = n - 1$'e kadar olan kısmi toplamın farkı $V^nW(A)$'nın bir elemanıdır.

::: check chk:lwit-frobenius
1. $W(\mathbb{F}_p)$'de $V(1)$, $V(1)^2$ ve $pV(1)$'i hesaplayın.
2. $p = 3$ olsun. $W(\mathbb{F}_3)$'te $3$'ün ve $9$'un bileşenlerini, $W(\mathbb{Z})$'de $3$'ün ilk iki bileşenini bulun.
3. $V$'nin her $A$ için birebir olduğunu gösterin. $pA = 0$ ise $F$ ne zaman birebirdir?
:::

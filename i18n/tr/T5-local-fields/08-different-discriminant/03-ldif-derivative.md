---
title: "Türev"
source: content/T5-local-fields/08-different-discriminant/03-ldif-derivative.md
source_hash: "a3a8c7c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Diferentin adı köklerin farklarından gelir. Bir $K$ sayı cisminde $\mathcal{O}_K = \mathbb{Z}[a]$ için diferenti $f'(a)$ üretir; burada $f$, $a$'nın minimal polinomudur (@prop:ramk-different-derivative). Yerel durumda bu daha da iyidir, çünkü hemen hemen bütün durumlarda tek bir üreteç yeter.

::: proposition prop:ldif-derivative (Diferent ve türev)
$L = K(x)$ olmak üzere $x \in \mathcal{O}_L$ olsun ve $g(X)$, $x$'in $K$ üzerindeki minimal polinomu olsun.

1. Her zaman $g'(x) \in \mathfrak{D}_{L/K}$'dir.
2. $\mathfrak{D}_{L/K} = g'(x)\mathcal{O}_L$ ancak ve ancak $\mathcal{O}_L = \mathcal{O}_K[x]$ ise geçerlidir.
:::

::: proof
$\mathcal{O}_K$ üzerinde $1, x, \dots, x^{n - 1}$ tabanıyla $R = \mathcal{O}_K[x]$ ve $0 \leq j < n$ için $v_j = \frac{x^j}{g'(x)}$ olsun. $g(X)$'in kökleri farklıdır, çünkü $L/K$ ayrılabilirdir. Demek ki @eq:ramk-euler içindeki basit kesirlerle hesap burada geçerlidir: $\operatorname{Tr}_{L/K}(x^iv_j)$, $i + j < n - 1$ için $0$'dır, $i + j = n - 1$ için $1$'dir ve $i + j \geq n$ için $\mathcal{O}_K$'dedir. Bu izlerin matrisinin elemanları $\mathcal{O}_K$'dedir ve determinantı $\pm1$'dir. $R^\vee$, $\operatorname{Tr}_{L/K}(yR) \subseteq \mathcal{O}_K$ olan $y \in L$'lerin kümesi olsun. @prop:ramk-different-derivative ispatındaki gibi, $v_j$'lerin $R^\vee$'nin bir tabanı olduğu çıkar. Demek ki
$$ R^\vee = g'(x)^{-1}R . $$ {#eq:ldif-dual-order}

*Madde 1.* $R \subseteq \mathcal{O}_L$'den $\mathcal{O}_L^\vee \subseteq R^\vee = g'(x)^{-1}R \subseteq g'(x)^{-1}\mathcal{O}_L$ elde ederiz. Demek ki $g'(x)\mathcal{O}_L^\vee \subseteq \mathcal{O}_L$'dir ve bu, $g'(x) \in \mathfrak{D}_{L/K}$ demektir.

*Madde 2.* $R = \mathcal{O}_L$ ise @eq:ldif-dual-order, $\mathcal{O}_L^\vee = g'(x)^{-1}\mathcal{O}_L$'dir. Tersine $\mathfrak{D}_{L/K} = g'(x)\mathcal{O}_L$ olsun. O zaman $g'(x)^{-1}\mathcal{O}_L = \mathcal{O}_L^\vee \subseteq g'(x)^{-1}R$ ve dolayısıyla $\mathcal{O}_L \subseteq R$'dir.
:::

::: lean prop:ldif-derivative
:::

$\ell/k$ ayrılabilir ise @thm:lrmg-monogenic gereğince $\mathcal{O}_L = \mathcal{O}_K[x]$ olan bir $x$ vardır. Demek ki tek bir türev diferenti hesaplar. Bir yerel cisim için bu her zaman olanaklıdır. $x = x_1, x_2, \dots, x_n$, $g(X)$'in $\bar K$'deki kökleri olsun. O zaman $g'(x) = \prod_{i \geq 2}(x - x_i)$'dir ve
$$ d(L/K) = v_L(g'(x)) = \sum_{i = 2}^n v_L(x - x_i) . $$ {#eq:ldif-distances}
Üretecin eşlenikleri ona yakınsa $d(L/K)$ üssü büyüktür.

::: example ex:ldif-zeta-nine (Dokuzuncu birim kökler)
$\zeta$'nın mertebesi $9$ olmak üzere $L = \mathbb{Q}_3(\zeta)$ olsun. @thm:lunr-cyclotomic gereğince $\mathcal{O}_L = \mathbb{Z}_3[\zeta]$'dır. Minimal polinom $g(X) = X^6 + X^3 + 1$'dir. Demek ki
$$ g'(\zeta) = 6\zeta^5 + 3\zeta^2 = 3\zeta^2(2\zeta^3 + 1) . $$
Burada $(2\zeta^3 + 1)^2 = 4\zeta^6 + 4\zeta^3 + 1 = -3$'tür. $v_L(3) = 6$ olduğundan $d(L/\mathbb{Q}_3) = 6 + 3 = 9$ ve $\mathfrak{d}_{L/\mathbb{Q}_3} = 3^9\mathbb{Z}_3$ elde ederiz.

Uzaklıklar aynı sayıyı verir. $a = 2, 5, 8$ için $\zeta - \zeta^a$ farkının değerlemesi $1$, $a = 4, 7$ için $3$'tür (@ex:lrmg-zeta-nine, @fig:ldif-derivative). Toplam $1 + 1 + 1 + 3 + 3 = 9$'dur.
:::

::: figure fig:ldif-derivative {fig=t5-ldif-derivative width=0.95}
$\mathbb{Q}_3$ üzerinde mertebesi $9$ olan $\zeta$ için ve $\mathbb{Q}_2$ üzerinde mertebesi $8$ olan $\zeta$ için, $\zeta$'dan eşleniklerine uzaklıklar. Daha küçük bir diskteki eşlenik $\zeta$'ya daha yakındır. Sayılar farkların değerlemeleridir. Toplamları olan $9$ ve $8$, diferentin üsleridir.
:::

::: example ex:ldif-seven-quadratic ($\mathbb{Q}_2$'nin kuadratik genişlemeleri)
Üreteçler ve polinomları @sec:lunr-opening kısmının tablosundadır. $x^2 - x - 1$ için $\omega$ kökündeki türev $2\omega - 1 = \sqrt5$'tir ve bir birimdir. Demek ki $\mathbb{Q}_2(\sqrt5)$'in üssü $0$'dır. $c = 3$ ve $c = 7$ için $x^2 - c$'nin türevi $2\sqrt c$'dir ve değerlemesi $2$'dir. $c = 2, 6, 10, 14$ için de $2\sqrt c$'dir, ama şimdi $\sqrt c$ bir yerel üreteçtir ve değerleme $3$'tür. Demek ki yedi cismin üsleri şunlardır:
$$ 0, \quad 2, 2, \quad 3, 3, 3, 3 . $$
Bütün durumlarda $f \cdot d$, polinomun diskriminantının üssüdür.

$x^2 - 5$ polinomunun $\sqrt5$ kökündeki türevi $2\sqrt5$'tir ve dallanmamış cisimdeki değerlemesi $1$'dir. Demek ki bu, $\mathfrak{D} = \mathcal{O}_L$'nin, üreteç olmayan bir elemanıdır. Önermenin 2. maddesi gereğince $\mathbb{Z}_2[\sqrt5]$, $\mathcal{O}_L$ halkasının tamamı değildir.
:::

## Diferent ne zaman aşikârdır?

Sıradaki teorem, Dedekind'in, bir asalın ancak ve ancak diskriminantı bölüyorsa dallandığı teoreminin yerel biçimidir (@thm:ramk-discriminant). $\ell/k$ üzerine bir varsayım gerektirmez, çünkü *dallanmamış*, $e = 1$ ve $\ell/k$'nin ayrılabilir olması demektir.

::: theorem thm:ldif-unramified (Dallanmamış genişlemeler)
Sonlu ayrılabilir bir $L/K$ genişlemesi için şu ifadeler denktir: $L/K$ dallanmamıştır; $d(L/K) = 0$; $\mathfrak{d}_{L/K} = \mathcal{O}_K$.
:::

::: proof
Son iki ifade, @prop:ldif-rules önermesinin 1. maddesi gereğince denktir.

$V = \mathcal{O}_L/\pi\mathcal{O}_L$ olsun. Bu, $k$ üzerinde boyutu $n$ olan bir vektör uzayı ve bir halkadır. $x \in \mathcal{O}_L$ için $x$ ile çarpmanın, $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanındaki matrisi, $\pi$ modülünde, $V$ üzerinde $\bar x$ sınıfıyla çarpmanın matrisi olur. Demek ki $\operatorname{Tr}_{L/K}(x)$'in sınıfı bu çarpmanın $\operatorname{Tr}_V(\bar x)$ izidir. O hâlde $\mathfrak{d}_{L/K} = \mathcal{O}_K$ ancak ve ancak $V$ üzerindeki $\operatorname{Tr}_V(yz)$ formu dejenere değilse geçerlidir.

*$e > 1$ olsun.* $\Pi$'nin $y$ sınıfı $V$'de $0$ değildir ve $y^e = 0$'dır. Demek ki her $z \in V$ için $yz$ ile çarpma nilpotenttir ve izi $0$'dır. Form dejeneredir.

*$e = 1$ olsun.* O zaman $V = \ell$'dir. $\ell/k$ ayrılabilir ise A7, @lem:intx-trace-form gereğince form dejenere değildir. Şimdi $\ell/k$, $p$ karakteristiğinde ayrılmaz olsun. Her $y \in \ell$'nin izinin $0$ olduğunu gösteriyoruz. Bu iz, $[\ell : k(y)]$ ile $y$'nin $k(y)/k$ için izinin çarpımıdır. $y$, $k$ üzerinde ayrılabilir ise $\ell/k(y)$ ayrılmazdır ve $p$ onun derecesini böler. $y$, $k$ üzerinde ayrılabilir değilse minimal polinomu $X^p$'ye göre bir polinomdur. Demek ki ikinci katsayısı $0$'dır ve bu, izin negatifidir. O hâlde form $0$'dır.
:::

::: lean thm:ldif-unramified
:::

::: check chk:ldif-derivative
1. $L = \mathbb{Q}_5(\sqrt[3]5)$ için $d(L/\mathbb{Q}_5)$'i bir türevden bulun.
2. $\zeta$, mertebesi $p$ olan bir birim kök olsun. $d(\mathbb{Q}_p(\zeta)/\mathbb{Q}_p) = p - 2$ olduğunu @eq:ldif-distances ile gösterin.
3. $\mathbb{Q}_2$ üzerinde $x^2 + x + 1$ polinomunun ve $x^2 + 3$ polinomunun parçalanma cismi aynıdır. Bunların hangisi için türev diferenti üretir?
:::

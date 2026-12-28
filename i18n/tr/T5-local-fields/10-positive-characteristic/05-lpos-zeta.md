---
title: "Kesir olan bir zeta fonksiyonu"
source: content/T5-local-fields/10-positive-characteristic/05-lpos-zeta.md
source_hash: "19f3bfc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann'ın zeta fonksiyonu, bütün pozitif sayılar üzerinden bir toplamdır. Aynısını bütün monik polinomlarla yapıyoruz.

## Polinomlar halkasının zeta fonksiyonu

$\operatorname{Re}s > 1$ olan $s \in \mathbb{C}$ için, toplam bütün monik $a \in A$ üzerinden olmak üzere, $\zeta_A(s) = \sum_a \lvert a \rvert^{-s}$ olsun. Mutlak değer yalnızca $q^n$ değerlerini alır, dolayısıyla her şey $u = q^{-s}$'nin bir fonksiyonudur. Derecesi $n$ olan $q^n$ monik polinom vardır. Buradan $Z(u) = \sum_a u^{\deg a}$ ile şu çıkar:
$$ Z(u) = \sum_{n = 0}^\infty q^nu^n = \frac1{1 - qu} , \qquad \zeta_A(s) = \frac1{1 - q^{1 - s}} . $$ {#eq:lpos-zeta}
Tek türlü çarpanlama Euler çarpımını verir:
$$ Z(u) = \prod_P \frac1{1 - u^{\deg P}} . $$ {#eq:lpos-euler-product}
$u$'ya göre seriler olarak iki formül de yakınsaklık sorusu olmadan özdeşliktir, çünkü verilen bir derecede yalnızca sonlu sayıda $P$ vardır. Fonksiyonlar olarak $\lvert u \rvert < \frac1q$ için geçerlidirler.

Demek ki zeta fonksiyonunun, $u = \frac1q$'da yalnız bir kutbu vardır ve hiç sıfırı yoktur. Bu, asalların kesin bir sayımı için yeterlidir. $N_d$, derecesi $d$ olan monik indirgenemez polinomların sayısı olsun. İki formülün de $u\frac d{du}\log$'unu alıyoruz. Bu, $n \geq 1$ ile $\sum_n q^nu^n = \sum_d dN_d\sum_{k \geq 1} u^{dk}$ verir, yani şu geçerlidir:
$$ q^n = \sum_{d \mid n} d\,N_d . $$ {#eq:lpos-count}
$n = 2$ için $N_2 = \frac{q^2 - q}2$ elde ederiz. Genel olarak, en çok $\frac{2q^{n/2}}n$ hatayla $N_n = \frac{q^n}n$'dir (@chk:lpos-zeta). $\int_2^x \frac{ds}{\log s}$ ile karşılaştırıldığında $x$'e kadar olan asalların sayısı için Riemann hipotezi, en çok $\sqrt x\log x$'in sabit bir katı kadar bir hata verirdi.

## Bir kuadratik genişlemenin L-fonksiyonu

$q$ tek sayı olsun ve $g \in A$, derecesi $n \geq 1$ ve başkatsayısı $c$ olan karesiz bir polinom olsun. Yerlerin $F(\sqrt g)$'deki parçalanması tek bir fonksiyonun içindedir:
$$ L(u, g) = \sum_{a \text{ monik}} \left(\frac ga\right)u^{\deg a} = \prod_P \frac1{1 - \left(\frac gP\right)u^{\deg P}} . $$ {#eq:lpos-l}

::: proposition prop:lpos-zeta (L-fonksiyonu bir polinomdur) {lean="none: Mathlib has no L-functions of characters of polynomial rings"}
1. $L(u, g)$, $u$'nun, katsayıları tam sayı ve derecesi en çok $n - 1$ olan bir polinomudur.
2. $n$ çift sayıysa $1 - \chi(c)u$, $L(u, g)$'yi böler.
:::

::: proof
Monik bir $g_1$ polinomuyla $g = cg_1$ olsun ve $a$, derecesi $m$ olan monik bir polinom olsun. $a$ ve $g_1$'in ortak çarpanı yoksa @eq:lpos-constant ve @cor:lpos-jacobi gereğince şu geçerlidir:
$$ \left(\frac ga\right) = \chi(c)^m\left(\frac{g_1}a\right) = \chi(c)^m(-1)^{\frac{q - 1}2nm}\left(\frac a{g_1}\right) . $$ {#eq:lpos-flip}
Ortak bir çarpanları varsa iki taraf da $0$'dır. Demek ki $L(u, g)$'de $u^m$'nin katsayısı $\pm S_m$'dir; burada $S_m = \sum \left(\frac a{g_1}\right)$, derecesi $m$ olan monik $a$'lar üzerinden bir toplamdır.

*Madde 1.* $m \geq n$ olsun. $g_1$ modülündeki her sınıf, derecesi $m$ olan tam olarak $q^{m - n}$ monik polinom içerir. Demek ki $S_m$, $\left(\frac a{g_1}\right)$'in $g_1$ modülündeki bütün $a$ sınıfları üzerinden toplamının $q^{m - n}$ katıdır. Bu $T$ toplamının $0$ olduğunu gösteriyoruz. $P$, $g_1$'in bir asal çarpanı olsun. Çin kalan teoremi gereğince, $P$ modülünde bir kare olmayan ve $\frac{g_1}P$ modülünde $1$ olan bir $b$ vardır. Burada $g$'nin karesiz olduğunu kullanıyoruz. O zaman $\left(\frac b{g_1}\right) = -1$'dir. $b$ ile çarpma, $g_1$ modülündeki birimleri permüte eder. Demek ki $T = -T$ ve $T = 0$'dır.

*Madde 2.* $n$ çift sayı olsun. O zaman @eq:lpos-flip içindeki işaret $\chi(c)^m$'dir. Demek ki $\varepsilon = \chi(c)$ için $L(\varepsilon, g) = \sum_{m < n} S_m$'dir ve bu, $\left(\frac a{g_1}\right)$'in $\deg a < n$ olan bütün monik $a$'lar üzerinden toplamıdır. $g_1$ modülünde sıfırdan farklı her sınıf, böyle tam olarak bir $a$ ve bir $c' \in \mathbb{F}_q^\times$ ile $c'a$'dır ve $\left(\frac{c'}{g_1}\right) = \chi(c')^n = 1$'dir. Demek ki $T = (q - 1)L(\varepsilon, g)$'dir. $T = 0$ olduğundan $L(\varepsilon, g) = 0$'dır.
:::

2\. maddedeki çarpan $\infty$ yerine aittir. @prop:lpos-quadratic gereğince $\infty$, $\chi(c) = 1$ için parçalanır, $\chi(c) = -1$ için ise atıldır. Çarpan, Euler çarpımındaki, $\infty$'un çarpanıyla sadeleşirdi.

::: example ex:lpos-l-functions ($\mathbb{F}_3$ üzerinde iki L-fonksiyonu)
$q = 3$ olsun. 1. madde gereğince kübik bir $g$ için $L(u, g) = 1 + a_1u + a_2u^2$'dir. $a_1$ katsayısı, $x \in \mathbb{F}_3$ için $\chi(g(x))$'lerin toplamıdır, çünkü $\left(\frac g{t - x}\right) = \chi(g(x))$'tir. $a_2$ katsayısı dokuz polinom üzerinden bir toplamdır. Altısı iki doğrusal polinomun çarpımıdır, üçü indirgenemezdir. @ex:lpos-two-cubics örneğindeki sembolleri kullanıyoruz.

- $g_1 = t^3 - t$ için doğrusal polinomların bütün sembolleri $0$'dır ve derecesi $2$ olan indirgenemezlerin sembolü $1$'dir. Demek ki $L(u, g_1) = 1 + 3u^2$'dir.
- $g_2 = t^3 - t + 1$ için doğrusal olanların sembolü $1$, derecesi $2$ olanların sembolü $-1$'dir. Demek ki $a_1 = 3$ ve $a_2 = 6 - 3 = 3$'tür ve $L(u, g_2) = 1 + 3u + 3u^2$'dir.

Sıfırlar birinci durumda $\pm\frac i{\sqrt3}$, ikinci durumda $\frac{-3 \pm i\sqrt3}6$'dır. Dördünün de mutlak değeri $\frac1{\sqrt3}$'tür.
:::

$a_1$ katsayısı noktaları sayar. $y^2 = g(x)$ denkleminin her $x$ için $1 + \chi(g(x))$ tane $y$ çözümü vardır. Demek ki $\mathbb{F}_q^2$'de $q + a_1$ çözümü vardır: $g_1$ için üç, $g_2$ için altı.

Dört sıfırın hepsinin tek bir çember üzerinde olması rastlantı değildir. Weil bunun her zaman böyle olduğunu 1948'de ispatladı.

*İfade edildi, burada ispatlanmadı* [@weil1948b]. *$g$ karesiz ve derecesi $n \geq 1$ olsun. $L(u, g)$'nin $u \neq \pm1$ olan her $u$ sıfırı için $\lvert u \rvert = q^{-1/2}$'dir.*

$u = q^{-s}$ ile bu, $\operatorname{Re}s = \frac12$ olduğunu söyler. Demek ki Riemann hipotezi sağ sütunda bir teoremdir. Sol sütun için OpenAI'ın 11 Aralık 2026 tarihli bir ön baskısı, bir ispat öne sürüyor [@openai2026da]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz. @fig:lpos-zeta içinde birçok $g$ için sıfırlar vardır. Weil'in ispatı $y^2 = g(x)$ eğrisinin geometrisini kullanır. Derecesi $3$ olan polinomlar için @exr:lpos-weil-cubic, kesin yarıçapı daha zayıf bir kestirimden türetir. [@rosen2002] kitabında, yüzeylerin geometrisini gerektirmeyen bir ispat vardır.

::: figure fig:lpos-zeta {fig=t5-lpos-zeta width=0.95}
$\mathbb{F}_3$ üzerinde derecesi $3$ (solda) ve derecesi $5$ (sağda) olan bütün monik karesiz $g$'ler için $L(u, g)$'nin sıfırları. $18$ ve $162$ polinom vardır ve birçoğunun L-fonksiyonu aynıdır. Bütün sıfırlar, yarıçapı $3^{-1/2}$ olan çemberin üzerindedir. Noktalı çemberin yarıçapı $1$'dir.
:::

::: check chk:lpos-zeta
1. $q = 2$ için $N_3$ ve $N_4$'ü bulun ve derecesi $3$ olan polinomları listeleyin.
2. @eq:lpos-count ile $q^n - 2q^{n/2} \leq nN_n \leq q^n$ olduğunu gösterin. Özel olarak her $n$ için $N_n > 0$'dır.
3. $g = t$ için ve bir kare olmayan bir sabit olan $g = c$ için $L(u, g)$'yi hesaplayın. İkinci durumda @eq:lpos-l tanımı anlamlıdır, ama önerme uygulanmaz.
:::

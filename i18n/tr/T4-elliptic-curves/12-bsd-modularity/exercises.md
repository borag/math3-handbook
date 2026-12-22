---
title: "Alıştırmalar"
source: content/T4-elliptic-curves/12-bsd-modularity/exercises.md
source_hash: "644fe1b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bsdm-traces-37 {level=1}
$E$, $y^2 + y = x^3 - x$ eğrisi olsun. $E$'nin $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerindeki noktalarını sayın ve $a_2$, $a_3$, $a_5$ ile @eq:bsdm-partial-product çarpımının $N_p/p$ çarpanlarını bulun.
:::

::: exercise exr:bsdm-conductor-32 {level=1}
$E$, $y^2 = x^3 - x$ eğrisi olsun. (a) $\Delta$ ve $c_4$'ü bulun ve 2'nin tek kötü asal olduğunu gösterin. (b) Denklemin neden 2'de minimal olduğunu açıklayın. (c) 2'deki indirgemenin toplamsal olduğunu, dolayısıyla $E$'nin yarı kararlı olmadığını gösterin. (d) Tate algoritması gereğince kondüktör $32$'dir [@cremona1997]. Bu, @def:bsdm-conductor tanımının hangi parçasını kullanır?
:::

::: exercise exr:bsdm-frey-odd {level=1}
@fig:bsdm-frey içindeki $A = 3$, $B = 5$ örnek değerlerini, yani $C = 8$'i ve $y^2 = x(x - 3)(x + 5)$ eğrisini alın. $\Delta$ ve $c_4$'ü bulun. @prop:bsdm-frey-discriminant önermesinin (b) maddesindeki gibi, 3'teki ve 5'teki indirgemenin çarpımsal olduğunu gösterin.
:::

::: exercise exr:bsdm-lean-flt-four {level=1 lean=true}
Mathlib, `FermatLastTheoremFor 4` ifadesini `fermatLastTheoremFour` adıyla ispatlar. Bunu kullanarak, sıfırdan farklı $a$, $b$, $c$ doğal sayıları için ve sonra sıfırdan farklı tam sayılar için $a^4 + b^4 \ne c^4$ olduğunu Lean'de ispatlayın. Bu, @thm:bsdm-flt ispatının hangi parçasını kapsar?
:::

::: exercise exr:bsdm-gamma0-cosets {level=1}
(a) $\Gamma_0(2)$'nin $\mathrm{SL}_2(\mathbb{Z})$ içindeki indeksinin 3 olduğunu, yan küme temsilcilerinin $I$, $S$ ve $ST$ olduğunu gösterin. (b) $\Gamma_0(11)$-yan kümesi $\begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}$ matrisini içeren $I$ ya da $ST^j$, $-5 \le j \le 5$, temsilcisini bulun.
:::

::: exercise exr:bsdm-parity {level=1}
$w(E) = -1$ olsun. @eq:bsdm-functional-equation içinde $s = 1$ alın ve $L(E, 1) = 0$ olduğunu çıkarın. O zaman zayıf biçim $E(\mathbb{Q})$ hakkında ne öngörür?
:::

::: exercise exr:bsdm-local-37 {level=2}
37a için 37'deki indirgeme parçalanmayan çarpımsaldır. (a) 37'deki yerel çarpanın $(1 + 37^{-s})^{-1}$ olduğunu ve $a_{37^k} = (-1)^k$ olduğunu gösterin. (b) $a_{74}$ ve $a_{111}$ sayılarını bulun. (c) $y^2 + y = x^3 - x$ eğrisinin 37'deki indirgemesinin, düğüm de sayıldığında, $\mathbb{F}_{37}$ üzerinde tam 39 noktası olduğunu, noktaları listelemeden gösterin.
:::

::: exercise exr:bsdm-level-eleven-ten {level=2}
(a) $q(1 - q)^2(1 - q^2)^2 \cdots (1 - q^{10})^2$ çarpımını $q^{10}$'a kadar açın; burada $(1 - q^{11n})^2$ çarpanlarının etkisi yoktur. Katsayıların $1, -2, -1, 2, 1, 2, -2, 0, -2, -2$ olduğunu kontrol edin. (b) 11a3 için $a_2 = -2$, $a_3 = -1$, $a_5 = 1$ ve $a_7 = -2$ alın ve $n \le 10$ için $a_n$'leri @prop:bsdm-local-factor ile kurun. Karşılaştırın.
:::

::: exercise exr:bsdm-frey-disc {level=2}
$y^2 = x^3 + (B - A)x^2 - ABx$ için $b_2$, $b_4$, $b_6$ ve $b_8$'i, sonra $\Delta = -b_2^2b_8 - 8b_4^3 - 27b_6^2 + 9b_2b_4b_6$'yı hesaplayın. Kökleri kullanmadan $\Delta = 16A^2B^2(A + B)^2$ olduğunu gösterin ve bir Frey eğrisi için $\Delta = 16(abc)^{2p}$ olduğunu çıkarın.
:::

::: exercise exr:bsdm-root-number-six {level=2}
$E_6$, 6 kongrüent sayısına karşılık gelen ve kondüktörü $N = 576$ olan $y^2 = x^3 - 36x$ eğrisi olsun. (a) $P = (-3, 9)$ noktasının $E_6$ üzerinde olduğunu ve $x(2P) = 25/4$ olduğunu kontrol edin. Bölüm 3'ten, $P$'nin sonsuz mertebeli olduğunu çıkarın. (b) $E_6(\mathbb{Q})$ grubunun rankı 1'dir [@cremona1997]. Zayıf biçim ve @eq:bsdm-parity hangi kök numarasını öngörür? (c) Program $w = -1$ ve $L'(E_6, 1) = 1.902460049018$ bulur. Bu, (b) ile ve @thm:cnum-parity teoreminin $n \equiv 6 \pmod 8$ için kuralıyla tutarlı mıdır?
:::

::: exercise exr:bsdm-compute {level=2 compute=true}
`examples/T4/lseries` paketinin `Partial` fonksiyonunu kullanarak 11a3, 37a, 389a ve 5077a için $P_E(X)$'i $0 \le k \le 60$ olmak üzere 61 sınır $X = 10^{3 + k/20}$ için hesaplayın. $(\log\log X, \log P_E(X))$ noktalarına en küçük karelerle bir doğru uydurun ve eğimleri ranklarla karşılaştırın. Uydurmayı $4 \le k \le 12$ olmak üzere 9 sınır $X = 10^{k/4}$ için yineleyin. Hangi aralık ranklara daha yakın eğimler verir?
:::

::: exercise exr:bsdm-l-eleven {level=2}
11a3 için, $w = 1$ ve $e^{-2\pi/\sqrt{11}} = 0.1504008$ ile @eq:bsdm-l-one eşitliğini kullanarak $n \le 7$ terimlerinden $L(E, 1)$'i hesaplayın. Kısmi toplamları $\Omega_E/25 = 0.2538418609$ ile karşılaştırın. Kaç terim altı ondalık basamak verir?
:::

::: exercise exr:bsdm-convergence-product {level=3}
@eq:bsdm-l-function içindeki Euler çarpımının $\operatorname{Re} s > 3/2$ için yakınsadığının ikinci bir ispatını verin. (a) $x_p$, her asal için bir tane olmak üzere, $\sum_p |x_p| < \infty$ ve $x_p \ne -1$ olan karmaşık sayılar olsun. $X \to \infty$ iken $\prod_{p \le X}(1 + x_p)$ çarpımının sıfırdan farklı bir limite yakınsadığını gösterin. (b) $p$'deki yerel çarpanı $1 + x_p(s)$ olarak yazın ve $\sigma = \operatorname{Re} s > 3/2$ için $|x_p(s)| \le 8p^{1/2 - \sigma}$ olduğunu gösterin. (c) $\operatorname{Re} s > 3/2$ için $L(E, s) \ne 0$ olduğunu çıkarın.
:::

::: exercise exr:bsdm-frey-two {level=3}
@prop:bsdm-frey-discriminant önermesinin (c) maddesini ispatlayın. (a) @eq:bsdm-frey içinde $x = 4X$ ve $y = 8Y + 4X$ alın; $A \equiv 3 \pmod 4$ ve $32 \mid B$ iken denklemin, katsayıları tam sayı olan
$$ Y^2 + XY = X^3 + \frac{B - A - 1}{4}X^2 - \frac{AB}{16}X , $$
denklemine dönüştüğünü gösterin. (b) Yeni denklem için $\Delta' = (abc)^{2p}/2^8$ ve $c_4' = A^2 + AB + B^2$ olduğunu gösterin. (c) 2'deki indirgemenin çarpımsal ve kondüktörün $\prod_{q \mid abc} q$ olduğunu çıkarın.
:::

::: exercise exr:bsdm-local-factor-roots {level=3}
@prop:bsdm-local-factor içindeki sınırın ikinci bir ispatını verin. $p$ iyi bir asal olsun ve $1 - a_pT + pT^2 = (1 - \alpha T)(1 - \beta T)$ yazın. (a) $\alpha$ ve $\beta$'nın, $|\alpha| = |\beta| = \sqrt{p}$ olan karmaşık eşlenikler olduğunu gösterin. (b) $a_{p^k} = \sum_{i + j = k}\alpha^i\beta^j$ olduğunu gösterin ve $|a_{p^k}| \le (k + 1)p^{k/2}$ olduğunu çıkarın. (c) $a_{p^k} = (\alpha^{k + 1} - \beta^{k + 1})/(\alpha - \beta)$ olduğunu gösterin ve bunu $\sin((k + 1)\theta)$'lı formülle ilişkilendirin.
:::

::: exercise exr:bsdm-deduce-flt {level=3}
@thm:bsdm-flt ispatındaki indirgeme adımlarını tamamlayın. (a) $x^p + y^p = z^p$ denkleminin pozitif tam sayılardaki bir çözümünün, $\gcd(x, y, z) = 1$ olan bir çözüm verdiğini ve onun terimlerinin o zaman ikişer ikişer aralarında asal, tam olarak birinin çift olduğunu gösterin. (b) $p$'nin tek sayı olmasını kullanarak, normalleştirilmiş bir $(a, b, c)$ çözümü veren bir $(x, y, -z)$ permütasyonu ve ortak bir işaret bulun. (c) @prop:bsdm-frey-discriminant önermesinin $a$, $b$, $c$'nin pozitif olmasını hiç kullanmadığını kontrol edin. (d) @fig:bsdm-proof-map zincirini yazın ve her adımda kullanılan, kaynaktan alınmış sonucu belirtin.
:::

::: exercise exr:bsdm-birch1965 {level=4 source=birch1965}
Birch ve Swinnerton-Dyer $y^2 = x^3 - Dx$ eğrileriyle çalıştı [@birch1965]. (a) $p \equiv 3 \pmod 4$ ve $p \nmid 2D$ olsun. $x$'i $-x$ ile eşleyerek $N_p = p + 1$ olduğunu gösterin. (b) Böyle bir $p$'de @eq:bsdm-partial-product çarpanının her $D$ için $1 + 1/p$ olduğunu, dolayısıyla bu eğrileri birbirinden yalnızca $p \equiv 1 \pmod 4$ asallarının ayırdığını çıkarın. (c) $D = 1$ için program $L(E, 1) = 0.6555143886$ ve $\Omega_E = 5.2441151086$ verir. $L(E, 1)/\Omega_E$'yi hesaplayın. $\#E(\mathbb{Q})_{\mathrm{tors}} = 4$ ve $c_2 = 2$ ile [@cremona1997], @eq:bsdm-strong Ш'nin mertebesi için ne öngörür?
:::

::: exercise exr:bsdm-frey1986 {level=4 source=frey1986}
Frey, eğrilerinin diskriminantının kondüktörlerine göre çok büyük olacağını gördü [@frey1986]. (a) $p$'inci kuvvet olmamaları dışında normalleştirilmiş bir çözümün koşullarını sağlayan $A = 3$, $B = 32$, $C = 35$ sayılarını alın. @exr:bsdm-frey-two ile $y^2 = x(x - 3)(x + 32)$ eğrisinin $\Delta'$ minimal diskriminantını ve $N$ kondüktörünü bulun. $\log|\Delta'|/\log N$'yi hesaplayın. (b) $p \ge 5$ olan bir çözümün Frey eğrisi için $\log|\Delta'|/\log N \ge 2p - 8\log 2/\log 6$ olduğunu gösterin. (c) Szpiro, her eğrinin minimal diskriminantı için, $C_\varepsilon$ yalnızca $\varepsilon > 0$ sayısına bağlı olmak üzere, $|\Delta| \le C_\varepsilon N^{6 + \varepsilon}$ olduğu sanısını ileri sürdü. Sonsuz çoklukta $p$ asalı için çözüm olmasının bununla neden çelişeceğini açıklayın.
:::

## Konuşalım

1. @fig:bsdm-opening içindeki çarpımlar yakınsamaz, yine de sanıyı öngördüler. Neyi ölçerler?
2. @prop:bsdm-37-check on basamakta uyuşur. Kısım 12.6 rank 1'i zaten kapsadığına göre bu ne kadar kanıttır?
3. Öğretin: diskriminantı $16(abc)^{2p}$ olan bir eğrinin neden var olamayacağını, yalnızca Fermat'nın son teoreminin ifadesini bilen bir arkadaşınıza @fig:bsdm-proof-map ile açıklayın.
4. Proje: @fig:bsdm-ranks aramasını `Survey` ile $|a_4|, |a_6| \le 400$'e genişletin ve kondüktörü 1000'in altında ve rankı 2 olan hangi yeni sınıfların ortaya çıktığını bulun.

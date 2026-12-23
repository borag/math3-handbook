---
title: "Sınıf sayısı formülü"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/05-dzet-formula.md
source_hash: "9a22a39d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Normu $m$ olan ideallerin $a_m$ sayılarını bir Dirichlet serisine koyuyoruz. Son kısmın sayımı onun kutbunu verir ve bu, cildin dönüm noktasıdır.

## Bir cismin zeta fonksiyonu

::: definition def:dzet-zeta (Dedekind zeta fonksiyonu)
Bir $K$ sayı cisminin **Dedekind zeta fonksiyonu** (Dedekind zeta function) şu Dirichlet serisidir:
$$ \zeta_K(s) = \sum_{\mathfrak{a}} \frac{1}{(\operatorname{N}\mathfrak{a})^s} = \sum_{m=1}^{\infty} \frac{a_m}{m^s} , $$
burada $\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı ideallerini dolaşır ve $a_m$, normu $m$ olan ideallerin sayısıdır.
:::

::: lean def:dzet-zeta
:::

@thm:dzet-ideal-count gereğince bir $C'$ sabiti için $a_1 + \dots + a_m = I_K(m) \leq C'm$ olur. Demek ki seri $\operatorname{Re} s > 1$ için yakınsar ve $a_m \geq 0$ olduğundan mutlak yakınsar. $K = \mathbb{Q}$ için bu, $\zeta(s)$ zeta fonksiyonudur.

::: proposition prop:dzet-euler (Euler çarpımı) {lean="none: Mathlib has no Euler product over the prime ideals for the Dedekind zeta function, and the proof is long"}
$\operatorname{Re} s > 1$ için
$$ \zeta_K(s) = \prod_{\mathfrak{p}} \frac{1}{1 - (\operatorname{N}\mathfrak{p})^{-s}} , $$
olur; burada $\mathfrak{p}$, $\mathcal{O}_K$'nin sıfırdan farklı asal ideallerini dolaşır. Çarpım mutlak yakınsar ve $\zeta_K(s) \neq 0$'dır.
:::

@exr:dzet-euler ispatı ister. $\zeta(s)$ için olduğu gibi, çarpım, her idealin tek bir biçimde asal ideallerin çarpımı olduğunu tek bir satırda söyler. Tek bir $p$ asal sayısının üstündeki asal idealleri bir araya topluyoruz. Kalan sınıfı dereceleri $f_1, \dots, f_g$ ise birlikte şu çarpanı verirler:
$$ \prod_{i=1}^{g} \frac{1}{1 - p^{-f_is}} . $$ {#eq:dzet-local-factor}
Demek ki $\zeta_K$ fonksiyonu $f_i$ sayılarını bütün asallar için bir arada içerir. $e_i$ üsleri görünmez, ama $g$ ve $f_i$'ler görünür.

## Dönüm noktası

::: theorem thm:dzet-class-number-formula (Analitik sınıf sayısı formülü)
$K$, derecesi $n$ ve imzası $(r_1, r_2)$ olan bir sayı cismi olsun. $\zeta_K$ fonksiyonu $\operatorname{Re} s > 1 - \frac1n$ yarı düzlemi üzerinde meromorf bir fonksiyona genişler. Oradaki biricik kutbu $s = 1$'deki bir basit kutuptur ve şu geçerlidir:
$$ \lim_{s \to 1}\,(s - 1)\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2}h_KR_K}{w_K\sqrt{\lvert d_K\rvert}} . $$ {#eq:dzet-class-number-formula}
Buna **analitik sınıf sayısı formülü** (analytic class number formula) denir.
:::

::: proof
$\zeta_K$'nin ilk $m$ katsayısının toplamı $I_K(m)$'dir. @thm:dzet-ideal-count gereğince şu koşulu sağlayan bir $C$ sabiti vardır:
$$ \lvert I_K(m) - h_K\kappa_Km\rvert \leq C\,m^{1-1/n} \qquad \text{şu sayıların her biri için: } m \geq 1 . $$
Burada $0 \leq 1 - \frac1n < 1$'dir. Demek ki @thm:dzet-tauberian-easy, $c = h_K\kappa_K$ ve $b = 1 - \frac1n$ ile uygulanır. $h_K\kappa_K$ sayısı pozitiftir ve @eq:dzet-class-number-formula eşitliğinin sağ tarafıdır.
:::

::: lean thm:dzet-class-number-formula
:::

@fig:dzet-parts her çarpanın nereden geldiğini gösterir. Sol taraf asal ideallerden kurulur. Sağ taraf, cismin Bölüm 1-7'deki değişmezlerini içerir.

::: figure fig:dzet-parts {fig=t2-dzet-parts width=0.95}
$\zeta_K$'nin $s = 1$'deki rezidüsünün çarpanları, her biri anlamıyla ve bulunduğu bölümle birlikte.
:::

::: example ex:dzet-residues (Beş rezidü)
1. $K = \mathbb{Q}$ için $r_1 = 1$, $r_2 = 0$, $w_K = 2$ ve $h_K = R_K = d_K = 1$'dir. Rezidü, olması gerektiği gibi, $2/2 = 1$'dir.
2. Diskriminantı $d$ olan bir sanal kuadratik cisim için rezidü $\dfrac{2\pi h}{w\sqrt{\lvert d\rvert}}$'dir. Temel birimi $\varepsilon > 1$ olan bir gerçek kuadratik cisim için $\dfrac{4h\log\varepsilon}{2\sqrt d} = \dfrac{2h\log\varepsilon}{\sqrt d}$'dir.
3. $\mathbb{Q}(\sqrt5)$ için $\varepsilon = (1 + \sqrt5)/2$ ve $h = 1$'dir. Rezidü $2\log\varepsilon/\sqrt5 = 0.4304\ldots$'tür (@fig:dzet-pole).
4. $\mathbb{Q}(\sqrt{-23})$ için $h = 3$'tür ve rezidü $3\pi/\sqrt{23} = 1.965\ldots$'tir.
5. $\mathbb{Q}(\sqrt[3]7)$ için $h = 3$ (@ex:fcls-cbrt-7), $R_K = 2.441\ldots$ (@ex:unth-pure-cubics) ve $d_K = -1323$'tür. Rezidü $2\pi \cdot 3 \cdot 2.441\ldots/\sqrt{1323} = 1.265\ldots$'tir. $\mathbb{Q}(\sqrt[3]2)$ için $0.8146\ldots$'dır.
:::

::: figure fig:dzet-pole {fig=t2-dzet-pole width=0.8}
Gerçek $s > 1$ için $K = \mathbb{Q}(\sqrt5)$'in $\zeta_K(s)$ fonksiyonu ve $0.4304/(s - 1)$ eğrisi (kesikli). $s$, $1$'e yaklaştığında fark sınırlı kalır.
:::

## Formül ne yapabilir

Formül sınıf sayısını ve regülatörü birbirine bağlar. $h_KR_K$ çarpımı, hiçbir ideal sınıfı ve hiçbir birim gerektirmeyen bir limittir:
$$ h_KR_K = \frac{w_K\sqrt{\lvert d_K\rvert}}{2^{r_1}(2\pi)^{r_2}}\,\lim_{X \to \infty}\frac{I_K(X)}{X} . $$ {#eq:dzet-hr}
Bu, @thm:dzet-ideal-count teoreminden çıkar. $K$'nin birimlerini biliyorsak $h_K$'yi asalların parçalanışından buluruz.

::: example ex:dzet-cbrt7-class (Bir sayımdan $\mathbb{Q}(\sqrt[3]7)$'nin sınıf sayısı)
$R_K = 2.441\ldots$'i bildiğimizi, $h_K$'yi ise bilmediğimizi varsayın. Kalbur, $K = \mathbb{Q}(\sqrt[3]7)$ için $I_K(10^5) = 126\,490$ verir. Demek ki rezidü yaklaşık $1.2649$'dur ve @eq:dzet-hr, $h_K \approx \frac{\sqrt{1323}}{2\pi R_K} \cdot 1.2649 = 2.9997$ verir. Sınıf sayısı bir tam sayıdır, dolayısıyla $3$ olmalıdır ve bu, Bölüm 6 ile uyuşur. $X = 10^5$'teki hata için bir sınırımız olana kadar hesap bir ispat değildir. İspatımızın sınırı bunun için fazlasıyla zayıftır.
:::

::: pitfall pit:dzet-one-number (İki bilinmeyen için tek bir denklem)
Rezidü $h_KR_K$ çarpımını verir, iki çarpanı vermez. Bir sanal kuadratik cisim için $R_K = 1$'dir ve formül $h_K$'yi bulur. Bir gerçek kuadratik cisim için aynı çarpım, küçük bir birimle birlikte büyük bir sınıf sayısından ya da büyük bir birimle birlikte $1$ sınıf sayısından gelebilir. İkisini ayırmak için Bölüm 7'deki birimlere ya da en azından $R_K$'nin bir katına ihtiyacımız vardır.
:::

Öteki yönde de bir kullanım vardır. Cisim ne olursa olsun rezidü pozitiftir. Sonraki kısımda bu, asalların olanaklı olduğu her aritmetik dizide sonsuz sayıda asal verir.

::: check chk:dzet-formula
1. $\zeta_K$'nin rezidüsünü $K = \mathbb{Q}(i)$ ve $K = \mathbb{Q}(\sqrt2)$ için hesaplayın.
2. $K = \mathbb{Q}(i)$ ve $p = 2, 3, 5$ için @eq:dzet-local-factor çarpanını yazın.
3. $K$, $a^3 + a^2 - 2a - 1 = 0$ olan cisim olsun. Burada $d_K = 49$, $R_K = 0.525\ldots$ ve $h_K = 1$'dir. Rezidüyü bulun. Neden hiç $\pi$ içermez?
:::

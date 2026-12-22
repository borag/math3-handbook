---
title: Hemen her yerde ve $L^1$ uzaklığı
source: content/N3-real-analysis/13-lebesgue/05-leb-almost-everywhere.md
source_hash: "805e97d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lebesgue ölçütü, integrallenebilir bir fonksiyonun sıfır ölçülü bir küme dışında sürekli olduğunu söyler. Sıfır ölçülü kümeler integralleri değiştirmez, bu yüzden yalnızca böyle bir küme üzerinde bozulan özellikler için kısa bir ada sahip olmak işe yarar. Bu adla, basamak fonksiyonlarının limitlerinde neyin ters gittiğini de ifade edebiliriz.

## Hemen her yerde sağlanan özellikler

::: definition def:leb-almost-everywhere (Hemen her yerde)
$[a, b]$ aralığının $x$ noktalarına ait bir özellik, sağlanmadığı noktalar kümesi sıfır ölçülü ise **hemen her yerde** (almost everywhere) sağlanır; kısaca h.h.y. yazılır.
:::

::: lean def:leb-almost-everywhere
:::

Örneğin Dirichlet fonksiyonu ve Thomae fonksiyonu, rasyonel sayıların ölçüsü sıfır olduğu için hemen her yerde $0$'dır. $f$ ve $g$ fonksiyonları, $\{x : f(x) \ne g(x)\}$ kümesi sıfır ölçülü ise hemen her yerde eşittir. Bu dille @thm:leb-criterion şunu söyler: $[a, b]$ üzerinde sınırlı bir fonksiyon ancak ve ancak hemen her yerde sürekli ise Riemann integrallenebilirdir.

::: pitfall pit:leb-ae-continuity
$f$'nin hemen her yerde sürekli olduğu önermesi, $f$'nin sürekli bir fonksiyona hemen her yerde eşit olduğu önermesi değildir. Dirichlet fonksiyonu hemen her yerde $0$ fonksiyonuna eşittir ama hiçbir noktada sürekli değildir. $[0, 1]$ üzerindeki $\mathbf 1_{[1/2, 1]}$ basamak fonksiyonu $\frac12$ dışındaki her noktada süreklidir, ama hiçbir sürekli fonksiyon ona hemen her yerde eşit değildir.
:::

::: proposition prop:leb-ae-zero-integral (Sıfır ölçülü bir küme üzerindeki değişiklikler)
$f$, $[a, b]$ üzerinde Riemann integrallenebilir olsun ve hemen her yerde $f = 0$ olsun. O zaman $\int_a^b f = 0$ olur. Yani hemen her yerde eşit olan iki integrallenebilir fonksiyonun integrali aynıdır.
:::

::: proof
$P$ bir bölüntü olsun. $P$'nin her parçasının uzunluğu pozitiftir, bu yüzden sıfır ölçülü değildir (@thm:leb-interval-not-null). Dolayısıyla parça, $f = 0$ olan bir nokta içerir ve $f$'nin parça üzerindeki infimumu ile supremumu $m_i \le 0 \le M_i$ koşulunu sağlar. O zaman her $P$ için $L(f, P) \le 0 \le U(f, P)$ olur ve bütün alt ve üst toplamların arasında yer alan integral $0$'dır. İkinci önerme için birincisini $f - g$ fonksiyonuna uygulayın.
:::

::: lean prop:leb-ae-zero-integral
:::

$f$'nin integrallenebilir olduğu varsayımı atlanamaz: Dirichlet fonksiyonu hemen her yerde $0$'dır ve Riemann integrali yoktur. Riemann integrali sıfır ölçülü kümeleri değerde yok sayar, ama onları fonksiyonun integrallenebilirliği yoluyla görür.

## Basamak fonksiyonları ve $L^1$ uzaklığı

Lebesgue integralinin kurulduğu fonksiyonlar, N1'deki basamak fonksiyonlarıdır (@exr:ri-step-functions).

::: definition def:leb-step-function (Aralık üzerinde basamak fonksiyonu)
Bir $\varphi \colon [a, b] \to \mathbb{R}$ fonksiyonu için, her açık $(x_{i-1}, x_i)$ parçasındaki bütün $x$ noktalarında $\varphi(x) = c_i$ olacak biçimde bir $a = x_0 < \dots < x_m = b$ bölüntüsü ve $c_1, \dots, c_m$ sayıları varsa, $\varphi$'ye $[a, b]$ üzerinde bir **aralık üzerinde basamak fonksiyonu** (step function on an interval) denir. $\varphi(x_i)$ değerleri keyfîdir.
:::

::: lean def:leb-step-function
:::

Bir basamak fonksiyonu integrallenebilirdir ve $\int_a^b \varphi = \sum_i c_i (x_i - x_{i-1})$ olur. İki basamak fonksiyonunun toplamı, çarpımı, maksimumu $\varphi \vee \psi$ ve minimumu $\varphi \wedge \psi$ de basamak fonksiyonudur: iki bölüntünün ortak bir inceltmesini kullanın. Hemen her yerde eşit olan iki basamak fonksiyonu yalnızca sonlu sayıda noktada farklıdır, çünkü sıfır ölçülü bir küme hiçbir açık parça içermez.

$[a, b]$ üzerinde integrallenebilir $f$ ve $g$ fonksiyonları için şunu tanımlayın:
$$ d_1(f, g) = \int_a^b |f - g| . $$ {#eq:leb-d1}
Bu, @prop:cmpl-l1-incomplete içindeki uzaklıktır; şimdi bütün Riemann integrallenebilir fonksiyonların $\mathcal R[a, b]$ kümesi üzerinde ele alınıyor. Simetriktir ve üçgen eşitsizliğini sağlar, ama $d_1(f, g) = 0$ olması $f = g$ olmasını gerektirmez. @prop:leb-ae-zero-integral gereğince hemen her yerde $f = g$ ise $d_1(f, g) = 0$ olur. Karşıtı da doğrudur (@exr:leb-zero-integral). Yani $d_1$, hemen her yerde eşit olan fonksiyonların sınıfları üzerinde bir metriktir.

$C[0, 1]$ uzayı $d_1$ için tam değildir. Limitleri $C[0, 1]$'in dışına çıkar, ama @prop:cmpl-l1-incomplete ispatındaki limit hâlâ integrallenebilir olan bir basamak fonksiyonudur. Şişman Cantor kümesi, integrallenebilir fonksiyonların kendilerinin de tam olmadığını gösterir.

::: proposition prop:leb-l1-not-complete (Riemann integrallenebilir fonksiyonlar tam değildir)
$S_k$ şişman Cantor kümesinin aşamaları olmak üzere $\varphi_k = \mathbf 1_{S_k}$ olsun. O zaman $(\varphi_k)$, $[0, 1]$ üzerinde $d_1$ için bir Cauchy dizisidir ve $d_1(\varphi_k, g) \to 0$ olacak biçimde Riemann integrallenebilir bir $g$ fonksiyonu yoktur.
:::

::: proof
$l > k$ için $\varphi_l \le \varphi_k$ olur, bu yüzden @eq:leb-fat-length gereğince şu eşitlik geçerlidir:
$$ d_1(\varphi_k, \varphi_l) = \int_0^1 (\varphi_k - \varphi_l) = 2^{-k-1} - 2^{-l-1} < 2^{-k-1} . $$
Böylece dizi bir Cauchy dizisidir.

$g$ integrallenebilir olsun ve $d_1(\varphi_k, g) \to 0$ olduğunu varsayalım. $I$, $S$'nin kuruluşunda çıkarılan açık aralıklardan biri olsun ve $[c, d] \subseteq I$ alalım. Büyük $k$ için $\varphi_k$ fonksiyonu $I$ üzerinde $0$'dır, bu yüzden $\int_c^d |g| \le d_1(\varphi_k, g) \to 0$ olur. O zaman $(c, d)$ aralığında $g$'nin sürekli olduğu her noktada $g = 0$ olur: böyle bir noktada $g(x) \ne 0$ ise $x$ çevresindeki bir aralıkta $|g| > |g(x)|/2$ olur ve $\int_c^d |g| > 0$ çıkar. Yani $[0, 1] \setminus S$ kümesinde $g$'nin sürekli olduğu her noktada $g = 0$ olur.

Şimdi $g$'nin sürekli olduğu bir $x \in S$ noktası alalım. $S$ hiçbir aralık içermediği için $x$ çevresindeki her aralık çıkarılmış bir aralıkla kesişir. Çıkarılmış bir aralık sıfır ölçülü değildir, bu yüzden $g$'nin sürekli olduğu noktalar içerir ve bu noktalarda $g = 0$ olur. Dolayısıyla $g(x)$ sıfırların bir limitidir ve $g(x) = 0$ olur.

Böylece $g$'nin sürekli olduğu her noktada $g = 0$ olur; @thm:leb-criterion gereğince bu, hemen her yerde $g = 0$ demektir. $|g|$ fonksiyonu integrallenebilirdir ve hemen her yerde $0$'dır, bu yüzden @prop:leb-ae-zero-integral gereğince $\int_0^1 |g| = 0$ olur. O zaman her $k$ için şu eşitsizlik geçerlidir:
$$ d_1(\varphi_k, g) \ge \int_0^1 \varphi_k - \int_0^1 |g| = \frac12 + 2^{-k-1} \ge \frac12 $$
Bu, $d_1(\varphi_k, g) \to 0$ ile çelişir.
:::

@fig:leb-l1-not-complete diziyi gösteriyor. Doğal limit $\mathbf 1_S$'dir ve integrali $\lim \int \varphi_k = \frac12$ olmalıdır. Bu fonksiyon Riemann integrallenebilir değildir (@prop:leb-fat-cantor). Bir sonraki kısımdaki Lebesgue integrali, gerçek sayıların rasyonellerin Cauchy dizilerinin limitlerini tamamlaması gibi, bu tür limitleri tamamlar.

::: figure fig:leb-l1-not-complete {fig=n3-leb-l1-not-complete width=0.85}
(a) $\varphi_2 = \mathbf 1_{S_2}$ basamak fonksiyonu ve gölgeli olarak $\varphi_2$ ile $\varphi_3$ arasındaki bölge. Alanı $d_1(\varphi_2, \varphi_3) = 2^{-3} - 2^{-4}$, $3$. aşamada çıkarılan uzunluktur. (b) $k = 0, \dots, 8$ için $\int_0^1 \varphi_k = \frac12 + 2^{-k-1}$ integralleri. $\frac12$'ye azalarak yakınsarlar, ama $d_1$ uzaklığında bu dizinin limiti olan ve integrali $\frac12$ olan hiçbir Riemann integrallenebilir fonksiyon yoktur.
:::

::: check chk:leb-almost-everywhere
1. $0$ noktasında değeri $0$ olan $x \mapsto \sin(1/x)$ fonksiyonu, $[0, 1]$ üzerinde sürekli bir fonksiyona hemen her yerde eşit midir?
2. $\varphi$, $\varphi \ge 0$ ve $\int_a^b \varphi = 0$ olan bir basamak fonksiyonu olsun. $\varphi$'nin sonlu sayıda nokta dışında $0$ olduğunu gösterin.
3. @prop:leb-l1-not-complete içindeki dizi için $d_1(\varphi_0, \varphi_k)$ değerini hesaplayın.
:::

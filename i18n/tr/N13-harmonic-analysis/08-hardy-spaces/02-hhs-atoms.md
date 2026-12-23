---
title: "Atomlar"
source: content/N13-harmonic-analysis/08-hardy-spaces/02-hhs-atoms.md
source_hash: "c8331d1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:hhs-atom (Atom) {lean="none: Mathlib has no atoms and no Hardy spaces of functions on the space"}
$\mathbb{R}^n$ üzerindeki ölçülebilir bir $a$ fonksiyonu için şunları sağlayan bir $Q$ küpü varsa $a$'ya **$H^1$ atomu** ($H^1$ atom) denir:

1. $Q$'nun dışında $a = 0$'dır;
2. hemen her yerde $|a| \le \frac{1}{|Q|}$'dur;
3. $\int a \, dx = 0$'dır.
:::

Demek ki her atom için $\lVert a \rVert_1 \le 1$'dir. @fig:hhs-atoms üç atom gösteriyor.

::: figure fig:hhs-atoms {fig=n13-hhs-atoms width=0.95}
$[0, 1]$, $[2, 4]$ ve $[5, 9]$ aralıkları üzerinde üç $H^1$ atomu. Kesikli dikdörtgenler $\pm \frac{1}{|Q|}$ sınırlarını gösterir. Her birinin alanı $2$'dir.
:::

$a_1, a_2, \dots$ atomsa ve $\sum_j |c_j| < \infty$ ise $\sum_j c_j a_j$, $L^1(\mathbb{R}^n)$'de mutlak yakınsar. Bir fonksiyonun bu türden birçok gösterimi vardır, bu yüzden infimumu alırız.

::: definition def:hhs-hardy-space ($H^1$ uzayı) {lean="none: Mathlib has no Hardy spaces of functions on the space"}
$H^1(\mathbb{R}^n)$ **gerçek Hardy uzayı** (real Hardy space), serinin $L^1(\mathbb{R}^n)$'de yakınsadığı bütün
$$ f = \sum_{j=1}^\infty c_j a_j , \qquad a_j \text{ atom} , \quad c_j \in \mathbb{C} , \quad \sum_j |c_j| < \infty , $$ {#eq:hhs-decomposition}
fonksiyonlarının kümesidir. @eq:hhs-decomposition gösterimine $f$'nin bir **atomik ayrışım**ı (atomic decomposition) deriz. Norm $\lVert f \rVert_{H^1} = \inf \sum_j |c_j|$'dir; burada infimum $f$'nin sonlu ya da sonsuz bütün atomik ayrışımları üzerindendir.
:::

$f$ gerçekse $c_j a_j$'lerin gerçek kısımlarını alabiliriz. Her $\operatorname{Re}(c_j a_j)$, gerçek bir atomun $|c_j|$ katıdır, dolayısıyla gerçek fonksiyonlar için yalnızca gerçek atomlar ve gerçek $c_j$'ler gerekir.

::: proposition prop:hhs-complete ($H^1$ uzayı tamdır) {lean="none: new; Mathlib has no atomic Hardy space"}
1. $H^1(\mathbb{R}^n)$ bir Banach uzayıdır ve $f \in H^1$ için $\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$ ve $\int f \, dx = 0$'dır.
2. @eq:hhs-decomposition serisi $H^1$'de yakınsar. Demek ki atomların katlarının sonlu toplamları $H^1$'de yoğundur.
:::

::: proof
*Madde 1.* Her ayrışım için $\lVert f \rVert_1 \le \sum_j |c_j|$'dir, dolayısıyla $\lVert f \rVert_1 \le \lVert f \rVert_{H^1}$'dir. İntegral $L^1$ üzerinde süreklidir ve atomlar için $0$'dır. $\lVert f \rVert_{H^1} = 0$ ise $f = 0$'dır. İki ayrışım birlikte tek bir seri oluşturur ve bu, üçgen eşitsizliğini verir.

Tamlık için $\sum_i \lVert f_i \rVert_{H^1} < \infty$ olsun. @thm:nsp-absolute-series gereğince $\sum_i f_i$'nin $H^1$'de yakınsadığını göstermek yeter. Her $i$ için $\sum_j |c_{ij}| \le \lVert f_i \rVert_{H^1} + 2^{-i}$ olan bir $f_i = \sum_j c_{ij} a_{ij}$ ayrışımı seçin. $\sum_{i,j} |c_{ij}| < \infty$ olduğundan bütün $c_{ij} a_{ij}$ terimleri birlikte bir atomik ayrışım oluşturur. Bunun $f$ toplamı $H^1$'dedir ve $L^1$'de $f = \sum_i f_i$'dir. $f - \sum_{i \le m} f_i$ fonksiyonunun, $i > m$ olan terimlerden oluşan bir ayrışımı vardır. Demek ki normu en çok $\sum_{i > m} (\lVert f_i \rVert_{H^1} + 2^{-i}) \to 0$'dır.

*Madde 2.* Geri kalan $\sum_{j > m} c_j a_j$ bir atomik ayrışımdır, dolayısıyla normu en çok $\sum_{j > m} |c_j|$'dir.
:::

::: example ex:hhs-telescoping (Teleskopik bir toplam)
Doğru üzerinde $h_j = 2^{-j} \, 1_{[0, 2^j)}$ olsun. O zaman $h_j - h_{j+1}$, $[0, 2^j)$ üzerinde $2^{-j-1}$, $[2^j, 2^{j+1})$ üzerinde $-2^{-j-1}$'dir. Bu, $[0, 2^{j+1})$ üzerinde bir atomdur ve
$$ 1_{[0, 1)} - 2^{-m} \, 1_{[0, 2^m)} = \sum_{j=0}^{m-1} (h_j - h_{j+1}) $$ {#eq:hhs-telescoping}
$m$ atomun toplamıdır (@fig:hhs-telescoping). $N = 2^m - 1$ için $1_{[N, N+1)}$ bloğu, $1_{[0, 1)}$'in $[0, 2^m)$ içindeki ayna görüntüsüdür. Toplamın ayna görüntüsünü çıkarırız ve geniş blok götürülür. Demek ki $\lVert 1_{[0, 1)} - 1_{[N, N+1)} \rVert_{H^1} \le 2m = 2 \log_2 (N + 1)$'dir.
:::

::: figure fig:hhs-telescoping {fig=n13-hhs-telescoping width=0.95}
$1_{[0, 1)} - \frac18 1_{[0, 8)}$ fonksiyonu (sol üst) ve toplamları bu fonksiyon olan üç atom: $h_0 - h_1$, $h_1 - h_2$ ve $h_2 - h_3$.
:::

## Dyadik atomlar

Verilen bir fonksiyonun ne zaman böyle bir ayrışımı vardır? Sıradaki lemma bunu tek bir küpün içinde yanıtlar ve ispatı Kısım 8.4 için örnektir. $f \in L^1(Q)$ için $M_Q f(x)$, $x \in R$ olan bütün $R \in \mathcal{D}(Q)$'lar üzerinden $|f_R|$'nin supremumu olsun; burada $\mathcal{D}(Q)$, $Q$'nun dyadik küplerinin ailesidir (Kısım 7.3). Mutlak değer ortalamanın dışındadır, dolayısıyla $f_R$'de $f$'nin değerleri birbirini götürebilir.

::: lemma lem:hhs-dyadic (Tek bir küpteki atomlar) {lean="none: new; the dyadic case can go to the Lean file of the volume"}
$Q$ bir küp olsun ve $f \in L^1(\mathbb{R}^n)$, $\int f = 0$ ve $\int_Q M_Q f \, dx < \infty$ ile, $Q$'nun dışında $0$ olsun. O zaman $f = \sum_j c_j a_j$'dir; burada $a_j$'ler $\mathcal{D}(Q)$'nun küpleri üzerinde atomlardır ve
$$ \lVert f \rVert_{H^1} \le \sum_j |c_j| \le 6 \cdot 2^n \int_Q M_Q f \, dx . $$ {#eq:hhs-dyadic}
:::

Her $2^k$ yüksekliği için, $f$'nin bir ortalamasının fazla büyüdüğü küplerde $f$'nin yerine ortalamasını koyarız. Atomlar böyle iki fonksiyonun farklarıdır.

::: proof
$k \in \mathbb{Z}$ olsun. Şu özelliği taşıyan maksimal $R \in \mathcal{D}(Q)$ küplerini seçeriz: $|f_R| > 2^k$ ya da $R$'nin bir $R'$ alt küpü için $|f_{R'}| > 2^k$. $O_k$ bunların birleşimi olsun. $R \ne Q$ seçilmişse $R$'nin öncülünde bu özellik yoktur, dolayısıyla $|f_R| \le 2^k$'dir. $R = Q$ için bu geçerlidir, çünkü $f_Q = 0$'dır. Dolayısıyla seçilen her küpün, üzerinde $M_Q f > 2^k$ olan bir alt küpü vardır ve
$$ |O_k| \le 2^n \, |\{ M_Q f > 2^k \}| . $$ {#eq:hhs-open-sets}
Seçilen her $R$ üzerinde $g_k = f_R$, $O_k$'nin dışında $g_k = f$ olsun. $x \in Q \setminus O_k$ noktasında bütün $R \ni x$ küpleri için $|f_R| \le 2^k$'dir. Demek ki @prop:ldiff-nicely gereğince hemen her yerde $|g_k| \le 2^k$'dir.

*Atomlar.* $k + 1$ için özellik, $k$ için olanı gerektirir. Demek ki $k + 1$ için seçilen her küp, $k$ için seçilen bir $R$ küpünün içindedir. $O_k$'nin dışında $g_{k+1} = f = g_k$'dir. $R$ üzerinde hem $g_{k+1}$'in hem $g_k$'nin integrali $\int_R f$'dir, çünkü $f$'nin yerine $R$'nin içindeki küpler üzerindeki ortalamaları koyduk. Demek ki $(g_{k+1} - g_k) 1_R$'nin integrali $0$, sınırı $3 \cdot 2^k$'dir ve bu fonksiyon $R$ üzerindeki bir atomun $3 \cdot 2^k |R|$ katıdır.

*Katsayıların toplamı.* @eq:hhs-open-sets gereğince bu şudur:
$$ \sum_{k \in \mathbb{Z}} 3 \cdot 2^k |O_k| \le 3 \cdot 2^n \int_Q \sum_{k \, : \, 2^k < M_Q f(x)} 2^k \, dx \le 6 \cdot 2^n \int_Q M_Q f \, dx . $$

*Atomların toplamı.* Bütün bu atomların serisi $L^1$'de yakınsar ve $k$ üzerinden kısmi toplamları $g_{m+1} - g_{-m}$'dir. $|g_{-m}| \le 2^{-m}$'dir. Ayrıca @eq:hhs-open-sets gereğince $|O_m| \to 0$'dır ve $O_m$ kümeleri azalır, dolayısıyla hemen her yerde $g_{m+1} \to f$'dir. Buradan toplam $f$'dir.
:::

::: proposition prop:hhs-l2-atoms ($L^q$'daki atomlar) {lean="none: new; Mathlib has no atoms"}
$1 < q \le \infty$ olsun, $Q$ bir küp olsun ve $a \in L^q(\mathbb{R}^n)$, $\int a = 0$ ve $\lVert a \rVert_q \le |Q|^{1/q - 1}$ ile, $Q$'nun dışında $0$ olsun. O zaman $q' = \frac{q}{q - 1}$ olmak üzere $\lVert a \rVert_{H^1} \le 6 \cdot 2^n q'$'dür. Demek ki böyle fonksiyonların, $\sum |c_j| < \infty$ ile, toplamları aynı $H^1$ uzayını ve denk bir norm verir.
:::

@lem:hhs-dyadic gereğince yalnızca $M_Q a$'nın integralini sınırlamamız gerekir ve bunu @exr:hhs-l2-atoms yapar. Bu fonksiyonlara $L^q$ atomları deriz. Demek ki $q > 1$ olmak üzere, kompakt destekli ve $\int f = 0$ olan her $f \in L^q$, $H^1$'dedir. $q = 1$ için bu yanlıştır.

::: example ex:hhs-not-hardy (İntegralin $0$ olması yetmez)
$(0, \frac12)$ üzerinde $f(y) = \frac{1}{y \log^2 y}$, $(1, 2)$ üzerinde $f = - \frac{1}{\log 2}$ ve başka yerde $f = 0$ olsun. $\int_0^{1/2} \frac{dy}{y \log^2 y} = \frac{1}{\log 2}$ olduğundan $f$'nin integrali $0$'dır. $0 < x < \frac12$ için $(0, \frac12)$ üzerindeki parça, @eq:hht-not-integrable içindeki gibi, şunu verir:
$$ |Hf(-x)| \ge \frac{1}{2 \pi x \, |\log x|} - \frac{1}{\pi \log 2} \int_1^2 \frac{dy}{x + y} \ge \frac{1}{2 \pi x \, |\log x|} - \frac1\pi . $$
Sağ taraf $0$'ın yakınında integrallenebilir değildir, dolayısıyla $Hf \notin L^1(\mathbb{R})$'dir. @thm:hhs-singular gereğince $H$, $H^1$'i $L^1$'e götürür. Buradan $f \notin H^1$'dir.
:::

::: check chk:hhs-atoms
1. $a$ bir atom ve $|c| \le 1$ olsun. $ca$ bir atom mudur? Ayrık küpler üzerindeki iki atomun toplamı bir atom mudur?
2. @prop:hhs-complete için neden sonsuz çoklukta terimi olan ayrışımlar gerekir?
3. $Q = [0, 1)$ olsun ve $[0, \frac12)$ üzerinde $f = 1$, $[\frac12, 1)$ üzerinde $f = -1$ olsun. $M_Q f$'yi bulun.
:::

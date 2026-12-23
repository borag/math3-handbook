---
title: Kendine benzer kümeler
source: content/N6-measure/13-hausdorff/05-haus-self-similar.md
source_hash: "661d5e6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N3'ten yinelenen fonksiyon sistemini hatırlayın: tam bir metrik uzayın $f_1, \dots, f_q$ büzülme dönüşümleri (@def:cmap-ifs). @thm:cmap-hutchinson gereğince $F = f_1(F) \cup \dots \cup f_q(F)$ eşitliğini sağlayan boş olmayan tek bir kompakt küme $F$ vardır; bu küme sistemin çekicisidir (@def:cmap-attractor). Bu kısımda her $f_i$, $\mathbb{R}^n$ üzerinde oranı $r_i \in (0, 1)$ olan bir benzerliktir. O zaman $F$, kendisinin sırasıyla $r_1, \dots, r_q$ oranlarıyla küçültülmüş $q$ kopyasının birleşimidir ve ona kendine benzer deriz. Cantor kümesi $x/3$ ve $x/3 + \frac23$ dönüşümlerinden gelir. @fig:haus-sierpinski, oranı $\frac12$ olan üç dönüşümden elde edilen Sierpiński üçgenini gösteriyor.

::: figure fig:haus-sierpinski {fig=n6-haus-sierpinski width=0.8}
Solda: köşeleri $(0, 0)$, $(1, 0)$ ve $(\frac12, \frac{\sqrt3}{2})$ olan $T$ üçgeni ve onun $f_1(x) = x/2$, $f_2(x) = x/2 + (\frac12, 0)$ ve $f_3(x) = x/2 + (\frac14, \frac{\sqrt3}{4})$ altındaki görüntüleri. Bunlar yalnızca köşelerde buluşur. Sağda: $5$. aşama, yani $T$'nin, beş dönüşümden oluşan bütün bileşkeler altındaki $3^5 = 243$ görüntüsü.
:::

$f_i(F)$ kopyalarının $\mathcal{H}^s$-ölçüsü $0$ olan kümelerde çakıştığını ve $0 < \mathcal{H}^s(F) < \infty$ olduğunu varsayın. O zaman @prop:haus-scaling, $\mathcal{H}^s(F) = \sum_i r_i^s \mathcal{H}^s(F)$ eşitliğini verir, dolayısıyla $\sum_i r_i^s = 1$ olur. Bu, bir sonraki tanımı akla getirir (@exr:haus-heuristic).

::: definition def:haus-similarity-dimension (Benzerlik boyutu)
$r_1, \dots, r_q \in (0, 1)$ ve $\varphi(s) = r_1^s + \dots + r_q^s$ olsun. $\varphi$ fonksiyonu süreklidir ve kesin azalandır; $\varphi(0) = q \ge 1$ ve $s \to \infty$ iken $\varphi(s) \to 0$ olur. $\varphi(s) = 1$ eşitliğini sağlayan tek $s \ge 0$ sayısına bu oranların **benzerlik boyutu** (similarity dimension) denir.
:::

$q$ tane eşit $r$ oranı için $q r^s = 1$ denklemi $s = \log q/\log(1/r)$ verir: Cantor kümesi için $\log 2/\log 3 \approx 0.6309$, Sierpiński üçgeni için $\log 3/\log 2 \approx 1.5850$. $\frac12$ ve $\frac14$ oranları için $u = 2^{-s}$ alın. O zaman $u + u^2 = 1$ olur, dolayısıyla $u = (\sqrt5 - 1)/2$ ve $s = \log\frac{1 + \sqrt5}{2} / \log 2 \approx 0.6942$ bulunur. @fig:haus-similarity bu üç durum için $\varphi$ fonksiyonunu çiziyor.

::: figure fig:haus-similarity {fig=n6-haus-similarity width=0.8}
$(\frac13, \frac13)$, $(\frac12, \frac14)$ ve $(\frac12, \frac12, \frac12)$ oranları için $\varphi(s) = \sum_i r_i^s$ fonksiyonu. Noktalar, ikiye bölme yöntemiyle bulunan $\varphi(s) = 1$ köklerini gösterir: $0.6309$, $0.6942$ ve $1.5850$.
:::

Genel olarak kökün kapalı bir formu yoktur, ama $\varphi$ azalan olduğu için ikiye bölme yöntemi onu bulur.

::: algorithm alg:haus-similarity (İkiye bölme ile benzerlik boyutu)
1. girdi: $r_1, \dots, r_q \in (0, 1)$ oranları ve bir $\varepsilon > 0$ toleransı
2. $lo = 0$ ve $hi = 1$ olsun
3. $\varphi(hi) > 1$ iken:
4. | $hi = 2 \, hi$ olsun
5. $hi - lo > \varepsilon$ iken:
6. | $mid = (lo + hi)/2$ olsun
7. | $\varphi(mid) > 1$ ise $lo = mid$ olsun, değilse $hi = mid$ olsun
8. $(lo + hi)/2$ döndürün
:::

```go file=examples/N6/hausdorff/hausdorff.go region=bisect
lo, hi := 0.0, 1.0
for phi(hi) > 1 {
    hi *= 2
}
for hi-lo > tol {
    mid := (lo + hi) / 2
    if phi(mid) > 1 {
        lo = mid
    } else {
        hi = mid
    }
}
return (lo + hi) / 2
```

Burada `phi`, $\varphi$ fonksiyonudur. Go testleri, bu bölümdeki kümelerin köklerini kapalı formlarıyla $10^{-12}$ duyarlılıkla karşılaştırır.

## Kütle dağılımı ilkesi

$\mathcal{H}^s$ için üst sınırlar tek bir iyi örtüden gelir. Bir alt sınır her örtü için geçerli olmalıdır ve bunu bir ölçü, **kütle dağılımı ilkesi** (mass distribution principle) ile sağlar.

::: theorem thm:haus-mass-distribution (Kütle dağılımı ilkesi)
$E$, bir $X$ metrik uzayında bir Borel kümesi olsun ve $\mu$, $X$'in Borel kümeleri üzerinde $\mu(E) > 0$ olan bir ölçü olsun. $s \ge 0$, $b > 0$ ve $\varepsilon > 0$ olsun ve $\operatorname{diam} U \le \varepsilon$ olan her kapalı $U$ kümesi için $\mu(U) \le b \, (\operatorname{diam} U)^s$ olduğunu varsayın. O zaman $\mathcal{H}^s(E) \ge \mu(E)/b$ olur, dolayısıyla $\dim_H E \ge s$ olur.
:::

::: proof
$\delta \le \varepsilon$ olsun ve $\{U_j\}$, $E$'nin kapalı kümelerden oluşan bir δ-örtüsü olsun. O zaman $\mu(E) \le \sum_j \mu(U_j) \le b \sum_j (\operatorname{diam} U_j)^s$ olur. @thm:haus-properties teoreminin 3. maddesi gereğince $\mathcal{H}^s_\delta(E) \ge \mu(E)/b$ bulunur. $\delta \to 0$ için limite geçin.
:::

Cantor kümesi için ölçü, Bölüm 3'teki $\mu_c$ Cantor ölçüsüdür ve $\mu_c(C) = 1$ olur (@prop:omeas-cantor-measure). Cantor fonksiyonu, $C_k$'nin her aralığında $2^{-k}$ kadar artar, bu yüzden her aralığın kütlesi $2^{-k}$'dır. @fig:haus-mass, kısa bir aralığın hiçbir zaman bu kütlenin büyük bir kısmını taşımadığını gösteriyor.

::: figure fig:haus-mass {fig=n6-haus-mass width=0.95}
Solda: $c$ Cantor fonksiyonu, $U = [0.6, 0.8]$ aralığı ve kütlesi $\mu_c(U) = c(0.8) - c(0.6) = \frac34 - \frac12 = \frac14$. Sağda: uzunluğu $h$ olan bir aralığın en büyük kütlesi $\mu_c([x, x + h])$, logaritmik eksenlerde. Noktalar $h^{\,s}$ doğrusunun altında kalır, $h = 3^{-k}$ değerlerindeki büyük noktalar ise doğrunun kendisi üzerinde yer alır. @prop:haus-cantor ispatı daha zayıf olan $2 h^{\,s}$ sınırını (kesikli çizgi) kullanır.
:::

::: proposition prop:haus-cantor
$s = \log 2/\log 3$ olsun. O zaman $\frac12 \le \mathcal{H}^s(C) \le 1$ olur, dolayısıyla $\dim_H C = \log 2/\log 3$ olur.
:::

::: proof
$C_k$ ile örtmek $\mathcal{H}^s_{3^{-k}}(C) \le 2^k 3^{-ks} = 1$ verir, dolayısıyla $\mathcal{H}^s(C) \le 1$ olur. Alt sınır için $0 < \operatorname{diam} U < 1$ olan kapalı bir $U$ alın. $3^{-k-1} \le \operatorname{diam} U < 3^{-k}$ olacak şekilde $k \ge 0$ seçin. $C_k$'nin aralıkları arasındaki boşlukların uzunluğu en az $3^{-k}$'dır, bu yüzden @fig:haus-cantor-covers içindeki gibi $U$, $C_k$'nin en çok bir aralığıyla kesişir. $\mu_c$, $\mathbb{R} \setminus C_k$ kümesine $0$ ölçüsünü verdiği için
$$ \mu_c(U) \le 2^{-k} = 3^{-ks} = 2 \, (3^{-k-1})^s \le 2 \, (\operatorname{diam} U)^s . $$
Bir noktanın $\mu_c$-ölçüsü $0$'dır. Dolayısıyla $b = 2$ ve $\varepsilon = \frac12$ ile @thm:haus-mass-distribution, $\mathcal{H}^s(C) \ge \frac12$ verir.
:::

::: figure fig:haus-cantor-covers {fig=n6-haus-cantor-covers width=0.95}
$C_0, \dots, C_4$ aşamaları: $C_k$, uzunluğu $3^{-k}$ olan $2^k$ aralığa sahiptir ve $2^k (3^{-k})^s = 1$ olur. $U = [0.62, 0.69]$ şeridi için $3^{-3} \le \operatorname{diam} U < 3^{-2}$ olur, bu yüzden $C_2$'nin yalnızca bir aralığıyla kesişir; burada bu aralık $[\frac69, \frac79]$'dur.
:::

Aslında $\mathcal{H}^s(C) = 1$ olur; @exr:haus-hausdorff alıştırması bunu ispatlar.

## Açık küme koşulu

Yukarıdaki sezgisel hesap, fazla çakışmayan kopyalara ihtiyaç duyar. Boş olmayan, sınırlı bir açık $V$ kümesi $f_i(V) \subseteq V$ koşulunu her $i$ için ve $f_i(V) \cap f_j(V) = \varnothing$ koşulunu her $i \ne j$ için sağlıyorsa $f_1, \dots, f_q$ benzerliklerinin **açık küme koşulu**nu (open set condition) sağladığı söylenir. Cantor kümesi için $V = (0, 1)$ alın; Sierpiński üçgeni için $T$'nin içindeki açık üçgeni alın. @fig:haus-koch, oranı $\frac13$ olan dört dönüşümden gelen Koch eğrisini, bir $V$ üçgeniyle gösteriyor.

::: figure fig:haus-koch {fig=n6-haus-koch width=0.95}
Koch eğrisinin $0$, $1$, $2$ ve $4$. aşamaları. Eğri, karmaşık gösterimle $f_1(z) = z/3$, $f_2(z) = e^{i\pi/3} z/3 + \frac13$, $f_3(z) = e^{-i\pi/3} z/3 + \frac12 + \frac{\sqrt3}{6} i$ ve $f_4(z) = z/3 + \frac23$ dönüşümlerinin çekicisidir. $k$. aşamada $4^k$ doğru parçası vardır ve uzunluk $(4/3)^k$'dır. Köşeleri $0$, $1$ ve $\frac12 + \frac{\sqrt3}{6} i$ olan açık $V$ üçgeni boyalıdır; $1$. aşamada onun dört görüntüsü de boyalıdır. Bunlar $V$ içinde kalır ve çakışmaz.
:::

::: theorem thm:haus-self-similar (Kendine benzer kümelerin boyutu)
$f_1, \dots, f_q$, $\mathbb{R}^n$ üzerinde oranları $r_i \in (0, 1)$ olan benzerlikler olsun, $F$ onların çekicisi olsun ve $s$ bu oranların benzerlik boyutu olsun.

1. $\mathcal{H}^s(F) \le (\operatorname{diam} F)^s < \infty$ olur, dolayısıyla $\dim_H F \le s$ olur.
2. Açık küme koşulu sağlanıyorsa $\mathcal{H}^s(F) > 0$ olur, dolayısıyla $\dim_H F = s$ olur.
:::

::: proof
(1) $w = i_1 \dots i_k$ kelimesi için $f_w = f_{i_1} \circ \dots \circ f_{i_k}$ olsun; bu, oranı $r_w = r_{i_1} \cdots r_{i_k}$ olan bir benzerliktir. $F = \bigcup_i f_i(F)$ eşitliğini $k$ kez kullanırsak $F$, uzunluğu $k$ olan $q^k$ kelimenin her biri için $f_w(F)$ kümelerinin birleşimi olur. Her birinin çapı $r_w \operatorname{diam} F \le \delta_k = (\max_i r_i)^k \operatorname{diam} F$ değerini aşmaz ve $\sum_w r_w^s = (\sum_i r_i^s)^k = 1$ olur. Böylece $\mathcal{H}^s_{\delta_k}(F) \le \sum_w (r_w \operatorname{diam} F)^s = (\operatorname{diam} F)^s$ bulunur. $k \to \infty$ için limite geçin.

(2) Bu maddeyi ispatsız veriyoruz. Moran bunu benzer parçalardan kurulan kümeler için [@moran1946], Hutchinson ise açık küme koşulunu sağlayan çekiciler için ispatladı [@hutchinson1981]. İspat, @thm:haus-mass-distribution teoremini $F$ üzerindeki doğal ölçüye uygular; bu ölçü her $f_w(F)$ kümesine $r_w^s$ kütlesini verir [@falconer2014, Bölüm 9].
:::

Böylece Sierpiński üçgeninin boyutu $\log 3/\log 2 \approx 1.5850$, Koch eğrisinin boyutu $\log 4/\log 3 \approx 1.2619$ olur. Açık küme koşulu olmadan 2. madde geçersiz olabilir (@exr:haus-hutchinson).

::: check chk:haus-self-similar
1. Oranı $\frac13$ olan beş dönüşümün benzerlik boyutunu bulun.
2. @prop:haus-cantor ispatında $U = [0.62, 0.69]$ kümesine hangi $k$ karşılık gelir ve bu $k$, $\mu_c(U)$ için hangi sınırı verir?
3. $\mathbb{R}$ üzerinde $x/2$ ve $x/2 + \frac12$ için açık küme koşulu neden sağlanır ve çekici nedir?
:::

---
title: Çözümlü problemler
source: content/C4-optimization/03-optimality-kkt/07-kkt-worked.md
source_hash: "a109a6d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım dört problemi KKT koşullarıyla çözer. Her seferinde aktif küme için bir tahmin koşulları denklemlere çevirir, çarpanların işaretleri de tahmini doğrular ya da çürütür. Her problemde $f$ dışbükeydir, bu yüzden @thm:kkt-sufficient gereğince bir KKT noktası bir global minimum noktasıdır. Bu teoremin ispatı $f$'yi yalnızca olurlu kümeyi içeren dışbükey bir açık kümede kullanır, dolayısıyla $f$ yalnızca orada tanımlı bir logaritma olabilir.

## Bir çokyüzlünün en yakın noktası

$x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeninin $z = (3, -1)$ noktasına en yakın noktasını bulun. $g_1 = -x \le 0$, $g_2 = -y \le 0$ ve $g_3 = x + y - 1 \le 0$ kısıtlarıyla $f(x, y) = \frac12 (x - 3)^2 + \frac12 (y + 1)^2$ fonksiyonunu minimize edin. $z$ noktasının kendisi $g_2$ ve $g_3$ kısıtlarını bozar. $\{2, 3\}$ aktif kümesini deneyin: bu durumda $y = 0$ ve $x = 1$ olur ve durağanlık şöyle yazılır:
$$ (1 - 3, \ 0 + 1) + \lambda_2 (0, -1) + \lambda_3 (1, 1) = 0 , $$
dolayısıyla $\lambda_3 = 2$ ve $\lambda_2 = 3$ bulunur. İkisi de pozitiftir, dolayısıyla en yakın nokta $(1, 0)$'dır. Diğer tahminler tutmaz. $\{1, 2\}$ ile $(0, 0)$ noktası $\lambda_1 = -3$ ister, $\{3\}$ tahmininde ise $(2.5, -1.5)$ noktası olurlu değildir.

Doğrusal kısıtlı, dışbükey ve ikinci dereceden bir amaç fonksiyonu için her tahmin bir doğrusal sistem verir. Sonraki algoritma bütün tahminleri sırayla dener.

::: algorithm alg:kkt-active-set-qp (Sayarak çalışan bir aktif küme yöntemi) {lean="none: the routine solves linear systems in floating point, and Mathlib has no specification for its output"}
1. eşitsizliklerin her $W$ alt kümesi için, büyüklük sırasıyla:
2. | $Qx + c + \sum_{i \in W} \lambda_i a_i + E^{\mathsf T} \nu = 0$, $a_i^{\mathsf T} x = b_i$ ($i \in W$ için), $Ex = d$ sistemini çözün
3. | sistem tekilse: bir sonraki $W$ kümesine geçin
4. | bütün $i$ için $a_i^{\mathsf T} x \le b_i$ ve $i \in W$ için $\lambda_i \ge 0$ ise: $x, \lambda, \nu$ döndürün
5. “KKT noktası yok” döndürün
:::

Burada problem “$a_i^{\mathsf T} x \le b_i$ ve $Ex = d$ kısıtlarıyla $\frac12 x^{\mathsf T} Q x + c^{\mathsf T} x$'i minimize edin” problemidir; $Q$ pozitif yarı tanımlıdır ve $i \notin W$ için $\lambda_i = 0$'dır. Döndürülen nokta @eq:kkt-conditions koşullarını sağlar, dolayısıyla bir minimum noktasıdır. `ActiveSet` fonksiyonu döngüyü çalıştırır, `solveKKT` ise 2. adımı pivotlamalı Gauss yok etmesiyle çözer. $m$ eşitsizlik için $2^m$ alt küme vardır, bu yüzden yöntem yalnızca küçük problemlere uygundur. Bölüm 5'teki simpleks yöntemi ise bunun yerine bir aktif kümeden komşu bir aktif kümeye geçer. `TestActiveSetCorner` testi $(1, 0)$ noktasını ve $(0, 3, 2)$ çarpanlarını bulur.

Şimdi $Q$ pozitif tanımlı olsun, $E$'nin satırları doğrusal bağımsız olsun ve problem olurlu olsun. Doğrusal kısıtlar için $\mathcal{F}(x) = T_S(x)$ olur, çünkü $d \in \mathcal{F}(x)$ ve küçük $t \ge 0$ için $x + td \in S$ sağlanır. Bu yüzden @thm:kkt-licq ispatının 1, 2 ve 3. adımları minimum noktasında çarpanları verir. Durağanlık denklemini $E$'nin satırlarının dik tümleyeni üzerine izdüşürün ve @lem:cvxs-caratheodory-cone sonucunu uygulayın. Bu, pozitif $\lambda_i$'lerin $W$ kümesi $a_i$ ($i \in W$) satırlarını ve $E$'nin satırlarını bağımsız kılan çarpanlar verir. Bu $W$ için 2. adımın sistemi tekil değildir, dolayısıyla yöntem bir nokta döndürür. $Q$ tekilse yöntem başarısız olabilir: $\mathbb{R}^2$ içinde “$-x_1 \le 0$ kısıtıyla $x_1$'i minimize edin” probleminde iki sistem de tekildir.

```go file=examples/C4/kkt/kkt.go region=active-set
x, lam, nu, ok := solveKKT(p, W) // the linear system with the rows of W as equations
if !ok {
    return true // a singular system: try the next set
}
for i := range p.A {
    if dot(p.A[i], x) > p.B[i]+tol {
        return true // x breaks an inequality that W left out
    }
}
for _, v := range lam {
    if v < -tol {
        return true // a negative multiplier: x is not a minimizer
    }
}
found = &Solution{X: x, Lambda: lam, Nu: nu, Active: append([]int(nil), W...)}
return false
```

Bir çözüm bulduğunu ileri süren bir program bir sertifika da vermelidir. @eq:kkt-conditions koşullarının dört artığı herhangi bir aday noktada kolayca hesaplanır.

::: algorithm alg:kkt-check (KKT artıkları) {lean="none: the routine compares floating point residuals with a tolerance, and Mathlib has no specification for its output"}
1. $r_{\mathrm{st}} \leftarrow \lVert \nabla f(x) + \sum_i \lambda_i \nabla g_i(x) + \sum_j \nu_j \nabla h_j(x) \rVert_\infty$
2. $r_{\mathrm{fe}} \leftarrow \max ( \max_i g_i(x), \ \max_j \lvert h_j(x) \rvert, \ 0 )$
3. $r_{\mathrm{si}} \leftarrow \max ( \max_i (-\lambda_i), 0 )$, $\ r_{\mathrm{sl}} \leftarrow \max_i \lvert \lambda_i g_i(x) \rvert$
4. dört artık da bir toleransı aşmıyorsa $x$'i kabul edin
:::

```go file=examples/C4/kkt/kkt.go region=kkt-check
grad := append([]float64(nil), p.GradF(x)...) // the gradient of the Lagrange function in x
for i, g := range p.G {
    gi := g(x)
    addScaled(grad, lambda[i], p.GradG[i](x))
    r.Feasibility = math.Max(r.Feasibility, gi)                 // g_i(x) ≤ 0
    r.Sign = math.Max(r.Sign, -lambda[i])                       // λ_i ≥ 0
    r.Slackness = math.Max(r.Slackness, math.Abs(lambda[i]*gi)) // λ_i g_i(x) = 0
}
for j, h := range p.H {
    addScaled(grad, nu[j], p.GradH[j](x))
    r.Feasibility = math.Max(r.Feasibility, math.Abs(h(x))) // h_j(x) = 0
}
for _, v := range grad {
    r.Stationarity = math.Max(r.Stationarity, math.Abs(v))
}
```

`TestCheckDisc` testi birim disk üzerinde $x + y$ fonksiyonunu minimize eder. $\lambda = 1/\sqrt2$ ile $-(1, 1)/\sqrt2$ noktasında bütün artıklar $10^{-15}$'in altındadır. $(1, 1)/\sqrt2$ maksimum noktasında durağanlık $\lambda = -1/\sqrt2$ ister ve $0.707$ olan işaret artığı bu noktayı reddeder.

## Markowitz portföyü

@eq:kkt-markowitz problemine dönün, önce $w \ge 0$ işaret kısıtları olmadan. $\Sigma$ pozitif tanımlı olsun, $\mathbf 1 = (1, \dots, 1)$ olsun ve $\mu$, $\mathbf 1$'in katı olmasın. Şunları tanımlayın:
$$ A = \mathbf 1^{\mathsf T} \Sigma^{-1} \mathbf 1 , \quad B = \mathbf 1^{\mathsf T} \Sigma^{-1} \mu , \quad C = \mu^{\mathsf T} \Sigma^{-1} \mu , \quad D = AC - B^2 . $$

::: proposition prop:kkt-markowitz (En az riskli portföyler) {lean="none: Mathlib has no result on this portfolio problem, and the proof needs long matrix algebra"}
Her $r$ için “$\mu^{\mathsf T} w = r$ ve $\mathbf 1^{\mathsf T} w = 1$ kısıtlarıyla $w^{\mathsf T} \Sigma w$'yi minimize edin” probleminin tek bir minimum noktası vardır:
$$ w = \Sigma^{-1} (\alpha \mu + \beta \mathbf 1) , \qquad \alpha = \frac{Ar - B}{D} , \quad \beta = \frac{C - Br}{D} , $$
ve varyansı $\sigma^2(r) = (A r^2 - 2Br + C)/D$'dir. Bütün $r$ değerleri üzerinde en küçük varyans $1/A$'dır ve $r = B/A$ için elde edilir.
:::

::: proof
Problem bir dışbükey programdır, bu yüzden @thm:kkt-sufficient gereğince bir KKT noktası bir minimum noktasıdır. Durağanlık $2 \Sigma w + \nu_1 \mu + \nu_2 \mathbf 1 = 0$ biçiminde yazılır, dolayısıyla $\alpha = -\nu_1/2$ ve $\beta = -\nu_2/2$ ile $w = \Sigma^{-1}(\alpha \mu + \beta \mathbf 1)$ olur. İki kısıt $C \alpha + B \beta = r$ ve $B \alpha + A \beta = 1$ biçimini alır. $u^{\mathsf T} \Sigma^{-1} v$ iç çarpımı için Cauchy-Schwarz eşitsizliği gereğince $B^2 < AC$'dir, yani $D > 0$'dır ve sistemin çözümü yukarıdaki gibidir. Amaç fonksiyonu kesin dışbükeydir, bu yüzden bu KKT noktası tek minimum noktasıdır. Varyansı $w^{\mathsf T} \Sigma w = w^{\mathsf T}(\alpha \mu + \beta \mathbf 1) = \alpha r + \beta$ olur, bu da formüldür. $r$'ye göre türevi $r = B/A$'da sıfırdır ve değer orada $(C - B^2/A)/D = 1/A$'dır.
:::

Formül $\sigma^2 - \frac{A}{D} (r - \frac{B}{A})^2 = \frac1A$ biçiminde yazılabilir. $\sigma$ riski ile $r$ getirisinin düzleminde en az riskli portföyler bir hiperbol üzerinde yer alır. Yalnızca üst yarısı, yani *etkin sınır* ilgi çekicidir: $r = B/A$'nın altındaki bir portföyle aynı riskte olup getirisi daha büyük olan bir portföy vardır.

Ortalama getirileri $\mu = (0.06, 0.10, 0.14)$, riskleri $0.2$, $0.3$ ve $0.4$ olan ve kovaryans matrisinin satırları $(0.04, 0.006, 0)$, $(0.006, 0.09, 0.018)$ ve $(0, 0.018, 0.16)$ olan üç varlığı alın. Bu durumda $A \approx 37.50$, $B \approx 3.012$, $C \approx 0.2775$ ve $D \approx 1.332$ olur. En az riskli portföyde $r \approx 0.0803$, $\sigma \approx 0.163$ ve $w \approx (0.633, 0.226, 0.141)$ bulunur. Varlıklar kısmen birbirini götürdüğü için bu portföyün riski her bir varlığın riskinden azdır. $r = 0.10$ için $w \approx (0.336, 0.328, 0.336)$ ve $\sigma \approx 0.194$ olur.

Ağırlıklar $r$'nin afin fonksiyonudur. $w_3$ ağırlığı $r < 0.0661$ için negatiftir, $w_1$ ise $r > 0.1223$ için negatiftir. $w \ge 0$ işaret kısıtları varken de formül $0.0661 \le r \le 0.1223$ için minimum noktasını verir: bu, bütün $\lambda_i = 0$ olan bir KKT noktasıdır. $0.06 < r < 0.0661$ ve $0.1223 < r < 0.14$ için bir işaret kısıtı aktiftir ve minimum noktası yalnızca iki varlık kullanır. $r = 0.06$ ve $r = 0.14$ için tek bir varlık tutar. $r < 0.06$ ve $r > 0.14$ getirileri olurlu değildir. `Portfolio` fonksiyonu iki sürümü de `ActiveSet` ile çözer ve @fig:kkt-markowitz içindeki resim iki sınırı gösterir.

::: figure fig:kkt-markowitz {fig=c4-kkt-markowitz width=0.8}
Üç varlık için en az riskli portföyler, $\sigma$ riski ile $r$ getirisinin düzleminde. İnce eğri, açığa satışa izin verilen durumun hiperbolüdür. Kalın eğri $w \ge 0$ için sınırdır ve $(0.2, 0.06)$ noktasındaki 1. varlıktan $(0.4, 0.14)$ noktasındaki 3. varlığa uzanır. $r = 0.0661$ ve $r = 0.1223$ düzeylerindeki kesikli çizgilerin arasında hiperbolü izler.
:::

## Su doldurma

Bir verici, gürültü düzeyleri $\alpha_i > 0$ olan $n$ kanaldan gönderim yapar ve toplam gücü $P > 0$'dır. $i$ kanalındaki $p_i$ gücü $\log(1 + p_i/\alpha_i)$ hızını verir. En iyi paylaşımı bulmak için $p_i \ge 0$ ve $\sum_i p_i = P$ kısıtlarıyla $-\sum_i \log(\alpha_i + p_i)$'yi minimize edin. Bu fonksiyon, toplam hızın negatifinden bir sabit kadar farklıdır.

::: proposition prop:kkt-water-filling (Su doldurma) {lean="none: Mathlib has no result on this allocation problem, and the proof needs a long argument with the multiplier"}
$\sum_i \max(\nu - \alpha_i, 0) = P$ eşitliğini sağlayan tek bir $\nu$ sayısı vardır ve tek minimum noktası şudur:
$$ p_i = \max(\nu - \alpha_i, 0) \qquad (i = 1, \dots, n) . $$ {#eq:kkt-water-filling}
:::

::: proof
$\varphi(\nu) = \sum_i \max(\nu - \alpha_i, 0)$ fonksiyonu süreklidir ve azalmayandır; $\nu \le \min \alpha_i$ için $0$'dır, ondan sonra kesin artandır ve limiti $+\infty$'dur. Bu yüzden $\varphi(\nu) = P$ denkleminin tek bir çözümü vardır. Eşitliğin çarpanını $\eta = 1/\nu$, $-p_i \le 0$ kısıtının çarpanını $\lambda_i$ olarak yazın. Durağanlık $-1/(\alpha_i + p_i) - \lambda_i + \eta = 0$ biçimindedir. $p$'yi @eq:kkt-water-filling denkleminden alın. $p_i > 0$ ise $\lambda_i = 0$ alın; $\alpha_i + p_i = \nu$ olduğundan durağanlık sağlanır. $p_i = 0$ ise $\alpha_i \ge \nu$ olur ve $\lambda_i = 1/\nu - 1/\alpha_i \ge 0$ bulunur. Demek ki $p$ bir KKT noktası, dolayısıyla bir minimum noktasıdır. Amaç fonksiyonu kesin dışbükeydir, bu yüzden tek minimum noktası odur.
:::

Yöntemin adı olan **su doldurma** (water-filling) şu resimden gelir. $i$ kanalını tabanı $\alpha_i$ yüksekliğinde olan bir kap olarak çizin ve $P$ kadar suyu bütün kaplara aynı anda dökün. Su $\nu$ düzeyinde durur ve @fig:kkt-water-filling içindeki resimde olduğu gibi $i$ tabanının üzerindeki derinlik $p_i$'dir. Tabanı düzeyin üstünde kalan gürültülü kanallar hiçbir şey almaz. $1, 2, 4$ tabanları ve $P = 3$ için düzey $\nu = 3$ ve güçler $(2, 1, 0)$'dır. Üçüncü kanal kapalıdır ve $\lambda_3 = \frac13 - \frac14 = \frac1{12}$'dir.

::: figure fig:kkt-water-filling {fig=c4-kkt-water-filling width=0.7}
$\alpha = (1, 2, 4)$ tabanları ve $3$ toplam gücü için su doldurma. Renkli gösterilen su $\nu = 3$ düzeyinde durur ve ilk iki tabanın üzerindeki derinlikler $2$ ve $1$'dir. Üçüncü taban düzeyin üstündedir ve güç almaz.
:::

::: algorithm alg:kkt-water-filling (İkiye bölmeyle su doldurma) {lean="none: the routine uses bisection on floating point numbers with a tolerance, and Mathlib has no specification for its output"}
1. $\ell \leftarrow \min_i \alpha_i$, $u \leftarrow \max_i \alpha_i + P$
2. $u - \ell >$ tolerans iken:
3. | $m \leftarrow (\ell + u)/2$; $\sum_i \max(m - \alpha_i, 0) < P$ ise: $\ell \leftarrow m$, değilse $u \leftarrow m$
4. $\nu \leftarrow (\ell + u)/2$; $\nu$ ve $p_i = \max(\nu - \alpha_i, 0)$ değerlerini döndürün
:::

$\ell$ düzeyinde su $0 < P$'dir, $u$ düzeyinde ise en az $P$'dir, bu yüzden düzey $[\ell, u]$ içinde kalır. Her adım aralığı yarıya böler, dolayısıyla ikiye bölme yaklaşık $\log_2((\max \alpha_i - \min \alpha_i + P)/\text{tolerans})$ adım ister. `TestWaterFill` testi yukarıdaki örneği $10^{-12}$ duyarlıkla kontrol eder. @prop:cvxs-simplex-projection için olduğu gibi, $\alpha_i$'leri sıralamak kesin düzeyi $O(n \log n)$ işlemde verir.

```go file=examples/C4/kkt/kkt.go region=water-filling
filled := func(level float64) float64 { // the water above the floors at this level
    s := 0.0
    for _, a := range alpha {
        s += math.Max(level-a, 0)
    }
    return s
}
for hi-lo > tol {
    mid := (lo + hi) / 2
    if filled(mid) < total {
        lo = mid // too little water: raise the level
    } else {
        hi = mid
    }
}
nu = (lo + hi) / 2
```

## Bir elipsoit içindeki en büyük kutu

$x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$ elipsoidinin içindeki, ayrıtları eksenlere paralel olan en büyük kutuyu bulun. Köşeleri $(\pm x, \pm y, \pm z)$ olan kutunun hacmi $8xyz$'dir ve köşesi içerideyse kutu da içeridedir. Çarpım içbükey değildir, ama logaritması içbükeydir. Bu yüzden $g = x^2/a^2 + y^2/b^2 + z^2/c^2 - 1 \le 0$ kısıtıyla açık oktant üzerinde $-\log x - \log y - \log z$ fonksiyonunu minimize edin. Bu bir dışbükey programdır.

Kısıt aktif olmalıdır, çünkü bir köşesi gevşek olan kutu büyüyebilir. Durağanlık $-1/x + 2\lambda x/a^2 = 0$ verir, yani $x^2/a^2 = 1/(2\lambda)$ olur; $y$ ve $z$ için de aynıdır. Kısıt $3/(2\lambda) = 1$ verir, yani $\lambda = \frac32$'dir ve şu bulunur:
$$ x = \frac{a}{\sqrt3} , \quad y = \frac{b}{\sqrt3} , \quad z = \frac{c}{\sqrt3} , \qquad \text{hacim: } \frac{8abc}{3\sqrt3} . $$
Kutu, hacmi $\frac43 \pi abc$ olan elipsoidin $2/(\sqrt3 \pi) \approx 0.37$ kadarını doldurur. Oran $a$, $b$ ve $c$'ye bağlı değildir, çünkü eksenleri uzatan bir dönüşüm problemi yuvar durumuna götürür.

::: check chk:kkt-worked
$x \ge 0$, $y \ge 0$, $x + y \le 1$ üçgeninin $(-1, 3)$ noktasına en yakın noktasını çarpanlarıyla birlikte bulun. Sonra $1, 2, 4$ tabanları ve $6$ toplam gücü için su düzeyini ve güçleri bulun.
:::

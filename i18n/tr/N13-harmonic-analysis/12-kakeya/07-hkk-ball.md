---
title: "Yuvar bir çarpan değildir"
source: content/N13-harmonic-analysis/12-kakeya/07-hkk-ball.md
source_hash: "f0d018a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Soru

Tek boyutta frekansların bir aralığa kesimi $1 < p < \infty$ için $L^p$ üzerinde sınırlıdır. $\mathbb{R}^n$'de aynısı bir yarı uzay ve bir çokgen için geçerlidir (@prop:hml-polygon). Bir yuvar, kenarlarının sayısı gittikçe artan çokgenlerin limitidir. Onun gösterge fonksiyonu da bir çarpan mıdır? Kısım 6.9'daki sayılar zaten büyüyor.

::: theorem thm:hkk-fefferman (Fefferman) {lean="none: new; Mathlib has no multipliers on Lp"}
$n \ge 2$, $1 \le p \le \infty$ ve $B$, $\mathbb{R}^n$'nin birim yuvarı olsun. $1_B$ fonksiyonu ancak ve ancak $p = 2$ ise bir $L^p$ çarpanıdır.
:::

Buna **yuvar çarpanı teoremi** (ball multiplier theorem) denir [@fefferman1971]. @prop:hml-rules önermesinin 4. kuralı gereğince her yuvar için geçerlidir. İspatın üç adımı vardır. $\mathbb{R}^n$'deki bir yuvar bir diske götürür. Büyük bir disk, sınırının her noktasının yakınında bir yarı düzlem gibi görünür, dolayısıyla disk için bir sınır, bütün yönlerin yarı düzlemleri için birlikte geçerli tek bir sınır verir. Ağaç böyle bir sınırın olmadığını gösterir.

## Yuvardan yarı düzlemlere

::: lemma lem:hkk-slices (Bir çarpanın dilimleri) {lean="none: new; Mathlib has no multipliers on Lp"}
$n \ge 2$, $1 < p < \infty$ ve $m \in \mathcal{M}_p(\mathbb{R}^n)$ olsun. $m$, hemen her $\xi' \in \mathbb{R}^{n-1}$ için $(\xi', 0)$'da sürekli olan sınırlı bir Borel fonksiyonu olsun. O zaman $m_0(\xi') = m(\xi', 0)$, $\mathcal{M}_p(\mathbb{R}^{n-1})$'dedir ve $\lVert m_0 \rVert_{\mathcal{M}_p} \le \lVert m \rVert_{\mathcal{M}_p}$'dir.
:::

İspat (@exr:hkk-slices) $m$'yi $f(x') \varphi(\varepsilon x_n)$ fonksiyonlarıyla test eder. Bunların frekansları $\xi_n = 0$ hiperdüzleminin yakınındadır. $1_B$ fonksiyonu birim kürenin dışında süreklidir ve dilimi, $\mathbb{R}^{n-1}$'deki birim yuvarın gösterge fonksiyonudur. Demek ki $1_B$ bir $n \ge 3$ için bir çarpan olsaydı disk de aynı $p$ için bir çarpan olurdu.

Bir $v \in \mathbb{R}^2$ birim vektörü için $P_v$, sembolü $1_{\{\xi \cdot v > 0\}}$ olan operatör, yani bir yarı düzleme kesim olsun.

::: lemma lem:hkk-meyer (Meyer) {lean="none: new; Mathlib has no multipliers on Lp"}
$1 < p < \infty$ olsun ve $N$, birim diskin gösterge fonksiyonunun $\mathcal{M}_p(\mathbb{R}^2)$'deki normu olsun. $N < \infty$ olsun. O zaman bütün $v_1, \dots, v_J$ birim vektörleri ve bütün $f_1, \dots, f_J \in L^2 \cap L^p$ için
$$ \Big\lVert \Big( \sum_j |P_{v_j} f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p N \, \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p , $$ {#eq:hkk-meyer}
burada $C_p$ sabiti $J$, $v_j$ ve $f_j$'ye bağlı değildir.
:::

@fig:hkk-meyer fikri gösterir. Yarıçapı $r$ ve merkezi $r v_j$ olan disklerin hepsi orijine değer. $r \to \infty$ için büyüyerek yarı düzlemlere dönüşürler. Ama bunlar tek bir diskin ötelenmiş kopyalarıdır ve sembolün ötelenmesi, fonksiyonları yalnızca modülü $1$ olan dalgalarla çarpar.

::: figure fig:hkk-meyer {fig=n13-hkk-meyer width=0.85}
Solda: yarıçapı $r = 1$, $2$ ve $4$, merkezi $r v$ olan diskler ve $\xi \cdot v > 0$ limiti. Sağda: beş $v_j$ vektörü için diskler, $0$ çevresindeki tek bir diskin (kesikli) ötelenmiş kopyalarıdır.
:::

::: proof
$S_r$, sembolü $1_{\{|\xi| < r\}}$ olan operatör olsun. @prop:hml-rules önermesinin 4. kuralı gereğince $L^p$ üzerindeki normu $N$'dir. $C_p = \frac{B_p}{A_p}$ ile, @prop:hlp-marcinkiewicz-zygmund gereğince
$$ \Big\lVert \Big( \sum_j |S_r g_j|^2 \Big)^{1/2} \Big\rVert_p \le C_p N \, \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p . $$
$g_j(x) = e^{-2\pi i r v_j \cdot x} f_j(x)$ alın. O zaman $|g_j| = |f_j|$'dir ve $e^{2\pi i r v_j \cdot x} S_r g_j$, dönüşümü $\hat f_j$'nin $|\xi - r v_j| < r$ diskine kesilmişi olan fonksiyondur. Bu disk $|\xi|^2 < 2r \, \xi \cdot v_j$ kümesidir. $r \to \infty$ için gösterge fonksiyonu her $\xi$'de $1_{\{\xi \cdot v_j > 0\}}$'a yakınsar. Demek ki Plancherel teoremi ve baskın yakınsaklık gereğince $L^2$'de $e^{2\pi i r v_j \cdot x} S_r g_j \to P_{v_j} f_j$'dir. Bir $r_i \to \infty$ dizisi için bu, bütün $j$'ler için hemen her yerde geçerlidir. O zaman $|S_{r_i} g_j| \to |P_{v_j} f_j|$'dir ve Fatou lemması @eq:hkk-meyer sınırını verir.
:::

## Bir yarı düzlem bir üçgene etki eder

$P_v$ operatörü yalnızca $v$ yönünde etki eder. $v$'ye paralel her doğru üzerinde, @ex:hht-half-line örneğinin $P = \frac12(I + iH)$ izdüşümüdür. Demek ki $f$'nin desteğinin dışında, $i$ çarpanı farkıyla, $f$'nin doğru boyunca Hilbert dönüşümünün yarısıdır.

::: example ex:hkk-half-plane (Komşu üçgen)
$T_j$, bir ağacın, köşesi $V_j$ olan ince bir üçgeni ve $R_j$ onun $V_j$'ye göre yansıması olsun. $u$, tabanın orta noktasından $V_j$'ye giden vektör, $v_j = \frac{u}{|u|}$ ve $h$, tabanın yarısı boyunca bir vektör olsun. O zaman
$$ T_j = \{ V_j - tu + sh : 0 \le t \le 1, \ |s| \le t \} , \qquad R_j = \{ V_j + \tau u + sh : 0 \le \tau \le 1, \ |s| \le \tau \} . $$ {#eq:hkk-coordinates}
$f_j = 1_{R_j}$ olsun ve $x = V_j - tu + sh$, $T_j$'nin, $t > 0$ ve $|s| \le \frac t2$ olan bir noktası olsun. $x$'ten geçen, $u$ yönündeki doğru $R_j$ ile $|s| \le \tau \le 1$ için kesişir. Bir doğru üzerindeki Hilbert dönüşümü uzunluk birimine bağlı değildir, dolayısıyla
$$ |P_{v_j} f_j(x)| = \frac{1}{2\pi} \int_{|s|}^1 \frac{d\tau}{\tau + t} = \frac{1}{2\pi} \log \frac{1 + t}{|s| + t} \ge \frac{1}{2\pi} \log \frac{1 + t}{\frac32 t} \ge \frac{1}{2\pi} \log \frac43 > 0.045 . $$ {#eq:hkk-half-plane}
$|s| \le \frac t2$ olan noktalar $T_j$'nin alanının yarısını doldurur (@fig:hkk-half-plane).
:::

::: figure fig:hkk-half-plane {fig=n13-hkk-half-plane width=0.9}
Solda: ince bir üçgen, $R$ yansıması ve üçgenin $|s| \le \frac t2$ olan yarısı (koyu). Sağda: $u$ yönündeki $s = 0$ doğrusu boyunca $|P_v 1_R|$; konum $|u|$ birimiyle verilir ve köşede $0$'dır. Üçgende, solda, en az $\frac{1}{2\pi} \log 2 = 0.110$'dur.
:::

Demek ki $P_{v_j}$, $1_{R_j}$ fonksiyonunun sabit bir payını $T_j$'ye taşır. $R_j$ kümeleri ayrıktır, ama $T_j$'ler küçük bir kümede üst üste durur.

## İspat

::: proof (@thm:hkk-fefferman teoreminin ispatı)
$p = 2$ için her sınırlı fonksiyon bir çarpandır. $1_B$ bir $p \ne 2$ için bir $L^p$ çarpanı olsun. @prop:hml-rules önermesinin 2. ve 3. kuralları gereğince $p'$ için ve $p$ ile $p'$ arasındaki bütün üsler için bir çarpandır. Demek ki $2 < p < \infty$ olduğunu varsayabiliriz. $n - 2$ kez uygulanan @lem:hkk-slices gereğince $n = 2$ olduğunu varsayabiliriz. $N$, bu $p$ için norm olsun.

$T$, alanı $1$ olan bir üçgen ve $\varepsilon > 0$ olsun. @thm:hkk-perron gereğince $T$'nin, $E$ birleşiminin alanı $\varepsilon$'dan küçük olan bir $T_1, \dots, T_J$ ağacı vardır. $R_j$, $v_j$ ve $f_j = 1_{R_j}$, @ex:hkk-half-plane örneğindeki gibi olsun. $|T_j|$ alanlarının toplamı $1$'dir. Demek ki @eq:hkk-half-plane şunu verir:
$$ \int_E \sum_j |P_{v_j} f_j|^2 \, dx \ge \sum_j \int_{T_j} |P_{v_j} f_j|^2 \, dx \ge \sum_j (0.045)^2 \, \tfrac12 |T_j| = c_0 > 0 . $$ {#eq:hkk-lower-sum}
Burada $c_0 = 0.001$ yeter. Üst sınır için, $E$ üzerinde $\frac p2 > 1$ üssüyle Hölder eşitsizliğini, sonra @lem:hkk-meyer lemmasını kullanırız:
$$ \int_E \sum_j |P_{v_j} f_j|^2 \, dx \le |E|^{1 - 2/p} \, \Big\lVert \Big( \sum_j |P_{v_j} f_j|^2 \Big)^{1/2} \Big\rVert_p^2 \le \varepsilon^{1 - 2/p} \, (C_p N)^2 \, \Big\lVert \Big( \sum_j 1_{R_j} \Big)^{1/2} \Big\rVert_p^2 . $$ {#eq:hkk-upper-sum}
@lem:hkk-reach gereğince $R_j$'ler ayrıktır, dolayısıyla son norm $1$'dir. Buradan her $\varepsilon > 0$ için $c_0 \le \varepsilon^{1 - 2/p} (C_p N)^2$'dir. Bu, küçük $\varepsilon$ için yanlıştır.
:::

İspat üç olgu kullanır: bir yarı düzlem kütleyi komşu üçgene taşır, birçok yön vardır ve $p > 2$ küçük bir küme üzerinde yoğunlaşmayı cezalandırır. Bir çokgenin sonlu sayıda yönü vardır, dolayısıyla onun için bir çelişki yoktur. Ama düzgün bir çokgenin normu, kenarlarının sayısı büyüdükçe sınırsız büyümek zorundadır. Yoksa @prop:hml-rules önermesinin 5. kuralı diski verirdi.

::: example ex:hkk-slow-growth (Birçok yön gerekir)
İspat $p = 4$ için kaç yarı düzlem gerektirir? $A$, $2^k$ ince üçgenli bir ağacın $v_j$ yönleri için @eq:hkk-meyer içinde $C_p N$'nin yerindeki en iyi sabit olsun. @exr:hkk-best-ratio alıştırmasının ağacı için, $|T| = 1$ iken, $|E| \le \frac{2}{k+2}$'dir. @eq:hkk-lower-sum ve @eq:hkk-upper-sum ile şunu elde ederiz:
$$ A \ge \sqrt{c_0} \, \Big( \frac{k+2}{2} \Big)^{\frac12 - \frac1p} , \qquad c_0 = \tfrac12 (0.045)^2 . $$ {#eq:hkk-slow-growth}
$p = 4$ için kuvvet $\frac14$'tür. Tek bir yarı düzlem zaten $A \ge 1$ gerektirir ve sağ taraf, yalnızca $k$ yaklaşık $1.95$ milyondan büyük olduğunda $1$'den büyüktür. Demek ki sabit sınırsız büyür, ama alt sınır yalnızca yönlerin sayısının logaritmasının bir kuvveti gibi büyür. $2$'ye yakın $p$ için kuvvet $0$'a yakındır ve $p = 2$ için hiçbir şey büyümez.
:::

Teoremin Fourier serileri için bir sonucu vardır. $\mathbb{T}^2$ simidi üzerindeki $f$ için, $|k_i| \le N$ kareleri üzerindeki kısmi toplamlar $1 < p < \infty$ için $L^p$'de $f$'ye yakınsar. $|k| \le N$ diskleri üzerindeki kısmi toplamlar bunu bütün $f \in L^p$ için yalnızca $p = 2$ ise yapar (@exr:hkk-partial-sums). Daha pürüzsüz bir kesim işe yarar. Bochner ve Riesz'in ortalamalarının yuvardaki sembolü $(1 - |\xi|^2)^a$'dır ve @thm:hrs-bochner-riesz onlar için sınırlar verir.

::: check chk:hkk-ball
1. @thm:hkk-fefferman, bir kare için neden @prop:hml-polygon ile çelişmez?
2. İspat $p > 2$'yi nerede kullanır ve böylece $p < 2$ durumu neden bitmiş olur?
3. $|P_{v_j} f_j|$'yi $T_j$'nin tabanının orta noktasında hesaplayın.
4. $1_{\{1 \le |\xi| < 2\}}$ bir $p \ne 2$ için bir $L^p$ çarpanı mıdır?
:::

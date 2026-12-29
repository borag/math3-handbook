---
title: Zayıf tekilliği olan çekirdekler ve alternatif
source: content/N24-integral-equations/02-fredholm-determinant/03-fdet-alternative.md
source_hash: "d2801ca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Potansiyel teorisinin çekirdekleri sürekli değildir. Bir eğri üzerinde $\log|x - y|$ ile, bir yüzey üzerinde $\frac{1}{|x - y|}$ ile karşılaşırız. Denklemin henüz determinantı yoktur, ama bir teorem çözümlerini sayar. Onu aralıklar, eğriler ve yüzeyler için aynı anda ispatlarız.

Bu kısım boyunca $X$, boş olmayan her açık kümenin ölçüsünün pozitif olduğu sonlu bir Borel ölçüsü taşıyan kompakt bir metrik uzaydır. Uzaklık için $|x - y|$, ölçü için $dy$ yazarız. Ayrıca şu koşulu sağlayan $c, d > 0$ sayılarının bulunduğunu varsayarız:
$$ \text{ölçü: } \{ y : |x - y| < \rho \} \le c \, \rho^d \qquad \text{şunların hepsi için: } x \in X , \; \rho > 0 . $$ {#eq:fdet-balls}
Bir aralık için $d = 1$'dir. Yay uzunluğuyla pürüzsüz kapalı bir eğri için $d = 1$, alanıyla pürüzsüz kapalı bir yüzey için $d = 2$'dir. @eq:fdet-balls gereğince her noktanın ölçüsü 0'dır.

::: definition def:fdet-weak (Zayıf tekilliği olan çekirdekler)
$X$'te $x \ne y$ için tanımlı ve sürekli olan bir $k(x, y)$ fonksiyonu için, $x \ne y$ iken $|k(x, y)| \le \dfrac{M}{|x - y|^\alpha}$ olan $M$ ve $0 \le \alpha < d$ sayıları varsa $k$'ye **zayıf tekilliği olan çekirdek** (kernel with a weak singularity) denir. $\alpha$'ya $k$'nin bir üssü deriz. $k^{\mathsf T}(x, y) = k(y, x)$ fonksiyonuna $k$'nin **devrik çekirdek**i (transposed kernel) denir. Operatörler şunlardır:
$$ (Ku)(x) = \int_X k(x, y) \, u(y) \, dy , \qquad (K^{\mathsf T}u)(x) = \int_X k(y, x) \, u(y) \, dy . $$
:::

Sürekli bir çekirdeğin üssü $0$'dır ve $k^{\mathsf T}$'nin üsleri $k$'ninkilerle aynıdır. $\log|x - y|$ logaritması için her $\alpha > 0$ bir üstür. Volterra denklemleri için @def:volt-weak, bir aralık üzerinde $\alpha = 1 - \beta$ üssüyle, aynı düşünceyi içerir.

İşin çoğunu bir kestirim yapar. $0 \le \alpha < d$ için, şunu sağlayan bir $C$ sabiti vardır:
$$ \int_{|x - y| < r} \frac{dy}{|x - y|^\alpha} \le C \, r^{d - \alpha} \qquad \text{şunların hepsi için: } x \in X , \; r > 0 . $$ {#eq:fdet-ball-integral}
Bunu ispatlamak için yuvarı $j \ge 0$ ile $2^{-j-1} r \le |x - y| < 2^{-j} r$ kabuklarına bölün. @eq:fdet-balls gereğince $j$ kabuğu en çok $(2^{-j-1}r)^{-\alpha} \, c \, (2^{-j} r)^d = 2^\alpha c \, r^{d - \alpha} \, 2^{-j(d - \alpha)}$ verir. $j$ üzerinden toplam bir geometrik seridir ve $\alpha < d$ olduğundan yakınsar.

::: theorem thm:fdet-weak-compact (Zayıf tekilliği olan çekirdekler kompakt operatörler verir) {lean="none: the library has no theory of integral operators with weakly singular kernels"}
$k$, $X$ üzerinde zayıf tekilliği olan bir çekirdek olsun. O zaman $K$, $C(X)$ üzerinde ve $L^2(X)$ üzerinde kompakt bir operatördür.
:::

::: proof
$t \le 1$ için $\varphi(t) = 0$, $1 \le t \le 2$ için $\varphi(t) = t - 1$ ve $t \ge 2$ için $\varphi(t) = 1$ olsun. $x \ne y$ için $k_n(x, y) = \varphi(n|x - y|) \, k(x, y)$ ve $k_n(x, x) = 0$ koyun. O zaman $k_n$, köşegenin yakınında 0 olduğundan, $X \times X$ üzerinde süreklidir. @eq:fdet-ball-integral gereğince her $x$ için
$$ \int_X |k - k_n|(x, y) \, dy \le \int_{|x - y| < 2/n} \frac{M \, dy}{|x - y|^\alpha} \le \varepsilon_n := MC \Big( \frac 2n \Big)^{d - \alpha} \to 0 , $$ {#eq:fdet-cutoff}
ve $x$ ile $y$ yer değiştirince aynı sınır geçerlidir.

*$K_n$ operatörü.* $k_n$ fonksiyonu kompakt $X \times X$ uzayı üzerinde düzgün süreklidir. $V$, $X$'in ölçüsü olsun. $u \in L^2(X)$ için Cauchy-Schwarz eşitsizliği şunu verir:
$$ |K_n u(x)| \le \max |k_n| \, V^{1/2} \lVert u \rVert_2 , \qquad |K_n u(x) - K_n u(x')| \le \max_y |k_n(x, y) - k_n(x', y)| \, V^{1/2} \lVert u \rVert_2 . $$
Demek ki $K_n$, $L^2(X)$'in birim yuvarını $C(X)$'te sınırlı ve eş sürekli bir kümeye gönderir. @thm:asc-arzela-ascoli gereğince $K_n : L^2(X) \to C(X)$ kompakttır. $C(X) \to L^2(X)$ içerme dönüşümü sınırlıdır, dolayısıyla $K_n$, $C(X)$ üzerinde ve $L^2(X)$ üzerinde kompakttır.

*Limit.* $C(X)$ üzerinde @eq:fdet-cutoff gereğince $\sup_x |Ku - K_n u| \le \varepsilon_n \sup |u|$'dur. Demek ki $Ku$ sürekli fonksiyonların düzgün bir limitidir ve $C(X)$ üzerindeki operatörlerin normunda $K_n \to K$'dir. $L^2(X)$ üzerinde Schur testi (her iki ağırlık 1 alınarak @prop:bop-schur) $\lVert K - K_n \rVert \le \varepsilon_n$ verir. @prop:fred-ideal gereğince kompakt operatörlerin normda bir limiti kompakttır.
:::

## Operatörün kuvvetleri

Sonraki lemma, bir operatörün karesinin daha iyi bir çekirdeği olduğunu ve bir kuvvetinin sınırlı bir çekirdeği olduğunu söyler.

::: lemma lem:fdet-composition (Bileşke) {lean="none: the library has no theory of integral operators with weakly singular kernels"}
$h$ ve $k$, üsleri $\alpha$ ve $\beta$ olan, zayıf tekilliği olan çekirdekler olsun. O zaman $HK$'nin çekirdeği $l(x, y) = \int_X h(x, z) \, k(z, y) \, dz$'dir. Bu, zayıf tekilliği olan bir çekirdektir ve üssü şudur:
$$ \gamma = \alpha + \beta - d \ \text{, eğer } \alpha + \beta > d , \qquad \gamma = 0 \ \text{, eğer } \alpha + \beta < d , \qquad \text{her } \gamma \in (0, d) \ \text{, eğer } \alpha + \beta = d . $$
:::

::: proof
*Sınır.* $x \ne y$, $r = |x - y|$ olsun ve $R$, $X$'in çapı olsun. $\alpha + \beta = d$ ise $\beta$'yı küçük bir $\varepsilon$ kadar büyütün. $|z - y|^{-\beta} \le R^\varepsilon |z - y|^{-\beta - \varepsilon}$ olduğundan buna izin vardır ve bu, $\gamma = \varepsilon$ ile birinci duruma götürür. Artık $\alpha + \beta \ne d$ olsun. $\int |x - z|^{-\alpha} |z - y|^{-\beta} dz$ için bir sınıra ihtiyacımız var.

- $|x - z| < \frac r2$ olan yerde $|z - y| > \frac r2$'dir. @eq:fdet-ball-integral gereğince bu parça en çok $(\frac r2)^{-\beta} \, C (\frac r2)^{d - \alpha} = C (\frac r2)^{d - \alpha - \beta}$'dır. $|z - y| < \frac r2$ olan parçanın sınırı da aynı biçimdedir.
- Her iki uzaklığın en az $\frac r2$ olduğu yerde $|x - z| \le r + |z - y| \le 3|z - y|$'dir. Demek ki fonksiyon en çok $3^\beta |x - z|^{-\alpha - \beta}$'dır. $\alpha + \beta < d$ için bunun $X$ üzerindeki integrali @eq:fdet-ball-integral gereğince sınırlıdır. $\alpha + \beta > d$ için $j \ge 0$ ile $2^j \frac r2 \le |x - z| < 2^{j+1} \frac r2$ kabuklarını kullanın. Bunlar en çok, ortak çarpanı $2^{d - \alpha - \beta} < 1$ olan bir geometrik seriyi, $\sum_j (2^j \frac r2)^{-\alpha - \beta} \, c \, (2^{j+1} \frac r2)^d = C' \, r^{d - \alpha - \beta}$'yı verir.

$r \le R$ olduğundan $\alpha + \beta < d$ için bütün parçalar sınırlıdır. Bu, $\gamma$ ile verilen sınırdır.

*Süreklilik.* Son ispattaki gibi kesilmiş $h_n, k_n$ çekirdekleriyle $l_n(x, y) = \int h_n(x, z) \, k_n(z, y) \, dz$ olsun. Bu çekirdekler düzgün süreklidir, dolayısıyla $l_n$ süreklidir. $|x - y| \ge \delta$ ve $\frac 2n < \frac \delta2$ olsun. $hk - h_n k_n$ fonksiyonu, $|x - z| < \frac2n$ ya da $|z - y| < \frac2n$ olan yerler dışında 0'dır. Birinci kümede $|z - y| > \frac \delta2$'dir, dolayısıyla @eq:fdet-cutoff gereğince integrali en çok $(\frac\delta2)^{-\beta} (\frac2n)^{d - \alpha}$'nın bir sabit katıdır. İkinci küme de benzerdir. Demek ki $|x - y| \ge \delta$ için düzgün olarak $l_n \to l$'dir ve $l$ köşegenin dışında süreklidir.

*Operatör.* $u \in L^2(X)$ olsun. $|h|, |k|$ çekirdekleri $L^2(X)$ üzerinde sınırlı operatörler verir, dolayısıyla hemen her $x$ için $\iint |h(x, z)| |k(z, y)| |u(y)| \, dy \, dz < \infty$'dur. Fubini teoremi bu $x$'ler için $HKu(x) = \int l(x, y) u(y) \, dy$ verir.
:::

::: example ex:fdet-half-power (Toplamı $d$ olan üsler)
$[0, 1]$ üzerinde $k(x, y) = |x - y|^{-1/2}$ olsun. Burada $\alpha + \beta = 1 = d$'dir. $x < y$ ve $\delta = y - x$ için $l$'nin $x < z < y$ üzerindeki parçası $\int_0^\delta \frac{ds}{\sqrt{s(\delta - s)}} = \pi$'dir. $z < x$ üzerindeki parça $\int_0^x \frac{ds}{\sqrt{s(s + \delta)}} = 2 \operatorname{arsinh} \sqrt{x/\delta}$'dır ve $z > y$ üzerindeki parça benzerdir. Demek ki
$$ l(x, y) = \pi + 2 \operatorname{arsinh} \sqrt{\frac{x}{y - x}} + 2 \operatorname{arsinh} \sqrt{\frac{1 - y}{y - x}} \qquad (x < y) . $$
Bu sınırlı değildir, ama yalnızca bir logaritma gibi büyür (@fig:fdet-weak). $K^3$'ün çekirdeği sınırlıdır.
:::

::: figure fig:fdet-weak {fig=n24-fdet-weak width=0.8}
$x = 0.4$ için, $[0, 1]$ üzerinde $|x - y|^{-1/2}$ çekirdeği (kesikli) ve operatörünün karesinin $l(x, y)$ çekirdeği (düz çizgi). İkisi de $y = x$'te sonsuzdur. Birincisi bir kuvvet gibi, ikincisi $2 \log \frac{1}{|x - y|}$ gibi büyür.
:::

::: lemma lem:fdet-regularity ($L^2$ içindeki çözümler süreklidir) {lean="none: the library has no theory of integral operators with weakly singular kernels"}
$k$, $X$ üzerinde zayıf tekilliği olan bir çekirdek olsun.

1. $K^m$'nin sınırlı bir çekirdeği olduğu ve $K^m$'nin $L^2(X)$'i $C(X)$'in içine gönderdiği bir $m \geq 1$ vardır.
2. $u \in L^2(X)$, $g \in C(X)$ ve hemen her yerde $u - Ku = g$ ise $u$ hemen her yerde sürekli bir fonksiyona eşittir.
:::

::: proof
$\alpha$, $k$'nin bir üssü olsun. @lem:fdet-composition gereğince, $K^j$'nin $\alpha_j$ üssü $d - \alpha$'dan büyük olduğu sürece $K^{j+1}$ operatörünün üssü $\alpha_{j+1} = \alpha_j - (d - \alpha)$'dır. Üs her seferinde aynı pozitif miktar kadar azalır. Demek ki birkaç adımdan sonra $d - \alpha$'dan küçük ya da ona eşittir. Eşitlik yalnızca bir $j \ge 1$ tam sayısı için $\alpha = \frac{jd}{j + 1}$ ise ortaya çıkar. Bu sayılar $d$'ye doğru artar ve $d$'den küçük herhangi bir sayının altında yalnızca sonlu sayıda vardır. Demek ki biraz daha büyük bir $\alpha < d$ hepsinden kaçınır. Bu, son ispattaki gibi, yine $k$'nin bir üssüdür. O zaman sonraki kuvvetin üssü 0'dır ve çekirdeği sınırlıdır.

$l$, $|l| \le M'$ ile $K^m$'nin bu sınırlı çekirdeği, $l_n$ de onun kesilmiş biçimi olsun. $u \in L^2(X)$ için
$$ \Big| \int (l - l_n)(x, y) \, u(y) \, dy \Big| \le M' \int_{|x - y| < 2/n} |u| \, dy \le M' \, c^{1/2} \Big( \frac2n \Big)^{d/2} \lVert u \rVert_2 , $$
Bu, Cauchy-Schwarz eşitsizliğinden ve @eq:fdet-balls eşitsizliğinden çıkar. Demek ki $K^m u$ sürekli fonksiyonların düzgün bir limitidir ve bu, 1. maddeyi ispatlar. 2\. madde için $u = g + Ku$'yu $m - 1$ kez kendi içine koyun. Bu, $u = g + Kg + \dots + K^{m-1}g + K^m u$ verir. @thm:fdet-weak-compact ve 1. madde gereğince sağdaki bütün terimler süreklidir.
:::

## Alternatif

Bir $A$ matrisi ile devriğinin rankı aynıdır ve $Ax = b$, ancak ve ancak $A^{\mathsf T}v = 0$ olan her $v$ için $b^{\mathsf T} v = 0$ ise çözülebilirdir. Aynısı integral denklemleri için de doğrudur. Eşleme, karmaşık eşlenik olmadan $\int uv$'dir ve Fubini teoremi gereğince
$$ \int_X (Ku) \, v \, dx = \int_X u \, (K^{\mathsf T}v) \, dx \qquad \text{şunlar için: } u, v \in L^2(X) . $$ {#eq:fdet-transpose}

::: theorem thm:fdet-alternative (Devrik çekirdekle Fredholm alternatifi) {lean="none: the library has the alternative for compact operators but not integral operators and their transposed kernels"}
$k$, $X$ üzerinde zayıf tekilliği olan bir çekirdek olsun.

1. $u = Ku$'nun $u \in C(X)$ çözümleri ile $v = K^{\mathsf T}v$'nin $v \in C(X)$ çözümleri, aynı sonlu boyutta uzaylar oluşturur.
2. $g \in C(X)$ için $u - Ku = g$ denkleminin, ancak ve ancak $v = K^{\mathsf T}v$ olan her $v \in C(X)$ için $\int_X g v \, dx = 0$ ise bir $u \in C(X)$ çözümü vardır.
3. $u = Ku$'nun $C(X)$'te yalnızca $0$ çözümü varsa her $g \in C(X)$ için $u - Ku = g$'nin tam olarak bir çözümü vardır ve $(I - K)^{-1}$, $C(X)$ üzerinde sınırlı bir operatördür.

Üç ifade $C(X)$ yerine $L^2(X)$ ile de doğrudur ve 1. maddedeki iki uzay değişmez.
:::

::: proof
*$L^2(X)$'te.* $v \in L^2(X)$ için $f_v(u) = \int uv$ olsun. $\bar v$ ile kullanılan @thm:hilb-riesz-frechet gereğince, doğrusal $v \mapsto f_v$ dönüşümü $L^2(X)$'ten onun dual uzayına birebir örten bir dönüşümdür. $K'$ dual operatörü $(K'f)(u) = f(Ku)$ ile tanımlanır ve @eq:fdet-transpose, $K' f_v = f_{K^{\mathsf T}v}$ der. Demek ki ancak ve ancak $v = K^{\mathsf T}v$ ise $f_v = K' f_v$'dir. $K$ operatörü @thm:fdet-weak-compact gereğince kompakttır. Demek ki $z = 1$ ile @thm:fred-alternative boyutların eşitliğini ve 3. maddeyi, @prop:fred-solvability ise 2. maddeyi verir.

*$L^2(X)$'ten $C(X)$'e.* $k$ ve $k^{\mathsf T}$ çekirdeklerinin ikisinin de zayıf tekilliği vardır. $g = 0$ ile @lem:fdet-regularity gereğince, $u = Ku$'nun ya da $v = K^{\mathsf T}v$'nin $L^2(X)$'teki her çözümünün sürekli bir temsilcisi vardır. Yalnız bir temsilcisi vardır, çünkü bir noktada farklı olan iki sürekli fonksiyon boş olmayan bir açık küme üzerinde farklıdır ve bu kümenin ölçüsü pozitiftir. Hemen her yerde $u = Ku$ olan sürekli bir $u$, aynı nedenle bunu her yerde sağlar. Demek ki $L^2(X)$'teki ve $C(X)$'teki uzaylar aynıdır ve 1. madde çıkar.

$g \in C(X)$ olsun. $u - Ku = g$'nin $L^2(X)$'te bir çözümü varsa bu çözüm @lem:fdet-regularity gereğince süreklidir. Demek ki $C(X)$ için 2. madde, $L^2(X)$ için 2. maddeden çıkar. 3\. madde, $C(X)$ üzerindeki kompakt $K$ operatörü için @thm:fred-alternative teoremidir.
:::

$k$ yerine $\lambda k$ ile $u - \lambda K u = g$ için teoremi elde ederiz. O zaman devrik denklem, $\lambda$ gerçek olmasa da, aynı $\lambda$ ile $v = \lambda K^{\mathsf T}v$'dir.

::: pitfall pit:fdet-transpose-adjoint (Devrik, eşlenik değildir)
N7'de bir Hilbert uzayında bir çözümün varlığı için koşul $T^*$ ve $\langle h, y \rangle = 0$'ı kullanır. $K$'nin eşleniğinin çekirdeği $\overline{k(y, x)}$'tir ve iç çarpımda da bir karmaşık eşlenik vardır. İkisi birbirini götürür. Karmaşık çekirdekler için, $\overline{k(y, x)}$ çekirdeğini $\int gv$ eşlemesiyle kullanmak gibi, iki biçimi karıştırmak yanlıştır.
:::

::: example ex:fdet-alternative (Bir koşul)
$[0, 1]$ üzerinde $k(x, y) = 2x$ olsun. $v = K^{\mathsf T}v$ denklemi $v(x) = \int_0^1 2y \, v(y) \, dy$'dir, dolayısıyla $v$ sabittir ve her sabit bir çözümdür. @thm:fdet-alternative gereğince $u(x) - 2x \int_0^1 u(y) \, dy = g(x)$ denklemi, ancak ve ancak $\int_0^1 g = 0$ ise çözülebilirdir. $u = Ku$'nun çözümleri $x$'in katlarıdır, dolayısıyla böyle bir $g$ için çözümler, herhangi bir $C$ sabitiyle $g(x) + Cx$'tir. İki uzayın boyutu aynıdır, 1'dir, ama fonksiyonları aynı değildir.
:::

::: check chk:fdet-alternative
1. $X$, $\mathbb{R}^3$'teki, alanıyla birim küre olsun. Bir $\{ y : |x - y| < \rho \}$ küresel başlığının alanı $\rho \le 2$ için $\pi \rho^2$'dir. Hangi $\alpha$'lar için $|x - y|^{-\alpha}$ zayıf tekilliği olan bir çekirdektir? $\int_X \frac{dy}{|x - y|}$'yi hesaplayın.
2. Bir yüzey ($d = 2$) üzerindeki bir çekirdeğin üssü $\alpha = 1.5$'tir. @lem:fdet-composition gereğince $K^2, K^3, K^4$'ün üsleri nedir?
3. $k$, $k(x, y) = k(y, x)$ ile gerçek olsun. $u - Ku = g$'nin çözülebilirliği için koşulu “devrik” sözcüğü olmadan ifade edin.
:::

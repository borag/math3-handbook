---
title: Montel teoremi
source: content/N5-complex-analysis/10-riemann-mapping/02-rmt-montel.md
source_hash: "cc5a2242"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}$ içinde her sınırlı dizinin yakınsak bir alt dizisi vardır. $C(U)$ içinde bu geçerli değildir: bir aralıktaki $\sin(k x)$ fonksiyonları $1$ ile sınırlıdır ve hiçbir alt dizi düzgün yakınsamaz. Holomorf fonksiyonlar için sınır yeterlidir. Holomorf fonksiyonlardan oluşan bir aile için bir sınır, Cauchy kestirimleri sayesinde, daha küçük kümeler üzerinde türevleri de sınırlar. Gerisini Arzelà-Ascoli teoremi tamamlar.

## Yerel sınırlı ve normal aileler

::: definition def:rmt-locally-bounded (Yerel sınırlı aile)
$U$ açık olsun. $U$ üzerindeki fonksiyonlardan oluşan bir $\mathcal{F}$ ailesi, her kompakt $K \subseteq U$ için, $|f(z)| \le M_K$ eşitsizliğini her $f \in \mathcal{F}$ ve her $z \in K$ için sağlayan bir $M_K$ sayısı varsa **yerel sınırlı aile** (locally bounded family) olarak adlandırılır.
:::

::: lean def:rmt-locally-bounded
:::

Her noktanın yakınında bir sınır istemek de aynı şeydir: her $a \in U$ için, $\mathcal{F}$ ailesinin bütün üyelerinin ortak bir sayıyla sınırlı olduğu bir $D(a, r)$ diski vardır. Gerçekten de kompakt bir küme, bu tür sonlu sayıda diskle örtülür. Bütün $U$ üzerinde ortak bir sayıyla sınırlı olan bir aile bir **yerel sınırlı aile**dir, ama karşıtı geçerli değildir. $\mathbb{D}$ üzerindeki $\{ n z^n : n \ge 1 \}$ ailesi $\bar D(0, r)$ üzerinde $\max_n n r^n$ ile sınırlıdır ve $\mathbb{D}$ üzerinde sınırlı değildir.

::: definition def:rmt-normal-family (Normal aile)
Bir $\mathcal{F} \subseteq H(U)$ ailesinin her dizisinin $U$ üzerinde yerel düzgün yakınsayan bir alt dizisi varsa, $\mathcal{F}$ bir **normal aile**dir (normal family).
:::

::: lean def:rmt-normal-family
:::

Limitin $\mathcal{F}$ içinde olması gerekmez, ama @thm:cif-weierstrass gereğince $H(U)$ içindedir. Metrik uzaylar diliyle, $\mathcal{F}$ ancak ve ancak $H(U)$ içindeki kapanışı kompakt ise normaldir. Bazı kitaplar yerel düzgün olarak $\infty$'a ıraksayan alt dizilere de izin verir. Biz vermiyoruz.

::: example ex:rmt-powers (z'nin kuvvetleri)
$f_n(z) = z^n$ olsun. $\mathbb{D}$ üzerinde aile $1$ ile sınırlıdır ve $\bar D(0, r)$ üzerinde $|z^n| \le r^n$ olduğundan $f_n \to 0$ yerel düzgün yakınsar. Yani aile $\mathbb{D}$ üzerinde normaldir. $|a| = 1$ olan bir $a$ noktasını içeren bir bölgede ise normal değildir. Yerel düzgün yakınsayan bir alt dizi, $a$ çevresindeki bir diskte yakınsardı. Bu disk $|z| > 1$ olan noktalar içerir ve orada $|z^n| \to \infty$ olur. @fig:rmt-montel içindeki resim, bu fonksiyonları gerçek eksen üzerinde gösteriyor.
:::

::: figure fig:rmt-montel {fig=n5-rmt-montel width=0.5}
$[0, 1.25]$ üzerinde $n = 1, 3, 8, 20, 50$ için $x^n$ fonksiyonları, $1.25$ yüksekliğinde kesilmiştir. $1$'in solunda, $r < 1$ olan her $[0, r]$ aralığında $0$'a düzgün yakınsarlar. $1$'in sağında sınırsız büyürler.
:::

## Cauchy kestirimlerinden eş süreklilik

::: proposition prop:rmt-equicontinuous (Yerel sınırlı aileler eş süreklidir)
$\mathcal{F} \subseteq H(U)$ yerel sınırlı olsun ve $K \subseteq U$ kompakt olsun. O zaman, öyle bir $L$ sayısı vardır ki her $f \in \mathcal{F}$ ve $|z - w| < r$ olan her $z, w \in K$ için $|f(z) - f(w)| \le L |z - w|$ olur. Burada $r > 0$ yalnızca $K$ ve $U$'ya bağlıdır. Özellikle $\mathcal{F}$ üyelerinin $K$ üzerindeki kısıtlamaları eş sürekli bir aile oluşturur (@def:asc-equicontinuous).
:::

::: proof
$K$ kompakt olduğundan, $K$ ile kapalı $\mathbb{C} \setminus U$ kümesi arasındaki $d$ uzaklığı pozitiftir. $3 r < d$ olacak şekilde bir $r > 0$ seçin ve $K' = \{ z : \operatorname{dist}(z, K) \le 2 r \}$ olsun. O zaman $K'$, $U$'nun kompakt bir alt kümesidir ve her $f \in \mathcal{F}$ için $K'$ üzerinde $|f| \le M$ olur. $\operatorname{dist}(\zeta, K) \le r$ olan her $\zeta$ noktası için $\bar D(\zeta, r) \subseteq K'$ olduğundan, Cauchy kestirimleri (@thm:cif-estimates) gereğince $|f'(\zeta)| \le M/r$ olur. $|z - w| < r$ olan $z, w \in K$ alın. $[z, w]$ doğru parçası $D(z, r)$ içinde yer alır ve orada $|f'| \le M/r$ olduğundan
$$ |f(z) - f(w)| = \Big| \int_{[w, z]} f'(\zeta) \, d\zeta \Big| \le \frac{M}{r} |z - w| . $$
Böylece $L = M/r$ işe yarar. $\varepsilon > 0$ verildiğinde $\delta = \min(r, \varepsilon / L)$ sayısı, $K$'nin her noktasında her $f$ için uygundur.
:::

::: lean prop:rmt-equicontinuous
:::

## Montel teoremi

::: theorem thm:rmt-montel (Montel teoremi) {lean="none: this library has only that the limits are holomorphic, not that a locally bounded family is normal"}
Yerel sınırlı bir $\mathcal{F} \subseteq H(U)$ ailesi normaldir. Yakınsak dizilerinin limitleri $U$ üzerinde holomorftur.
:::

::: proof
$(f_k)$, $\mathcal{F}$ içinde bir dizi olsun ve $(K_n)$, $U$'nun bir tükenişi olsun. Kompakt $K_1$ kümesi üzerinde $f_k$ fonksiyonları ortak bir sayıyla sınırlıdır ve @prop:rmt-equicontinuous gereğince eş süreklidir. Bu durumda $K_1$ üzerindeki $\operatorname{Re} f_k$ gerçek kısımları $C(K_1)$ içinde sınırlı ve eş sürekli bir aile oluşturur. Bu yüzden Arzelà-Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince bunların bir alt dizisi $K_1$ üzerinde düzgün yakınsar. Teoremi bu alt dizinin sanal kısımlarına yeniden uygulayın. Sonuçta $(f_k)$ dizisinin, $K_1$ üzerinde düzgün yakınsayan bir $(f_{1, k})$ alt dizisi elde edilir.

Aynı yolla $(f_{1, k})$ dizisinin, $K_2$ üzerinde düzgün yakınsayan bir $(f_{2, k})$ alt dizisi vardır ve böyle sürer. $g_k = f_{k, k}$ köşegen dizisi $(f_k)$ dizisinin bir alt dizisidir ve @prop:asc-diagonal içindeki gibi, $n$ indisinden itibaren $(f_{n, k})$ dizisinin bir alt dizisidir. Böylece $(g_k)$ her $K_n$ üzerinde düzgün yakınsar. $U$'nun her kompakt alt kümesi bir $K_n$ içinde yer alır, bu yüzden $(g_k)$ yerel düzgün yakınsar. Limiti @thm:cif-weierstrass gereğince holomorftur.
:::

@thm:rmt-montel ile verilen teoreme **Montel teoremi** (Montel's theorem) denir. Bir sınır bilindiğinde kompaktlığı kendiliğinden verir. Dönüşüm teoremindeki sınırlar diskten gelir: $\mathbb{D}$ içine giden dönüşümlerden oluşan bir aile $1$ ile sınırlıdır. Karşıtı da geçerlidir: normal bir aile yerel sınırlıdır (@exr:rmt-montel-converse). Yani $H(U)$ içinde bir kümenin kapanışı ancak ve ancak küme yerel sınırlı ise kompakttır; tıpkı $\mathbb{C}^n$ içinde bir kümenin kapanışının ancak ve ancak küme sınırlı ise kompakt olması gibi.

::: example ex:rmt-normal-families (Normal olan ve olmayan aileler)
Bütün holomorf $f \colon \mathbb{D} \to \mathbb{D}$ fonksiyonlarının ailesi $1$ ile sınırlıdır, bu yüzden normaldir. $\mathbb{D}$ üzerindeki $\{ n z : n \ge 1 \}$ ailesi normal değildir: $z = 1/2$ noktasında $n/2$ değerlerinin yakınsak bir alt dizisi yoktur. $\mathbb{D}$ üzerinde $|p| \le 1$ olan $p$ polinomlarının ailesi normaldir ve limitleri arasında polinom olmayan $e^{z - 1}$ de vardır. Yani normal bir ailenin limiti aileden çıkabilir.
:::

Son iddiayı kontrol etmek kolaydır. $s_n(z) = e^{-1} \sum_{k = 0}^{n} \frac{z^k}{k!}$ polinomları $\mathbb{D}$ üzerinde $|s_n(z)| \le e^{-1} \sum_{k} \frac{1}{k!} = 1$ eşitsizliğini sağlar ve $s_n \to e^{z - 1}$ yerel düzgün yakınsar.

::: check chk:rmt-montel
$\mathbb{D}$ üzerindeki şu ailelerden hangileri normaldir: (a) $\{ z^n + 1/n \}$; (b) $\{ e^{n z} \}$; (c) $\{ f \in H(\mathbb{D}) : |f(z)| \le \frac{1}{1 - |z|} \}$?
:::

---
title: "Alıştırmalar"
source: content/G13-schemes/10-smooth-morphisms/exercises.md
source_hash: "fb83c8d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:smo-seven {level=1}
$f = x^7$ ve $f = x^7 - x$ için, bütün $a \in \mathbb{F}_7$'lerde $f(a + \varepsilon)$'u hesaplayın. İki $x \mapsto f(x)$ morfizması, $\mathbb{F}_7$ üzerindeki $\mathbb{A}^1$'in hangi noktalarında étaledir?
:::

::: exercise exr:smo-double-point {level=1}
$B = k[x]/(x^2)$ olsun. $k$'nin karakteristiği $2$ iken ve $3$ iken $\Omega_{B/k}$'yi ve $k$ üzerindeki boyutunu bulun. $\Omega_{B/k}$ hangi karakteristikler için bir serbest $B$-modülüdür?
:::

::: exercise exr:smo-nodal-five {level=1}
$X$, $\mathbb{F}_5$ üzerindeki $y^2 = x^3 + x^2$ eğrisi olsun. $X$'in $\overline{\mathbb{F}}_5$ üzerindeki, $X$'in pürüzsüz olmadığı bütün noktalarını bulun. $(0, 0)$'daki ve $(-1, 0)$'daki teğet vektörleri bulun.
:::

::: exercise exr:smo-cubic-quintic {level=1}
1. $\mathbb{P}^2_k$'de pürüzsüz bir kübik eğrinin ve derecesi beş olan pürüzsüz bir eğrinin kanonik demetlerini bulun.
2. Hangi $p$ asalları için $x_0^5 + x_1^5 + x_2^5 = 0$ eğrisi $\mathbb{F}_p$ üzerinde pürüzsüzdür?
:::

::: exercise exr:smo-quadratic-rings {level=2}
$d$ tam kare olmayan bir tam sayı ve $B = \mathbb{Z}[\sqrt{d}]$ olsun.

1. $\Omega_{B/\mathbb{Z}}$'yi, eleman sayısını ve değişmeli grup olarak uzunluğunu bulun.
2. $\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$ hangi asallar üzerinde étaledir?
3. Aynısını $\mathbb{Z}[\frac{1 + \sqrt{5}}{2}]$ için yapın ve $\mathbb{Z}[\sqrt{5}]$ ile karşılaştırın.
:::

::: exercise exr:smo-conic-three {level=2}
$X \subset \mathbb{P}^2_{\mathbb{Z}}$, $x^2 + y^2 = 3z^2$ koniği olsun. $X$'in ve $z \neq 0$ afin parçasının kötü asallarını, yani lifi göreli boyutu $1$ olan pürüzsüz bir şema olmayan $p$ asallarını bulun. $X \to \operatorname{Spec}\mathbb{Z}$'nin pürüzsüz olmadığı bütün noktaları da bulun.
:::

::: exercise exr:smo-etale-field {level=2}
$k$ bir cisim ve $X \to \operatorname{Spec} k$ sonlu tipli bir morfizma olsun. Bunun, ancak ve ancak $X$, $K_i$'ler $k$'nin sonlu ayrılabilir genişlemeleri olmak üzere, sonlu sayıda $\operatorname{Spec} K_i$ şemasının ayrık birleşimi ise étale olduğunu gösterin.
:::

::: exercise exr:smo-composition {level=2}
@prop:smo-permanence önermesinin 2. maddesini ispatlayın.
:::

::: exercise exr:smo-product-map {level=2}
$k$ bir cisim ve $m : \mathbb{A}^2_k \to \mathbb{A}^1_k$, $(x, y) \mapsto xy$ morfizması olsun. $m$'nin orijinin dışında göreli boyutu $1$ olan pürüzsüz bir morfizma olduğunu, orijinde ise pürüzsüz olmadığını gösterin. Sonra $(x, y) \mapsto x^2y$'nin pürüzsüz olduğu noktaları bulun.
:::

::: exercise exr:smo-products {level=2}
$X$ ve $Y$, $S$ üzerinde şemalar, $p$ ve $q$, $X \times_S Y$'nin izdüşümleri olsun.

1. $\Omega_{X \times_S Y/S} \cong p^\ast\Omega_{X/S} \oplus q^\ast\Omega_{Y/S}$ olduğunu gösterin.
2. $X$ ve $Y$, bir $k$ cismi üzerinde göreli boyutları $a$ ve $b$ olan pürüzsüz şemalar olsun. $\omega_{X \times Y} \cong p^\ast\omega_X \otimes q^\ast\omega_Y$ olduğunu gösterin. $\mathbb{P}^1_k \times \mathbb{P}^1_k$ için $\omega$ nedir?
:::

::: exercise exr:smo-lean {level=2 lean=true}
Bir $R[x_i : i \in I]$ polinom halkasının $R$ üzerindeki diferansiyeller modülünün serbest olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:smo-lean
:::

::: exercise exr:smo-fifty {level=2 compute=true}
1. $-2 \le a \le 2$ ve $0 \le b \le 9$ olan $50$ tane $y^2 + y = x^3 + ax + b$ eğrisinin kötü asallarını bulun. Bunların kaçı için $3$ kötüdür? Kaçının yalnız bir kötü asalı vardır?
2. $p$'nin, ancak ve ancak $p$, $64a^3 + 27(4b + 1)^2$'yi bölüyorsa kötü olduğunu gösterin.
:::

::: exercise exr:smo-open-diagonal {level=3}
1. $f : X \to S$ yerel olarak sonlu tipli olsun. $f$'nin, ancak ve ancak $\Delta : X \to X \times_S X$ köşegeni bir açık daldırma ise dallanmamış olduğunu gösterin.
2. $i : Y \to X$ étale olan bir kapalı daldırma olsun. $i$'nin bir açık daldırma da olduğunu gösterin.
:::

::: exercise exr:smo-etale-maps {level=3}
$X$ ve $Y$, $S$ üzerinde étale olsun. Her $h : X \to Y$ $S$-morfizmasının étale olduğunu gösterin. İspat, $Y$ hakkındaki varsayımın hangi kısmını kullanır?
:::

::: exercise exr:smo-not-reduced {level=3}
$k = \mathbb{F}_p(t)$, $X = \operatorname{Spec} k[x, y]/(x^p - ty^p)$ ve $U \subset X$, $y \neq 0$ açık kümesi olsun.

1. $U$'nun yerel halkalarını bulun ve $U$'nun düzenli ve boyutunun $1$ olduğunu gösterin. $X$ orijinde düzenli midir?
2. $k' = k(t^{1/p})$ olsun. $U \times_k \operatorname{Spec} k'$'nün indirgenmiş olmadığını ve $X$'in hiçbir noktada $k$ üzerinde pürüzsüz olmadığını gösterin.
3. Şimdi $k = \mathbb{F}_p(s, t)$ olsun. $\mathbb{P}^2_k$'deki $x^p + sy^p + tz^p = 0$ projektif eğrisinin düzenli olduğunu ve hiçbir noktada pürüzsüz olmadığını gösterin.
:::

::: exercise exr:smo-section {level=3}
$X \to S$ göreli boyutu $d$ olan pürüzsüz bir morfizma, $\sigma : S \to X$ bir kesit ve $x = \sigma(s)$ olsun. $x$'in öyle bir $U$ açık komşuluğunun ve $U$ üzerinde öyle $g_1, \dots, g_d$ étale koordinatlarının var olduğunu gösterin ki $\sigma(S) \cap U$, $U$'nun $g_1 = \dots = g_d = 0$ kapalı alt şeması olsun.
:::

::: exercise exr:smo-dense {level=3}
1. $k$ mükemmel ve $X$, $k$ üzerinde yerel olarak sonlu tipli, indirgenmiş bir şema olsun. $X$'in $k$ üzerinde pürüzsüz olduğu noktaların yoğun bir açık küme oluşturduğunu gösterin.
2. $\mathbb{F}_p(t)$ üzerinde, bu kümenin boş olduğu, boyutu $1$ olan indirgenmiş bir şema verin.
:::

::: exercise exr:smo-minkowski {level=4 source=minkowski1891}
$X$ boş olmayan bağlantılı bir şema ve $f : X \to \operatorname{Spec}\mathbb{Z}$ sonlu bir étale morfizma olsun.

1. $x \in X$, $p$ asalı üzerinde bir kapalı nokta olsun. $\mathcal{O}_{X,x}$'in, maksimal ideali $(p)$ olan bir ayrık değerleme halkası olduğunu gösterin. $X$'i $x$'in yakınında $n$ değişkenli $n$ denklemle yazın ve $\mathbb{Z}[x_1, \dots, x_n]$ düzenli halkasını kullanın.
2. Bir $K$ sayı cismi için $X = \operatorname{Spec}\mathcal{O}_K$ olduğunu ve $K$'de hiçbir asalın dallanmadığını gösterin.
3. $f$'nin bir izomorfizma olduğunu göstermek için sayı teorisinin bir teoremini kullanın. Demek ki $\operatorname{Spec}\mathbb{Z}$'nin derecesi $1$'den büyük olan bağlantılı bir sonlu étale örtüsü yoktur.
:::

## Konuşalım

1. “Düzenli, bir uzayın bir özelliğidir; pürüzsüz ise bir ailenin bir özelliğidir.” Bunu bir arkadaşınıza $\operatorname{Spec}\mathbb{Z}[i]$ ile ve $x^p = t$ ile açıklayın.
2. $x^p$'nin türevi $p$ karakteristiğinde $0$'dır, ama $x^p$ sabit değildir. Analizin hangi ifadeleri bu nedenle bozulur? Bu bölümün hangi ifadeleri mükemmel bir cisim gerektirir?
3. Bir topolog, yerel olarak ayrık bir uzayla çarpım olan bir dönüşüme örtü der. “Étale” bundan neyi korur, neden vazgeçer?

Proje: $a$ ve $b$ tam sayılarıyla bir $y^2 = x^3 + ax + b$ eğrisi seçin ve kötü asallarını programla bulun. Her tekil noktada teğet vektörleri ve denklemdeki, derecesi $2$ olan formu bu noktada bulun. Bu form $\mathbb{F}_p$ üzerinde ya da $\mathbb{F}_{p^2}$ üzerinde iki doğrusal formun çarpımı mıdır, yoksa bir kare midir? On eğri için bir tablo yapın.

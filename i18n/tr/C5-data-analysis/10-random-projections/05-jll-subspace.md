---
title: "Alt uzay gömmeleri"
source: content/C5-data-analysis/10-random-projections/05-jll-subspace.md
source_hash: "b2ebc8bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lemma sonlu sayıda uzaklığı korur, ama en küçük karelerin $Xb - y$ artıkları bir alt uzayı doldurur. Bu kısımda ve sonrakinde $n$, uzun bir matrisin satır sayısıdır, $V$, $\mathbb{R}^n$'nin boyutu $d$ olan bir alt uzayıdır ve bir rastgele $S$ matrisi $m \times n$ boyutludur.

## Tanım

::: definition def:jll-subspace-embedding (Alt uzay gömmesi)
$V$, $\mathbb{R}^n$'nin bir alt uzayı ve $0 < \varepsilon < 1$ olsun. Aşağıdaki koşulu sağlayan $m \times n$ boyutlu bir $S$ matrisine $V$ için bir $\varepsilon$-**alt uzay gömmesi** (subspace embedding) denir:
$$ (1 - \varepsilon) \lVert v \rVert^2 \le \lVert S v \rVert^2 \le (1 + \varepsilon) \lVert v \rVert^2 \quad \text{şu vektörlerin her biri için: } v \in V . $$ {#eq:jll-embedding}
:::

::: lean def:jll-subspace-embedding
:::

$n \times d$ boyutlu bir $U$ matrisinin sütunları $V$'nin bir ortonormal tabanı olsun. Her $v \in V$, $\lVert v \rVert = \lVert c \rVert$ olmak üzere $Uc$ biçimindedir, dolayısıyla @eq:jll-embedding, $U^{\mathsf T} S^{\mathsf T} S U$'nun Rayleigh bölümlerini sınırlar. @thm:rayleigh gereğince bu koşul, ancak ve ancak $SU$'nun tekil değerleri $[\sqrt{1 - \varepsilon}, \sqrt{1 + \varepsilon}]$ içindeyse, yani şu eşitsizlik geçerliyse sağlanır:
$$ \lVert U^{\mathsf T} S^{\mathsf T} S U - I \rVert \le \varepsilon . $$ {#eq:jll-embedding-norm}

Lemma doğrudan uygulanamaz, çünkü $V$'nin sonsuz sayıda vektörü vardır. Doğrusallık sayesinde $V$'nin bir küre oluşturan birim vektörlerini korumak yeter ve küreye sonlu bir küme yaklaşır.

## Kürenin ağları

$S^{d-1}$, $\mathbb{R}^d$'nin birim küresi olsun. $\rho > 0$ için, her $y \in S^{d-1}$ bir $t \in T$ noktasına $\rho$'dan küçük bir uzaklıktaysa $T \subseteq S^{d-1}$ kümesi bir $\rho$-ağıdır (@def:cpt-epsilon-net).

::: theorem thm:jll-net (Kürenin ağları)
$d \ge 1$ ve $\rho > 0$ olsun. $S^{d-1}$ küresinin, $T \subseteq S^{d-1}$ olan ve en çok $(1 + 2/\rho)^d$ noktası bulunan bir $\rho$-ağı vardır.
:::

::: proof
Birbirinden farklı her $t, t' \in T$ için $\lVert t - t' \rVert \ge \rho$ ise $T \subseteq S^{d-1}$ kümesine ayrılmış diyelim. O zaman üçgen eşitsizliği gereğince, $t \in T$ olan $B(t, \rho/2)$ açık yuvarları ikişer ikişer ayrıktır ve $B(0, 1 + \rho/2)$ içinde kalır. $r$ yarıçaplı bir yuvarın hacmi $c_d r^d$'dir ve
$$ \lvert T \rvert \, c_d \Big( \frac{\rho}{2} \Big)^d \le c_d \Big( 1 + \frac{\rho}{2} \Big)^d , \qquad \text{dolayısıyla} \qquad \lvert T \rvert \le \Big( 1 + \frac{2}{\rho} \Big)^d . $$
Küme ayrılmış kaldığı sürece kürenin noktalarını birer birer ekleyin. Sınır gereğince bu, hiçbir noktanın eklenemeyeceği ayrılmış bir $T$ kümesiyle durur. O zaman her $y \in S^{d-1}$ için $\lVert y - t \rVert < \rho$ olan bir $t \in T$ vardır, dolayısıyla $T$ bir $\rho$-ağıdır.
:::

::: lean thm:jll-net
:::

@fig:jll-net içindeki resim çemberin bir ağını gösterir.

::: figure fig:jll-net {fig=c5-jll-net width=0.9}
$S^1$ birim çemberinin $\rho = 0.5$ için bir ağı: eşit aralıklı on iki nokta; bu, komşuların birbirinden en az 0.5 uzakta kaldığı en büyük sayıdır. Solda: noktaların çevresindeki 0.5 yarıçaplı diskler çemberi örter. Sağda: 0.25 yarıçaplı diskler, @thm:jll-net teoreminin ispatındaki gibi, örtüşmez ve 1.25 yarıçaplı diskin (kesikli çizgi) içinde kalır.
:::

$d = 2$ ve $\rho = \frac12$ için teorem $5^2 = 25$ noktaya izin verir, @fig:jll-net içindeki ağın ise 12 noktası vardır. Hacim ispatı alanı boşa harcar, ama sonraki ispat yalnızca $C^d$ biçimine gerek duyar.

Bir ağ, simetrik bir matrisin normunu denetler.

::: lemma lem:jll-net-norm (Bir ağ üzerinde norm)
$A$ simetrik bir $d \times d$ matris ve $T$, $S^{d-1}$'in bir $\frac14$-ağı olsun. O zaman şu geçerlidir:
$$ \lVert A \rVert \le 2 \max_{t \in T} \lvert t^{\mathsf T} A t \rvert . $$
:::

::: proof
@thm:rayleigh gereğince bir $y$ birim vektörü için $\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert$'dir. $\lVert y - t \rVert < \frac14$ olan bir $t \in T$ alın. O zaman
$$ y^{\mathsf T} A y - t^{\mathsf T} A t = (y - t)^{\mathsf T} A y + t^{\mathsf T} A (y - t) , $$
olur ve her terimin mutlak değeri en çok $\lVert y - t \rVert \, \lVert A \rVert \le \frac14 \lVert A \rVert$'dır. Dolayısıyla $\lVert A \rVert = \lvert y^{\mathsf T} A y \rvert \le \lvert t^{\mathsf T} A t \rvert + \frac12 \lVert A \rVert$ olur ve bu, sınırı verir.
:::

::: lean lem:jll-net-norm
:::

## Rastgele matrisler alt uzayları gömer

::: theorem thm:jll-subspace (Gauss alt uzay gömmeleri) {lean="none: the proof applies the chi-squared tail bound thm:jll-chi-squared at each point of a net, and Mathlib has no chi-squared law"}
$V$, $\mathbb{R}^n$'nin boyutu $d$ olan bir alt uzayı olsun, $0 < \varepsilon < 1$ ve $0 < \delta < 1$ olsun ve şu koşul sağlansın:
$$ m \ge \frac{24}{\varepsilon^2} \Big( d \ln 9 + \ln \frac{2}{\delta} \Big) . $$ {#eq:jll-subspace-rows}
$G$, elemanları bağımsız standart normal olan $m \times n$ boyutlu bir matris ve $S = G/\sqrt{m}$ olsun. O zaman $S$, en az $1 - \delta$ olasılıkla, $V$ için bir $\varepsilon$-alt uzay gömmesidir.
:::

::: proof
$U$ yukarıdaki gibi olsun ve $A = U^{\mathsf T} S^{\mathsf T} S U - I$ olsun; bu, simetrik bir $d \times d$ matristir. @eq:jll-embedding-norm gereğince $\lVert A \rVert \le \varepsilon$ olduğunu göstermeliyiz. $S^{d-1}$'in en çok $9^d$ noktalı bir $\frac14$-ağı $T$'yi alın ($\rho = \frac14$ ile @thm:jll-net).

$t \in T$ için $Ut$ vektörü $\mathbb{R}^n$'nin bir birim vektörüdür ve $t^{\mathsf T} A t = \lVert S U t \rVert^2 - 1 = Q/m - 1$'dir; burada @eq:jll-chi gereğince $Q = \lVert G U t \rVert^2 \sim \chi^2(m)$'dir. @thm:jll-chi-squared teoremini $\varepsilon$ yerine $\varepsilon/2$ ile uygulayın. $\varepsilon < 1$ olduğundan
$$ \frac{(\varepsilon/2)^2}{2} - \frac{(\varepsilon/2)^3}{3} = \frac{\varepsilon^2}{8} - \frac{\varepsilon^3}{24} \ge \frac{\varepsilon^2}{8} - \frac{\varepsilon^2}{24} = \frac{\varepsilon^2}{12} , $$
olur, dolayısıyla $P(\lvert t^{\mathsf T} A t \rvert \ge \varepsilon/2) \le 2 e^{-m \varepsilon^2 / 24}$'tür. $T$ üzerinde birleşim sınırı gereğince
$$ P\Big( \max_{t \in T} \lvert t^{\mathsf T} A t \rvert \ge \frac{\varepsilon}{2} \Big) \le 2 \cdot 9^d e^{-m \varepsilon^2/24} \le \delta , $$
olur; burada son adım @eq:jll-subspace-rows koşuludur. Bu olayın dışında @lem:jll-net-norm, $\lVert A \rVert < 2 \cdot \varepsilon/2 = \varepsilon$ verir.
:::

Bu, lemmanın ispatıdır; $n$ veri noktasının yerinde bir ağın $9^d$ noktası vardır. Demek ki $m$, $d / \varepsilon^2$ gibi büyür ve $n$'ye bağlı değildir. İspat yalnızca @eq:jll-one-vector kuyruk sınırını kullanır, bu yüzden işaret matrisleri de alt uzayları aynı satır sayısıyla gömer.

## Şaraplar

P. Cortez ve başkalarının verisi Portekiz'den 1599 kırmızı şarap içerir; her şarabın 11 ölçümü ve 0'dan 10'a kadar bir not olan kalitesi vardır [@cortez2009]. $[\mathbf{1} \ X \ y]$ matrisinin 13 sütunu vardır ve matris tam ranklıdır, dolayısıyla $V$ sütun uzayının boyutu $d = 13$'tür.

$\varepsilon = 0.5$ ve $\delta = 0.1$ için @eq:jll-subspace-rows $m = 3030$ satır ister; bu, verinin 1599 satırından çoktur. @fig:jll-subspace içindeki resim bir Gauss matrisinin ne yaptığını gösterir.

::: figure fig:jll-subspace {fig=c5-jll-subspace width=1}
Şaraplar için $SU$'nun 13 tekil değeri, $m$'ye karşı; burada $S$, bir Gauss matrisinin (tohum 17) ilk $m$ satırının $\sqrt{m}$'ye bölünmüşüdür. Kalın çizgiler en büyük ve en küçük tekil değerdir, kesikli eğriler ise Gordon teoreminden gelen $1 \pm \sqrt{13/m}$ eğrileridir. En büyük tekil değer $m = 20$ ve $m = 120$'de üst eğriye yaklaşır, en küçüğü $m = 780$'de alt eğrinin altına düşer. Teorem beklenen değerler hakkındadır.
:::

$m = 200$ için tekil değerler 0.784 ile 1.216 arasındadır, dolayısıyla $\varepsilon = 0.479$'dur; bu, $1 - 0.784^2$ ile $1.216^2 - 1$'in büyüğüdür. $m = 800$ için 0.873 ile 1.087 arasındadırlar ve $\varepsilon = 0.238$'dir.

$m \times d$ boyutlu $GU$ matrisinin elemanları bağımsız standart normaldir. Gordon teoremi, $m \ge d$ için, bu matrisin en küçük tekil değerinin beklenen değerinin en az $\sqrt{m} - \sqrt{d}$, en büyüğünün beklenen değerinin ise en çok $\sqrt{m} + \sqrt{d}$ olduğunu söyler [@vershynin2018]. Demek ki ortalamada $4d/\varepsilon^2$ yakınında bir $m$ yeter; 24 ve $\ln 9$ sabitleri ağın ve birleşim sınırının bedelidir.

::: check chk:jll-subspace
1. @eq:jll-embedding koşulunu $V$'nin birim vektörleri için kontrol etmek neden yeter?
2. $S^0 = \{-1, 1\}$'in bir $\rho$-ağı nedir ve @thm:jll-net $d = 1$ için hangi sınırı verir?
3. $U$'nun sütunları ortonormal, $G$'nin elemanları bağımsız standart normal olsun. $GU$'nun elemanları neden bağımsız ve standart normaldir?
:::

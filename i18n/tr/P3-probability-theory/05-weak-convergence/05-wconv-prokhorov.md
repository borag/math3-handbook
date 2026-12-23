---
title: Sıkılık ve Prokhorov teoremi
source: content/P3-probability-theory/05-weak-convergence/05-wconv-prokhorov.md
source_hash: "042b85a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:wconv-escape örneğinde $\delta_n$'nin kütlesi her sınırlı aralığın dışına çıkar. Kütlesinin çoğunu, aile boyunca düzgün olarak, tek bir kompakt kümede tutan bir dağılım ailesi bu biçimde kütle kaybedemez. Bu kısım, sıkılık denen bu koşulun yakınsak alt diziler verdiğini gösterir: doğru üzerinde Helly teoremiyle, bir Polonya uzayında ise **Prokhorov teoremi** (Prokhorov's theorem) ile.

## Sıkı aileler

::: definition def:wconv-tight (Sıkı aile)
$\Pi$, bir $S$ metrik uzayı üzerindeki dağılımların bir ailesi olsun. Her $\varepsilon > 0$ için, bütün $\mu \in \Pi$ dağılımları için birden $\mu(K) > 1 - \varepsilon$ koşulunu sağlayan bir $K \subseteq S$ kompakt kümesi varsa bu aileye **sıkı** (tight) denir.
:::

$\mathbb{R}$ üzerinde kompakt kümeler $[-a, a]$ aralıklarının içinde kalır, dolayısıyla bir aile ancak ve ancak $a \to \infty$ iken $\sup_{\mu \in \Pi} \mu(\mathbb{R} \setminus [-a, a]) \to 0$ ise sıkıdır.

::: example ex:wconv-tight-normals (Parametreleri sınırlı normal dağılımlar)
$\Pi$, $|m| \le 1$ ve $0 < s \le 1.5$ olan $N(m, s^2)$ normal dağılımlarının ailesi olsun. $\varepsilon = 0.05$ ve $a = 1 + 1.5 \cdot 1.96 = 3.94$ alın. $X$'in dağılımı $N(m, s^2)$ ise $|X| > a$ olması $|X - m| > 1.5 \cdot 1.96$ olmasını gerektirir ve bunun olasılığı $0.05$'ten küçüktür. Böylece $K = [-a, a]$, $\Pi$'deki her dağılımın $1 - \varepsilon$'dan fazlasını taşır. $m \in \{-1, 0, 1\}$ ve $s \in \{0.5, 1, 1.5\}$ olan dokuz dağılım için $K$'nin dışındaki en büyük kütle $0.0255$'tir; bu, $m = \pm 1$ ve $s = 1.5$ için olur.

$n \ge 0$ için $N(n, 1)$ dağılımları sıkı olmayan bir aile oluşturur. Her $a$ için, $n > a + 2$ olan $N(n, 1)$ dağılımı $[-a, a]$ aralığına $\Phi(-2) = 0.0228$'den az kütle verir.
:::

@fig:wconv-tight, sıkı ailenin dağılımlarını ve sıkı olmayan ailenin dağılımlarını gösterir.

::: figure fig:wconv-tight {fig=p3-wconv-tight width=1.0 panels=2}
(a) $\lvert m \rvert \le 1$ ve $s \le 1.5$ olan dokuz $N(m, s^2)$ normal dağılımının yoğunlukları ve her birinin en az $0.95$'ini taşıyan $K = [-3.94, 3.94]$ aralığı (gölgeli). (b) $n = 0, \ldots, 4$ için $N(n, 1)$'in yoğunlukları: hiçbir sabit aralık hepsinin kütlesinin çoğunu taşımaz.
:::

Sınırlı momentler sıkılık verir. $\sup_{\mu \in \Pi} \int |x| \, d\mu(x) = C < \infty$ ise Markov eşitsizliği gereğince her $\mu \in \Pi$ için $\mu(\mathbb{R} \setminus [-a, a]) \le C / a$ olur ve bu $a \to \infty$ iken $0$'a yakınsar. Sonlu bir aile sıkıdır, çünkü $\mathbb{R}$ üzerindeki tek bir $\mu$ dağılımı için $\mu([-a, a]) \to 1$'dir.

## Doğru üzerinde sıkı diziler

::: proposition prop:wconv-tight-real (Doğru üzerinde sıkılık)
$\mu_n$, $\mathbb{R}$ üzerinde sıkı bir dağılım dizisi olsun. O zaman bir alt dizi bir dağılıma zayıf yakınsar. Ayrıca, zayıf yakınsayan her alt dizinin limiti aynı $\mu$ ise $\mu_n \Rightarrow \mu$ olur.
:::

::: proof
Helly teoremi (@thm:wconv-helly) gereğince $F_{n_k}$ dağılım fonksiyonlarından oluşan bir alt dizi, $G$'nin her süreklilik noktasında bir $G$ eksik dağılım fonksiyonuna yakınsar. $\varepsilon > 0$ olsun ve $\mu_n([-a, a]) > 1 - \varepsilon$ eşitsizliğini her $n$ için sağlayan bir $a$ seçin. $G$'nin $x < -a$ ve $y > a$ süreklilik noktalarını seçin. O zaman
$$ G(x) = \lim_k F_{n_k}(x) \le \varepsilon , \qquad G(y) = \lim_k F_{n_k}(y) \ge 1 - \varepsilon . $$
Böylece her $\varepsilon$ için $G(-\infty) \le \varepsilon$ ve $G(\infty) \ge 1 - \varepsilon$ olur; yani $G$ bir dağılım fonksiyonudur. @prop:wconv-cdf gereğince $\mu_{n_k}$, dağılım fonksiyonu $G$ olan dağılıma zayıf yakınsar.

İkinci iddia için $\mu_n \not\Rightarrow \mu$ olduğunu varsayın. O zaman bir $f \in C_b(\mathbb{R})$, bir $\delta > 0$ ve her $k$ için $|\int f \, d\mu_{n_k} - \int f \, d\mu| \ge \delta$ olan bir alt dizi vardır. Bu alt dizi sıkıdır, dolayısıyla birinci iddia gereğince onun da zayıf yakınsayan bir alt dizisi vardır ve varsayım gereğince limit $\mu$'dür. Bu, $\delta$ sınırıyla çelişir.
:::

İkinci iddia, zayıf yakınsaklığı ispatlamanın olağan yoludur: sıkılığı gösterin ve yakınsak her alt dizinin limitini belirleyin. Bölüm 6 limiti karakteristik fonksiyonlar aracılığıyla belirler ve Bölüm 7'deki Lindeberg-Feller teoremi bu yolla ispatlanır.

## Prokhorov teoremi

$\Pi$'deki her dizinin $S$ üzerindeki bir dağılıma zayıf yakınsayan bir alt dizisi varsa, $S$ üzerindeki dağılımların $\Pi$ ailesi *göreli kompakt*tır. Limitin $\Pi$ içinde olması gerekmez. G1'den hatırlayın: bir Polonya uzayı, tam bir metriği olan ayrılabilir bir uzaydır (@def:cplt-polish). $\mathbb{R}^d$, sup metriğiyle $C[0, 1]$ uzayı ve $\mathbb{R}^{\mathbb{N}}$ buna örnektir.

::: theorem thm:wconv-prokhorov (Prokhorov teoremi)
$\Pi$, bir $S$ metrik uzayı üzerindeki dağılımların bir ailesi olsun.

1. $\Pi$ sıkı ise $\Pi$ göreli kompakttır.
2. $S$ bir Polonya uzayı ve $\Pi$ göreli kompakt ise $\Pi$ sıkıdır.
:::

Birinci maddeyi üç adımda ispatlarız: kompakt bir uzay, kompakt bir uzaya gömme ve geri aktarma. Kompakt uzay için araç, N6'daki Riesz temsil teoremidir (@thm:rmk-riesz). Bu teorem, kompakt bir $K$ metrik uzayı için $C(K)$ üzerindeki pozitif doğrusal bir $\Lambda$ fonksiyonelinin, tek bir sonlu $\mu$ Borel ölçüsü için $\Lambda f = \int f \, d\mu$ biçiminde olduğunu söyler.

::: proof
Birinci madde, Adım 1: kompakt bir uzay. $K$ kompakt bir metrik uzay ve $\nu_n$, $K$ üzerinde dağılımlar olsun. N3'teki Stone-Weierstrass teoremi gereğince $C(K)$ ayrılabilirdir (@cor:sw-separable). $f_1, f_2, \ldots$, $C(K)$ içinde yoğun olsun. $\int f_j \, d\nu_n$ sayıları $\lVert f_j \rVert_\infty$ ile sınırlıdır. @thm:wconv-helly teoreminin ispatındaki gibi, köşegen bir $\nu_{n_k}$ alt dizisi için her $j$ için $\int f_j \, d\nu_{n_k}$ yakınsaktır. $f \in C(K)$ ve $\varepsilon > 0$ için $\lVert f - f_j \rVert_\infty < \varepsilon$ olan bir $j$ seçin. O zaman $\int f \, d\nu_{n_k}$ sayıları yakınsak bir diziden en çok $\varepsilon$ kadar farklıdır. Dolayısıyla bir Cauchy dizisi oluştururlar ve her $f \in C(K)$ için şu limit vardır:
$$ \Lambda f = \lim_k \int f \, d\nu_{n_k} $$
$\Lambda$ fonksiyoneli doğrusaldır, $f \ge 0$ için $\Lambda f \ge 0$ ve $\Lambda 1 = 1$'dir. @thm:rmk-riesz gereğince $K$ üzerinde $\Lambda f = \int f \, d\nu$ olan bir $\nu$ ölçüsü vardır ve $\nu(K) = \Lambda 1 = 1$'dir. Böylece $\nu_{n_k} \Rightarrow \nu$.

Adım 2: gömme. $\mu_n$, $\Pi$'de bir dizi olsun. Sıkılığı kullanarak her $n$ için $\mu_n(K_m) > 1 - 1/m$ olan $K_1 \subseteq K_2 \subseteq \cdots$ kompakt kümelerini seçin; gerekirse $K_m$ yerine $K_1 \cup \cdots \cup K_m$ alın. Her kompakt metrik uzay ayrılabilirdir, dolayısıyla $S_0 = \bigcup_m K_m$ ayrılabilir bir metrik uzaydır. Ayrılabilir bir metrik uzay regüler ve ikinci sayılabilirdir, dolayısıyla Urysohn metriklenebilirlik teoremi (@thm:metz-urysohn) gereğince $S_0$'ı $Q = [0, 1]^{\mathbb{N}}$ küpünün bir alt kümesi üzerine götüren bir $\iota$ homeomorfizması vardır. Küp kompakt bir metrik uzaydır. Her $\mu_n$, $S_0$'a $1$ kütlesini verir, dolayısıyla $\hat\mu_n(B) = \mu_n(\iota^{-1}(B) \cap S_0)$, $Q$ üzerinde $\hat\mu_n$ dağılımlarını tanımlar. Adım 1 gereğince bir $\hat\mu_{n_k}$ alt dizisi $Q$ üzerindeki bir $\hat\mu$ dağılımına zayıf yakınsar.

Adım 3: $S$'ye dönüş. $\iota(K_m)$ kümesi kompakttır, dolayısıyla $Q$'da kapalıdır. @thm:wconv-portmanteau teoreminin kapalı küme biçimi gereğince
$$ \hat\mu\big(\iota(K_m)\big) \ge \limsup_k \hat\mu_{n_k}\big(\iota(K_m)\big) = \limsup_k \mu_{n_k}(K_m) \ge 1 - 1/m . $$
Böylece $\hat\mu$, $\bigcup_m \iota(K_m) = \iota(S_0)$ kümesine $1$ kütlesini verir. Bir $A \subseteq S$ Borel kümesi için $\iota(A \cap K_m)$, $\iota(K_m)$ kompakt kümesinin bir Borel kümesidir, çünkü $\iota$, $K_m$'yi bu küme üzerine götüren bir homeomorfizmadır. Şunu tanımlayın:
$$ \mu(A) = \lim_m \hat\mu\big(\iota(A \cap K_m)\big) = \hat\mu\big(\iota(A \cap S_0)\big) . $$
Bu, $S$ üzerinde bir dağılımdır. $F \subseteq S$ kapalı olsun. O zaman $F \cap K_m$ kompakttır, dolayısıyla $\iota(F \cap K_m)$, $Q$'da kapalıdır ve
$$ \limsup_k \mu_{n_k}(F) \le \frac1m + \limsup_k \mu_{n_k}(F \cap K_m) \le \frac1m + \hat\mu\big(\iota(F \cap K_m)\big) \le \frac1m + \mu(F) . $$
$m \to \infty$ alın. Portmanteau teoremi gereğince $\mu_{n_k} \Rightarrow \mu$ olur.

İkinci madde. $S$ için tam bir metrik seçin; zayıf yakınsaklık ve kompaktlık yalnızca topolojiye bağlıdır, dolayısıyla bu metriği kullanabiliriz. $x_1, x_2, \ldots$, $S$ içinde yoğun olsun ve $m, k \ge 1$ için $G_{m,k} = \bigcup_{i \le k} B(x_i, 1/m)$ açık kümesini alın. Sabit $m$ için $k \to \infty$ iken $G_{m,k}$ artarak $S$'ye yaklaşır. İddiamız şu: her $m$ ve $\delta > 0$ için öyle bir $k$ vardır ki her $\mu \in \Pi$ için $\mu(G_{m,k}) > 1 - \delta$ olur. Öyle değilse, her $k$ için $\mu_k(G_{m,k}) \le 1 - \delta$ olan $\mu_k \in \Pi$ vardır. Bir $\mu_{k_j}$ alt dizisi bir $\mu$ dağılımına zayıf yakınsar. Sabit $k$ ve $k_j \ge k$ için $G_{m,k} \subseteq G_{m,k_j}$'dir, dolayısıyla portmanteau teoreminin açık küme biçimi gereğince
$$ \mu(G_{m,k}) \le \liminf_j \mu_{k_j}(G_{m,k}) \le \liminf_j \mu_{k_j}(G_{m,k_j}) \le 1 - \delta . $$
Bu, $k \to \infty$ iken $\mu(G_{m,k}) \to 1$ olmasıyla çelişir.

Şimdi $\varepsilon > 0$ olsun. Her $m$ için, $\mu(G_{m,k_m}) > 1 - \varepsilon 2^{-m}$ eşitsizliğini her $\mu \in \Pi$ için sağlayan bir $k_m$ seçin ve $K$, $\bigcap_m G_{m,k_m}$ kümesinin kapanışı olsun. Her $m$ için $K$, yarıçapı $1/m$ olan $k_m$ tane kapalı yuvarla örtülür, dolayısıyla $K$ tümüyle sınırlıdır. $K$, tam $S$ uzayında kapalıdır, dolayısıyla tamdır ve bu yüzden kompakttır. Her $\mu \in \Pi$ için
$$ \mu(S \setminus K) \le \sum_m \mu(S \setminus G_{m,k_m}) < \sum_m \varepsilon 2^{-m} = \varepsilon . $$
:::

Tek elemanlı bir aile göreli kompakttır, dolayısıyla ikinci madde kendi başına bir sonuç verir: bir Polonya uzayı üzerindeki her dağılım sıkıdır. $\mathbb{R}$ üzerindeki bir dağılım için bu açıktır; ama $C[0, 1]$ üzerindeki bir dağılım için bu, rastgele bir sürekli fonksiyonun, $\varepsilon$ olasılığı farkıyla, kompakt bir fonksiyon kümesinde olduğunu söyler. Arzelà ve Ascoli teoremi (@thm:asc-arzela-ascoli) gereğince böyle bir küme eş sürekli fonksiyonlardan oluşur. P4 bunu, zamanda ve uzayda ölçeklenmiş rastgele yürüyüşlerin dağılımda Brown hareketine yakınsadığını ispatlamak için kullanır.

::: pitfall pit:wconv-relatively-compact (Limit aileden çıkabilir)
$N(0, 1/n)$ normal dağılımları sıkı bir aile oluşturur ve normal dağılım olmayan $\delta_0$'a zayıf yakınsar. Göreli kompaktlık $\Pi$ dışındaki limitlere izin verir. Bir aile ancak limitleri de içeriyorsa kompakttır; Adım 1 gereğince kompakt bir metrik uzay üzerindeki bütün dağılımların ailesi böyledir.
:::

::: check chk:wconv-prokhorov
1. Ortalaması $\lambda \in (0, 5]$ olan bütün Poisson dağılımlarının ailesi sıkı mıdır? Bütün Poisson dağılımlarının ailesi sıkı mıdır?
2. $X_n$, $\sup_n \mathbb{E}[X_n^2] < \infty$ olan rastgele değişkenler olsun. $X_n$'lerin dağılımlarının sıkı bir aile oluşturduğunu gösterin.
3. İspatın Adım 3'ünde $F \cap K_m$ neden yalnızca kapalı değil, kompakt da olmalıdır?
:::

---
title: "Reinhardt bölgeleri"
source: content/N15-several-complex-variables/02-hartogs-extension/03-hart-reinhardt.md
source_hash: "64950dfe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:hart-figure içindeki küme yalnızca $\lvert z \rvert$ ve $\lvert w \rvert$'ye bağlıdır. Böyle kümeler için fonksiyonların ne kadar uzağa genişlediğini kesin olarak söyleyebiliriz. Araç Laurent serisidir.

::: definition def:hart-reinhardt (Reinhardt bölgesi) {lean="none: not in Mathlib"}
Bir $\Omega \subseteq \mathbb{C}^n$ bölgesinde $z \in \Omega$, bütün gerçek $\theta_1, \ldots, \theta_n$'ler için $(e^{i\theta_1} z_1, \ldots, e^{i\theta_n} z_n) \in \Omega$ olmasını gerektiriyorsa $\Omega$'ya **Reinhardt bölgesi** (Reinhardt domain) denir. $z \in \Omega$ ve bütün $j$'ler için $\lvert w_j \rvert \le \lvert z_j \rvert$ olması $w \in \Omega$'yı gerektiriyorsa $\Omega$ *tamdır*.
:::

0 merkezli polidiskler ve yuvarlar tam Reinhardt bölgeleridir. Hartogs şekli, tam olmayan bir Reinhardt bölgesidir. $n = 1$ için Reinhardt bölgeleri, 0 merkezli diskler, düzlem ve 0 merkezli dairesel halkalardır. Burada 0 iç yarıçapına ve $\infty$ dış yarıçapına izin verilir.

$z \in \Omega$ olan bütün $(\lvert z_1 \rvert, \ldots, \lvert z_n \rvert)$'lerin kümesi için $\lvert \Omega \rvert$ yazın. Bütün $\rho_j > 0$ olan $\rho$ için $T_\rho = \mathbb{T}(0, \rho)$ olsun. Bu simit ancak ve ancak $\rho \in \lvert \Omega \rvert$ ise $\Omega$ içindedir.

::: lemma lem:hart-tori (Bir Reinhardt bölgesindeki simitler) {lean="none: not in Mathlib"}
$\Omega$ bir Reinhardt bölgesi olsun. $\lvert \Omega \rvert^* = \{ \rho \in \lvert \Omega \rvert : \rho_j > 0 \text{ bütün şu indisler için: } j \}$ kümesi $\mathbb{R}^n$ içinde açıktır, bağlantılıdır ve boş değildir. Her $z \in \Omega$ için, bütün $j$'lerde $\rho_j > \lvert z_j \rvert$ olan bir $\rho \in \lvert \Omega \rvert^*$ vardır.
:::

::: proof
$z \in \Omega$ olmak üzere $\rho = (\lvert z_1 \rvert, \ldots, \lvert z_n \rvert)$ olsun. O zaman $\rho$ da $\Omega$'dadır ve $\Omega$, $\rho$ yakınındaki bütün noktaları içerir. Demek ki $\lvert \Omega \rvert$, $\rho$ yakınındaki bütün $\sigma \in [0, \infty)^n$'leri içerir. Bu, $\lvert \Omega \rvert^*$'ın açık olduğunu gösterir. Küçük bir $\varepsilon > 0$ için $\sigma = \rho + \varepsilon (1, \ldots, 1)$ ile son iddiayı da verir.

$\rho, \sigma \in \lvert \Omega \rvert^*$ olsun. $\lvert \Omega \rvert$ kümesi bir bölgenin görüntüsüdür, dolayısıyla $\rho$'dan $\sigma$'ya bir $\gamma \colon [0, 1] \to \lvert \Omega \rvert$ yolu vardır. $\gamma$'nın görüntüsü kompakttır ve $\lvert \Omega \rvert$, $[0, \infty)^n$ içinde açıktır. Demek ki bütün $t$'ler ve $0 \le s \le \varepsilon$ için $\gamma(t) + s (1, \ldots, 1) \in \lvert \Omega \rvert$ olacak biçimde bir $\varepsilon > 0$ vardır. $\rho$'dan $\rho + \varepsilon(1, \ldots, 1)$'e gidin, sonra $\gamma + \varepsilon (1, \ldots, 1)$ boyunca ilerleyin, sonra $\sigma$'ya gidin. Bu yol $\lvert \Omega \rvert^*$ içinde kalır.
:::

## Laurent serileri

$\nu \in \mathbb{Z}^n$ için $z^\nu = z_1^{\nu_1} \cdots z_n^{\nu_n}$ olsun; burada $\nu_j = 0$ olan bir çarpan $z_j = 0$ için de 1'dir.

::: theorem thm:hart-laurent (Bir Reinhardt bölgesi üzerinde Laurent serisi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ bir Reinhardt bölgesi ve $f \in \mathcal{O}(\Omega)$ olsun.

1. $\nu \in \mathbb{Z}^n$ için
$$ c_\nu = \frac{1}{(2\pi i)^n} \int_{T_\rho} \frac{f(\zeta)}{\zeta_1^{\nu_1 + 1} \cdots \zeta_n^{\nu_n + 1}} \, d\zeta_1 \cdots d\zeta_n $$ {#eq:hart-laurent}
sayısı bütün $\rho \in \lvert \Omega \rvert^*$'lar için aynıdır.
2. $\Omega$, $z_j = 0$ olan bir nokta içeriyorsa $\nu_j < 0$ olan bütün $\nu$'ler için $c_\nu = 0$'dır.
3. Bütün $z \in \Omega$ için $f(z) = \sum_\nu c_\nu z^\nu$'dür; burada toplam $c_\nu \ne 0$ olan $\nu$'ler üzerindendir. Seri, $\Omega$'nın her kompakt alt kümesi üzerinde normal yakınsar.
4. $\sum_\nu b_\nu z^\nu$, bir $\rho \in \lvert \Omega \rvert^*$ için $T_\rho$ üzerinde $f$'ye normal yakınsarsa bütün $\nu$'ler için $b_\nu = c_\nu$'dür.
:::

::: proof
*Madde 1.* $\rho \in \lvert \Omega \rvert^*$ olsun ve $\rho$'yu içinde bulunduran kapalı bir $Q \subset \lvert \Omega \rvert^*$ kutusu seçin. Bir $\rho_j$ yarıçapını $Q$ içinde değiştirin ve öteki yarıçapları koruyun. Simit üzerindeki integral, herhangi bir sırada bir ardışık integraldir (@thm:fub-fubini), dolayısıyla önce $\zeta_j$ üzerinden integral alabiliriz. $k \ne j$ olan sabit $\zeta_k$'ler için integrand, bir dairesel halka üzerinde $\zeta_j$'nin holomorf bir fonksiyonudur. @thm:laur-laurent gereğince $\lvert \zeta_j \rvert = \rho_j$ üzerindeki integrali değişmez. Demek ki $c_\nu$, yarıçaplar art arda değiştirilince, $Q$ üzerinde sabittir. Bağlantılı bir küme üzerinde yerel sabit olan bir fonksiyon sabittir ve @lem:hart-tori gereğince $\lvert \Omega \rvert^*$ bağlantılıdır.

*Madde 2.* $a_j = 0$ olan $a \in \Omega$ ve $\nu_j < 0$ olsun. @lem:hart-tori ispatı gereğince öyle bir $\varepsilon > 0$ ve $k \ne j$ için öyle $\rho_k > 0$ sayıları vardır ki $\lvert \Omega \rvert$, bu $\rho_k$'lerle ve $0 \le \rho_j \le \varepsilon$ ile bütün noktaları içerir. Bu simitler $\Omega$'nın kompakt bir alt kümesi içindedir. $M$, $\lvert f \rvert$'nin onun üzerindeki maksimumu olsun. O zaman @eq:hart-laurent şunu verir:
$$ \lvert c_\nu \rvert \le M \rho_1^{-\nu_1} \cdots \rho_n^{-\nu_n} . $$ {#eq:hart-laurent-estimate}
Burada $\rho_j \to 0$ için $\rho_j^{-\nu_j} \to 0$'dır ve $c_\nu$, $\rho_j$'ye bağlı değildir. Demek ki $c_\nu = 0$'dır.

*Madde 3, yakınsaklık.* $a \in \Omega$ olsun. $a$'nın, üzerinde yakınsamanın normal olduğu bir komşuluğunu buluruz. Her kompakt küme böyle sonlu sayıda komşulukla örtülür. $a_j \ne 0$ olan bütün $j$'ler için $2\delta < \lvert a_j \rvert$ olacak ve
$$ A = \{ z : \bigl\lvert \lvert z_j \rvert - \lvert a_j \rvert \bigr\rvert \le 2\delta \text{ bütün şu indisler için: } j \} $$
$\Omega$'nın bir alt kümesi olacak biçimde $\delta > 0$ seçin. $A$ kümesi kapalı dairesel halkaların ve disklerin bir çarpımıdır. Kompakttır, dolayısıyla bir $M$ için $A$ üzerinde $\lvert f \rvert \le M$'dir. $\nu$, $c_\nu \ne 0$ olan bir indis olsun. Madde 2 gereğince $a_j = 0$ ise $\nu_j \ge 0$'dır. $\nu_j \ge 0$ ise $\rho_j = \lvert a_j \rvert + 2\delta$, $\nu_j < 0$ ise $\rho_j = \lvert a_j \rvert - 2\delta$ koyun. O zaman $T_\rho \subseteq A$'dır. Şimdi $z$, bütün $j$'ler için $\bigl\lvert \lvert z_j \rvert - \lvert a_j \rvert \bigr\rvert < \delta$ koşulunu sağlasın. @eq:hart-laurent-estimate gereğince
$$ \lvert c_\nu z^\nu \rvert \le M \prod_{j=1}^n \Bigl( \frac{\lvert z_j \rvert}{\rho_j} \Bigr)^{\nu_j} \le M \prod_{j=1}^n q_j^{\lvert \nu_j \rvert} . $$ {#eq:hart-normal}
Burada $q_j < 1$, $\frac{\lvert a_j \rvert + \delta}{\lvert a_j \rvert + 2\delta}$ ile, $a_j \ne 0$ için, $\frac{\lvert a_j \rvert - 2\delta}{\lvert a_j \rvert - \delta}$'nın büyük olanıdır. $\prod q_j^{\lvert \nu_j \rvert}$'nin $\mathbb{Z}^n$ üzerinden toplamı, yakınsak serilerin bir çarpımıdır.

*Madde 4.* @eq:hart-laurent içinde $f$ yerine $\sum b_\nu \zeta^\nu$ serisini koyun ve terim terim integral alın. $\zeta_j^{k - 1}$'in 0 merkezli bir çember üzerindeki integrali $k = 0$ için $2\pi i$, öteki $k$ tam sayıları için 0'dır. Demek ki $c_\nu = b_\nu$'dür.

*Madde 3, toplam $f$'dir.* $s$ serinin toplamı olsun. $c_\nu \ne 0$ olan her terim madde 2 gereğince $\Omega$ üzerinde holomorftur, dolayısıyla @thm:hsev-weierstrass gereğince $s \in \mathcal{O}(\Omega)$'dır. Madde 4 gereğince $g = f - s$'nin bütün @eq:hart-laurent katsayıları 0'dır. Merkezleri 0 olan açık dairesel halkaların bir $A' = A_1 \times \cdots \times A_n \subseteq \Omega$ çarpımı üzerinde $g = 0$ olduğunu iddia ediyoruz. O zaman @thm:hsev-identity gereğince $\Omega$ üzerinde $g = 0$'dır.

İddia, $n$ üzerinden tümevarımla ispatlanır. $n = 1$ için bu @thm:laur-laurent teoremidir. $n \ge 2$ için $z' \in A_1 \times \cdots \times A_{n-1}$'i sabitleyin ve $w = z_n$'ye göre açın:
$$ g(z', w) = \sum_{k \in \mathbb{Z}} g_k(z') w^k , \qquad g_k(z') = \frac{1}{2\pi i} \int_{\lvert \zeta \rvert = \rho_n} \frac{g(z', \zeta)}{\zeta^{k + 1}} \, d\zeta . $$
@thm:hart-figure ispatındaki gibi her $g_k$ holomorftur. Laurent katsayıları, $g$'nin $\nu_n = k$ olan @eq:hart-laurent katsayılarıdır, dolayısıyla 0'dır. Tümevarımla bütün $k$'ler için $g_k = 0$'dır ve $A'$ üzerinde $g = 0$'dır.
:::

Madde 2 fonksiyonları şimdiden genişletir. $\Omega$ her $z_j = 0$ düzlemiyle kesişiyorsa Laurent serisi bir kuvvet serisidir. Bütün koordinatları 0'dan farklı olan bir noktada yakınsayan bir kuvvet serisi, aşağıdaki @lem:hart-abel gereğince, bir polidisk üzerinde yakınsar.

## Bir kuvvet serisi nerede yakınsar

Çok değişkende terimlerin sırası belirli değildir, dolayısıyla $\sum_\nu c_\nu z^\nu$'nün $z$'de *yakınsaması* $\sum_\nu \lvert c_\nu z^\nu \rvert < \infty$ demektir. Bir kuvvet serisinin *yakınsaklık bölgesi*, serinin yakınsadığı bütün noktaların kümesinin içidir (iç noktalarının kümesidir). Bu bölge boş olabilir.

::: lemma lem:hart-abel (Abel lemması) {lean="none: Mathlib has only the case of one variable"}
$\rho_j > 0$ ve bütün $\nu$'ler için $\lvert c_\nu \rvert \rho^\nu \le M$ olsun. O zaman $\sum_\nu c_\nu z^\nu$, $P(0, \rho)$'nun her kompakt alt kümesi üzerinde normal yakınsar.
:::

::: proof
Kompakt bir alt küme, bir $q < 1$ için $\overline{P}(0, q\rho)$ içindedir. Orada $\lvert c_\nu z^\nu \rvert \le M q^{\lvert \nu \rvert}$'dür ve @eq:hsev-geometric gereğince $\sum_\nu q^{\lvert \nu \rvert} = (1 - q)^{-n}$'dir.
:::

Bir Reinhardt bölgesinin ikinci bir resmi vardır. Şunu tanımlayalım:
$$ \log \lvert \Omega \rvert = \{ (\log \rho_1, \ldots, \log \rho_n) : \rho \in \lvert \Omega \rvert^* \} \subseteq \mathbb{R}^n . $$ {#eq:hart-log}

::: definition def:hart-log-convex (Logaritmik dışbükeylik) {lean="none: not in Mathlib"}
$\log \lvert \Omega \rvert$ kümesi dışbükey ise $\Omega$ Reinhardt bölgesi bir **logaritmik dışbükey Reinhardt bölgesi**dir (logarithmically convex Reinhardt domain).
:::

$z_j = 0$ olan noktalar bu resimde yoktur, çünkü $\log 0 = -\infty$'dur. Tam bir bölge için hiçbir şey kaybolmaz: @lem:hart-tori gereğince bölge, $\rho \in \lvert \Omega \rvert^*$ olan $P(0, \rho)$ polidisklerinin birleşimidir.

::: proposition prop:hart-log-convex (Yakınsaklık bölgeleri) {lean="none: not in Mathlib"}
$G$, bir $\sum_\nu c_\nu z^\nu$ kuvvet serisinin yakınsaklık bölgesi olsun ve boş olmasın. O zaman $G$ tam, logaritmik dışbükey bir Reinhardt bölgesidir. Seri, $G$'nin her kompakt alt kümesi üzerinde normal yakınsar, dolayısıyla toplamı $G$ üzerinde holomorftur.
:::

::: proof
$a \in G$ olsun. $G$ açık olduğundan, bütün $j$'ler için $\lvert b_j \rvert > \lvert a_j \rvert$ olan bir $b$ noktası içerir. Yakınsak bir serinin terimleri sınırlıdır, dolayısıyla @lem:hart-abel gereğince seri, $\rho_j = \lvert b_j \rvert$ ile $P(0, \rho)$ üzerinde yakınsar. Bu polidisk açıktır, dolayısıyla $G$ içindedir. $a$'yı içerir. Demek ki $G$, 0 merkezli polidisklerin bir birleşimidir. Bu, $G$'yi bağlantılı, bir Reinhardt bölgesi ve tam yapar. $G$'nin kompakt bir alt kümesi, $q < 1$ olmak üzere ve $P(0, \rho)$ bu türden olmak üzere, sonlu sayıda $P(0, q \rho)$ polidiskiyle örtülür ve bunların her biri üzerinde yakınsama normaldir.

$\rho, \sigma \in \lvert G \rvert^*$ ve $0 < t < 1$ olsun. @lem:hart-tori gereğince, bütün $j$'ler için $\tilde\rho_j > \rho_j$ ve $\tilde\sigma_j > \sigma_j$ anlamında daha büyük $\tilde\rho, \tilde\sigma \in \lvert G \rvert^*$ vardır. $M$, bütün $\lvert c_\nu \rvert \tilde\rho^\nu$ ve $\lvert c_\nu \rvert \tilde\sigma^\nu$ için bir sınır olsun. $\tau_j = \tilde\rho_j^{1-t} \tilde\sigma_j^t$ koyun. O zaman
$$ \lvert c_\nu \rvert \tau^\nu = \bigl( \lvert c_\nu \rvert \tilde\rho^\nu \bigr)^{1-t} \bigl( \lvert c_\nu \rvert \tilde\sigma^\nu \bigr)^t \le M . $$ {#eq:hart-hoelder}
@lem:hart-abel gereğince $P(0, \tau) \subseteq G$'dir. Koordinatları $\rho_j^{1-t} \sigma_j^t < \tau_j$ olan nokta $P(0, \tau)$ içindedir. Logaritmaları $(1 - t) \log \rho_j + t \log \sigma_j$'dir, dolayısıyla $\log \lvert G \rvert$ dışbükeydir.
:::

## Örtü

::: theorem thm:hart-reinhardt (Bir Reinhardt bölgesinden genişletme) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$, her $j$ için $z_j = 0$ olan bir nokta içeren bir Reinhardt bölgesi olsun. $\hat L \subseteq \mathbb{R}^n$, $s$, $\log \lvert \Omega \rvert$'nın dışbükey örtüsünde ve $h \in [0, \infty)^n$ olmak üzere bütün $s - h$ noktalarının kümesi olsun ve şunu koyun:
$$ \hat\Omega = \{ z \in \mathbb{C}^n : \text{şöyle bir nokta vardır: } s \in \hat L \text{ ve } \lvert z_j \rvert < e^{s_j} \text{ bütün şu indisler için: } j \} . $$ {#eq:hart-hull}

1. $\hat\Omega$, $\Omega$'yı içeren tam, logaritmik dışbükey bir Reinhardt bölgesidir ve $\Omega$'yı içeren bu türden başka her bölgenin içindedir.
2. Her $f \in \mathcal{O}(\Omega)$'nın tam olarak bir $F \in \mathcal{O}(\hat\Omega)$ genişlemesi vardır. $F$, $f$'nin Laurent serisinin toplamıdır ve bu serinin yalnızca bütün $j$'ler için $\nu_j \ge 0$ olan terimleri vardır.
:::

::: proof
*Madde 1.* Açık $\log \lvert \Omega \rvert$ kümesinin dışbükey örtüsü açıktır, dolayısıyla $\hat L$ açıktır. Aynı zamanda dışbükeydir ve noktalarından birinin bütün koordinatlarda altında kalan her noktayı içerir. $\hat\Omega$ kümesi 0 merkezli polidisklerin bir birleşimidir, dolayısıyla tam bir Reinhardt bölgesidir. Bir $s \in \hat L$ noktası için $\hat L$ içinde daha büyük bir $s + \varepsilon (1, \ldots, 1)$ noktası vardır. Demek ki $\log \lvert \hat\Omega \rvert = \hat L$'dir ve $\hat\Omega$ logaritmik dışbükeydir. @lem:hart-tori gereğince her $z \in \Omega$ için bütün $j$'lerde $\rho_j > \lvert z_j \rvert$ olan bir $\rho \in \lvert \Omega \rvert^*$ vardır, dolayısıyla $z \in \hat\Omega$'dır.

$G \supseteq \Omega$ tam ve logaritmik dışbükey olsun. O zaman $\log \lvert G \rvert$ dışbükeydir ve $\log \lvert \Omega \rvert$'yı içerir. $G$ tam olduğundan, bir noktayla birlikte onun altındaki bütün noktaları içerir. Demek ki $\hat L \subseteq \log \lvert G \rvert$'dir. $s \in \hat L$ ile bütün $j$'ler için $\lvert z_j \rvert < e^{s_j}$ ise, yine $G$ tam olduğundan, $z \in G$'dir.

*Madde 2.* @thm:hart-laurent teoreminin 2 numaralı maddesi gereğince $f$'nin Laurent serisi bir kuvvet serisidir ve 3 numaralı maddesi gereğince $\Omega$ üzerinde yakınsar. Demek ki yakınsaklık bölgesi $G$, $\Omega$'yı içerir. @prop:hart-log-convex ve madde 1 gereğince $\hat\Omega$'yı içerir ve $F$ toplamı orada holomorftur. @thm:hart-laurent teoreminin 3 numaralı maddesi gereğince $\Omega$ üzerinde $F = f$'dir. Genişleme @thm:hsev-identity gereğince tek türlü belirlidir.
:::

Hartogs şekli için $\log \lvert H \rvert$, $s, t < 0$ çeyrek düzleminde L biçiminde bir kümedir ve $\hat H = \Delta^2$'dir. Kısım 3.7, $\hat\Omega$'dan daha ileri gidilemeyeceğini gösterir.

::: example ex:hart-bidiscs (İki bidisk)
$\Omega = \{ \lvert z \rvert < 1, \lvert w \rvert < 2 \} \cup \{ \lvert z \rvert < 2, \lvert w \rvert < 1 \}$ olsun. $s = \log \lvert z \rvert$ ve $t = \log \lvert w \rvert$ ile $\log \lvert \Omega \rvert$ kümesi, köşeleri $(0, \log 2)$ ve $(\log 2, 0)$ olan iki çeyrek düzlemin birleşimidir. İki köşeden geçen doğru $s + t = \log 2$'dir. Demek ki dışbükey örtü $s < \log 2$, $t < \log 2$ ve $s + t < \log 2$ ile verilir ve
$$ \hat\Omega = \{ \lvert z \rvert < 2 , \ \lvert w \rvert < 2 , \ \lvert zw \rvert < 2 \} . $$
@fig:hart-log iki resmi de gösterir. $\Omega$'nın hacmi $4\pi^2 + 4\pi^2 - \pi^2 = 7\pi^2 \approx 69.09$'dur. $\hat\Omega$ için $\lvert w \rvert$'nin üst sınırı, $\lvert z \rvert \le 1$ ise 2, ondan sonra $\frac{2}{\lvert z \rvert}$'dir. @eq:hsev-volume gereğince
$$ \lambda(\hat\Omega) = 4\pi^2 \Bigl( \int_0^1 \rho \cdot \frac{2^2}{2} \, d\rho + \int_1^2 \rho \cdot \frac{4}{2 \rho^2} \, d\rho \Bigr) = 4\pi^2 (1 + 2 \log 2) \approx 94.21 . $$
Demek ki $\Omega$ üzerindeki her holomorf fonksiyon, hacmi %36 daha büyük olan bir kümeye genişler.
:::

::: figure fig:hart-log {fig=n15-hart-log width=0.95 panels=2}
@ex:hart-bidiscs içindeki iki bidisk ve örtü. Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde yeni kısım $\lvert zw \rvert = 2$ eğrisinin altındadır. Sağda: logaritmalar düzleminde bu eğri bir doğrudur ve örtü dışbükeydir.
:::

::: check chk:hart-reinhardt
1. $\{ (z, w) : \lvert z - 1 \rvert < 2 , \lvert w \rvert < 1 \}$ bir Reinhardt bölgesi midir?
2. $\{ 0 < \lvert z \rvert < 1 , \lvert w \rvert < 1 \}$ üzerinde $\frac1z + zw$ fonksiyonu veriliyor. Laurent katsayıları nelerdir? @thm:hart-reinhardt teoreminin hangi varsayımı sağlanmaz?
3. Bütün $\nu = (k, k)$'ler için $c_\nu = 1$, $\nu \ge 0$ olan öteki $\nu \in \mathbb{Z}^2$'ler için $c_\nu = 0$ olsun. Yakınsaklık bölgesi nedir ve $\log \lvert G \rvert$ nedir?
:::

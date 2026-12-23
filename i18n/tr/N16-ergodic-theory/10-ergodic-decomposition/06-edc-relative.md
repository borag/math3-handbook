---
title: "Bir çarpan üzerinde çarpımlar"
source: content/N16-ergodic-theory/10-ergodic-decomposition/06-edc-relative.md
source_hash: "2cc4c2a6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$'in $x$ ve $x'$ noktalarını, çarpandaki görüntüleri aynı olmak koşuluyla, bağımsız olarak seçin. Bu, $X \times X$ üzerinde bir ölçü verir. Bu kısımda bütün uzaylar standarttır.

::: definition def:edc-relative (Göreli bağımsız birleştirme)
$\pi : X \to Y$ ve $\pi' : X' \to Y$, iki sistemden aynı $(Y, \mathcal{C}, \nu, S)$ sistemine çarpan dönüşümleri olsun. $\mu_y$ ve $\mu'_y$, bunların, @thm:edc-disintegration teoreminin 3. maddesindeki koşullu ölçüleri olsun. $X \times X'$ üzerindeki
$$ \lambda(W) = \int_Y (\mu_y \times \mu'_y)(W) \, d\nu(y) $$ {#eq:edc-relative}
ölçüsüne iki sistemin $Y$ üzerindeki **göreli bağımsız birleştirme**si (relatively independent joining) denir. Bir sistemin iki kopyası ve $\mathcal{Y} = \pi^{-1}\mathcal{C}$ için $\mu \times_{\mathcal{Y}} \mu$ yazarız.
:::

$W = A \times A'$ için $y \mapsto \mu_y(A) \, \mu'_y(A')$ fonksiyonu ölçülebilirdir ve π-λ teoremi her $W$ için ölçülebilirliği verir. Sistemler ve $S$ tersinir ise $\lambda$, @def:orn-joining anlamında bir birleştirmedir. Aşağıdaki 3. maddeye, iki sistem için @exr:edc-common-factor alıştırmasına bakın. @fig:edc-relative bir örnek gösterir.

::: figure fig:edc-relative {fig=n16-edc-relative width=0.95 panels=2}
Sol: üç noktalı bir $Y$ çarpanı üzerinde bir sistem. Çubuklar $X$'in noktalarının ağırlıklarıdır. Sağ: $\mu \times_{\mathcal{Y}} \mu$ ölçüsü. $Y$'nin her noktası üzerinde bir blok vardır ve bloğun üzerindeki ölçü, $\mu_y$'nin kendisiyle çarpımıdır. Blokların dışında ölçü $0$'dır.
:::

::: proposition prop:edc-relative (Göreli bağımsız birleştirme)
$\pi$ bir çarpan dönüşümü, $\mathcal{Y} = \pi^{-1}\mathcal{C}$ ve $\lambda = \mu \times_{\mathcal{Y}} \mu$ olsun.

1. Bütün sınırlı ölçülebilir $f$ ve $g$ için
$$ \int f(x) \, g(x') \, d\lambda(x, x') = \int \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \, d\mu , $$ {#eq:edc-relative-integral}
ve bu özelliği taşıyan yalnızca $\lambda$ ölçüsüdür.
2. $X \times X$ üzerindeki her sınırlı ölçülebilir $H$ için $\int H \, d\lambda = \int \big( \int H(x, x') \, d\mu_x(x') \big) d\mu(x)$'tir.
3. $\lambda$'nın iki izdüşümü de $\mu$'dür. $T$ ve $S$ tersinir ise $T \times T$, $\lambda$'yı korur.
4. $X \times_Y X = \{ (x, x') : \pi(x) = \pi(x') \}$ kümesinin ölçüsü $\lambda(X \times_Y X) = 1$'dir. $C \in \mathcal{Y}$ ise $C \times X$ ile $X \times C$, $\lambda$'nın sıfır ölçülü bir kümesi kadar farklıdır.
:::

::: proof
*1. madde.* @eq:edc-relative gereğince sol taraf $\int_Y \int f \, d\mu_y \int g \, d\mu_y \, d\nu(y)$'dir. $\nu = \pi_*\mu$ ve $\mu_x = \mu_{\pi(x)}$ olduğundan bu, sağ taraftır. $f = 1_A$ ve $g = 1_B$ için $\lambda$'nın $A \times B$ kümeleri üzerindeki değerlerini elde ederiz. Bu kümeler, $X \times X$'in σ-cebirini üreten bir π-sistemi oluşturur, dolayısıyla değerler $\lambda$'yı belirler.

*2. madde.* İçteki integral, $H = 1_{A \times B}$ için, π-λ teoremi gereğince de her $H$ için, $x$'e göre ölçülebilirdir. Demek ki sağ taraf, $H$'nin $X \times X$ üzerindeki bir ölçü için integralidir. $H = 1_{A \times B}$ için değeri $\int 1_A \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu = \int \mathbb{E}[1_A \mid \mathcal{Y}] \, \mathbb{E}[1_B \mid \mathcal{Y}] \, d\mu$'dür. Demek ki 1. madde gereğince ölçü $\lambda$'dır.

*3. madde.* @eq:edc-relative-integral içinde $g = 1$ ya da $f = 1$ koyun. Değişmezlik için, $\mathcal{Y}$ @thm:edc-factors gereğince değişmezdir ve @prop:edc-equivariance şunu verir:
$$ \int f(Tx) \, g(Tx') \, d\lambda = \int \big( \mathbb{E}[f \mid \mathcal{Y}] \, \mathbb{E}[g \mid \mathcal{Y}] \big) \circ T \, d\mu = \int f(x) \, g(x') \, d\lambda . $$
Demek ki $T \times T$ her $A \times B$ kümesinin ölçüsünü korur. @prop:mps-pi-system önermesini kullanın.

*4. madde.* $Y$ metrik uzayının köşegeni kapalı olduğundan küme ölçülebilirdir. Hemen hemen her $y$ için $\mu_y(\pi^{-1}\{y\}) = 1$'dir, dolayısıyla $\mu_y \times \mu_y$, $X \times_Y X$'e $1$ ölçüsünü verir. $C = \pi^{-1}B$ ve $\pi(x) = \pi(x')$ ise ancak ve ancak $x' \in C$ iken $x \in C$'dir.
:::

$T$ ve $S$ tersinir ise $\mu \times_{\mathcal{Y}} \mu$, sistemin kendisiyle bir birleştirmesidir. 4. madde gereğince $\mathcal{Y}$ σ-cebirinin çarpımda yalnız bir kopyası vardır. Tersinir standart bir sistemin değişmez bir $\mathcal{Y}$ σ-cebirinin, @thm:edc-factors gereğince, sıfır ölçülü kümeler farkıyla, bir çarpan dönüşümü vardır. Demek ki $\mu \times_{\mathcal{Y}} \mu$ tanımlıdır. @eq:edc-relative-integral gereğince bu, çarpan dönüşümünün seçimine değil, yalnızca $\mathcal{Y}$'ye bağlıdır.

@eq:edc-relative-integral eşitliğini $g \cdot U^n f$'ye ve eşleniğine uygulayın. Sınırlı $f, g$ ve $n \in \mathbb{Z}$ için bu şunu verir:
$$ \int \big\lvert \mathbb{E}[g \cdot U^n f \mid \mathcal{Y}] \big\rvert^2 \, d\mu = \int g(x) \, \overline{g(x')} \, f(T^n x) \, \overline{f(T^n x')} \, d\lambda(x, x') . $$ {#eq:edc-correlation}
Demek ki $(X \times X, \lambda, T \times T)$ için ergodik teoremler, liflerin içindeki korelasyonlara uygulanır.

::: example ex:edc-skew (Birinci koordinatı üzerinde bir çarpık çarpım)
$\alpha$ irrasyonel, $\mathbb{T}^2$ üzerinde $F(x, y) = (x + \alpha, y + x)$ ve $\pi(x, y) = x$ olsun. Koşullu ölçüler $\delta_x \times m$'dir. Demek ki $\lambda$, bağımsız düzgün $x, y, y'$ ile $\big( (x, y), (x, y') \big)$ ikilisinin dağılımıdır. Bu üçlüler üzerinde $F \times F$, $(x, y, y') \mapsto (x + \alpha, y + x, y' + x)$ dönüşümüdür. $y - y'$ fonksiyonu değişmezdir. Demek ki $F$ ergodik olduğu hâlde (@prop:uqe-tower) birleştirme ergodik değildir. Her $c$ için $y - y' = c$ olan ikililer, $(x, y, y') \mapsto (x, y)$ ile, $F$ sisteminin bir kopyasını oluşturur. Bu kopyalar $\lambda$'nın ergodik parçalarıdır. Bölüm 11'de, $\mu \times_{\mathcal{Y}} \mu$ ergodik ise bir sistem $Y$'nin *zayıf karıştırıcı genişlemesidir*. Demek ki $F$ bunlardan biri değildir.
:::

::: check chk:edc-relative
1. $X$'in, ağırlığı $\frac14$ olan dört noktası olsun ve $\pi$ bunların ikisini $a$'ya, ikisini $b$'ye götürsün. $X \times X$'in kaç noktasının $\mu \times_{\mathcal{Y}} \mu$ için ölçüsü pozitiftir ve ağırlıkları nedir?
2. Hangi $f$ fonksiyonları için $\int f(x) \overline{f(x')} \, d\lambda = 0$'dır?
3. @ex:edc-skew örneğinde $f(x, y) = e^{2\pi i y}$ ve $g = \overline{f}$ için @eq:edc-correlation eşitliğinin iki tarafını hesaplayın.
:::

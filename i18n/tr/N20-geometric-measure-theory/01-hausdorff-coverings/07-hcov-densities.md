---
title: Yoğunluklar
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/07-hcov-densities.md
source_hash: "fe6ae202"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük bir yuvarın kütlesi $r^s$ ile karşılaştırıldığında ne kadar büyüktür ve bu, $\mathcal{H}^s$ hakkında ne söyler?

## Tanım

::: definition def:hcov-density (Bir ölçünün yoğunluğu)
$\mu$, bir $\Omega \subset \mathbb{R}^n$ açık kümesi üzerinde bir Radon ölçüsü olsun; $s \ge 0$ ve $x \in \Omega$ olsun. $\mu$'nün $x$ noktasındaki $s$ boyutlu *üst yoğunluğu* ve *alt yoğunluğu* şunlardır:
$$ \Theta^{*s}(\mu, x) = \limsup_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} , \qquad \Theta_*^s(\mu, x) = \liminf_{r \to 0} \frac{\mu(\overline{B}(x, r))}{\omega_s r^s} . $$ {#eq:hcov-density}
Bunlar eşitse, ortak $\Theta^s(\mu, x)$ değerine $x$ noktasında **ölçünün yoğunluğu** (density of a measure) denir.
:::

Açık yuvarlar, @sec:hcov-differentiation kısmında olduğu gibi, aynı sayıları verir ve her iki yoğunluk da $x$'in Borel fonksiyonudur. Bir $E \subset \mathbb{R}^n$ Borel kümesi için $\mathcal{H}^s \llcorner E$ ölçüsü $(\mathcal{H}^s \llcorner E)(B) = \mathcal{H}^s(E \cap B)$ ile tanımlanır. Her kompakt $K$ için $\mathcal{H}^s(E \cap K) < \infty$ ise bu bir Radon ölçüsüdür. Aynısı, bu sınırı sağlayan $\mathcal{H}^s$-ölçülebilir bir $E$ kümesi için de geçerlidir, çünkü o zaman $E$ bir Borel kümesinden bir sıfır kümesi kadar farklıdır.

::: example ex:hcov-segment-density (Bir doğru parçası ve bir köşe)
$E \subset \mathbb{R}^2$ bir doğru parçası ve $\mu = \mathcal{H}^1 \llcorner E$ olsun. Burada $\omega_1 r = 2r$ olur. Bir iç noktada küçük bir yuvar, uzunluğu $2r$ olan bir parça keser, dolayısıyla yoğunluk $1$'dir. Bir uçta parçanın uzunluğu $r$, yoğunluk ise $\frac12$'dir. $E$'nin dışında yoğunluk $0$'dır.

Şimdi bir uca ikinci bir doğru parçası ekleyin. Ortak nokta yeni eğrinin bir köşesidir, orada uzunluğu $r$ olan iki parça buluşur ve yoğunluk her açı için yine $1$'dir. @fig:hcov-density bütün $r$ değerleri için oranları gösteriyor.
:::

::: figure fig:hcov-density {fig=n20-hcov-density width=0.95}
(a) Uzunluğu $2$ olan bir doğru parçası ile uzunluğu $1$ olan bir doğru parçasından oluşan $E$ eğrisi. İşaretli noktalar $a$ ucu, $b$ iç noktası ve $c$ köşesidir. (b) $x = a, b, c$ için $\mathcal{H}^1(E \cap \overline{B}(x, r)) / (2r)$ oranının $r$'ye göre grafiği. $r$, $0$'a giderken değerler $\frac12$, $1$ ve $1$ olur.
:::

## Hausdorff ölçüsüyle karşılaştırma

::: theorem thm:hcov-density-comparison (Yoğunluklarla karşılaştırma)
$\mu$, $\Omega$ üzerinde bir Radon ölçüsü, $A \subset \Omega$ bir Borel kümesi, $s \ge 0$ ve $0 < t < \infty$ olsun.

1. Bütün $x \in A$ için $\Theta^{*s}(\mu, x) \ge t$ ise $\mu(A) \ge t \, \mathcal{S}^s(A) \ge t \, \mathcal{H}^s(A)$ olur.
2. Bütün $x \in A$ için $\Theta^{*s}(\mu, x) \le t$ ise $\mu(A) \le 2^s t \, \mathcal{H}^s(A)$ olur.
:::

::: proof
*Madde 1.* $\mu(A) < \infty$, $0 < t' < t$ ve $\delta, \varepsilon > 0$ olsun. $A \subset U \subset \Omega$ ve $\mu(U) \le \mu(A) + \varepsilon$ olacak şekilde bir $U$ açık kümesi alın. Her $x \in A$, $\mu(\overline{B}(x, r)) \ge t' \omega_s r^s$ koşulunu sağlayan, istenildiği kadar küçük yuvarların merkezidir. @thm:hcov-fill-radon gereğince bu türden, $2r_j \le \delta$ olan sayılabilir sayıda ayrık $\overline{B}(x_j, r_j) \subset U$ yuvarı, $\mu(Z) = 0$ olan bir $Z$ kümesi dışında $A$'yı örter. Dolayısıyla şu elde edilir:
$$ \mathcal{S}^s_\delta(A \setminus Z) \le \sum_j \omega_s r_j^s \le \frac{1}{t'} \sum_j \mu(\overline{B}(x_j, r_j)) \le \frac{\mu(A) + \varepsilon}{t'} . $$
$Z$ kümesi için $Z \subset V \subset \Omega$ ve $\mu(V) \le \varepsilon$ olacak şekilde bir $V$ açık kümesi alın. Her $x \in Z$, $10r \le \delta$ ve $\mu(B(x, r)) \ge t' \omega_s r^s$ olan bir *açık* $B(x, r) \subset V$ yuvarının merkezidir. @thm:ldiff-vitali-lemma içindeki madde 2 gereğince bunların arasında öyle sayılabilir sayıda ayrık $B(z_i, \rho_i)$ yuvarı vardır ki $B(z_i, 5\rho_i)$ yuvarları $Z$'yi örter. Buradan $\mathcal{S}^s_\delta(Z) \le \sum_i \omega_s (5\rho_i)^s \le \frac{5^s}{t'} \, \mu(V) \le \frac{5^s \varepsilon}{t'}$ çıkar. Önce $\varepsilon \to 0$, sonra $\delta \to 0$, sonra $t' \to t$ alın. Bu, $t \, \mathcal{S}^s(A) \le \mu(A)$ verir; gerisini @prop:hcov-spherical verir.

*Madde 2.* $\mathcal{H}^s(A) < \infty$, $t' > t$ ve $\varepsilon > 0$ olsun. $k \ge 1$ için $A_k$, $\mathbb{R}^n \setminus \Omega$ kümesine uzaklığı $\frac1k$'den büyük olan ve bütün $0 < r \le \frac1k$ için $\mu(\overline{B}(x, r)) \le t' \omega_s r^s$ koşulunu sağlayan $x \in A$ noktalarının kümesi olsun. $A_k$ kümeleri Borel kümeleridir, $k$ ile birlikte artarlar ve birleşimleri $A$'dır. $A_k$'yi, çapları $d_j \le \frac1k$ olan ve $\frac{\omega_s}{2^s} \sum_j d_j^s \le \mathcal{H}^s(A) + \varepsilon$ koşulunu sağlayan $U_j$ kümeleriyle örtün. Her $U_j$'nin bir $x_j \in A_k$ noktası içerdiğini varsayabiliriz. $d_j > 0$ ise $U_j \subset \overline{B}(x_j, d_j)$ olur, dolayısıyla şu geçerlidir:
$$ \mu(A_k \cap U_j) \le t' \omega_s d_j^s = 2^s t' \cdot \frac{\omega_s}{2^s} d_j^s . $$ {#eq:hcov-two-to-s}
$d_j = 0$ ise bütün küçük $r$ değerleri için $\mu(\{ x_j \}) \le t' \omega_s r^s$ olur ve bu, $s = 0$ için de, yine @eq:hcov-two-to-s eşitsizliğini verir. $j$ üzerinden toplayın: $\mu(A_k) \le 2^s t' (\mathcal{H}^s(A) + \varepsilon)$. $\varepsilon \to 0$, $k \to \infty$ ve $t' \to t$ alın.
:::

@prop:hcov-spherical içinde olduğu gibi, $2^s$ çarpanı, çapı $d$ olan kümelerin çevresindeki $d$ yarıçaplı yuvarlardan gelir. @exr:hcov-cantor-densities alıştırması her iki sınırı da Cantor kümesi için hesaplar.

::: pitfall pit:hcov-density-zero (Yoğunluğun 0 olması ölçünün 0 olmasını vermez)
$\mu$, doğru üzerindeki Lebesgue ölçüsü ve $s = \frac12$ olsun. O zaman her $x$ için $\Theta^{*s}(\mu, x) = 0$ olur, ama $\mu$ ölçüsü $0$ değildir. Madde 2 her $t > 0$ değerine izin verir ve $\mu(A) > 0$ olan bir $A$ kümesi için yalnızca $\mu(A) \le 2^s t \cdot \infty$ olduğunu söyler. $A$, $\mathcal{H}^s$ ölçüsü sonlu olan kümelerin sayılabilir bir birleşimi ise, $A$ üzerinde $\Theta^{*s}(\mu, x) = 0$ olması gerçekten $\mu(A) = 0$ verir.
:::

::: corollary cor:hcov-density-bounds (Bir kümenin yoğunlukları)
$E \subset \mathbb{R}^n$, her kompakt $K$ için $\mathcal{H}^s(E \cap K) < \infty$ olan bir Borel kümesi olsun. O zaman şu geçerlidir:
$$ 2^{-s} \le \Theta^{*s}(\mathcal{H}^s \llcorner E, x) \le 1 \quad \text{şunlar için: } \mathcal{H}^s\text{-hemen her } x \in E , $$ {#eq:hcov-density-bounds}
ve $\mathcal{H}^s$-hemen her $x \in \mathbb{R}^n \setminus E$ için $\Theta^s(\mathcal{H}^s \llcorner E, x) = 0$ olur.
:::

::: proof
$\mu = \mathcal{H}^s \llcorner E$ ve $t > 0$ olsun. $A = \{ x \notin E : \Theta^{*s}(\mu, x) \ge t \}$ için madde 1, $t \, \mathcal{H}^s(A) \le \mu(A) = 0$ verir. Bütün $k$ değerleri için $t = \frac1k$ alın. Bu, son önermedir.

$t > 1$ olsun ve $A$, $\{ x \in E : \Theta^{*s}(\mu, x) \ge t \}$ kümesinin bir yuvarla kesilen sınırlı bir parçası olsun. O zaman $t \, \mathcal{H}^s(A) \le \mu(A) = \mathcal{H}^s(A) < \infty$ olur, dolayısıyla $\mathcal{H}^s(A) = 0$ bulunur. $0 < t < 2^{-s}$ olsun ve $A$, $\{ x \in E : \Theta^{*s}(\mu, x) \le t \}$ kümesinin sınırlı bir parçası olsun. Madde 2, $2^s t < 1$ olmak üzere $\mathcal{H}^s(A) = \mu(A) \le 2^s t \, \mathcal{H}^s(A)$ verir, dolayısıyla $\mathcal{H}^s(A) = 0$ bulunur. Sayılabilir sayıda $t$ ve sayılabilir sayıda yuvar yeterlidir.
:::

Bölüm 4, doğrultulabilir bir küme üzerinde yoğunluğun hemen her yerde $1$ olduğunu gösterir.

## İçeriğin yoğunluğu

Sonuç, yerel sonlu bir ölçü ve bir Borel kümesi gerektirir. İçerik için ikisine de ihtiyacımız yoktur. Bölüm 11, bir tekil kümenin büyüklüğünü bu yolla kestirir.

::: proposition prop:hcov-content-density (İçeriğin yoğunluğu)
$s > 0$ olsun ve $A \subset \mathbb{R}^n$ herhangi bir küme olsun. O zaman $\mathcal{H}^s$-hemen her $x \in A$ için şu geçerlidir:
$$ \limsup_{r \to 0} \frac{\mathcal{H}^s_\infty(A \cap \overline{B}(x, r))}{\omega_s r^s} \ge 2^{-s} . $$ {#eq:hcov-content-density}
:::

::: proof
$0 < t < 2^{-s}$ ve $k \ge 1$ olsun. $E$, $|x| < k$ olan ve bütün $0 < r \le \frac1k$ için $\mathcal{H}^s_\infty(A \cap \overline{B}(x, r)) \le t \, \omega_s r^s$ koşulunu sağlayan $x \in A$ noktalarının kümesi olsun. $A$'nın @eq:hcov-content-density eşitsizliğini sağlamayan her noktası, en az bir $k$ ve $m \ge 2$ için $t = 2^{-s} (1 - \frac1m)$ ile böyle bir kümede bulunur. Dolayısıyla $\mathcal{H}^s(E) = 0$ olduğunu göstermek yeterlidir.

$0 < \delta \le \frac1k$ ve $\varepsilon > 0$ olsun. $\mathcal{H}^s_\delta(E)$ sayısı sonludur, çünkü $E$ sınırlıdır ve sonlu sayıda küçük küp onu örter. $E$'yi, çapları $d_j \le \delta$ olan ve $\omega_s 2^{-s} \sum_j d_j^s \le \mathcal{H}^s_\delta(E) + \varepsilon$ koşulunu sağlayan boş olmayan $U_j \subset E$ kümeleriyle örtün. İddiamız şudur:
$$ \mathcal{H}^s_\delta(U_j) \le 2^s t \cdot \omega_s 2^{-s} d_j^s . $$ {#eq:hcov-recover}
$d_j = 0$ için her iki taraf da $0$'dır, çünkü $s > 0$. $d_j > 0$ için $x_j \in U_j$ alın. O zaman $U_j \subset A \cap \overline{B}(x_j, d_j)$ olur, dolayısıyla $\mathcal{H}^s_\infty(U_j) \le t \, \omega_s d_j^s$ bulunur. $U_j$'nin bir örtüsünde her kümenin yerine, onun $U_j$ içindeki parçasını koyabiliriz; bu parçanın çapı en çok $d_j \le \delta$ olur. Dolayısıyla $\mathcal{H}^s_\delta(U_j) = \mathcal{H}^s_\infty(U_j)$ olur ve iddia geçerlidir.

@eq:hcov-recover eşitsizliğini $j$ üzerinden toplayın. O zaman $\mathcal{H}^s_\delta(E) \le 2^s t \, (\mathcal{H}^s_\delta(E) + \varepsilon)$ olur ve $\varepsilon \to 0$ ile $\mathcal{H}^s_\delta(E) \le 2^s t \, \mathcal{H}^s_\delta(E)$ de elde edilir. $2^s t$ çarpanı $1$'den küçüktür ve sayı sonludur, dolayısıyla $\mathcal{H}^s_\delta(E) = 0$ olur. Bu, bütün küçük $\delta$ değerleri için geçerlidir.
:::

::: check chk:hcov-densities
1. $E$, $0$'da başlayan ve başka ortak noktası olmayan $m$ doğru parçasından oluşuyorsa $\Theta^1(\mathcal{H}^1 \llcorner E, 0)$ değerini bulun. Bu neden @eq:hcov-density-bounds ile çelişmez?
2. $\mu$, $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü olsun. $s < n$, $s = n$ ve $s > n$ için $\Theta^s(\mu, x)$ değerini bulun.
3. @thm:hcov-density-comparison, $s = 0$ için ne söyler?
:::

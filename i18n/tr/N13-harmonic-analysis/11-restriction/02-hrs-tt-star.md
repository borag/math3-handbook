---
title: "Tek bir sınırın üç biçimi"
source: content/N13-harmonic-analysis/11-restriction/02-hrs-tt-star.md
source_hash: "e588bff5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Genişletme operatörü

Bir operatör için bir sınır, eşlenik operatörü için bir sınıra denktir. Kısıtlamanın eşlenik operatörü, yüzey üzerindeki bir fonksiyondan $\mathbb{R}^n$ üzerinde bir fonksiyon kurar.

::: definition def:hrs-extension (Kısıtlama ve genişletme operatörleri) {lean="none: Mathlib has the Fourier integral of a function against a measure, but no extension operator of a surface"}
$\mu$, $\mathbb{R}^n$ üzerinde sonlu bir Borel ölçüsü olsun. $f \in L^1(\mathbb{R}^n)$ için $Rf$, $\hat f$'nin $\mu$'nün desteğine kısıtlaması olsun. $g \in L^1(\mu)$ için $Eg$ şöyle tanımlansın:
$$ Eg(x) = \int e^{2\pi i x \cdot \xi} \, g(\xi) \, d\mu(\xi) \qquad (x \in \mathbb{R}^n) . $$ {#eq:hrs-extension}
$S$ pürüzsüz bir hiperyüzey, $\sigma$ onun yüzey ölçüsü ve $\mu = \psi\sigma$ ise $E$'ye **yüzeyin genişletme operatörü** (extension operator of a surface) denir.
:::

$Eg$ fonksiyonu sınırlı ve süreklidir. Birim küre için bu, $|\xi| = 1$ olan $e^{2\pi i x \cdot \xi}$ düzlem dalgalarının bir toplamıdır. Bunların her biri $\Delta u = -4\pi^2 u$'yu sağlar, dolayısıyla $Eg$ de sağlar.

$f \in L^1(\mathbb{R}^n)$ ve $g \in L^1(\mu)$ olsun. Fubini teoremi şunu verir:
$$ \int_{\mathbb{R}^n} f \, \overline{Eg} \, dx = \int \hat f \, \overline{g} \, d\mu , \qquad E(Rf) = f * \check\mu , \qquad \check\mu(x) = \int e^{2\pi i x \cdot \xi} \, d\mu(\xi) . $$ {#eq:hrs-duality}
Birinci formül $E$'nin $R$'nin eşlenik operatörü olduğunu söyler. İkincisi için $E(Rf)(x) = \int \int e^{2\pi i (x - y) \cdot \xi} f(y) \, dy \, d\mu(\xi)$ yazar ve sırayı değiştiririz.

$1 \le p, q \le \infty$ ve $A \ge 0$ olsun. Şu iki sınır
$$ \lVert \hat f \rVert_{L^q(\mu)} \le A \, \lVert f \rVert_p \quad (f \in \mathcal{S}(\mathbb{R}^n)) , \qquad \lVert Eg \rVert_{p'} \le A \, \lVert g \rVert_{L^{q'}(\mu)} \quad (g \in L^{q'}(\mu)) $$ {#eq:hrs-dual-bounds}
denktir. Önce $E$ için olan sınırın, en azından sınırlı $g$ Borel fonksiyonları için, geçerli olduğunu varsayalım. O zaman bütün $g$ basit fonksiyonları için $\big| \int \hat f \, \overline g \, d\mu \big| = \big| \int f \, \overline{Eg} \, dx \big| \le A \lVert f \rVert_p \lVert g \rVert_{L^{q'}(\mu)}$'dür. Hölder eşitsizliğinin karşıtı (@lem:hip-converse) $\hat f$ için sınırı verir.

Şimdi $\hat f$ için olan sınırın geçerli olduğunu varsayalım. O zaman aynı eşitsizlik $f \in \mathcal{S}(\mathbb{R}^n)$ ve $g \in L^{q'}(\mu)$ için doğrudur. $f$, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon olsun. $f$'yi büyük bir yuvarın dışında keser ve bir yumuşatıcıyla evrişimini alırız. Bu, $L^1$'de $f_k \to f$ ve $\lVert f_k \rVert_p \le \lVert f \rVert_p$ olan $f_k \in \mathcal{S}(\mathbb{R}^n)$ fonksiyonlarını verir. $Eg$ fonksiyonu sınırlıdır, dolayısıyla eşitsizlik $f$ için de geçerlidir ve @lem:hip-converse, $Eg$ için sınırı verir.

## Yöntem

$q = 2$ için üçüncü bir biçim vardır ve bu yalnızca $\check\mu$ çekirdeğini içerir.

::: lemma lem:hrs-tt-star ($TT^*$ lemması) {lean="none: Mathlib has the identity of the norms of T and TT* for bounded operators, but not this form with p and p'"}
$\mu$, $\mathbb{R}^n$ üzerinde sonlu bir Borel ölçüsü, $1 \le p < \infty$ ve $A \ge 0$ olsun. Şunlar denktir.

1. Bütün $f \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert \hat f \rVert_{L^2(\mu)} \le A \lVert f \rVert_p$'dir.
2. Bütün $g \in L^2(\mu)$ için $\lVert Eg \rVert_{p'} \le A \lVert g \rVert_{L^2(\mu)}$'dür.
3. Bütün $f \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert f * \check\mu \rVert_{p'} \le A^2 \lVert f \rVert_p$'dir.
:::

İspat @exr:hrs-tt-star içindedir. 3'ten 1'e adım tek satırdır:
$$ \lVert \hat f \rVert_{L^2(\mu)}^2 = \int \hat f \, \overline{Rf} \, d\mu = \int f \, \overline{E(Rf)} \, dx \le \lVert f \rVert_p \, \lVert f * \check\mu \rVert_{p'} . $$ {#eq:hrs-tt-star}

Bu, **$TT^*$ yöntemi**dir ($TT^*$ method): $T$'yi bir Hilbert uzayından $L^{p'}$'ye sınırlamak için $TT^*$'ı $L^p$'den $L^{p'}$'ye sınırlayın. Burada $T = E$ ve $T^* = R$'dir ve yıldız eşlenik operatördür. $L^2(\mu)$ Hilbert uzayı ortadan kalkmıştır; onunla birlikte, istediği biçimde salınabilen $g$ fonksiyonu da. Elimizde yalnızca bilinen tek bir fonksiyonla bir evrişim vardır. Bu fonksiyon hakkında iki bilgi hazırdır:

- yüzeyin eğriliği varsa büyük $|x|$ için $|\check\mu(x)|$ küçüktür (@thm:hos-surface-decay);
- $\check\mu$'nün dönüşümü $\mu$ ölçüsüdür, dolayısıyla $\check\mu$'nün parçalarının dönüşümleri yalnızca $S$'nin yakınında büyüktür.

::: example ex:hrs-young (Çekirdeğin büyüklüğünün verdiği)
$\sigma$, $S^{n-1}$'in yüzey ölçüsü olsun. @thm:hos-surface-decay gereğince $|\check\sigma(x)| \le C (1 + |x|)^{-(n-1)/2}$'dir. Demek ki $r > \frac{2n}{n-1}$ için $\check\sigma \in L^r$'dir. Young eşitsizliği (@cor:hip-young), $\frac{1}{p'} + 1 = \frac1p + \frac1r$, yani $r = \frac{p'}{2}$ ise $\check\sigma$ ile evrişimi $L^p$'den $L^{p'}$'ye sınırlar. Bu, @eq:hrs-restriction eşitsizliğini $q = 2$ ile $p' > \frac{4n}{n-1}$ için, yani $p < \frac{4n}{3n+1}$ için verir. $n = 3$ için bu, $p < \frac65$'tir.
:::

Örnek yalnızca birinci bilgiyi kullanır. Kısım 11.4 ikisini de kullanır ve $n = 3$ için $p \le \frac43$ elde eder.

::: check chk:hrs-tt-star
1. $\xi_1, \dots, \xi_m$'de kütleleri $1$ olan $\mu$ ölçüsü için $Eg$'yi yazın. Bunun @fig:hrs-opening içindeki üç tümsekle ilişkisi nedir?
2. @lem:hrs-tt-star içinde $p = 1$'e neden her zaman izin vardır ve en iyi $A$ nedir?
3. @eq:hrs-tt-star, $\mu$ üzerindeki üssün $2$ olmasını nerede kullanır?
:::

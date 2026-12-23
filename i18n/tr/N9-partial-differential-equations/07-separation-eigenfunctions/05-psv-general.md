---
title: "Herhangi bir sınırlı açık küme"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/05-psv-general.md
source_hash: "db79d1a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

L biçimli bir levha ya da kenarı pürüzlü bir levha için özfonksiyonları hiçbir formül vermez. Şimdi bunların, sınır üzerinde hiçbir koşul olmadan, her sınırlı $U \subset \mathbb{R}^n$, $U \ne \varnothing$ açık kümesi için var olduğunu ispatlıyoruz. Önce iki soru gelir. Hangi uzayda ararız ve pürüzlü bir sınır için “$\partial U$ üzerinde $u = 0$” ne demektir?

## Enerji uzayı

::: definition def:psv-energy (Enerji uzayı)
$V(U)$ **enerji uzayı** (energy space), $L^2(U)$'da $v_j \to u$ olan ve $1 \le i \le n$ için her $\partial_i v_j$ dizisi $L^2(U)$'da yakınsayan $v_j \in C_c^\infty(U)$ fonksiyonlarının var olduğu bütün $u \in L^2(U)$'ların kümesidir. Limitler $\nabla u$ vektörünü oluşturur. $u, v \in V(U)$ için $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$ olsun.
:::

::: lean def:psv-energy
:::

$\nabla u$ vektörü diziye bağlı değildir. $F_i$, $\partial_i v_j$'nin limiti ve $\psi \in C_c^\infty(U)$ olsun. $v_j$ için kısmi integrasyon ve Cauchy-Schwarz eşitsizliği gereğince izin verilen $j \to \infty$ limiti şunu verir:
$$ \int_U F_i \, \psi \, dx = -\int_U u \, \partial_i \psi \, dx . $$ {#eq:psv-gradient}
Sağ taraf yalnızca $u$'yu içerir ve test fonksiyonları $L^2(U)$'da yoğundur (@thm:lcvx-mollifier-density). Demek ki $u$, $F_i$'yi belirler.

$V(U)$'nun fonksiyonları, $\partial U$'nun yakınında sıfır olan fonksiyonların limitleridir. Sınırdaki $0$ değerinden anladığımız budur. Bu, hiçbir sınır noktasında bir değer gerektirmez. N11 bu uzayı $H_0^1(U)$ adıyla inceler.

::: proposition prop:psv-poincare (Sıfır sınır değerleri için Poincaré eşitsizliği) {lean="none: Mathlib has no Poincare inequality for functions with zero boundary values"}
$U$, aralarındaki uzaklık $d$ olan iki paralel düzlemin arasında olsun. O zaman şu geçerlidir:
$$ \int_U u^2 \, dx \le \Big( \frac d\pi \Big)^2 D(u, u) \qquad \text{şunların hepsi için: } u \in V(U) , $$ {#eq:psv-poincare}
ve $D$ iç çarpımıyla $V(U)$ bir Hilbert uzayıdır.
:::

Buna **sıfır sınır değerleri için Poincaré eşitsizliği** (Poincaré's inequality for zero boundary values) denir ve @exr:psv-poincare ispatı ister. Sınırda $0$ olan bir fonksiyon, gradyanı büyük olmadan büyük olamaz.

::: definition def:psv-eigenvalue (Dirichlet özdeğeri)
Şunu sağlayan bir $u \in V(U)$, $u \ne 0$ varsa $\lambda$ sayısına $U$'nun bir **Dirichlet özdeğeri** (Dirichlet eigenvalue) denir:
$$ D(u, v) = \lambda \int_U u v \, dx \qquad \text{şunların hepsi için: } v \in V(U) . $$ {#eq:psv-weak-eigen}
Böyle bir $u$, $\lambda$'ya ait bir özfonksiyondur.
:::

::: lean def:psv-eigenvalue
:::

$v = u$ seçimi $\lambda > 0$ verir. $u$ ve $v$, $\lambda \ne \mu$'ye ait özfonksiyonlarsa $\lambda \langle u, v \rangle = D(u, v) = \mu \langle u, v \rangle$'dir, dolayısıyla $L^2(U)$'da ortogonaldirler.

::: proposition prop:psv-classical (Klasik özfonksiyonlar) {lean="none: needs the Green identity on a bounded domain and elliptic regularity, which Mathlib does not have"}
$u$, $\overline U$ üzerinde sürekli ve $U$'da $C^2$ sınıfından olsun; $\partial U$ üzerinde $u = 0$ ve $\int_U |\nabla u|^2 \, dx < \infty$ olsun. O zaman, alışılmış gradyanıyla, $u \in V(U)$'dur. Ayrıca $U$'da $-\Delta u = \lambda u$ ve $u \ne 0$ ise $u$, $\lambda$ Dirichlet özdeğerine ait bir özfonksiyondur.
:::

::: proof
$|s| \le 1$ için $\eta(s) = 0$ ve $|s| \ge 2$ için $\eta(s) = s$ olan bir $\eta \in C^\infty(\mathbb{R})$ alın ve $u_\varepsilon = \varepsilon \eta(u/\varepsilon)$ olsun. Bu fonksiyon $\{ |u| \ge \varepsilon \} \subset U$ kompakt kümesinin dışında $0$'dır ve $u_\varepsilon \to u$ düzgün olarak yakınsar. $\eta'(u/\varepsilon) \nabla u$ gradyanı en çok $C |\nabla u|$'dur ve $u \ne 0$ olan yerde $\nabla u$'ya yakınsar. $u = 0$ ve $\nabla u \ne 0$ olan bir noktanın yakınında $\{ u = 0 \}$ kümesi bir grafiktir; bu ise sıfır ölçülü bir kümedir. Demek ki hemen her yerde $\nabla u_\varepsilon \to \nabla u$'dur, baskın yakınsaklık gereğince de $L^2(U)$'da böyledir. $u_\varepsilon$'un yumuşatılmış kopyaları test fonksiyonlarıdır ve gradyanlarıyla birlikte $u_\varepsilon$'a düzgün yakınsarlar. Buradan $u \in V(U)$'dur.

$v \in C_c^\infty(U)$ için kısmi integrasyon $D(u, v) = -\int_U \Delta u \, v \, dx = \lambda \langle u, v \rangle$ verir. İki taraf da $v$'ye göre $V(U)$ normu için süreklidir, dolayısıyla bu, bütün $v \in V(U)$'lar için geçerlidir.
:::

Demek ki @prop:psv-rectangle önermesinin sinüslü çarpımları ve @thm:psv-disc teoreminin çarpımları yeni anlamda özfonksiyonlardır. İki sistemin her biri tamdır ve başka bir $\lambda$'ya ait bir özfonksiyon, sistemin tamamına ortogonal olurdu. Demek ki kutular için ve disk için olan listeler tam listelerdir.

## Varlık

::: theorem thm:psv-eigenfunctions (Sınırlı bir açık kümenin özfonksiyonları) {lean="none: Mathlib has no Sobolev space H^1_0 of a bounded open set and no Rellich compactness theorem"}
$U \subset \mathbb{R}^n$ sınırlı, açık ve boş olmayan bir küme olsun.

1. Dirichlet özdeğerleri, $\lambda_k \to \infty$ olan bir $0 < \lambda_1 \le \lambda_2 \le \cdots$ dizisi oluşturur; bu dizide her özdeğer, özuzayının sonlu olan boyutu kadar kez yer alır. $L^2(U)$'nun bir tam ortonormal sistemini oluşturan, $\lambda_k$'ye ait $\varphi_k$ özfonksiyonları vardır.
2. Sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra her $\varphi_k$, $U$'da $C^\infty$ sınıfındandır ve orada $-\Delta \varphi_k = \lambda_k \varphi_k$'dir.
3. $u = \sum c_k \varphi_k \in L^2(U)$ olsun. $u \in V(U)$ ancak ve ancak $\sum \lambda_k c_k^2 < \infty$ ise geçerlidir. Bu durumda $D(u, u) = \sum \lambda_k c_k^2$'dir ve seri $u$'ya $V(U)$'da da yakınsar.
:::

Planın dört adımı vardır.

1. $-\Delta u = f$'yi $V(U)$'da Riesz-Fréchet teoremiyle çözün. Bu, $u = Gf$ olan bir $G$ operatörü verir.
2. $V(U)$'nun sınırlı kümelerinin $L^2(U)$'daki kapanışı kompakttır. Demek ki $G$ kompakttır ve spektral teorem 1. maddeyi verir.
3. $e^{\sqrt\lambda s} u(x)$ fonksiyonu Weyl lemması gereğince $U \times \mathbb{R}$'de harmoniktir. Bu, 2. maddeyi verir.
4. 3\. madde için iki iç çarpımı karşılaştırın.

::: proof
*Adım 1.* $f \in L^2(U)$ olsun. @eq:psv-poincare gereğince $v \mapsto \langle f, v \rangle$ dönüşümü $V(U)$ Hilbert uzayı üzerinde sınırlı bir fonksiyoneldir. Demek ki @thm:hilb-riesz-frechet gereğince şunu sağlayan tek bir $Gf \in V(U)$ vardır:
$$ D(Gf, v) = \langle f, v \rangle \qquad \text{şunların hepsi için: } v \in V(U) . $$ {#eq:psv-green-operator}
$v = Gf$ ile $D(Gf, Gf) \le \lVert f \rVert \lVert Gf \rVert \le \frac d\pi \lVert f \rVert D(Gf, Gf)^{1/2}$ elde ederiz. Demek ki $G$, $L^2(U)$'dan $V(U)$'ya sınırlıdır. $\langle f, Gh \rangle = D(Gf, Gh)$ olduğundan $G$, $L^2(U)$ üzerinde öz-eşleniktir. $Gf = 0$ ise $f$ bütün test fonksiyonlarına ortogonaldir, dolayısıyla $f = 0$'dır.

*Adım 2.* $\mathcal{F} = \{ v \in V(U) : D(v, v) \le 1 \}$ kümesinin $L^2(U)$'daki kapanışının kompakt olduğunu gösteriyoruz. Üyelerini $0$ ile $\mathbb{R}^n$'ye genişletin. @thm:lsp-kolmogorov-riesz teoreminin üç koşulunu $p = 2$ için kontrol ediyoruz.

- @eq:psv-poincare gereğince $\mathcal{F}$, $L^2(\mathbb{R}^n)$'de sınırlıdır.
- Bir $v$ test fonksiyonu ve $h \in \mathbb{R}^n$ için $v(x + h) - v(x) = \int_0^1 h \cdot \nabla v(x + th) \, dt$'dir. Cauchy-Schwarz eşitsizliği ve Fubini teoremi $\int |v(x + h) - v(x)|^2 dx \le |h|^2 D(v, v)$ verir. Limit alınarak bu, bütün $v \in V(U)$'lar için geçerlidir. Demek ki ötelemeler düzgün biçimde yakındır.
- $U$'yu içeren bir yuvarın dışında kuyruklar $0$'dır.

Demek ki $G$, $L^2(U)$ üzerinde bir operatör olarak kompakttır. $G$ birebirdir ve @thm:cst-spectral gereğince $G\varphi_k = \mu_k \varphi_k$ olan $\varphi_k$ özvektörlerinden oluşan bir tam ortonormal sistemi vardır. $L^2(U)$ uzayı sonsuz boyutludur, dolayısıyla dizi sonsuzdur ve $\mu_k \to 0$'dır. @eq:psv-green-operator gereğince, $\mu \ne 0$ ile $Gu = \mu u$, bütün $v$'ler için $D(u, v) = \frac1\mu \langle u, v \rangle$ demektir. Demek ki Dirichlet özdeğerleri $\lambda_k = \frac{1}{\mu_k} > 0$ sayılarıdır ve özuzayları aynıdır.

*Adım 3.* $u$, $\lambda$'ya ait bir özfonksiyon olsun ve $U \times \mathbb{R}$ üzerinde $W(x, s) = e^{\sqrt\lambda s} u(x)$ olsun. Weyl lemmasının (@thm:plp-weyl) koşulunu kontrol ediyoruz. $\psi \in C_c^\infty(U \times \mathbb{R})$ olsun. Her $s$ için $\psi(\cdot, s)$ fonksiyonu $U$ üzerinde bir test fonksiyonudur. $\psi$ yerine $\partial_i \psi$ konmuş @eq:psv-gradient ve @eq:psv-weak-eigen gereğince şu geçerlidir:
$$ \int_U u \, \Delta_x \psi \, dx = -D(u, \psi(\cdot, s)) = -\lambda \int_U u \, \psi \, dx . $$
$s$'ye göre iki kısmi integrasyon $\int_{\mathbb{R}} e^{\sqrt\lambda s} \psi_{ss} \, ds = \lambda \int_{\mathbb{R}} e^{\sqrt\lambda s} \psi \, ds$ verir. Birinci özdeşliği $e^{\sqrt\lambda s}$ ile çarpın ve $s$ üzerinden integralini alın. İkincisini $u(x)$ ile çarpın ve $x$ üzerinden integralini alın. Fubini teoremi gereğince toplam şudur:
$$ \int_{U \times \mathbb{R}} W \, ( \Delta_x \psi + \psi_{ss} ) \, dx \, ds = 0 . $$
Demek ki $W$, $U \times \mathbb{R}$ üzerinde harmonik olan bir $w$ fonksiyonuna hemen her yerde eşittir. Fubini teoremi gereğince öyle bir $s_0$ vardır ki hemen her $x$ için $w(x, s_0) = e^{\sqrt\lambda s_0} u(x)$ olur. Buradan $u$, hemen her yerde, $C^\infty$ sınıfından olan $\varphi(x) = e^{-\sqrt\lambda s_0} w(x, s_0)$ fonksiyonuna eşittir. $U$ üzerindeki her $\psi$ test fonksiyonu için $\int_U (\Delta\varphi + \lambda\varphi) \psi \, dx = 0$ elde ederiz, dolayısıyla $-\Delta\varphi = \lambda\varphi$'dir.

*Adım 4.* @eq:psv-weak-eigen gereğince $D(\varphi_j, \varphi_k) = \lambda_j \langle \varphi_j, \varphi_k \rangle$'dir. Demek ki $e_k = \lambda_k^{-1/2} \varphi_k$ fonksiyonları $V(U)$'da ortonormaldir. Bütün $k$'ler için $D(u, \varphi_k) = 0$ ise bütün $k$'ler için $\langle u, \varphi_k \rangle = 0$ ve $u = 0$'dır. Demek ki $V(U)$'da tamdırlar. $u \in V(U)$ için $D(u, e_k) = \sqrt{\lambda_k} \, c_k$'dir ve Parseval özdeşliği (@thm:hilb-parseval), $V(U)$'da yakınsaklıkla, $D(u, u) = \sum \lambda_k c_k^2$ verir. Tersine, $\sum \lambda_k c_k^2 < \infty$ olsun. O zaman $\sum c_k \varphi_k$'nin kısmi toplamları $V(U)$'da bir Cauchy dizisi oluşturur. Oradaki limit aynı zamanda $L^2(U)$'daki limittir, dolayısıyla $u$'dur.
:::

Bundan sonra $\varphi_k$, 2. maddenin pürüzsüz fonksiyonudur. $\varphi_k$'nin $\partial U$'ya kadar sürekli olduğunu ileri sürmüyoruz. @fig:psv-general içindeki gibi, içeri doğru bakan bir köşesi olan bir küme için öyle olduğu gösterilebilir, ama orada $\varphi_1$'in gradyanı sınırlı değildir. Bir disk merkezini yitirirse $\varphi_k$'ler değişmez ve bu yeni sınır noktasında $\varphi_1$, $0$'a yakınsamaz.

## İlk özdeğer

3\. madde gereğince $u \in V(U)$ için $D(u, u) = \sum \lambda_k c_k^2 \ge \lambda_1 \sum c_k^2 = \lambda_1 \lVert u \rVert^2$'dir. Eşitlik yalnızca $\lambda_1$'in özfonksiyonları ve $u = 0$ için geçerlidir. Demek ki $\frac{1}{\lambda_1}$, Poincaré eşitsizliğindeki en iyi sabittir.

::: proposition prop:psv-first (İlk özfonksiyon) {lean="none: needs the Dirichlet eigenfunctions and the Harnack inequality, which Mathlib does not have"}
$U$ ayrıca bağlantılı olsun. O zaman $\lambda_1$ özdeğeri basittir, yani $\lambda_1 < \lambda_2$'dir ve $\varphi_1$'in $U$'da sıfırı yoktur. Başka bir özdeğere ait her özfonksiyon her iki işareti de alır.
:::

::: proof
*Mutlak değer.* $u \in V(U)$ olsun. $|u| \in V(U)$ ve $D(|u|, |u|) \le D(u, u)$ olduğunu gösteriyoruz. @def:psv-energy tanımındaki gibi $v_j \to u$ olan test fonksiyonları alın ve $w_j = \sqrt{v_j^2 + j^{-2}} - \frac1j$ olsun. Bunlar, $\big| w_j - |v_j| \big| \le \frac1j$ ve $|\nabla w_j| \le |\nabla v_j|$ olan test fonksiyonlarıdır. Demek ki $L^2(U)$'da $w_j \to |u|$'dur. Her $K$ için @thm:psv-eigenfunctions teoreminin 3. maddesi şunu verir:
$$ \sum_{k \le K} \lambda_k \langle |u|, \varphi_k \rangle^2 = \lim_{j \to \infty} \sum_{k \le K} \lambda_k \langle w_j, \varphi_k \rangle^2 \le \lim_{j \to \infty} D(v_j, v_j) = D(u, u) . $$
$K \to \infty$ olsun ve 3. maddeyi yeniden kullanın.

*İşaret.* $u$, $\lambda_1$'e ait bir özfonksiyon olsun. O zaman $D(|u|, |u|) \le \lambda_1 \lVert u \rVert^2$'dir, dolayısıyla eşitlik geçerlidir ve $|u|$ da $\lambda_1$'e ait bir özfonksiyondur. Yukarıdaki Adım 3 gereğince $e^{\sqrt{\lambda_1} s} |u(x)|$, $U \times \mathbb{R}$'de harmoniktir. Bu küme bağlantılıdır ve fonksiyon $\ge 0$'dır. Bir noktada $0$ olsaydı minimumunu orada alırdı ve @thm:plp-strong-maximum gereğince sabit olurdu, dolayısıyla $u = 0$ olurdu; bu bir çelişkidir. Demek ki $u$'nun sıfırı yoktur ve $U$ bağlantılı olduğundan $u$ tek bir işaret taşır.

*Geri kalanı.* Her biri tek bir işaret taşıyan iki fonksiyon ortogonal değildir. Demek ki $\lambda_1$'in özuzayının boyutu $1$'dir. $\lambda \ne \lambda_1$'e ait bir özfonksiyon $\varphi_1$'e ortogonaldir ve $0$ değildir, dolayısıyla her iki işareti de alır.
:::

::: figure fig:psv-general {fig=n9-psv-general width=0.8}
L biçimli bölgenin, yani sağ üst çeyreği çıkarılmış $(0, 2)^2$ karesinin ilk özfonksiyonu; @sec:psv-computing kısmının yöntemiyle ve $\frac{1}{40}$ adımıyla. Çizgiler, maksimumun $0.1, 0.2, \dots, 0.9$ katı olan düzeyleri gösterir. @prop:psv-first önermesinin söylediği gibi, fonksiyonun içeride sıfırı yoktur.
:::

::: check chk:psv-general
1. $1$ sabiti $L^2(U)$'dadır. $V(U)$'da mıdır?
2. Adım 2'deki üç koşulun hangisi $\{ v \in C_c^\infty(\mathbb{R}^n) : D(v, v) \le 1 \}$ için hâlâ geçerlidir?
3. $U$, yarıçapı $1$ olan ayrık iki diskin birleşimi olsun. $\lambda_1$ ve $\lambda_2$ kaçtır?
4. $e^{\sqrt\lambda s} u$'nun hangi özelliği $U \times \mathbb{R}$'yi $U$'dan daha kullanışlı kılar?
:::

---
title: "İndirgenemez karakterler bir tabandır"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/05-chor-basis.md
source_hash: "0d3ad8d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndirgenemez karakterler $\mathcal{C}(G)$ içinde ortonormaldir; bu yüzden doğrusal bağımsızdırlar ve sayıları en çok $r$'dir; burada $r$ sınıf sayısıdır. $S_3$ ve $S_4$ için tam olarak $3$ ve $5$ tane bulduk. Bu kısım, bunun her zaman böyle olduğunu gösterir.

::: theorem thm:chor-basis (İndirgenemez karakterler bir tabandır) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
$G$'nin indirgenemez karakterleri $\mathcal{C}(G)$'nin bir ortonormal tabanını oluşturur.
:::

::: proof
@thm:chor-orthogonality gereğince farklı indirgenemez karakterler ortogonaldir ve normları $1$'dir. Bu yüzden doğrusal bağımsızdırlar: $\sum_\chi c_\chi\chi = 0$ ise $\psi$ ile iç çarpım $c_\psi = 0$ verir. Geriye onları saymak kalır. @thm:rgal-modules gereğince $G$'nin indirgenemez temsilleri basit $\mathbb{C}[G]$-modülleridir ve denklik, modüllerin izomorfizmasıdır. @cor:chor-determines ve @def:chor-character tanımından sonraki açıklama gereğince iki indirgenemez temsil ancak ve ancak karakterleri aynı ise denktir. Demek ki $|\operatorname{Irr}(G)|$, izomorfizma farkıyla basit $\mathbb{C}[G]$-modüllerinin sayısıdır. A6, @thm:artw-sum-of-squares gereğince $\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$ olur; burada $r$ sınıf sayısıdır. A6, @thm:artw-artin-wedderburn gereğince bu $r$, basit modüllerin de sayısıdır. Demek ki $|\operatorname{Irr}(G)| = r = \dim \mathcal{C}(G)$ olur ve boyutu $r$ olan bir uzayda $r$ bağımsız vektör bir taban oluşturur.
:::

A6'yı gerektiren tek adım bu sayımdır. @exr:chor-basis-fourier teoremi, $\mathbb{C}[G]$'nin yapısını hiç kullanmadan, karakterlerle ve Schur lemmasıyla ispatlar. @fig:chor-class-functions teoremi $S_3$ için gösterir. Her $C$ sınıfı üzerindeki değeri $\sqrt{|C|/|G|}$ ile ölçekleyin. O zaman @def:chor-inner-product tanımındaki iç çarpım $\mathbb{C}^3$'ün standart çarpımına, üç indirgenemez karakter de üç ortonormal vektöre dönüşür.

::: figure fig:chor-class-functions {fig=a8-chor-class-functions width=0.8}
$S_3$'ün sınıf fonksiyonları, her $C$ sınıfı üzerindeki değer $\sqrt{|C|/6}$ ile ölçeklenmiş olarak, $\mathbb{R}^3$'ün vektörleri biçiminde. Üç indirgenemez karakter $(0.408, 0.707, 0.577)$, $(0.408, -0.707, 0.577)$ ve $(0.816, 0, -0.577)$ olur. Bunlar üç ortonormal vektördür, dolayısıyla bir tabandır.
:::

::: corollary cor:chor-sum-squares (İndirgenemez karakterleri sayma) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
$G$'nin indirgenemez karakterlerinin sayısı, $G$'nin eşlenik sınıflarının sayısıdır ve $|G| = \sum_{\chi \in \operatorname{Irr}(G)}\chi(1)^2$ olur.
:::

::: proof
Birinci iddia, @thm:chor-basis teoreminin ispatındaki sayımdır, ikincisi ise @cor:chor-regular sonucudur.
:::

Bu, A6, @thm:artw-sum-of-squares teoreminin, A6'nın söz verdiği biçimidir: oradaki $n_i$'ler $\chi(1)$ dereceleridir. @fig:chor-sum-squares bunu $S_4$ için gösterir. Burada sonuç tek başına dereceleri belirler. $5$ sınıf vardır, bu yüzden $24$, biri aşikâr karakterin $1$'i olan beş karenin toplamı olmalıdır. Kısa bir arama, böyle tek toplamın $1 + 1 + 4 + 9 + 9$ olduğunu gösterir.

::: figure fig:chor-sum-squares {fig=a8-chor-sum-squares width=0.9}
$S_4$'ün indirgenemez karakterlerinin dereceleri, kenarları $1, 1, 2, 3$ ve $3$ olan kareler olarak. $1 + 1 + 4 + 9 + 9$ alanları, $24$ birim hücreli, $4 \times 6$'lık bir dikdörtgeni doldurur; $S_4$'ün her elemanı için bir hücre vardır.
:::

## Fourier ters çevirmesi

$f: G \to \mathbb{C}$, yalnızca bir sınıf fonksiyonu değil, herhangi bir fonksiyon olsun. Bir $\rho$ temsili için $\hat{f}(\rho) = \sum_{g}f(g)\rho(g)$ koyun; bu, $\rho$'nun boyutunda bir matristir. İndirgenemez temsillerin her denklik sınıfından bir $\rho$ seçin; derecesi $d_\rho$ olsun. $G = C_n$ için bütün $\rho$'ların derecesi $1$'dir ve $\hat f$, [[discrete-fourier-transform|ayrık Fourier dönüşümüdür]].

::: theorem thm:chor-fourier-inversion (Fourier ters çevirmesi ve Plancherel) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
$f, h: G \to \mathbb{C}$ olsun ve $h^{*}(g) = \overline{h(g^{-1})}$ koyalım. O zaman
$$ f(g) = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\rho(g^{-1})\hat{f}(\rho)\bigr), $$
$$ \sum_{g \in G}f(g)\overline{h(g)} = \frac{1}{|G|}\sum_{\rho}d_\rho\operatorname{tr}\bigl(\hat{f}(\rho)\widehat{h^{*}}(\rho)\bigr), $$
olur; burada indirgenemez temsillerin her denklik sınıfından bir $\rho$ alınır.
:::

::: proof
Birinci formülün iki tarafı da $f$'ye göre doğrusaldır, bu yüzden $x$'te $1$, başka her yerde $0$ değerini alan $f = \delta_x$'i almak yeter. O zaman $\hat{f}(\rho) = \rho(x)$'tir ve sağ taraf $\frac{1}{|G|}\sum_\rho d_\rho\chi_\rho(g^{-1}x)$ olur. @cor:chor-regular gereğince bu $\frac{1}{|G|}\chi_{\mathrm{reg}}(g^{-1}x)$'tir; $g = x$ ise $1$, değilse $0$, yani $\delta_x(g)$'dir.

İkinci formül için $(f * k)(x) = \sum_y f(y)k(y^{-1}x)$ olsun. $x = yz$ koyalım; o zaman $\widehat{f * k}(\rho) = \sum_{y, z}f(y)k(z)\rho(y)\rho(z) = \hat{f}(\rho)\hat{k}(\rho)$ olur. Birinci formülü $g = 1$'de $f * h^{*}$'a uygulayalım. Sol taraf $(f * h^{*})(1) = \sum_y f(y)h^{*}(y^{-1}) = \sum_y f(y)\overline{h(y)}$ olur.
:::

$\rho$ üniter ise (@exr:chor-basic-proof) $\widehat{h^{*}}(\rho)$, $\hat{h}(\rho)$'nun eşlenik devriğidir. Sınıf fonksiyonları, her $\rho$ için $\hat{f}(\rho)$'su skaler olan $f$'lerdir ve bunlar için formüller, $\operatorname{Irr}(G)$ tabanındaki açılımdır (@exr:chor-fourier-proof).

Örnek olarak $S_3$ üzerindeki $f$, $1$'de ve $r$ dönmesinde $1$, başka her yerde $0$ olsun; düzlem için @sec:rgal-opening kısmındaki tam sayı matrislerini kullanın. O zaman $\hat{f}(1) = 2$, $\hat{f}(\operatorname{sgn}) = 2$ ve
$$ \hat{f}(\chi) = I + r = \begin{pmatrix} 1 & -1 \\ 1 & 0 \end{pmatrix}. $$
$g = r$'de $\operatorname{tr}(r^{-1}(I + r)) = \operatorname{tr}(r^2 + I) = -1 + 2 = 1$ olur ve formül $\frac{1}{6}(2 + 2 + 2 \cdot 1) = 1 = f(r)$ verir. $g = r^2$'de $\frac{1}{6}(2 + 2 + 2\operatorname{tr}(r + r^2)) = \frac{1}{6}(4 - 4) = 0$ verir. @fig:chor-fourier fonksiyonu ve katsayılarını gösterir. $h = f$ ile Plancherel formülü için $\widehat{f^{*}}(\chi) = I + r^2$ ve $\operatorname{tr}((I + r)(I + r^2)) = \operatorname{tr}(2I + r + r^2) = 2$ olur; dolayısıyla sağ taraf $\frac{1}{6}(4 + 4 + 2 \cdot 2) = 2$'dir ve bu, $f = 1$ olan elemanların sayısıdır.

::: figure fig:chor-fourier {fig=a8-chor-fourier width=0.95}
Solda: $S_3$ üzerinde $1$'de ve $r$'de $1$ değerini alan $f$ fonksiyonu; altı eleman çizilmiş, ikisinin içi doldurulmuştur. Sağda: Fourier katsayıları, yani $\hat{f}(1) = 2$ ve $\hat{f}(\operatorname{sgn}) = 2$ sayıları ile $\hat{f}(\chi) = I + r$, $2 \times 2$ matrisi. Altta, ters çevirme formülünün $d_\rho = 1, 1, 2$ ağırlıkları durur.
:::

::: check chk:chor-basis
1. $D_4$'ün kaç indirgenemez karakteri vardır ve dereceleri nedir?
2. Bir $\varphi$ sınıf fonksiyonu için, her $\chi \in \operatorname{Irr}(G)$ ile $\langle \varphi, \chi \rangle = 0$ olsun. $\varphi$ nedir?
3. $f = \delta_1$ için $\hat{f}(\rho)$ nedir ve ters çevirme formülü $g = 1$'de ne söyler?
:::

---
title: "Bağlantı: P3'te karakteristik fonksiyonlar"
source: content/N8-fourier-analysis/05-fourier-transform/08-ftr-link-p3.md
source_hash: "ae363cd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bölümü P3'ün karakteristik fonksiyonlarıyla karşılaştırır. Sonraki bölümler ona bağlı değildir.

## Karakteristik fonksiyonlar ve yoğunluklar {#sec:ftr-p3-link link=P3}

P3, Bölüm 6, $\mathbb{R}$ üzerindeki bir $\mu$ dağılımına $\varphi(t) = \int e^{itx} \, d\mu(x)$ karakteristik fonksiyonunu eşledi (@def:chf-characteristic). $\mu$'nün yoğunluğu $f$ ise $\varphi(t) = \int f(x) e^{itx} \, dx$'tir ve @eq:ftr-transform ile karşılaştırma şunu verir:
$$ \varphi(t) = \hat f\Big( {-\frac{t}{2\pi}} \Big) , \qquad \hat f(\xi) = \varphi(-2\pi \xi) . $$ {#eq:ftr-chf}
Demek ki N8'in Fourier dönüşümü, $t$'nin işareti ve bir $2\pi$ çarpanı farkıyla, bir yoğunluğun karakteristik fonksiyonudur ve @prop:chf-density onun ters çevirme teoremidir. $t = -2\pi \xi$ değişken değişikliği, @prop:chf-density önermesindeki $f(x) = \frac{1}{2\pi} \int e^{-itx} \varphi(t) \, dt$ formülünü $f(x) = \int \hat f(\xi) e^{2\pi i x \xi} \, d\xi$ formülüne, yani @thm:ftr-inversion teoreminin 2. maddesine dönüştürür.

İki sonuç farklı yerlerden başlar. @prop:chf-density yalnızca $\mu$'nün $\varphi \in L^1$ olan bir olasılık olduğunu varsayar ve $\mu$'nün sürekli bir yoğunluğu olduğunu ispatlar. @thm:ftr-inversion teoreminin 2. maddesi ise herhangi bir $n$ için $\mathbb{R}^n$ üzerinde, $\hat f \in L^1$ olan, karmaşık değerli de olabilen bir $f \in L^1$ yoğunluğu varsayar. İspatlar da farklıdır. P3, @prop:chf-density önermesini, ispatı Dirichlet integraline dayanan @thm:chf-inversion teoreminden türetir. Bu bölüm $f$'nin $G_\delta$ Gauss fonksiyonlarıyla evrişimini alır ve çarpma formülünü kullanır.

Öbür sonuçlar da aynı biçimde birbirine karşılık gelir.

- Teklik. @thm:chf-uniqueness, $\varphi$'nin $\mu$'yü her dağılım için belirlediğini söyler. @cor:ftr-injective, $\hat f$'nin $f$'yi belirlediğini söyler, ama yalnızca yoğunluğu olan dağılımlar için. P3'teki ispat, bir aralığın $\mu$ ölçüsünü geri elde eden @thm:chf-inversion teoreminden geçer.
- Aralıklar. @thm:chf-inversion teoreminin çekirdeği $\frac{e^{-ita} - e^{-itb}}{it} = \int_a^b e^{-itu} \, du$'dur; bu, $t$'nin işareti farkıyla $\mathbf{1}_{[a,b]}$'nin karakteristik fonksiyonudur. $[a, b] = [-\frac12, \frac12]$ ve $x$'teki bir nokta kütlesi olan $\mu$ için @thm:chf-inversion, @prop:ftr-dirichlet-integral önermesidir. $\frac12 \mu(\{a\})$ ve $\frac12 \mu(\{b\})$ yarımları, kutunun sıçramalarındaki $\frac12$ değerleridir.
- Toplamlar. Yoğunlukları olan bağımsız $X$ ve $Y$ için $X + Y$'nin yoğunluğu $f * g$'dir. O zaman @prop:chf-sum önermesindeki $\varphi_{X+Y} = \varphi_X \varphi_Y$ kuralı @thm:ftr-convolution teoremidir.
- Laplace ve Cauchy. @ex:chf-laplace-cauchy, Cauchy satırını elde etmek için $\frac12 e^{-|x|}$ yoğunluğunun karakteristik fonksiyonu olan $\frac{1}{1 + t^2}$'yi ters çevirir. Bu, Kısım 5.7'nin değişken değişikliğinden sonra @eq:ftr-exp-inverted eşitliğidir.
- Üçgenler. $\hat \Lambda = \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$'yi $\xi = \frac{x}{2\pi}$ ile ters çevirmek $\Lambda(t) = \int \frac{1 - \cos x}{\pi x^2} e^{itx} \, dx$ verir. Bu, @prop:chf-polya önermesinin 1. maddesidir.

Gauss satırı da uyuşur: @thm:ftr-gaussian, bir genleşme ve @eq:ftr-chf ile birlikte, standart normal yoğunluğun $e^{-t^2/2}$ karakteristik fonksiyonunu verir.

::: check chk:ftr-link-p3
1. $[-\frac12, \frac12]$ üzerindeki düzgün dağılımın karakteristik fonksiyonunu kutu satırından bulun.
2. @cor:ftr-injective neden @thm:chf-uniqueness teoremini ispatlamaz?
3. Üstel dağılımın yoğunluğu $x > 0$ için $e^{-x}$'tir. $\hat f$ ve $\varphi$'yi bulun ve $\varphi$'nin neden integrallenebilir olmadığını açıklayın.
:::

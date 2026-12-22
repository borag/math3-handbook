---
title: "$L^p$ üzerinde dönüşüm"
source: content/N8-fourier-analysis/06-plancherel/07-plch-lp.md
source_hash: "49cacced"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık dönüşüm için iki sınırımız var. $f \in L^1(\mathbb{R}^n)$ için, $|e^{-2\pi i x \cdot \xi}| = 1$ olduğundan $\lVert \hat f \rVert_\infty \le \lVert f \rVert_1$'dir. $f \in L^2(\mathbb{R}^n)$ için $\lVert \mathcal{F} f \rVert_2 = \lVert f \rVert_2$'dir. $1$ ile $2$ arasındaki üsleri, $\frac1p + \frac{1}{p'} = 1$ olan $p' = \frac{p}{p - 1}$ eşlenik üssü birleştirir.

$1 < p < 2$ olan bir $f \in L^p(\mathbb{R}^n)$ fonksiyonunun dönüşümü vardır. $f_1 = f \mathbf{1}_{\{|f| > 1\}}$ ve $f_2 = f \mathbf{1}_{\{|f| \le 1\}}$ olmak üzere $f = f_1 + f_2$ diye ayırın. O zaman $|f_1| \le |f|^p$ ve $|f_2|^2 \le |f|^p$, dolayısıyla $f_1 \in L^1$ ve $f_2 \in L^2$ olur; $\mathcal{F} f = \hat f_1 + \mathcal{F} f_2$ koyarız. Başka bir ayırma da aynı fonksiyonu verir, çünkü iki tanım @thm:plch-plancherel teoreminin 2. maddesi gereğince $L^1 \cap L^2$ üzerinde çakışır. Sonraki teorem $\mathcal{F} f$'nin ne kadar büyük olduğunu söyler.

::: theorem thm:plch-hausdorff-young (Hausdorff-Young eşitsizliği) {lean="none: Mathlib has no Riesz-Thorin interpolation and no Hausdorff-Young inequality"}
$1 \le p \le 2$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman $\mathcal{F} f \in L^{p'}(\mathbb{R}^n)$ olur ve şu geçerlidir:
$$ \lVert \mathcal{F} f \rVert_{p'} \le \lVert f \rVert_p . $$
:::

Bu eşitsizlik **Hausdorff-Young eşitsizliği** (Hausdorff-Young inequality) adını taşır. İspatı, N13 cildinin ispatladığı M. Riesz ve Thorin teoremiyle, $p = 1$ ve $p = 2$ durumları arasında interpolasyon yapar. Titchmarsh'ın kitabı bir ispat verir [@titchmarsh1937], tarihçesini de notlar anlatır.

$\mathbb{R}$ üzerindeki $g(x) = e^{-\pi x^2}$ Gauss fonksiyonu için $\hat g = g$ ve $\lVert g \rVert_p = p^{-1/(2p)}$'dir. $p = \frac43$ ve $p' = 4$ ile şu elde edilir:
$$ \frac{\lVert \hat g \rVert_4}{\lVert g \rVert_{4/3}} = \frac{4^{-1/8}}{(4/3)^{-3/8}} = \frac{0.840896}{0.897735} = 0.936687 . $$
Demek ki $p = \frac43$ için, $p = 2$ durumundan farklı olarak, Gauss fonksiyonunda kesin eşitsizlik vardır.

## Yalnızca $p'$ üssü

Her $f \in \mathcal{S}(\mathbb{R}^n)$ için $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ olduğunu varsayın. $\lambda > 0$ için $f_\lambda(x) = f(\lambda x)$ olsun. O zaman $\lVert f_\lambda \rVert_p = \lambda^{-n/p} \lVert f \rVert_p$'dir ve $\hat f_\lambda(\xi) = \lambda^{-n} \hat f(\xi / \lambda)$ eşitliği $\lVert \hat f_\lambda \rVert_q = \lambda^{-n + n/q} \lVert \hat f \rVert_q$ verir. İki tarafın her $\lambda$ için aynı biçimde ölçeklenmesi, ancak $-n + \frac{n}{q} = -\frac{n}{p}$, yani $q = p'$ ise olur.

$q = p'$ ve $p > 2$ olan çiftler için de sınır yoktur. $\mathbb{R}$ üzerinde, $t$ gerçek olmak üzere $f_t(x) = e^{-\pi (1 - i t) x^2}$ cıvıltı (chirp) fonksiyonunu alın. Modülü $g$'dir, dolayısıyla $\lVert f_t \rVert_p = \lVert g \rVert_p$ olur. @thm:ftr-gaussian teoremindeki Gauss dönüşümü ve parametreye göre analitik devam gereğince $\hat f_t(\xi) = (1 - i t)^{-1/2} e^{-\pi \xi^2 / (1 - i t)}$'dir ve modülü $(1 + t^2)^{-1/4} e^{-\pi \xi^2 / (1 + t^2)}$'dir. Bir hesap şunu verir:
$$ \frac{\lVert \hat f_t \rVert_{p'}}{\lVert f_t \rVert_p} = c_p \, (1 + t^2)^{\frac14 - \frac{1}{2p}} , $$ {#eq:plch-chirp}
burada $c_p$, $t$'ye bağlı değildir. $p > 2$ için üs pozitiftir, dolayısıyla oran sınırsızdır. $p = 4$ için oran $t = 10$, $100$ ve $1000$'de $1.9008$, $3.3761$ ve $6.0035$'e eşittir. Cıvıltı fonksiyonu, $|f_t|$'yi değiştirmeden dönüşümünü geniş bir banda yayar. @fig:plch-lp içindeki resim üsleri gösteriyor.

::: figure fig:plch-lp {fig=n8-plch-lp width=0.55}
$(\frac1p, \frac1q)$ çiftlerinin karesi. $\lVert \hat f \rVert_q \le C \lVert f \rVert_p$ sınırı yalnızca $\frac1p + \frac1q = 1$ doğrusu üzerinde geçerli olabilir. Sınır, $L^1 \to L^\infty$'dan $(\frac12, \frac12)$'deki Plancherel teoremine kadar olan düz çizgili yarıda geçerlidir, kesikli çizgili yarıda ise geçersizdir.
:::

Demek ki $p > 2$ için $L^{p'}$ normunda bir sınır yoktur. Aslında $p > 2$ iken $L^p$'deki bir fonksiyonun dönüşümü bir fonksiyon olmak zorunda bile değildir. Bölüm 8 böyle fonksiyonları, dönüşümün her zaman tanımlı olduğu ılımlı distribüsyonlar olarak ele alır.

::: check chk:plch-lp
1. Hausdorff-Young eşitsizliği $p = 1$ ve $p = 2$ için ne söyler?
2. Ölçekleme akıl yürütmesini kullanarak $\mathcal{S}(\mathbb{R})$ üzerinde $\lVert \hat f \rVert_2 \le C \lVert f \rVert_1$ biçiminde hiçbir sınırın geçerli olmadığını gösterin.
3. Cıvıltı fonksiyonu $p = \frac43$ için teoremle neden çelişmez?
:::

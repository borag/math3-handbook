---
title: "M. Riesz teoremi"
source: content/N13-harmonic-analysis/03-hilbert-transform/02-hht-riesz.md
source_hash: "ab457eb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^2$ için $\frac12 (f + iHf)^{\wedge}$ dönüşümü $(0, \infty)$ üzerinde $\hat f$, $(-\infty, 0)$ üzerinde $0$'dır. Demek ki $F = f + iHf$'nin yalnızca pozitif frekansları vardır. O zaman $F^2$ karesinin de yalnızca pozitif frekansları vardır, çünkü bir çarpımın dönüşümü bir evrişimdir. Böyle fonksiyonlar üzerinde $H$, $-i$ ile çarpmadır. Gerçek $f$ için $H(F^2) = -iF^2$'nin gerçek ve sanal kısımlarını karşılaştırır ve $(Hf)^2$ için bir özdeşlik elde ederiz.

## Kare için bir özdeşlik

::: lemma lem:hht-square (Bir Hilbert dönüşümünün karesi) {lean="none: Mathlib has no Hilbert transform"}
$f \in L^2(\mathbb{R}) \cap L^\infty(\mathbb{R})$ olsun. O zaman $f \, Hf \in L^2(\mathbb{R})$'dir, dolayısıyla $H(f \, Hf)$ tanımlıdır ve
$$ (Hf)^2 = f^2 + 2 H(f \, Hf) \qquad \text{hemen her yerde.} $$ {#eq:hht-square}
Özellikle $(Hf)^2 \in L^2(\mathbb{R})$ ve $Hf \in L^4(\mathbb{R})$'dir.
:::

@exr:hht-square, sembolle yapılan ve karmaşık $f$'yi de kapsayan ispatı ister. $f \, Hf$ çarpımı $L^2$'dedir, çünkü $f$ sınırlıdır ve $Hf \in L^2$'dir. @fig:hht-square üç fonksiyonu bir üçgen için gösteriyor.

$f = \frac{1}{1 + x^2}$ için $(Hf)^2 - f^2 = \frac{x^2 - 1}{(1 + x^2)^2}$'dir. Demek ki lemma yeni bir çift verir: $\frac{x}{(1 + x^2)^2}$'nin dönüşümü $\frac{x^2 - 1}{2 (1 + x^2)^2}$'dir.

::: figure fig:hht-square {fig=n13-hht-square width=0.95}
Solda: $f(x) = \max(0, 1 - |x|)$ üçgeni ve $Hf$. Sağda: $f \, Hf$ ve dönüşümü $H(f \, Hf)$. Noktalar, soldaki resimden hesaplanan $\frac12 ((Hf)^2 - f^2)$ değerleridir. $H(f \, Hf)$ eğrisinin üzerindedirler.
:::

Özdeşlik, $L^p$ üzerindeki bir sınırı $L^{2p}$ üzerindeki bir sınıra çevirir. $\lVert Hg \rVert_p \le c \lVert g \rVert_p$ olduğunu varsayalım. $(Hf)^2$'nin $L^p$'deki normu $\lVert Hf \rVert_{2p}^2$'dir ve Hölder eşitsizliği gereğince $\lVert f \, Hf \rVert_p \le \lVert f \rVert_{2p} \lVert Hf \rVert_{2p}$'dir. Demek ki $X = \lVert Hf \rVert_{2p} / \lVert f \rVert_{2p}$ ile
$$ X^2 \le 1 + 2cX , \qquad \text{yani} \qquad X \le c + \sqrt{c^2 + 1} . $$ {#eq:hht-doubling}
$p = 2$'de $c = 1 = \cot \frac\pi4$ ile başlarız. $0 < \gamma < \frac\pi2$ olmak üzere $c = \cot \gamma$ ise $c + \sqrt{c^2 + 1} = \frac{\cos\gamma + 1}{\sin\gamma} = \cot \frac\gamma2$'dir. Demek ki her adım açıyı yarıya indirir.

## Sınır

::: theorem thm:hht-riesz (M. Riesz) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun. Öyle bir $C$ sabiti vardır ki bütün $f \in L^2(\mathbb{R}) \cap L^p(\mathbb{R})$ için $\lVert Hf \rVert_p \le C \lVert f \rVert_p$'dir. $N_p$ böyle sabitlerin en küçüğü olsun.

1. $p = 2, 4, 8, \dots$ için $N_p \le \cot \frac{\pi}{2p}$'dir; ayrıca $N_{p'} = N_p$'dir ve bütün $p$ için $N_p \le \frac4\pi \max(p, p')$'dir.
2. $H$'nin $L^2 \cap L^p$'den $L^p(\mathbb{R})$ üzerinde sınırlı bir operatöre tek bir genişlemesi vardır. Ona da $H$ deriz. Normu $N_p$'dir ve iki üs için olan genişlemeler, iki uzaya da ait olan fonksiyonlarda çakışır.
3. $L^p(\mathbb{R})$ üzerinde $H^2 = -I$'dır ve $f \in L^p(\mathbb{R})$ ve $g \in L^{p'}(\mathbb{R})$ için @eq:hht-transpose geçerlidir.
:::

Bu, **M. Riesz teoremi**dir (M. Riesz's theorem).

::: proof
*Adım 1: $2$'nin kuvvetleri.* $c_p = \cot \frac{\pi}{2p}$ olsun. $p = 2, 4, 8, \dots$ için tümevarımla, bütün $f \in L^2 \cap L^\infty$ için $\lVert Hf \rVert_p \le c_p \lVert f \rVert_p$ olduğunu gösteririz. $p = 2$ için bu, $c_2 = 1$ ile geçerlidir. $p$ için geçerli olduğunu varsayalım ve $f \ne 0$ olmak üzere $f \in L^2 \cap L^\infty$ olsun. O zaman $f \in L^p$, dolayısıyla $Hf \in L^p$'dir. $f \, Hf$ fonksiyonu $L^2$'de ve $L^p$'dedir. Sınırı ona uygulamak için sınırlı fonksiyonlar gerekir, bu yüzden $h_k = f \, Hf \, 1_{\{|Hf| \le k\}}$ olsun. O zaman $L^2$'de ve $L^p$'de $h_k \to f \, Hf$ ve $L^2$'de $H h_k \to H(f \, Hf)$'dir. Bir alt dizi hemen her yerde yakınsar ve Fatou lemması $\lVert H(f \, Hf) \rVert_p \le c_p \lVert f \, Hf \rVert_p < \infty$ verir. @eq:hht-square gereğince $(Hf)^2$, $L^p$'dedir, dolayısıyla $\lVert Hf \rVert_{2p}$ sonludur. Buna göre @eq:hht-doubling, $c = c_p$ ile geçerlidir ve $X \le \cot \frac{\pi}{4p} = c_{2p}$'dir.

*Adım 2: $p \ge 2$.* $k \ge 1$ olmak üzere $2^k \le p \le 2^{k+1}$ olsun. Adım 1, $S(\mathbb{R})$ üzerinde iki uçtaki sınırları verir. @thm:hip-riesz-thorin ve @rem:hip-extension gereğince sınır $p$'de $S(\mathbb{R})$ üzerinde, iki sabitin büyüğünü, yani $c_{2^{k+1}}$'i aşmayan bir sabitle geçerlidir. $(0, \frac\pi2)$ üzerinde $\cot t \le \frac1t$ olduğundan $c_{2^{k+1}} \le \frac{2}{\pi} 2^{k+1} \le \frac4\pi p$'dir. $f \in L^2 \cap L^p$ için, $L^2$'de ve $L^p$'de $f$'ye yakınsayan $s_n \in S(\mathbb{R})$ fonksiyonları vardır. O zaman $L^2$'de $H s_n \to Hf$'dir ve bir alt dizi üzerinde Fatou lemması $f$ için sınırı verir. $p$, $2$'nin bir kuvvetiyse interpolasyon gerekmez. Adım 1, $S(\mathbb{R})$ üzerinde sınırı $c_p$ sabitiyle verir ve aynı limit onu $f$ için verir. Demek ki $N_p \le c_p$'dir.

*Adım 3: $1 < p < 2$.* $f \in L^2 \cap L^p$ ve $g \in S(\mathbb{R})$ olsun. @eq:hht-transpose ve Hölder eşitsizliği gereğince
$$ \Big| \int (Hf) \, g \, dx \Big| = \Big| \int f \, (Hg) \, dx \Big| \le N_{p'} \lVert f \rVert_p \lVert g \rVert_{p'} , $$
dolayısıyla @lem:hip-converse gereğince $\lVert Hf \rVert_p \le N_{p'} \lVert f \rVert_p$'dir. Buna göre $N_p \le N_{p'}$'dir ve @exr:hht-dual-norm eşitliği verir.

*Adım 4: genişleme.* $L^2 \cap L^p$, $L^p$'de yoğundur ve $L^p$ tamdır, dolayısıyla @thm:cmpl-extension genişlemeyi verir. $f \in L^p \cap L^r$ ise Adım 2'nin $s_n$ fonksiyonları iki normda da $f$'ye yakınsar. Demek ki $H s_n$'nin bir alt dizisi hemen her yerde iki genişlemeye de yakınsar ve bunlar çakışır. $H^2 f = -f$'nin iki tarafı da $L^p$ üzerinde süreklidir ve yoğun $S(\mathbb{R})$ alt uzayında çakışır, çünkü $s \in S(\mathbb{R})$ için $Hs \in L^2 \cap L^p$'dir. Son iddia @exr:hht-transpose alıştırmasıdır.
:::

::: example ex:hht-constants (Sabitler)
$p = 2, 4, 8, 16$ için $\cot \frac{\pi}{2p}$ sınırları $1$, $2.4142$, $5.0273$ ve $10.1532$'dir. $1$'den $2.4142$'ye giden adım $1 + \sqrt2$'dir. Sınırlar $\frac2\pi p$ gibi büyür. Demek ki, blokla uyumlu olarak, $p \to \infty$ iken sınırlı kalmazlar. $f = \frac{1}{1 + x^2}$ fonksiyonu bu sınırdan uzaktır: $\int f^4 = \frac{5\pi}{16}$ ve $\int (Hf)^4 = \frac{\pi}{16}$'dır, dolayısıyla $\lVert Hf \rVert_4 = 5^{-1/4} \lVert f \rVert_4 = 0.6687 \, \lVert f \rVert_4$'tür.
:::

::: remark rem:hht-best-constant (En iyi sabitler)
Pichorides, bütün $p \ge 2$ için $N_p = \cot \frac{\pi}{2p}$ ve $1 < p \le 2$ için $N_p = \tan \frac{\pi}{2p}$ olduğunu ispatladı [@pichorides1972]. Bunu tam bir ispat vermeden ifade ediyoruz. @exr:hht-best-constants daha küçük bir sabitin olanaksız olduğunu gösterir. Demek ki 1. maddenin $p = 2, 4, 8, \dots$ için sınırları kesin normlardır. @fig:hht-constants, $N_p$'yi $\frac1p$'ye göre gösteriyor.
:::

::: figure fig:hht-constants {fig=n13-hht-constants width=0.75}
$H$'nin $L^p$ üzerindeki normu, $\frac1p$'ye göre. $p = 2, 4, 8$ için noktalar karenin özdeşliğinden, $p = \frac43, \frac87$ için noktalar dualiteden gelir. Eğri, Pichorides'in en iyi sabitidir. $\frac1p = \frac12$'ye göre simetriktir ve iki uçta da $\infty$'a gider.
:::

Büyük $p$ için sınırın $\frac{4}{\pi} p$ büyüklüğü, $p = \infty$'da bir önerme verir.

::: corollary cor:hht-exponential (Üstel integrallenebilirlik) {lean="none: Mathlib has no Hilbert transform"}
$f$ sınırlı olsun ve ölçüsü sonlu bir $E$ kümesinin dışında $0$ olsun. $0 \le c \lVert f \rVert_\infty < \frac{\pi}{4e}$ ise $e^{c |Hf|}$ her sınırlı küme üzerinde integrallenebilirdir.
:::

::: proof
$a = \lVert f \rVert_\infty$ olsun ve $B$ sınırlı bir küme olsun. $k \ge 2$ için $\int |Hf|^k \, dx \le \big( \frac{4k}{\pi} \big)^k a^k |E|$'dir. Üstel fonksiyonu seriye açar ve $k^k \le e^k k!$'i kullanırız:
$$ \int_B e^{c|Hf|} \, dx \le |B| + c \int_B |Hf| \, dx + |E| \sum_{k \ge 2} \Big( \frac{4e \, c a}{\pi} \Big)^k . $$
$Hf \in L^2$ olduğundan ikinci terim sonludur ve seri yakınsar.
:::

Blok için $1$'in yakınında $e^{\pi |H1_{[0,1]}|} = \frac{|x|}{|x - 1|}$'dir ve bu integrallenebilir değildir. Demek ki bütün $c$ değerleri için geçerli böyle bir önerme yoktur. @sec:hht-stein-weiss, gösterge fonksiyonları için her $c < \pi$'ye izin verildiğini gösterir.

::: check chk:hht-riesz
1. $p = 4$'teki sınır $1 + \sqrt 2$'dir. $p = \frac43$'te ve $p = 8$'de hangi sınırı elde ederiz?
2. @eq:hht-doubling için önce $\lVert Hf \rVert_{2p}$'nin sonlu olduğunu bilmek neden gerekir?
3. $1 < p < \infty$ olmak üzere $f \in L^p(\mathbb{R})$ olsun. $\lVert f \rVert_p \le N_p \lVert Hf \rVert_p$ olduğunu gösterin.
:::

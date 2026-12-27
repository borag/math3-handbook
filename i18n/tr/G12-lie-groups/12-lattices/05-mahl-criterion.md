---
title: "Mahler ölçütü"
source: content/G12-lie-groups/12-lattices/05-mahl-criterion.md
source_hash: "bf8bf221"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Son iki kısımda grup verilmişti ve bölüm uzayını inceledik. Şimdi bölüm uzayının noktalarına dönüyoruz: bunlar $\mathbb{R}^n$'de kafeslerdir ve bir kafesler kümesinin ne zaman sınırlı olduğunu soruyoruz.

::: definition def:mahl-space-of-lattices (Kafeslerin uzayı)
[[space-of-lattices|**Unimodüler kafeslerin uzayı**]] (space of unimodular lattices) $X_n = SL(n, \mathbb{R})/SL(n, \mathbb{Z})$'dir. $g\,SL(n, \mathbb{Z})$ noktası $g\mathbb{Z}^n$ kafesidir. $\Lambda \in X_n$ için $\ell(\Lambda)$, $\Lambda$'nın sıfırdan farklı en kısa bir vektörünün uzunluğu olsun.
:::

::: lean def:mahl-space-of-lattices
:::

*Unimodüler* sözcüğü burada eş hacmin $1$ olduğu anlamına gelir. Topoloji bölüm uzayınınkidir: $\Lambda_k \to \Lambda$ ancak ve ancak $\Lambda_k$'lerin, $\Lambda$'nın bir tabanına yakınsayan tabanları varsa geçerlidir. Bu, @thm:gsub-quotient teoreminin yerel kesitlerinden çıkar. @thm:mahl-finite-volume gereğince $X_n$ uzayının tek bir $SL(n, \mathbb{R})$-değişmez olasılık ölçüsü vardır. Onu $\lambda_1$ ile gösteriyoruz. *Rastgele bir kafes*, $X_n$'nin, dağılımı bu olan rastgele bir noktasıdır.

$\ell$ fonksiyonu süreklidir. Gerçekten, $h \in SL(n, \mathbb{R})$ için her $v$ vektörü $|v|/\lVert h^{-1} \rVert \le |hv| \le \lVert h \rVert |v|$'yi sağlar. Bu yüzden
$$ \lVert h^{-1} \rVert^{-1}\ell(\Lambda) \le \ell(h\Lambda) \le \lVert h \rVert \, \ell(\Lambda) , $$ {#eq:mahl-ell}
ve $h \to I$ için iki çarpan da $1$'e yakınsar.

::: theorem thm:mahl-mahler (Mahler ölçütü) {lean="none: not in Mathlib"}
$X_n$'nin bir $M$ alt kümesinin kapanışı ancak ve ancak öyle bir $r > 0$ sayısı varsa kompakttır ki bütün $\Lambda \in M$ için $\ell(\Lambda) \ge r$ olsun.
:::

::: proof
$M$'nin kapanışı kompaktsa sürekli ve pozitif $\ell$ fonksiyonunun onun üzerinde bir $r > 0$ minimumu vardır.

Tersine, $M$ üzerinde $\ell \ge r$ olsun. @thm:mahl-siegel gereğince her $\Lambda \in M$, $g = kan \in \mathfrak{S}$ ile $g\mathbb{Z}^n$'dir. $g$'nin birinci sütunu olan $a_1k_1$, $\Lambda$'dadır, dolayısıyla $a_1 \ge r$'dir. Siegel koşulları gereğince
$$ a_i \ge \Big( \frac{\sqrt3}{2} \Big)^{i - 1}a_1 \ge \Big( \frac{\sqrt3}{2} \Big)^{n}r = s \qquad (1 \le i \le n) . $$ {#eq:mahl-lower}
$\prod a_i = 1$ olduğundan ayrıca $a_i \le s^{-(n - 1)}$'dir. Demek ki $(k, a, n)$, $K \times A \times N$'nin, $\Lambda$'ya bağlı olmayan kompakt bir alt kümesindedir. Bu alt kümenin $X_n$'deki görüntüsü kompakttır ve $M$'yi içerir.
:::

Bu teoreme [[mahler-criterion|**Mahler kompaktlık ölçütü**]] (Mahler's compactness criterion) denir [@mahler1946]. Sözle: $X_n$'deki bir dizinin kafesleri her kompakt kümeyi yalnızca bir yoldan terk edebilir: gittikçe daha kısa vektörler içerirler. Demek ki $X_n$, kompakt $\{ \Lambda : \ell(\Lambda) \ge r \}$ kümelerinin bir birleşimidir ve geri kalan $\{ \ell < r \}$ kümesine *sivri uç* denir. $n = 2$ için indirgenmiş tabanda $|v_1| = y^{-1/2}$'dir, dolayısıyla
$$ \ell(\Lambda) = y^{-1/2} \quad \text{şu biçim için: } x + iy \in \mathcal{F} , $$ {#eq:mahl-ell-y}
ve sivri uç, $\mathcal{F}$'nin üst ucudur.

::: example ex:mahl-cusp (Sivri uca giden bir yol)
$t \ge 1$ için $\Lambda_t = \operatorname{diag}(1/t, t)\mathbb{Z}^2$ olsun. $(m/t, 0)$ noktaları birbirine gittikçe yaklaşır, aralarındaki uzaklık $t$ olan satırlar ise birbirinden uzaklaşır (@fig:mahl-cusp). $\ell(\Lambda_t) = 1/t$'dir ve biçim $\tau = it^2$'dir. $\Lambda_1, \Lambda_2, \dots$ dizisinin $X_2$'de bir limit noktası yoktur. Büyük bir disk sabit tutulursa $\Lambda_t$'nin içindeki noktaları sonunda bir doğru parçasını doldurur. Demek ki $\Lambda_t$ kümelerinin limiti bir doğrudur ve bu bir kafes değildir.
:::

::: figure fig:mahl-cusp {fig=g12-mahl-cusp width=1.0}
$t = 1$, $1.5$ ve $2.5$ için $\operatorname{diag}(1/t, t)\mathbb{Z}^2$ kafesleri. Hücrenin alanı her zaman $1$'dir. En kısa vektörün uzunluğu $1/t$'dir ve biçim $\mathcal{F}$'de yukarı çıkar.
:::

::: pitfall pit:mahl-covolume
Ölçüt, eş hacmi sabit olan kafesler hakkındadır. $t \ge 1$ için $t\mathbb{Z}^n$ kafeslerinin kısa vektörleri yoktur, ama hiçbir kompakt matris kümesi onların hepsini vermez. Eş hacmi herhangi bir sayı olan kafesler için iki sınır gerekir: $\ell(\Lambda) \ge r$ ve eş hacim için bir üst sınır.
:::

::: corollary cor:mahl-systole (En iyi kafesler vardır) {lean="none: the statement uses the length of a shortest nonzero vector of a lattice, which this library has not defined yet"}
$\ell$ fonksiyonunun $X_n$ üzerinde bir maksimumu vardır ve $1 \le \max\ell \le (4/3)^{(n - 1)/4}$'tür. $n = 2$ için maksimum $(4/3)^{1/4} \approx 1.0746$'dır ve onu yalnızca altıgen kafesin döndürülmüş kopyaları alır.
:::

::: proof
$\{ \ell \ge 1 \}$ kümesi kapalıdır ve $\mathbb{Z}^n$'yi içerir. @thm:mahl-mahler gereğince kompakttır, dolayısıyla $\ell$'nin bir maksimumu vardır. Üst sınır @cor:mahl-hermite sonucudur. $n = 2$ için @eq:mahl-ell-y eşitliğini kullanın. $\mathcal{F}$ üzerindeki en küçük $y$, $\frac{\sqrt3}{2}$'dir ve yalnızca iki köşede ortaya çıkar.
:::

$\Lambda$'nın noktalarının çevresindeki $\frac12\ell(\Lambda)$ yarıçaplı yuvarlar örtüşmez. Demek ki sonuç, bütün kafesler arasında birinin, $\mathbb{R}^n$'de, merkezleri bir kafeste olan eşit yuvarların en yoğun paketlemesini verdiğini söyler. Kompaktlık bu kafesin var olduğunu ispatlar, ama onu bulmaz. @fig:mahl-shortest, $\mathcal{F}$ üzerinde $\ell$'yi gösterir.

::: figure fig:mahl-shortest {fig=g12-mahl-shortest width=0.72}
En kısa bir vektörün $\ell$ uzunluğunun $\mathcal{F}$ üzerindeki seviye eğrileri. $1.0746$ maksimumu köşelerdedir. Her eğrinin üstündeki kısım sivri ucun bir komşuluğudur ve sağdaki sayı onun bütün kafesler içindeki payıdır.
:::

::: check chk:mahl-criterion
1. $\{ \Lambda \in X_2 : \ell(\Lambda) \ge c \}$ kümesi hangi $c$'ler için boştur?
2. $C \subset SL(n, \mathbb{R})$ kompakt ve $\Lambda \in X_n$ olsun. $\{ h\Lambda : h \in C \}$ üzerinde $\ell \ge r > 0$ olduğunu önce @eq:mahl-ell ile, sonra ölçütle gösterin.
3. $X_3$'te sivri uca giden ve ikinci ardışık uzaklık $a_2$'nin de $0$'a yakınsadığı bir yol verin.
:::

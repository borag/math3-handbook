---
title: "Bant sınırlı fonksiyonların uzayı"
source: content/C6-signal-processing/02-sampling/03-smpl-space.md
source_hash: "6c68c508"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mikrofonun gerilimi $\frac F2$'nin üstünde tonlar içerir ve örnekleme onları banda katlar. Onları örneklemeden önce gidermek mi daha iyidir, yoksa katlanmalarına izin verip umut etmek mi? Bir [[hilbert-space|Hilbert uzayının]] geometrisi kesin bir cevap verir.

## Bir ortonormal sistem

$\mathcal{B}_F$, $[-\frac F2, \frac F2]$'ye bant sınırlı bütün $f \in L^2(\mathbb{R})$'lerin kümesi olsun. Her zaman bunların sürekli biçimlerini alıyoruz. [[plancherel-theorem|Plancherel teoremi]] $\mathcal{B}_F$'yi, $L^2(\mathbb{R})$'de $J = [-\frac F2, \frac F2]$ dışında $0$ olan bütün fonksiyonların uzayına çevirir. O uzay kapalıdır, dolayısıyla $\mathcal{B}_F$, $L^2(\mathbb{R})$'nin kapalı bir alt uzayıdır.

::: theorem thm:smpl-orthonormal (Kaydırılmış sinc fonksiyonlarının ortonormal sistemi) {lean="none: Mathlib has no Paley-Wiener space B_F of band-limited functions, so the complete orthonormal system of moved sinc functions has no statement there"}
$n \in \mathbb{Z}$ için $\varphi_n(t) = \sqrt F \operatorname{sinc}(Ft - n)$ fonksiyonları $\mathcal{B}_F$'nin bir tam ortonormal sistemini oluşturur. $f \in \mathcal{B}_F$ için katsayılar örneklerdir:
$$ \langle \varphi_n, f \rangle = \frac{1}{\sqrt F}\, f(n/F) . $$ {#eq:smpl-coefficient}
:::

::: proof
Bir üstel fonksiyonun $J$ üzerindeki integrali gereğince, $F^{-1/2}\, e^{-2\pi i n\xi/F}\, \mathbf{1}_J(\xi)$'nin ters dönüşümü $\varphi_n$'dir. Demek ki bu fonksiyon $\hat\varphi_n$'dir. $\xi = \frac{F\omega}{2\pi}$ ile $\hat\varphi_n$ fonksiyonları, $F^{-1/2}$ çarpanı farkıyla, $[-\pi, \pi]$ üzerindeki $e^{-in\omega}$ sistemine, $d\xi$ de $\frac{F}{2\pi} d\omega$'ya dönüşür. O sistem $\frac{1}{2\pi} d\omega$ ölçüsü için tam ve ortonormaldir (@thm:hilb-trig-complete). Demek ki $\hat\varphi_n$'ler $L^2(J)$'nin bir tam ortonormal sistemidir. @thm:plch-plancherel gereğince dönüşüm iç çarpımları korur ve $\mathcal{B}_F$'yi $L^2(J)$ üzerine götürür, dolayısıyla $\varphi_n$'ler $\mathcal{B}_F$'nin böyle bir sistemidir. $\langle \varphi_n, f \rangle$ katsayısı $F^{-1/2} \int_J \hat f(\xi)\, e^{2\pi i n \xi/F} \, d\xi$'dir ve @eq:psum-band-inverse gereğince bu $F^{-1/2} f(\frac nF)$'dir.
:::

Demek ki örnekler, $f$'nin bir ortonormal sistemdeki koordinatlarıdır. Birbirlerinden bağımsızdırlar: karelerinin toplamı sonlu olan her dizi, $\mathcal{B}_F$'deki yalnız bir fonksiyonun örneklerinin listesidir.

## İdeal filtre

::: definition def:smpl-prefilter (Örneklemeden önceki ideal filtre) {lean="none: Mathlib has the Fourier transform on L^2 as an isometry, but the band projection P_F needs a cut off by an indicator inside L^2 between two transforms, which the Lean files do not define"}
$P_F$, $f \in L^2(\mathbb{R})$'yi, dönüşümü $\hat f(\xi)\, \mathbf{1}_{[-F/2, F/2]}(\xi)$ olan fonksiyona gönderen dönüşüm olsun. $\frac F2$'nin üstündeki frekansları gidermek ya da zayıflatmak için $F$ hızındaki örneklemeden önce uygulanan bir filtreye **örtüşme önleyici filtre** (anti-aliasing filter) denir ve $P_F$ bunların ideal olanıdır.
:::

::: proposition prop:smpl-prefilter (En iyi yaklaşım ve katlanmanın bedeli) {lean="none: the best approximation and the folding error need the band projection P_F of def:smpl-prefilter with the Plancherel theorem on L^2, which the Lean files do not state"}
$f \in L^2(\mathbb{R})$ olsun.

1. Her $g \in \mathcal{B}_F$ için $\lVert f - g \rVert^2 = \lVert f - P_F f \rVert^2 + \lVert P_F f - g \rVert^2$. Demek ki $P_F f$, $\mathcal{B}_F$'nin $f$'ye en yakın olan biricik fonksiyonudur. Hatasının karesi, bandın dışındaki enerji olan $\int_{|\xi| > F/2} |\hat f(\xi)|^2 \, d\xi$'dir.
2. $f$ ayrıca sürekli ve $\sum_n |f(\frac nF)|^2 < \infty$ olsun. O zaman $Sf(t) = \sum_n f(\frac nF) \operatorname{sinc}(Ft - n)$ serisi, $L^2(\mathbb{R})$ içinde, $\mathcal{B}_F$'de olan ve örnekleri $f$'ninkilerle aynı olan bir fonksiyona yakınsar ve şu geçerlidir:
$$ \lVert f - Sf \rVert^2 = \lVert f - P_F f \rVert^2 + \frac1F \sum_n \Big| f(n/F) - P_F f(n/F) \Big|^2 . $$ {#eq:smpl-alias-cost}
:::

::: proof
Madde 1 için, $f - P_F f$'nin dönüşümü $J$ üzerinde, $P_F f - g$'nin dönüşümü ise $J$'nin dışında $0$'dır. Demek ki iki fonksiyon ortogonaldir ve Pisagor teoremi eşitliği verir. Hatanın formülü Plancherel teoremidir.

Madde 2 için $Sf = \sum_n F^{-1/2} f(\frac nF)\, \varphi_n$'dir. @thm:smpl-orthonormal gereğince bu seri $\mathcal{B}_F$'deki bir fonksiyona yakınsar ve @eq:smpl-coefficient, bu fonksiyonun örneklerinin $f(\frac nF)$ olduğunu gösterir. Madde 1'i $g = Sf$ ile kullanın. $P_F f - Sf$ fonksiyonu $\mathcal{B}_F$'dedir ve örnekleri $P_F f(\frac nF) - f(\frac nF)$'dir. @eq:psum-sampling-energy gereğince $\lVert P_F f - Sf \rVert^2$, bunların büyüklüklerinin karelerinin toplamının $\frac1F$ katıdır.
:::

Demek ki ideal filtre olmadan örnekleme, $L^2$'de hiçbir zaman daha iyi sonuç vermez. Yalnızca, giderilen $f - P_F f$ parçasının örneklerinin hepsi $0$ olduğunda eşit derecede iyi sonuç verir. @eq:smpl-alias-cost içindeki ikinci terim katlanmanın bedelidir.

::: example ex:smpl-prefilter (Yavaş bir dalga ve hızlı bir dalga)
$p(t) = e^{-\pi t^2/9} \cos(0.6 \pi t)$ ve $h(t) = \frac12 e^{-\pi t^2/9} \cos(3.2 \pi t)$ ile $f = p + h$ olsun. Birinci parçanın frekansları $0.3$'ün, ikincisininkiler $1.6$'nın yakınındadır. $F = 2$ hızında filtre, $0.0001$'in altında bir hata farkıyla, $p$'yi korur ve $h$'yi giderir, dolayısıyla en iyi hata $\lVert h \rVert$'dir.

Filtre olmadan $h$, $1.6$'dan $2 - 1.6 = 0.4$'e katlanır. Katlanan parçanın enerjisi $h$'ninki kadardır ve bu parça $h$'ye ortogonaldir. Demek ki hatanın karesi, yukarıda anılan küçük hata farkıyla, $2 \lVert h \rVert^2$'dir. @fig:smpl-prefilter içindeki resimde kesikli fonksiyon $f$'nin bütün örneklerinden geçer ve daha kötü olan odur.
:::

::: figure fig:smpl-prefilter {fig=c6-smpl-prefilter width=0.95}
(a) @ex:smpl-prefilter örneğindeki $f$ fonksiyonu (ince), ideal filtrenin $P_F f$ fonksiyonu (düz) ve $f$'nin örneklerinden yapılan $Sf$ fonksiyonu (kesikli). (b) $f - P_F f$ (düz) ve $f - Sf$ (kesikli) hataları.
:::

Hiçbir gerçek aygıt tam olarak $\frac F2$'de kesmez. Gerçek bir filtre, belli bir genişliği olan bir bant boyunca $1$ kazancından küçük bir kazanca geçer. Müzik CD'lerinde $\frac F2 = 22\,050$ Hz'dir ve insanlar yaklaşık $20\,000$ Hz'e kadar duyar. Aradaki $2050$ Hz bu geçiş için ayrılan yerdir.

::: check chk:smpl-space
1. $\int \operatorname{sinc}(t) \operatorname{sinc}(t - 3) \, dt$ ve $\int \operatorname{sinc}(2t)^2 \, dt$ integrallerini hesaplayın.
2. $f \in L^2(\mathbb{R})$ sürekli olsun, $[-\frac F2, \frac F2]$ üzerinde $\hat f = 0$ olsun ve bütün örnekleri $0$ olsun. $P_F f$ ve $Sf$ nedir?
:::

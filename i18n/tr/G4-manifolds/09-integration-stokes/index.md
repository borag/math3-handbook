---
title: Yönlendirme, integral ve Stokes teoremi
source: content/G4-manifolds/09-integration-stokes/index.md
source_hash: "c722303b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir manifold üzerinde en yüksek dereceli bir formun integrali, manifoldun bir yönlendirmesi olduğunda alınabilir: yönlendirme, bütün noktalarında tutarlı bir dönüş yönüdür. Kürenin bir yönlendirmesi vardır, Möbius şeridinin yoktur. Sınırı olan yönlendirilmiş bir manifoldda $d\omega$ formunun manifold üzerindeki integrali, $\omega$ formunun manifoldun sınırı üzerindeki integraline eşittir. Bu, Stokes teoremidir. @fig:stk-opening üç fikri gösteriyor: ters dönerek geri gelen bir normal, bir dış normal ve oklu bir sınır.

::: figure fig:stk-opening {fig=g4-stk-opening width=1.0}
Yönlendirme ve sınır. (a) Möbius şeridi ve merkez çemberin çevresinde bir kez dolaştırılan bir birim normal. Normal, kendisinin negatifi olarak geri gelir. (b) $S^2$ küresi, birkaç noktada dış normal ve dışarıdan bakıldığında saat yönünün tersine dönen küçük bir çember. (c) Kapalı disk ve saat yönünün tersine dolaşılan sınır çemberi; önce dış normal, sonra teğet gelir.
:::

Kısım 9.1, vektör uzaylarını ve manifoldları yönlendirir. Bunu, geçiş dönüşümlerinin Jacobi determinantları pozitif olan haritalarla yapar. Küreler ve simitler yönlendirilebilirdir, Möbius şeridi değildir ve $\mathbb{R}P^n$ ancak ve ancak $n$ tek sayı ise yönlendirilebilirdir. Kısım 9.2, bir yönlendirmenin pozitif bir çarpan farkıyla bir hacim formuyla aynı şey olduğunu gösterir. Yönlendirme çift örtüsünü kurar ve “önce dış normal” kuralıyla bir manifoldun sınırını yönlendirir. Kısım 9.3, $\mathbb{R}^n$ içindeki her kompakt hiperyüzeyin yönlendirilebilir olduğunu ve $\mathbb{R}^n$'yi iki parçaya ayırdığını, Bölüm 4'teki mod $2$ sayımıyla ispatlar.

Kısım 9.4 formların integralini alır. Bir haritada bir formun integrali, N2'deki integralin bir işaretle alınmış hâlidir ve birimin ayrışımı haritaları birbirine yapıştırır. Kürenin alanı $4\pi$, simidin alanı $4\pi^2 R r$'dir. Kısım 9.5, Stokes teoremini bir yarı uzayda analizin temel teoremiyle, genel durumda ise haritalarla ispatlar. Bundan, $S^2$'nin alan formunun tam olmadığı çıkar. Kısım 9.6, N2'deki Green, Gauss ve Stokes teoremlerini türetir. Kısım 9.7, bir Riemann metriğinin hacim formunu, diverjansı ve Laplace operatörünü kurar ve manifold üzerinde diverjans teoremini verir. Kısım 9.8, G3'teki Gauss-Bonnet teoreminin ispatını, yüzey üzerindeki bir form için Stokes teoremi olarak okur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir manifoldun yönlendirilebilir olup olmadığına haritalarla, bir hacim formuyla ya da bir örtü üzerinde etki eden bir grupla karar vermek;
- bir diskin, bir dairesel halkanın, bir silindirin ve bir yuvarın sınır yönlendirmesini bulmak;
- $\mathbb{R}^n$ içindeki kompakt hiperyüzeylerin yönlendirilebilir olduğunu ve $\mathbb{R}^n$'yi ayırdığını ispatlamak;
- formların yönlendirilmiş manifoldlar ve altmanifoldlar üzerindeki integrallerini, haritalarda ve birimin ayrışımıyla almak;
- Stokes teoremini ifade etmek ve ispatlamak, kapalı bir formun tam olmadığını göstermek için kullanmak;
- vektör analizindeki Green, Gauss ve Stokes teoremlerini tek bir teoremden türetmek;
- Riemann manifoldları üzerinde hacimleri, diverjansları ve Laplace operatörlerini hesaplamak, diverjans teoremini ve Green özdeşliklerini kullanmak;
- Stokes teoreminin iki tarafını haritalarda sayısal integralle kontrol etmek.

## Ön koşullar

Bölüm 8: manifoldlar üzerinde formlar, geri çekme, dış türev ve Cartan formülü. Bölüm 4: birimin ayrışımları ve mod $2$ derece. Bölüm 7: Riemann metrikleri ve gradyan. N2'den değişken değiştirme teoremi ile Green, Gauss ve Stokes teoremleri. G3'ten yerel ve global Gauss-Bonnet teoremleri, @sec:stk-link-g3 için.

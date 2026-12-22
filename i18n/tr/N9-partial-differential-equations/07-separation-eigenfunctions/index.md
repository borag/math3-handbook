---
title: "Değişkenlerine ayırma ve özfonksiyon açılımları"
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/index.md
source_hash: "8a164f57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İnce bir çubuk sıcaktır ve iki ucu eriyen buza konuyor. Nasıl soğur? @fig:psv-opening bu bölümün cevabını gösteriyor. Başlangıçtaki sıcaklık, sinüs dalgalarının bir toplamıdır. Her dalga biçimini korur ve yalnızca küçülür; kısa olanlar uzun olanlardan çok daha hızlı küçülür. Kısa bir süre sonra yalnızca en uzun dalga kalır.

::: figure fig:psv-opening {fig=n9-psv-opening width=0.95}
Uçları $0$'da olan ve başlangıcı $g = \sin \pi x + \frac35 \sin 2\pi x + \frac25 \sin 3\pi x$ olan bir $0 < x < 1$ çubuğu. (a) $u_t = u_{xx}$ denkleminin $t = 0$, $0.01$, $0.03$ ve $0.1$ anlarındaki çözümü. (b) $g$'nin üç dalgası. (c) Bunların $e^{-\pi^2 t}$, $\frac35 e^{-4\pi^2 t}$ ve $\frac25 e^{-9\pi^2 t}$ büyüklükleri, zamana göre.
:::

Aynı fikir bir davul için, bir yuvar için ve sonunda her sınırlı açık küme için işler. Kümenin dalgaları, Laplace operatörünün sınırda sıfır olan özfonksiyonlarıdır. Bunlar yalnızca birkaç biçim için formüllerle verilir, ama her zaman vardır ve sayıları basit bir yasaya uyar: özdeğerler kümenin hacmini gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ısı denklemini ve dalga denklemini bir aralık üzerinde serilerle çözmek ve verilerin hangi anlamda alındığını söylemek;
- dikdörtgenler, diskler ve yuvarlar üzerindeki problemleri sinüslerle, Bessel fonksiyonlarıyla ve küresel harmoniklerle çözmek ve bu sistemlerin tam olduğunu ispatlamak;
- sınırlı bir açık küme üzerinde Laplace operatörünün, içeride pürüzsüz olan özfonksiyonlardan oluşan bir tam ortonormal sistemi olduğunu ispatlamak;
- ısı denklemini böyle bir küme üzerinde, azalma hızıyla birlikte çözmek;
- farklı kümelerin özdeğerlerini karşılaştırmak ve onları deneme fonksiyonlarıyla üstten sınırlamak;
- özdeğerlerin sayısı için Weyl yasasını ispatlamak ve ilk özdeğerleri bir ızgara üzerinde hesaplamak.

## Ön koşullar

N9'dan harmonik fonksiyonlar, ortalama değer özelliği, maksimum ilkesi ve Weyl lemması (Bölüm 3), yuvar için Poisson formülü (Bölüm 4) ve ısı denklemi için maksimum ilkesi (Bölüm 5) gerekir. N4'ten bir aralık üzerindeki özdeğer problemi ile Bessel ve Legendre fonksiyonları gerekir. N7'den tam ortonormal sistemler ve kompakt öz-eşlenik operatörler için spektral teorem gerekir. N3 ve N6'dan Stone-Weierstrass ve Kolmogorov-Riesz teoremleri ile $L^2$'deki yoğun sınıflar gerekir. N8'den Fejér teoremi gerekir.

Metin aksini söylemedikçe fonksiyonlar gerçek değerlidir. $L^2(U)$'nun iç çarpımı ve normu için $\langle u, v \rangle = \int_U u v \, dx$ ve $\lVert u \rVert$ yazarız. Özdeğerler artan sırada ve her biri özuzayının boyutu kadar sayıda listelenir.

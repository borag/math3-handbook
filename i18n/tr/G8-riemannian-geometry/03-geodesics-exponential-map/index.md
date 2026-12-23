---
title: "Jeodezikler ve üstel dönüşüm"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/index.md
source_hash: "fa21ff54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir boncuk pürüzsüz bir yüzey üzerinde kayıyor. Onu yüzey boyunca iten hiçbir şey yok ve sürtünme de yok. Yüzey boncuğu tutuyor, ama yalnızca yüzeye normal olan bir kuvvetle. Dolayısıyla boncuk hızını korur ve hiçbir zaman sola ya da sağa dönmez. @fig:rgeo-opening, bir elipsoit üzerinde böyle bir yolu ve yanında dönen bir eğriyi gösteriyor.

::: figure fig:rgeo-opening {fig=g8-rgeo-opening width=1.0}
Yarı eksenleri $2$, $1.5$ ve $1$ olan elipsoit üzerinde sabit hızlı iki eğri ve bazı noktalarda bunların $\mathbb{R}^3$'teki $\gamma''$ ivmesi. (a) Hiçbir kuvvetin yüzey boyunca itmediği bir boncuğun yolu. Her ok yüzeye normaldir. (b) Üçüncü koordinatın sabit olduğu bir eğri. Oklar yatay düzlemdedir. Bunların bir teğet bileşeni vardır, dolayısıyla yüzey boyunca bir kuvvet gerekir.
:::

Bu yol bir jeodeziktir. Denklemi yalnızca metriği kullanır, dolayısıyla her Riemann manifoldu üzerinde bir anlamı vardır. Bu bölümde jeodeziklerin metrik hakkında ne bildiğini ve en kısa eğriler olup olmadıklarını soruyoruz.

Kısım 3.1 ve 3.2 jeodezikleri tanımlar ve hepsini teğet demet üzerinde tek bir akışta birleştirir. Bir $p$ noktasından başlayan jeodezikler üstel dönüşümü, onunla birlikte de $p$'nin yakınında metriğe en iyi uyan koordinatları verir (Kısım 3.3). Gauss lemması kısa jeodeziklerin en kısa eğriler olduğunu gösterir (Kısım 3.4). Birinci varyasyon bunun için başka bir neden verir ve uçları serbest olan eğrileri de ele alır (Kısım 3.5).

Küçük yuvarlar dışbükeydir ve bu, her manifolda bir iyi örtü verir (Kısım 3.6). Simetri, denklemi çözmeden jeodezik bulur: Killing alanlarından, iki yanlı değişmez metriklerden ve batırmalardan (Kısım 3.7 ve 3.8). Bir formül yoksa jeodezikleri bir program hesaplar (Kısım 3.9).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- jeodezik denklemini bir haritada yazmak ve bir eğrinin ne zaman jeodezik olduğunu söylemek;
- $\mathbb{R}^n$'nin, $S^n$'nin, $\mathbb{H}^n$'nin, düz simitlerin, kompakt grupların ve $\mathbb{CP}^n$'nin jeodeziklerini betimlemek;
- üstel dönüşümü ve normal koordinatları kullanmak;
- bir noktada birinci mertebeye kadar uyuşan iki izometrinin eşit olduğunu ispatlamak;
- Gauss lemmasını ispatlamak ve bundan kısa jeodeziklerin en kısa eğriler olduğu sonucunu çıkarmak;
- enerjinin ve uzunluğun birinci varyasyonunu hesaplamak;
- küçük yuvarların kuvvetli dışbükey olduğunu ispatlamak ve bir iyi örtü kurmak;
- jeodeziklerin korunan niceliklerini Killing alanlarından bulmak;
- bir jeodeziği başlangıcından ya da atışla iki nokta arasında hesaplamak.

## Ön koşullar

Bu kitaptan Bölüm 2: Levi-Civita koneksiyonu, bir eğri boyunca $D_t$ türevi ve Killing alanları. Bölüm 1: model uzaylar, bölüm uzayları ve Riemann batırmaları. G4'ten: bir vektör alanının [[flow-of-vector-field|akışı]], bir manifold olarak [[tangent-bundle|teğet demet]] ve ters fonksiyon teoremi. G3'ten, yüzeyler durumu olarak: jeodezikler, Clairaut bağıntısı ve birinci varyasyon.

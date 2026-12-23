---
title: "Kuvvetsiz hareket"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/01-rgeo-opening.md
source_hash: "dfb01fae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S$, $\mathbb{R}^3$'te bir yüzey olsun ve kütlesi $1$ olan bir parçacık $S$ üzerinde $\gamma(t)$ konumuyla hareket etsin. Newton yasasına göre $\gamma''(t)$ ivmesi toplam kuvvettir. Sürtünme yoksa ve etki eden biricik kuvvet, parçacığı $S$ üzerinde tutan kuvvetse $\gamma''(t)$, $\gamma(t)$ noktasında $S$'ye normaldir. Bu, $\gamma''$ ivmesinin teğet bileşeninin $0$ olduğunu söyler.

@prop:lcc-submanifold gereğince $\gamma''$ ivmesinin teğet bileşeni, $\mathbb{R}^3$'ün $S$ üzerinde indüklediği metriğin Levi-Civita koneksiyonu için $D_t \gamma'$'dür. Demek ki koşul şudur:
$$ D_t \gamma' = 0 . $$ {#eq:rgeo-no-force}
Yüzey ve onun dış uzayı denklemden kaybolmuş, geriye yalnızca metrik kalmıştır.

Bir sonucu hemen okuyabilirsiniz. $\gamma''$ normal ve $\gamma'$ teğet olduğundan $\frac{d}{dt} |\gamma'|^2 = 2 \langle \gamma'', \gamma' \rangle = 0$'dır. Dolayısıyla hız sabittir.

Birim küre üzerinde $\gamma(t) = (\cos t, \sin t, 0)$ için $\gamma'' = -\gamma$'dır ve bu, küreye normaldir. Demek ki boncuk bir büyük çember üzerinde hareket eder. $c(t) = (\cos t, \sin t, 1)/\sqrt{2}$ enlem çemberi için $c'' = -(\cos t, \sin t, 0)/\sqrt{2}$'dir. $(\cos t, \sin t, -1)$ vektörü $c(t)$ noktasında küreye teğettir ve $c''$ ile çarpımı $-1/\sqrt{2}$'dir. Dolayısıyla $c''$ normal değildir ve bu çember üzerinde kalmak için bir kuvvet gerekir.

Boncuğun yolu, noktaları arasındaki en kısa yol mudur? Küre üzerinde bu yol, $\pi$'den uzun olmadığı sürece en kısasıdır. Bundan sonra aynı büyük çember üzerinde öbür yönden giden yol daha kısadır. Demek ki cevap “kısa bir süre için” olmalıdır. Bölüm boyunca bize üç soru yol gösterir.

1. Bir $p$ noktasından hangi yollar başlar ve bunlar başlangıca nasıl bağlıdır?
2. Böyle bir yol ne zaman uçları arasındaki en kısa eğridir?
3. $p$'den $q$'ya giden bir yol nasıl bulunur?

::: check chk:rgeo-opening
1. Bir parçacık dairesel bir silindir üzerinde, yüzey boyunca hiçbir kuvvet olmadan hareket ediyor. Dümdüz yukarı giden bir yol üzerinde $\gamma''$ nedir?
2. $c(t) = \gamma(2t)$ eğrisi aynı boncuğun iki kat hızla izlediği bir yoldur. $c$, @eq:rgeo-no-force denklemini sağlar mı? Peki $\gamma(t^2)$?
3. Ekvator boyunca neden hiçbir kuvvet etki etmez de öbür enlem çemberlerinin her biri boyunca bir kuvvet etki eder?
:::

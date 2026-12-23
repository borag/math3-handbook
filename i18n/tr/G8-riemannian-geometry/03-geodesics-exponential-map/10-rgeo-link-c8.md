---
title: "Bir manifold üzerinde serbest hareket"
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/10-rgeo-link-c8.md
source_hash: "ea2b114d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hamilton denklemleri {#sec:rgeo-c8-link link=C8}

Klasik mekanikte jeodezik denklemi, kinetik enerjisi olan ve potansiyeli olmayan bir parçacığın hareketidir. Metrik, $v \mapsto \xi = \langle v, \cdot \rangle$ ile $TM$'yi $T^*M$ ile özdeşleştirir, dolayısıyla bir haritada $\xi_i = g_{ij} v^j$'dir. $\frac12 |v|^2$ enerjisi şu fonksiyon olur:
$$ H(x, \xi) = \tfrac12 \, g^{ij}(x) \, \xi_i \xi_j . $$ {#eq:rgeo-hamiltonian}
$T^*M$'nin kanonik simplektik formunu kullanın. @eq:dfm-hamilton-equations gereğince $X_H$'nin integral eğrileri şunu sağlar:
$$ \dot{x}^i = g^{ij} \xi_j , \qquad \dot{\xi}_k = -\tfrac12 \, \partial_k g^{ij} \, \xi_i \xi_j = \tfrac12 \, \partial_k g_{ij} \, \dot{x}^i \dot{x}^j . $$ {#eq:rgeo-hamilton}
Burada $\partial_k g^{ij} = -g^{ia} \, \partial_k g_{ab} \, g^{bj}$'yi kullandık. Birinci denklem, $\xi$'nin $\dot{x}$ vektörüne ait olduğunu söyler. O zaman ikincisi $\frac{d}{dt}(g_{kj} \dot{x}^j) = \frac12 \partial_k g_{ij} \dot{x}^i \dot{x}^j$'dir. @eq:lcc-christoffel ile bu, @eq:rgeo-geodesic denklemidir. Demek ki jeodezik akış, $H$'nin Hamilton akışıdır.

@thm:dfm-hamiltonian-flow gereğince bu akış $H$'yi korur, dolayısıyla hız sabittir. $T^*M$'nin $\omega^n$ hacim formunu ve $H$'nin her seviye kümesini de korur. Bu ikisi birlikte, $UM$ birim teğet demeti üzerinde akışın koruduğu pürüzsüz bir ölçü verir. $M$ kompakt ise bu ölçünün toplam kütlesi sonludur. Bir $X$ Killing alanı, momentuma göre doğrusal olan ve akış boyunca sabit kalan $\xi(X)$ fonksiyonunu verir. Bu, @prop:rgeo-killing-clairaut önermesidir ve Noether teoreminin bir durumudur: her simetri korunan bir nicelik verir.

Akışın dinamiği eğriliğe bağlıdır. Düz bir simit üzerinde birbirine yakın iki jeodezik zamana göre en çok doğrusal olarak birbirinden uzaklaşır. Eğriliği $-1$ olan kompakt bir yüzey üzerinde üstel olarak uzaklaşırlar ve hemen hemen her jeodezik yoğundur. N10 böyle akışları inceler.

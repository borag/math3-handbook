---
title: "Alt modüler fonksiyonlar"
source: content/C7-combinatorial-optimization/09-submodular-functions/index.md
source_hash: "598337a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir atölye üç proje alabilir. Projeler 8, 5 ve 4 bin kron getirir. Ama atölye önce makine satın almalıdır. 1 numaralı proje A ve B makinelerini, 2 numaralı proje A'yı, 3 numaralı proje B ve C'yi gerektirir. Makinelerin maliyetleri 6, 4 ve 5'tir. Her projeye öbürleri olmadan bakın: birincisi 2, ikincisi 1, üçüncüsü 5 zarar eder. Bu yüzden atölye sahibi üçünü de reddeder. Bu doğru muydu? @fig:subm-opening projeleri ve makineleri gösterir.

::: figure fig:subm-opening {fig=c7-subm-opening width=0.95}
$s$'den çıkan yaylarda getirileri yazılı üç proje ve $t$'ye giren yaylarda maliyetleri yazılı üç makine. Bir projeden bir makineye giden yay “gerektirir” anlamına gelir. Dolu köşeler en iyi seçimdir: 1 ve 2 numaralı projeler ile A ve B makineleri. Kalın yaylar ona karşılık gelen kesimi oluşturur.
:::

Doğru değildi. 1 ve 2 numaralı projeler A makinesini paylaşır. Birlikte 13 getirir ve 10'a mal olurlar. Bir makineyi kullanan ikinci proje onu bedavaya alır. Bütün bölümün konusu olan özellik budur: *zaten ne kadar çok şey varsa, bir şey daha eklemenin ek maliyeti o kadar azdır*. Kümeler üzerinde bu özelliği olan bir fonksiyona alt modüler denir.

Böyle fonksiyonlar bu ciltte her yerdedir. Bir kesimin kapasitesi bunlardan biridir, bir matroidin rankı da bir başkasıdır. Gerçek doğru üzerindeki fonksiyonlarda, eğimin yalnızca büyümesi fonksiyonu dışbükey yapar ve dışbükey fonksiyonların, en küçük değerleri üzerine bir teorisi vardır. Alt modüler fonksiyonların, kümeler üzerindeki fonksiyonlar arasında dışbükey fonksiyonların yerini tuttuğunu göreceğiz. Bir algoritma onları küçültebilir ve daha küçüğünün olmadığına dair kısa bir ispat verir. Onları büyütmek zordur, ama açgözlü bir seçim optimuma yaklaşır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir kümenin alt kümeleri üzerindeki bir fonksiyonun alt modüler olup olmadığına karar vermek;
- taban politopunun köşelerini açgözlü algoritmayla bulmak;
- bir fonksiyonu bir küpün köşelerinden bütün küpe genişletmek ve bu genişlemenin ne zaman dışbükey olduğunu söylemek;
- hiçbir kümenin daha küçük bir değeri olmadığını bir vektörle ispatlamak;
- bir politopun en kısa vektöründen değeri en küçük olan bir küme hesaplamak;
- kümeler üzerindeki iki fonksiyonun arasında tam sayılı bir modüler fonksiyon bulmak;
- $k$ elemanın açgözlü seçiminin ne kadar iyi olduğunu ispatlamak.

## Ön koşullar

Bölüm 2'den [[linear-program|doğrusal programlar]] ve dualiteleri (@prop:pldy-duality), yüzler ve köşeler (@thm:pldy-faces), tümüyle dual tam sayılı sistemler (@def:pldy-tdi) ve [[separation-problem|ayırma]] ile optimizasyon üzerine teorem (@thm:pldy-gls) gerekir. Bölüm 7 iki zincirin [[totally-unimodular-matrix|tümüyle unimodüler matrisini]] (@ex:tuni-star-path) verir. Bölüm 8 [[matroid-rank-function|bir matroidin rank fonksiyonunu]] (@def:mati-rank) ve iki matroid üzerine teoremi (@thm:mati-intersection) verir. C4'ten [[convex-function-rn|dışbükey fonksiyonlar]], dışbükey bir kümenin en yakın noktası (@thm:cvxs-projection) ve Frank-Wolfe yöntemi (@prop:gdes-frank-wolfe) gerekir. D12'den projelerin bir kesimle seçilmesini (@prop:flw-project-selection) alıyoruz. Kısım 9.8 [[np-hard|NP-zor]] problemler kullanır.

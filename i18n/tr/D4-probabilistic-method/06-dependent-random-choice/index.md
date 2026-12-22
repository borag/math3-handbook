---
title: "Bağımlı rastgele seçim"
source: content/D4-probabilistic-method/06-dependent-random-choice/index.md
source_hash: "8d12d1f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki parçalı bir çizgenin 12'şer köşeli $X$ ve $Y$ parçaları vardır ve her $x, y$ ikilisi $1/2$ olasılıkla bir ayrıttır. $X$'te, herhangi iki köşesinin çok sayıda ortak komşusu olan büyük bir $U$ kümesi bulabilir miyiz? Genel bir yoğun çizgede bazı ikililerin az sayıda ortak komşusu vardır ve $X$'in rastgele bir alt kümesi böyle birçok ikili içerir. @fig:drch-opening daha iyi bir yol gösterir.

::: figure fig:drch-opening {fig=d4-drch-opening width=1}
Her parçasında 12 köşe olan, 74 ayrıtlı rastgele bir iki parçalı çizge (tohum 1). (a) Alt parçanın rastgele iki köşesi, vurgu renginde. (b) Bunların ortak komşuluğu $A$: ikisiyle de komşu olan 3 üst köşe. $A$'nın büyüklüğünün beklenen değeri $3.74$, @sec:drch-opening kısmındaki sınır ise $3.17$'dir.
:::

$Y$'de birkaç rastgele köşeden oluşan bir $T$ seçin ve $A$, bunların $X$'teki ortak komşularının kümesi olsun. Az sayıda ortak komşusu olan bir ikilinin $A$'da olma olasılığı düşüktür, çünkü $T$'nin tamamının bu komşuların arasına düşmesi gerekir. $A$'nın köşeleri bağımsız olarak seçilmez ve yöntemin adı buradan gelir.

Bölüm, yöntemin arkasındaki lemmayı ispatlar ve onu Turán sayılarına, Ramsey sayılarına ve altbölüntülere uygular.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- lemmanın $d^t / n^{t-1} - \binom{n}{r} (m/n)^t$ sınırını hesaplamak ve en iyi $t$'yi seçmek;
- bağımlı rastgele seçim lemmasını beklenen değerin doğrusallığı ve Jensen eşitsizliğiyle ispatlamak;
- iki parçalı bir $H$ çizgesini, herhangi $r$ köşesinin en az $\lvert V(H) \rvert$ ortak komşusu olan bir $U$ kümesine gömmek;
- $H$'nin bir parçasının her köşesinin derecesi en çok $r$ olduğunda $\operatorname{ex}(n, H) = O(n^{2 - 1/r})$ olduğunu ispatlamak;
- $n$ köşeli ve en büyük derecesi $\Delta$ olan iki parçalı bir $H$ çizgesi için $r(H) \le \Delta \, 2^{\Delta + 3} \, n$ olduğunu ispatlamak ve küplerin Ramsey sayılarını sınırlamak;
- $\varepsilon n^2$ ayrıtlı bir çizgede, her $k \le \varepsilon^{3/2} \sqrt{n}$ için $K_k$'nin 1-altbölüntüsünü bulmak;
- yöntemi bir program olarak çalıştırmak ve bulduğu kümenin büyüklüğünü lemmayla karşılaştırmak.

## Ön koşullar

D1 Bölüm 9'dan [[neighbourhood|komşuluklar]], [[bipartite-graph|iki parçalı çizgeler]], [[complete-bipartite-graph|tam iki parçalı çizgeler]] (@def:graph-complete-bipartite) ve $Q_d$ [[hypercube-graph|hiperküpü]] (@def:graph-hypercube) gerekir. D1 Bölüm 14'ten [[ramsey-number|Ramsey sayıları]] (@def:ramsey-number) gerekir. D3 Bölüm 8'den [[extremal-number|ekstremal sayılar]] (@def:tur-extremal-number) ve Kővári, Sós ve Turán'ın sınırı (@thm:tur-kst) gerekir. D3 Bölüm 5 [[degenerate-graph|dejenere çizgeleri]] (@def:vcol-degenerate), D3 Bölüm 12 de [[graph-subdivision|altbölüntüyü]] (@def:kur-subdivision) tanımladı. P1'den [[convex-function|dışbükey]] bir fonksiyon için Jensen eşitsizliği (@thm:jensen) gerekir. D1 Bölüm 15'ten beklenen değerin doğrusallığı (@thm:linearity-expectation-finite), Bölüm 2'den de [[deletion-method|silme yöntemi]] (@thm:altr-independent) gerekir.

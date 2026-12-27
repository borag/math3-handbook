---
title: Notlar
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/notes.md
source_hash: "df14ec71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P. Turán teoremini 1941'de ispatladı ve aynı makalede, tam bir parça içermeyen en büyük hiperçizgeleri sordu [@turan1941]. P. Erdős ve A. H. Stone teoremlerini 1946'da ispatladı [@erdosstone1946]; bu teoremde parçaların büyüklüğü $n$ ile birlikte yavaşça büyür. Yirmi yıl sonra Erdős ve M. Simonovits, teoremin her çizgenin yoğunluğunu verdiğini fark etti [@erdossimonovits1966]. Oktahedron için kesin ekstremal çizgeleri 1971'de buldular [@erdossimonovits1971].

B. Bollobás ve Erdős 1973'te, parçaların büyüklüğünün $\log n$ mertebesinde olabileceğini gösterdi [@bollobaserdos1973]. V. Chvátal ve E. Szemerédi, büyüklüğün fazladan yoğunluk $\varepsilon$'a nasıl bağlı olduğunu buldu [@chvatalszemeredi1981]. V. Nikiforov 2008'de, çok sayıda kliğin yeterli olduğunu ispatladı [@nikiforov2008] ve @lem:esst-covered onun fikrini basit bir biçimde kullanır.

Erdős, tam $k$-parçalı hiperçizgeler hakkındaki teoremi 1964'te ispatladı [@erdos1964a]. Aşırı doygunluğun sistemli incelenmesi, Erdős ve Simonovits'in 1983 tarihli makalesiyle başladı [@erdossimonovits1983]. D. de Caen, tam hiperçizgeler için sınırını 1983'te verdi [@decaen1983]. P. Frankl ve V. Rödl 1984'te, hiperçizgelerin her yerde sıçrama yapmadığını gösterdi [@franklrodl1984]; bu, Erdős'ün bir sorusunu yanıtladı. R. Baber ve J. Talbot 2011'de $\frac{2}{9}$'nin üzerinde sıçramalar buldu [@babertalbot2011]. A. V. Kostochka, Turán'ın inşası kadar iyi olan birçok hiperçizge buldu [@kostochka1982].

## Buradan nereye

Bölüm 3, iki parçalı çizgeler için $\operatorname{ex}(n, H)$ sayısını inceler; bu durumda Turán yoğunluğu 0'dır ve mertebe hakkında hiçbir şey söylemez. Bölüm 5, Erdős ve Stone'un teoremine düzenlilik lemmasından yola çıkan ikinci bir ispat verir ve çıkarma lemmasını gösterir. Bölüm 10, bayrak cebirlerini tanıtır; bunlar @sec:esst-density kısmındaki ortalamaları bilgisayar için bir yönteme dönüştürür. $K_4^{(3)}$ için $0.57$'nin altındaki sınırlar bu yöntemden gelir.

## Başka kitaplar

P. Keevash'ın derleme makalesi [@keevash2011], hiperçizgeler üzerindeki Turán problemleri için standart kaynaktır ve @sec:esst-density, @sec:esst-blowup ve @sec:esst-tetrahedron bunun küçük bir parçasını ele alır. Y. Zhao [@zhao2023, Bölüm 1], Erdős ve Stone'un teoremini aynı yoldan, aşırı doygunluk ve $k$-parçalı hiperçizgeler için sınır ile ispatlar. R. Diestel [@diestel2017, Bölüm 7] düzenlilik lemmasını kullanır.

Mathlib'de bir çizgenin Turán yoğunluğu ve limitin var olduğunun ispatı, `Mathlib/Combinatorics/SimpleGraph/Extremal` içindeki `TuranDensity.lean` ve `ErdosStoneSimonovits.lean` dosyalarında bulunur [@mathlib2026]. Kullandığımız sürümde Erdős ve Stone'un teoremi, en küçük derece için bir sınırla yer alır. @exr:esst-lean-density, ayrıtlı biçim için neyin eksik olduğunu gösterir. Bu bölümün hiperçizgeler hakkındaki sonuçları bu sürümde yoktur.

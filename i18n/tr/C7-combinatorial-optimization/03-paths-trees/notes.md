---
title: Notlar
source: content/C7-combinatorial-optimization/03-paths-trees/notes.md
source_hash: "b550780e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

İplerden yapılan ağ, George Minty'nin 1957 tarihli bir mektubundandır [@minty1957]. Minty, yolculuk ağını şehirler için düğümler kullanarak iplerden kurmayı, Los Angeles düğümünü bir ele, Boston düğümünü öbür ele alıp bunları çekerek birbirinden uzaklaştırmayı önerir. Schrijver bunu konunun tarihçesinde [@schrijver2005], aynı yıllarda Ford, Bellman, Dijkstra ve başkalarının en kısa yollar üzerine çalışmalarıyla birlikte anlatır. Dijkstra'nın 1959 tarihli makalesi [@dijkstra1959] yalnızca üç sayfadır ve en kısa yol ile en ucuz ağı birlikte ele alır.

Hart, Nilsson ve Raphael, tahminle aramayı 1968'de yayımladı [@hart1968]. Algoritmaya A\* adını verdiler. Bir döngünün en küçük ortalaması için formül Karp'ındır [@karp1978].

Kruskal, algoritmasının ispatını 1956'da verdi [@kruskal1956]. Kapsayan ağaç politopunun eşitsizlikleri, Edmonds'un matroidler üzerine bir teoreminin özel durumudur. @sec:spst-tree-polytope kısmındaki dual çözüm, onun matroidler ve açgözlü algoritma üzerine makalesindeki akıl yürütmedir [@edmonds1971].

En ucuz köklü yönlü ağaçlar için algoritma üç kez bulundu. Onu 1965'te Chu ve Liu [@chuliu1965], 1967'de Edmonds [@edmonds1967a] ve 1971'de Bock [@bock1971] yayımladı. Fulkerson, köklü kesimlerin paketlenmesi üzerine teoremi 1974'te ispatladı [@fulkerson1974]. Edmonds, ayrık köklü yönlü ağaçlar üzerine teoremi 1973'te ispatladı [@edmonds1973]; @sec:spst-disjoint kısmındaki kısa ispat Lovász'ındır [@lovasz1976]. Frank, @exr:spst-frank alıştırmasında olduğu gibi, dallanmaların bir yönlü çizgenin bütün yaylarını ne zaman örttüğünü inceledi [@frank1979].

## Buradan nereye

Potansiyeller, en küçük maliyetli akışın onları sertifika olarak kullandığı Bölüm 4'ün fiyatlarıdır. Orada ortalaması en küçük olan döngüler de giderilir. Bölüm 5'te köşelerdeki ve eleman sayısı tek olan köşe kümelerindeki sayılar, bir eşlemenin en iyisi olduğunu ispatlar. Bölüm 8, ormanların yerine bir matroidin bağımsız kümelerini koyar ve @thm:spst-tree-polytope özel bir durum olur. @sec:spst-cut-relaxation kısmındaki bileşenlerin büyümesi, verilen ikilileri bağlayan ağlar için Bölüm 10'da geri gelir. Bölüm 12'de tur, kapsayan ağaç politopundan bir sınır alır.

## Başka kitaplar

[@schrijver2003, Bölüm 6-8] en kısa yolları kesimler ve potansiyellerle ele alır; aynı kitabın Bölüm 50-53 kısmı kapsayan ağaçları ve köklü yönlü ağaçları çokyüzlüleriyle birlikte ele alır. [@kortevygen2018, Bölüm 6] içinde kapsayan ağaçlar, köklü yönlü ağaçlar ve bunların paketlenmesi, [@kortevygen2018, Bölüm 7] içinde en kısa yollar ve en küçük ortalama vardır.

Mathlib'de yürüyüşler `SimpleGraph.Walk`, ağaçlar `SimpleGraph.IsTree` olarak bulunur [@mathlib2026]. Bu bölümün teoremlerini orada bulamadık.

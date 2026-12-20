---
title: Notlar
source: content/D1-discrete-mathematics/07-generating-functions/notes.md
source_hash: "09516818"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. de Moivre 1720'lerde doğrusal indirgeme bağıntılarını çözmek için serileri kullandı. Bu, Kısım 3'teki yöntemdir. L. Euler bu yöntemi sayma için bir araç hâline getirdi. 1748'de Introductio in analysin infinitorum [@euler1748] adlı kitabının bütün bir bölümü sayıların bölüntülerini ele alır. Euler orada @thm:euler-partition-product ile verilen çarpımı bulur ve Kısım 5'teki sadeleşmeyle @thm:odd-equals-distinct teoremini ispatlar. @exr:gf-pentagonal alıştırmasındaki beşgen sayı teoremini de birçok terimi hesaplayarak buldu ve onu ispatlamak için birkaç yıla daha ihtiyaç duydu. P. S. Laplace, on dokuzuncu yüzyılın başlarında olasılık üzerine çalışmasında “üreteç fonksiyon” adını verdi.

Euler 1750'lerde bir dışbükey çokgenin üçgenlemelerini saydı ve J. A. von Segner bunlar için @eq:gf-catalan-rule ile verilen kuralı buldu. E. Catalan 1838'de bir çarpımın parantezlemelerini inceledi [@catalan1838] ve sayılar yirminci yüzyıldan beri onun adını taşır. R. P. Stanley'nin kitabı [@stanley2015], $C_n$ ile sayılan iki yüzden fazla nesne ailesini tarihçeleriyle birlikte derler.

Bire bir eşlemeler serilerden daha sonra geldi. J. W. L. Glaisher 1883'te @fig:gf-glaisher ile gösterilen dönüşümü, @exr:gf-glaisher-three içindeki gibi aynı türden başka özdeşliklerle birlikte verdi [@glaisher1883]. F. Franklin 1881'de beşgen sayı teoremini @exr:gf-pentagonal alıştırmasındaki bire bir eşlemeyle ispatladı [@franklin1881]. G. H. Hardy ve S. Ramanujan 1918'de $p(n)$'nin büyümesini buldu [@hardyramanujan1918]. P. A. MacMahon, formüllerini kontrol etmek için $p(n)$ değerlerini $n = 200$'e kadar elle hesapladı ve Ramanujan @exr:gf-partitions-compute içindeki bölünebilirliği bu tabloda gördü.

## Buradan nereye

Bölüm 8, Kısım 6'daki küme bölüntülerine ve Kısım 5'teki tam sayı bölüntülerine döner. Stirling sayılarını, @exr:gf-bell-egf içindeki Bell sayılarını ve Ferrers diyagramını yansıtan eşlenik bölüntüyü inceler. Bölüm 11 köklü ağaçları sayar ve Kısım 4'teki ikili ağaçlara döner. Olasılıkta, değerleri $\{0, 1, 2, \dots\}$ kümesinde olan bir rastgele değişkenin $\sum_n P(X = n) x^n$ serisi vardır ve bağımsız değişkenlerin toplamları, @ex:gf-dice içindeki gibi serilerini çarpar. Algoritmaların çözümlenmesinde katsayıların büyümesi, Kısım 7'deki fikirle, fonksiyonun tekil noktalarından gelir. Sayılar kuramında Kısım 5'teki seriler, Ramanujan'ın bulduğu bölünebilirliği açıklayan modüler formlara götürür. Mathlib'de formal kuvvet serileri `PowerSeries` olarak bulunur. Lean alıştırmasının kullandığı `catalan` ve `Nat.Partition` üzerindeki teoremler de oradadır.

## Başka kitaplar

[@graham1994, Bölüm 7], üreteç fonksiyonlar üzerine, çözülmüş birçok problemi içeren uzun bir bölümdür. Bu problemler arasında bir doların bozukluğu ve Catalan sayıları da vardır. [@wilf2006] aynı yöntem üzerine, ücretsiz erişilebilen kısa bir kitaptır ve iki tür seriyi de ele alır. [@levin2019], Kısım 1 ile 3 düzeyinde üreteç fonksiyonlara ayrılmış bir kısım içerir. [@stanley2012, Bölüm 1], formal kuvvet serilerini özenle kurar ve bölüntüleri ve üstel seriyi daha yüksek bir düzeyde ele alır. [@andrews1976], Euler'in çarpımlarından Hardy ve Ramanujan'ın çalışmasına kadar tam sayı bölüntüleri üzerine standart ders kitabıdır. [@stanley2015], her ailenin alıştırmalarıyla birlikte Catalan sayıları üzerine başvuru kitabıdır.

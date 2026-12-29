---
title: "Notlar"
source: content/N15-several-complex-variables/02-hartogs-extension/notes.md
source_hash: "6a34afb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bu kısımdaki tarihçe, başka türlü söylenmedikçe, Merker ve Porten'in derleme makalesini [@merkerporten2006] izler. Hurwitz 1897'de $\mathbb{C}^2 \setminus \{0\}$ üzerindeki bir fonksiyonun orijine genişlediğini gösterdi. Hartogs bunu 1906'da, disk aileleri üzerinde Cauchy formülüyle genelleştirdi. O yılki uzun makalesi, çok değişkenli fonksiyonları, değişkenlerden birinin kuvvet serileriyle ele alır [@hartogs1906].

Osgood 1924'te kompakt delikler üzerine teoremi ifade etti. İspatı kabuklar gibi basit kümeler için doğrudur, ama genel olarak eksiktir. Fueter 1930'ların sonlarında çok değişkenli bir integral formülüyle tam bir ispat verdi, Martinelli de 1943'te bunu sadeleştirdi. Bochner'in aynı yıldan bir makalesi fonksiyonları Green formülüyle devam ettirir [@bochner1943].

Ehrenpreis, $\bar\partial$-denklemiyle yapılan kısa ispatı 1961'de buldu [@ehrenpreis1961]. Bu, @thm:hart-extension teoreminin ispatıdır. Demailly, Kısım 2.8'deki lemmanın kaynağı olarak Dolbeault'nun 1953 tarihli bir notunu gösterir [@dolbeault1953; @demailly2012].

## Buradan nereye

Bir Hartogs şekli üzerindeki her holomorf fonksiyon daha büyük bir kümeye genişler. Bölüm 3, en az bir fonksiyonun genişlemesinin olmadığı bölgeleri inceler. Bölüm 4 bunlara sınırın yakınında bakar ve Hartogs şekilleri orada geri gelir.

Kısım 2.9, $\bar\partial$-denkleminin her zaman çözülebilir olmadığı bir bölge gösterir. Bölüm 5 ve 6 bu denklemi, önce kestirimlerle, bütün holomorfluk bölgeleri üzerinde çözer. Bölüm 10, her noktanın yakınındaki çözümleri, başarısızlığı ölçen gruplarda bir araya getirir ve @ex:hart-one-over-zw bunun ilk örneğidir.

## Bağlantı: bir karmaşık boyut

Kısım 2.8'in lemması $\bar\partial u = f$'yi diskler üzerinde, $f$ üzerinde koşul olmadan çözer. Kompakt bir yüzey üzerinde koşullar olabilir: G6'nın 4.5 numaralı kısmı bunları @cor:hodg-dbar içinde bulur ve sayıları yüzeyin cinsine eşittir. Demek ki denklem her noktanın yakınında çözülebilir, ama bütün yüzey üzerinde her zaman çözülebilir değildir.

## Başka kitaplar

Hörmander'in [@hormander1990], Range'in [@range1986] ve Krantz'ın [@krantz2001] kitapları Hartogs teoremini ve $\bar\partial$-denklemini ele alır. Demailly'nin açık kitabının birinci bölümü, kompakt delikler üzerine teoremi, bizim gibi, $\bar\partial$-denklemiyle ispatlar [@demailly2012].

## Lean

Mathlib'de bir disk için Cauchy formülü, örneğin `DiffContOnCl.circleIntegral_sub_inv_smul` olarak, ve dikdörtgenler için @thm:hart-pompeiu türünden bir formül, `Complex.integral_boundary_rect_of_hasFDerivAt_real_off_countable`, vardır [@mathlib2026]. Bu bölümün genişletme teoremlerini, Reinhardt bölgelerini ve Cauchy dönüşümünü orada bulamadık. @exr:hart-lean içinde, parametreli Cauchy integrali holomorftur. Bu, @thm:hart-figure ispatının ilk adımıdır.

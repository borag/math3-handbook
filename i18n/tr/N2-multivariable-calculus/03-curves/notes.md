---
title: Notlar
source: content/N2-multivariable-calculus/03-curves/notes.md
source_hash: "aea14ded"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir eğrinin uzunluğu, analizin en eski problemlerinden biridir. Arşimet çemberin çevre uzunluğunu, çembere içten ve dıştan çizilen düzgün çokgenlerin çevre uzunlukları arasına sıkıştırdı ve 96-genlerle $3\tfrac{10}{71} < \pi < 3\tfrac{1}{7}$ sonucunu buldu [@heath1897]. Ondan sonra yaklaşık iki bin yıl boyunca çember ve doğru dışında hiçbir eğrinin uzunluğu bilinmiyordu. Pek çok matematikçi, başka hiçbir cebirsel eğrinin doğrultulamayacağını, yani uzunluğunun inşa edilebilen bir doğru parçasının uzunluğuna eşit olamayacağını düşünüyordu.

İlk örnek 1657'de geldi: William Neile, @exr:cur-lengths-practice alıştırmasındaki $(t^2, t^3)$ eğrisinin izi olan $y^2 = x^3$ eğrisini doğrulttu. 1658'de Christopher Wren, @ex:cur-cycloid-length örneğinde olduğu gibi, sikloidin bir kemerinin uzunluğunun tekerleğin yarıçapının 8 katı olduğunu buldu. Christiaan Huygens sikloidi sarkaçlı saati için inceledi. 1673 tarihli kitabında bir eğrinin eğrilik merkezini, yani bizim oskülatör çemberimizin merkezini tanımladı ve bu merkezlerin çizdiği eğriyi kullandı [@huygens1673]. Sonra Newton ve Leibniz uzunluğu bir integral olarak verdi; bu, bizim @thm:arc-length-integral teoremimizdir. Newton da eğrilik yarıçapını fluksiyonlarla hesapladı.

@def:frenet-frame tanımındaki çatı ve denklemleri aynı dönemde iki Fransız matematikçiden geldi. Jean Frédéric Frenet denklemleri 1847 tarihli tezinde buldu ve 1852'de yayımladı [@frenet1852]. Joseph Alfred Serret onları bağımsız olarak buldu ve 1851'de yayımladı [@serret1851]. Bu yüzden denklemlere çoğu zaman Frenet-Serret formülleri denir. Uzunluğun bütün sürekli eğriler için içten çizilen çokgenlerle tanımlanması, @ex:cur-non-rectifiable örneğindeki gibi sonsuz uzunluklu eğrilerle birlikte, on dokuzuncu yüzyılın ilerleyen yıllarında geldi. @exr:cur-four-vertex alıştırmasındaki dört tepe noktası teoremi 1909 tarihlidir [@mukhopadhyaya1909].

## Buradan nereye

Bölüm 12, bu bölümdeki $ds = \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ yay uzunluğu elemanıyla fonksiyonların ve vektör alanlarının eğriler boyunca integralini alır. Bölüm 14, bu bölümün eğriler için yaptığını yüzeyler için yapar. Alanı bir hızın integraliyle ölçer; bu hız artık bir vektörel çarpımın normudur ve yüzeyin normal vektörü $\mathbf{N}$'nin rolünü oynar. Eğrilik ve burulma diferansiyel geometrinin başlangıcıdır; orada bir yüzeyin eğriliği, üzerindeki eğrilerin eğrilikleriyle ölçülür.

## Başka kitaplar

[@docarmo1976, Bölüm 1] düzlem ve uzay eğrilerini, Frenet çatısını, @rem:cur-fundamental-theorem açıklamasındaki temel teoremi ve dört tepe noktası teoremini ele alır. [@rudin1976, Bölüm 6] doğrultulabilir eğrileri içten çizilen çokgenlerle tanımlar ve @thm:arc-length-integral teoremini ispatlar. Mathlib, değerlerini bir çarpımda ya da normlu bir uzayda alan bir eğrinin türevini `HasDerivAt` ile verir ve bir eğrinin uzunluğunu varyasyonuyla, `eVariationOn` ile ölçer [@mathlib2026].

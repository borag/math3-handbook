---
title: "Notlar"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/notes.md
source_hash: "8d4b3a55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Leopold Kronecker 1882'de bir denklem sisteminin çözümlerini, yok etme yöntemiyle, serbest parametrelerinin sayısına göre sıraladı [@kronecker1882]. Aynı çalışmada, çağdaş dille $\mathbb{P}^n$ içindeki her cebirsel küme için $n + 1$ hiperyüzeyin yettiğini söyleyen bir teorem ispatladı [@hartshornepolini2021]. Asal ideal zincirleriyle yapılan tanım Wolfgang Krull'a aittir. Esas ideal teoremini 1928'de ispatladı [@krull1928b]. Geometride bu, @thm:vdim-hypersurface teoremidir.

Claude Chevalley inşa edilebilir kümeleri tanımladı ve 1955'te Henri Cartan'ın seminerinde, inşa edilebilir bir kümenin görüntüsünün inşa edilebilir olduğunu ispatladı [@chevalley1955]. Bu, @prop:vdim-image önermesidir. Serge Lang ve André Weil 1954'te bir varyetenin sonlu bir cisim üzerindeki nokta sayısını kestirdi [@langweil1954]. David Eisenbud ve Graham Evans 1973'te $n$ boyutlu uzaydaki her cebirsel küme için $n$ hiperyüzeyin yettiğini ispatladı [@eisenbudevans1973]. @exr:vdim-n-hypersurfaces $\mathbb{P}^n$ için ispatı verir.

## Buradan nereye

Bölüm 5 bir varyetenin boyutunu teğet uzaylarının boyutuyla karşılaştırır ve @thm:vdim-hypersurface-model teoremini kullanır. Bölüm 7 bir projektif varyetenin derecesini tanımlar ve bir hiperyüzeyle alınan bir kesitin bileşenlerinin derecelerini hesaplar. Bölüm 10, @thm:vdim-fibres ve @thm:vdim-irreducible teoremlerini doğrusal alt uzaylar için kullanır ve her kübik yüzeyin bir doğru içerdiğini gösterir. Bölüm 11 böyle bir doğrudan başlar ve pürüzsüz bir kübik yüzeyin $27$ doğrusunun hepsini bulur. A7'de bu bölümün arkasındaki cebir vardır: zincirler için @thm:nlst-dimension, birkaç denklem için @thm:kpit-height.

Şemalar için sonlu morfizmanın tanımı aynıdır; bir afin varyetenin yerinde bir halkanın spektrumu vardır. Orada lifleri sonlu olan has bir morfizma sonludur ve @prop:vdim-finite-fibres özel bir durumdur.

Mathlib'de [@mathlib2026] `topologicalKrullDim`, bir topolojik uzayın, indirgenemez kapalı alt kümelerin zincirleriyle tanımlanan boyutudur. Bir Noether halkası üzerindeki bir polinom halkasının boyutu `MvPolynomial.ringKrullDim_of_isNoetherianRing`, esas ideal teoremi ise `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`'dır.

## Başka kitaplar

Shafarevich sonlu morfizmaları ve boyutu Bölüm I, Kısım 5 ve 6'da ele alır [@shafarevich2013]. Harris'in Ders 11 ve 12'sinde birçok örnek vardır; determinant varyeteleri ve üzerinde bulunma varyeteleri bunların arasındadır [@harris1992]. Mumford liflerin boyutu teoremini Bölüm I, Kısım 8'de ispatlar [@mumford1999]. Reid boyutu teğet uzaylarla tanımlar ve Kısım 6'da bunun fonksiyon cisminin aşkınlık derecesi olduğunu ispatlar [@reid1988].

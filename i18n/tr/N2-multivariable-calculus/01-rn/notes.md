---
title: Notlar
source: content/N2-multivariable-calculus/01-rn/notes.md
source_hash: "8dd2e774"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Üç koordinatlı noktalar Descartes ve Fermat'ya kadar uzanır ama daha çok boyutlu uzaylar geç geldi. Hermann Grassmann 1844'te toplamlardan ve katlardan yola çıkarak her boyuttaki nicelikler için bir teori kurdu [@grassmann1844]. O zaman az sayıda okur onu anladı. On dokuzuncu yüzyılın ikinci yarısında çok parçacıklı mekanik ve kuadratik form teorisi, $n$ sayıdan oluşan listeleri yaygın bir nesne yaptı ve $\sqrt{x_1^2 + \dots + x_n^2}$ uzunluğu da onlarla birlikte geldi.

@prop:rn-cauchy-schwarz-sums içindeki eşitsizliğin üç adı vardır. Augustin-Louis Cauchy onu toplamlar için 1821 tarihli dersinde ispatladı [@cauchy1821]. Viktor Bunyakovsky integraller için olan sürümü 1859'da ispatladı ve Hermann Amandus Schwarz onu 1888'de iki katlı integraller için yeniden buldu. Tarihçe ve birçok ispat [@steele2004, Bölüm 1] içinde bulunur.

Öklid normundan başka normlar, sayılar geometrisinden geldi. Hermann Minkowski 1896'da merkezi olan her dışbükey cismin vektörlerin bir büyüklüğünü, kendi birim yuvarıyla birlikte, tanımladığını ve üçgen eşitsizliğinin bu yuvarın dışbükeyliği olduğunu gördü [@minkowski1896]. Maurice Fréchet 1906'da soyut bir küme üzerinde bir uzaklığı özellikleriyle, yani @prop:rn-distance-rules içindeki kurallarla tanımladı [@frechet1906]. Bu, metrik uzaylar teorisini başlattı. Stefan Banach ve Norbert Wiener 1920 dolaylarında normlu uzayın aksiyomlarını verdi ve bir doğrusal dönüşümün operatör normu, sonraki on yılda standart bir araç oldu.

## Buradan nereye

Bölüm 2, normla açık yuvarları ve onlarla açık ve kapalı kümeleri, limitleri ve sürekliliği tanımlar. @thm:norms-equivalent her normun aynı açık kümeleri, aynı limitleri ve aynı sürekli fonksiyonları verdiğini gösterir. Bölüm 4, bir $f$ dönüşümünün türevini, $\lVert f(\mathbf{a} + \mathbf{h}) - f(\mathbf{a}) - Df(\mathbf{a})\mathbf{h} \rVert$ ifadesi $\lVert \mathbf{h} \rVert$ yanında küçük olan bir $Df(\mathbf{a})$ doğrusal dönüşümü olarak tanımlar. Operatör normu $Df(\mathbf{a})$'nın en çok ne kadar uzatabileceğini ölçer ve Bölüm 8'deki ortalama değer eşitsizliğini ve ters fonksiyon teoreminin ispatını verir. Hiperdüzlemler, grafiklerin ve düzey kümelerinin teğet düzlemleri olarak geri döner. Analiz üzerine sonraki ciltlerde, @rem:rn-infinite-dimension içindeki fonksiyon uzaylarının normları başlı başına konudur.

## Başka kitaplar

[@spivak1965, Bölüm 1], $\mathbb{R}^n$'yi, normunu ve Cauchy-Schwarz eşitsizliğini birkaç sayfada, güzel alıştırmalarla ele alır. [@rudin1976, Bölüm 1 ve 9], Öklid uzaylarını Bölüm 1'in sonunda, doğrusal dönüşümün normunu Bölüm 9'un başında tanımlar. [@lebl2023, Bölüm 8] ücretsizdir ve bu bölümle aynı konuları, operatör normu ve normların denkliğiyle birlikte kapsar. Mathlib, Öklid uzayına `EuclideanSpace ℝ (Fin n)` der ve bu bölümün sonuçlarını her normlu uzay için ifade eder [@mathlib2026].

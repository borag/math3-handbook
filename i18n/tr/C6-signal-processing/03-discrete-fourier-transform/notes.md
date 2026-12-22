---
title: "Notlar"
source: content/C6-signal-processing/03-discrete-fourier-transform/notes.md
source_hash: "a6095e0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Cooley ve Tukey 1965'te, uzunluğu çarpanların çarpımı olan dönüşümü yayımladı [@cooley1965]. Düşünce daha eskiydi. Heideman, Johnson ve Burrus'un gösterdiği gibi, Gauss'un 1805 dolaylarından, yaşarken yayımlanmamış bir notunda böyle bir yöntem vardır [@heideman1984]. Stockham 1966'da hızlı dönüşümü uzun evrişimler için kullandı [@stockham1966]. Rader 1968'de asal uzunlukları [@rader1968], Bluestein 1970'te bütün uzunlukları [@bluestein1970] ele aldı. Duhamel ve Hollmann 1984'te bölünmüş tabanı betimledi [@duhamelhollmann1984]. Harris'in 1978 tarihli bir makalesi birçok pencereyi ortak ölçülerle karşılaştırır ve güçlü bir tonun yanındaki zayıf ton testini kullanır [@harris1978].

Schuster periodogramı 1898'de, havada var olduğu sanılan 26 günlük bir periyodu test etmek için tanıttı [@schuster1898]. Rastlantının ne kadar büyük bir ordinat üretebileceğini daha o zaman sordu. Fisher 1929'da, en büyük ordinatın bütün ordinatların toplamına oranının kesin dağılımını buldu [@fisher1929]. Welch 1967'de örtüşen parçaların ortalamasını aldı [@welch1967].

Strang 1986'da dolaşımlı ön koşullandırıcıları önerdi [@strang1986]. Chan ve Strang 1989'da özdeğerlerin 1'de kümelendiğini ispatladı [@chanstrang1989].

## Buradan nereye

Bölüm 4 filtreler tasarlar ve @alg:fftp-overlap-add onları uzun sinyaller üzerinde çalıştırır. Bölüm 4 beyaz olmayan gürültüyü de ele alır. Bölüm 10 seyrek bir sinyalin yalnızca birkaç sayısını ölçer; bunların bazıları dönüşümünün elemanlarıdır.

Düzensiz örnek zamanlarıyla hızlı dönüşüm (@sec:smpl-irregular) için Plonka, Potts, Steidl ve Tasche'nin kitabına bakın [@plonka2023].

## Başka kitaplar

[@oppenheimschafer2010, Bölüm 8-10] dönüşümü, algoritmalarını ve sinyallerin pencerelerle analizini, mühendislikten birçok örnekle ele alır. [@golubvanloan2013, Bölüm 4] içinde Toeplitz sistemleri için doğrudan yöntemler ve dolaşımlı matrisler üzerine daha çok şey vardır. @thm:fftp-rounding teoreminin ispatı [@higham2002, Bölüm 24] içindeki planı izler; orada yuvarlama hatalarıyla dolaşımlı sistemleri de bulursunuz.

Mathlib'de $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşüm `ZMod.dft` olarak, toplamı `ZMod.dft_apply` içinde ve iki kez alınan dönüşüm `ZMod.dft_dft` içinde bulunur [@mathlib2026]. Dolaşımlı matrisler `Matrix.circulant`'tır ve `Matrix.circulant_mul` çarpımlarının dolaşımlı olduğunu söyler. Bir Öklid uzayı üzerindeki standart normal dağılım `ProbabilityTheory.stdGaussian`'dır. Mathlib'de ne bir hızlı dönüşüm, ne @thm:fftp-bluestein gibi bir ifade, ne de bir periodogram bulduk. Bu bölüm için bir Lean modülü `Math3/C6/Ch03DiscreteFourier.lean` olurdu.

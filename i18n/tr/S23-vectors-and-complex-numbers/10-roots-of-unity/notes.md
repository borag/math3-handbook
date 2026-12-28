---
title: Notlar
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/notes.md
source_hash: "aefae405"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, 1770 tarihli cebir kitabında $x^3 = 1$ denklemini çözdü [@euler1984]. $x^3 - 1$ ifadesini $x - 1$ ifadesine böldü ve $x^2 + x + 1 = 0$ ikinci dereceden denklemini çözdü. Onun gösteriminde iki yeni kök $\frac{-1 + \sqrt{-3}}{2}$ ve $\frac{-1 - \sqrt{-3}}{2}$ sayılarıdır. Bu kitapta onları, @pit:uni-root-sign nedeniyle $-\frac{1}{2} \pm \frac{\sqrt{3}}{2}\,i$ biçiminde yazıyoruz. Euler sonra her sayının üç küpkökü olduğunu belirtti.

Birim köklerle düzgün çokgenler arasındaki bağ, Yunanlılardan beri düzgün bir çokgenin ilk yeni çizimini verdi. Gauss, 1798'de Göttingen'den ayrılmadan önce, 17 kenarlı düzgün çokgenin cetvel ve pergelle çizilebileceğini buldu. Yöntemi 1801 tarihli Disquisitiones Arithmeticae adlı kitabının VII. kısmına koydu [@oconnor1996b]. Gauss ayrıca, çizimin hangi kenar sayıları için mümkün olduğunu da belirtti ve bu listede 7 ya da 9 yoktur [@stillwell2010].

## Buradan nereye

Bölüm 11, $z^n - 1$ ifadesinin çarpanlarından başlar. Karmaşık katsayılı her polinom $z - c$ biçimindeki çarpanlara ayrılır ve $n$. dereceden birim kökler bunun bir örneğidir: $z^n - 1$ polinomunun kökleridir. @sec:sums-and-products kısmındaki toplamlar, bir polinomun köklerini katsayılarına bağlayan Vieta formüllerinin ilk örneğidir.

@prop:uni-power-sums toplam kuralı, N8 Fourier Analizi'ndeki ayrık Fourier dönüşümünün temelidir. Bu dönüşüm $n$ sayıdan oluşan bir listeyi $1, \omega^k, \omega^{2k}, \dots$ listelerinin bir bileşimi olarak yazar ve bilgisayarlar sesi ve resimleri bu yöntemle işler. Kökleri ilkel $n$. dereceden birim kökler olan polinomun katsayıları tam sayıdır. Cebir ciltleri onu inceler ve Gauss'un düzgün çokgenler hakkındaki ifadesini ispatlar.

Bu kitabın Lean kütüphanesinde $n$. dereceden birim kökler, karmaşık sayıların tersinir elemanlarından oluşan `rootsOfUnity n` grubunu oluşturur ve ilkel olan her kök `IsPrimitiveRoot` özelliğini sağlar. @eq:uni-omega eşitliğindeki $\omega$ sayısı, `Complex.isPrimitiveRoot_exp` ile ilkel bir köktür.

## Başka kitaplar

Andreescu ve Andrica [@andreescu2005], yarışmalardan çok sayıda problemle birlikte birim köklere tam bir bölüm ayırır. Needham [@needham2023], birim kökleri ve çokgenleri düzlemin dönüşleri olarak çizer. Rusczyk [@rusczyk2009], geometri ve sayma problemlerini çözmek için birim kökleri kullanır. Stillwell [@stillwell2010], düzgün çokgen çizimlerinin tarihini anlatır.

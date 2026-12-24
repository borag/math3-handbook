---
title: Kenarlar ve köşeler
source: content/S1-numbers-to-100/10-shapes/01-sides-and-corners.md
source_hash: "a2b79945"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üçgen, kare ve daire gibi, kâğıda çizebildiğimiz şekillere **geometrik şekil** denir. Birçok geometrik şeklin çevresinde düz çizgiler vardır. Bu düz çizgilerin her biri şeklin bir **kenar**ıdır. İki kenarın kesiştiği noktaya **köşe** denir. @fig:sides-corners içindeki (a) resmine bakın. Bir kenar kalın çizgiyle gösterilmiş, bir köşenin de etiketi var.

::: figure fig:sides-corners {fig=s1-sides-corners width=0.99}
(a) Bir kenarı ve bir köşesi gösterilen üçgen. (b) Bir dikdörtgen. (c) Bir daire.
:::

3 kenarı ve 3 köşesi olan geometrik şekle **üçgen** denir. @fig:sides-corners (a) içindeki şekil bir üçgendir. (b) şeklinin 4 kenarı ve 4 köşesi vardır. (c) şekli yuvarlaktır. Hiç kenarı ve hiç köşesi yoktur. (c) gibi yuvarlak bir geometrik şekle **daire** denir. Dairenin çevresindeki çizgiye çember denir. Çemberin üzerindeki her nokta, merkezden aynı uzaklıktadır.

Kenarları, hiçbirini iki kez saymadan nasıl sayarsınız? Parmağınızı bir köşenin üzerine koyun. Şeklin çevresinde kenarlar boyunca ilerleyin ve her kenarı geçerken sayın. Başladığınız köşeye geri döndüğünüzde durun. Köşeler için de aynısını yapın.

::: proposition prop:sides-corners (Kenarlar ve köşeler)
Düz kenarlı bir geometrik şeklin köşe sayısı kenar sayısı kadardır.
:::

::: proof (Neden işe yarar)
Şeklin çevresinde dolaşın. Her kenardan sonra bir köşeye gelirsiniz. Son kenardan sonra ilk köşeye geri dönersiniz. Yani her kenarın ucunda bir köşe vardır ve her kenar için bir köşe vardır.
:::

Bir üçgen uzun ya da geniş, büyük ya da küçük olabilir ve herhangi bir biçimde durabilir. @fig:triangles-circles içindeki (a) resmine bakın. Dört şekil birbirinden farklı görünür ama her birinin 3 düz kenarı ve 3 köşesi vardır. Bu yüzden her biri bir üçgendir. (b) içindeki dairelerin boyutları farklıdır ama her biri yuvarlaktır, kenarı da köşesi de yoktur.

::: figure fig:triangles-circles {fig=s1-triangles-circles width=1.00}
(a) Dört üçgen. (b) Üç daire.
:::

::: pitfall pit:turned-triangle (Döndürülmüş üçgen yine üçgendir)
Ucu aşağıda olan bir üçgen yine bir üçgendir. Sayfayı döndürün, şekil değişmez. Bir şeklin üçgen olup olmadığını anlamak için kenarlarını ve köşelerini sayın. Şeklin duruş biçimine bakmayın.
:::

@fig:triangle-or-not içindeki resme bakın. Hangi şekiller üçgendir? (b) şekli kapalı değildir: bir boşluğu vardır. (c) şeklinin bir kenarı yuvarlaktır. (e) şeklinin 4 kenarı vardır. (a), (d) ve (f) şekilleri üçgendir: her biri kapalıdır ve 3 düz kenarı vardır.

::: figure fig:triangle-or-not {fig=s1-triangle-or-not width=0.98}
\(a) ile (f) arasında altı şekil. Hangileri üçgendir?
:::

::: check chk:sides-corners
1. Bir üçgenin kaç kenarı vardır? Kaç köşesi vardır?
2. Bir dairenin kaç köşesi vardır?
3. Bir geometrik şeklin 5 düz kenarı var. Kaç köşesi vardır?
:::

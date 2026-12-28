---
title: "Yarışlar ve alanlar"
source: content/S20-sequences-and-series/11-infinite-geometric-series/03-igs-pictures.md
source_hash: "65df388b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz bir geometrik seri bir yarışı ya da bir alanı anlatabilir. Bu kısımda önce resimler gelir, seri onları açıklar.

## Aşil ve kaplumbağa

Bölüm 10, Zenon'un Aşil ile kaplumbağa hikâyesini @sec:inf-zeno kısmında anlattı [@huggett2024]. @ex:inf-achilles örneğinde yakalamalar $1 + 0.1 + 0.01 + \dots$ saniye sürdü. @thm:igs-sum bu süreyi hemen verir: $\frac{1}{1 - 0.1} = \frac{10}{9}$ s. Aynı adımlar bu türden her yarış için işe yarar.

::: example ex:igs-race (Aşil'in her yarışı)
Aşil her saniye $v$ m koşar, kaplumbağa her saniye $w$ m yol alır ve $0 < w < v$ olur. Kaplumbağa $d$ m önde başlar. İlk yakalama $\frac{d}{v}$ s sürer. Bu sürede kaplumbağa $\frac{dw}{v}$ m ilerler, bu yüzden ikinci yakalama $\frac{d}{v} \cdot \frac{w}{v}$ s sürer. Her yakalama, kendinden öncekinin süresinin $\frac{w}{v}$ katı kadar sürer. Böylece süreler $a = \frac{d}{v}$ ve $r = \frac{w}{v} < 1$ olan bir geometrik seri oluşturur ve toplam süre şudur:
$$ \frac{d/v}{1 - w/v} = \frac{d}{v - w} \text{ s}. $$
Bu, aradaki başlangıç uzaklığının hızların farkına bölümüdür. Cebir de aynı cevabı verir: $t = \frac{d}{v - w}$ olduğunda $vt = d + wt$ olur. $v = 10$, $w = 1$ ve $d = 10$ için süre, @ex:inf-achilles örneğindeki gibi $\frac{10}{9}$ s olur.
:::

Bitmeyen yakalamalar listesi sonlu bir zaman alır, çünkü süreler oranı 1'den küçük bir geometrik seri oluşturur.

## Toplanan alanlar

::: example ex:igs-triangle (Bir üçgenin üçte biri)
Kenarlarının orta noktalarını birleştirerek bir üçgeni dört eş üçgene bölün. Sol alttakini koyu, ortadakini açık renkli, sağ alttakini beyaz yapın. Üstteki üçgeni aynı biçimde yeniden bölün ve bunu sonsuza kadar sürdürün (@fig:igs-triangle). Koyu parçalar $\frac14 + \frac{1}{16} + \frac{1}{64} + \dots = \frac{1/4}{3/4} = \frac13$ olarak toplanır. Resim bunu formülsüz gösterir. Her adımda koyu, açık renkli ve beyaz üçgenler eştir. Üstteki üçgenler bir noktaya kadar küçülür, bu yüzden koyu, açık renkli ve beyaz parçaların alanları eşittir ve her biri bütünün üçte biridir.
:::

::: figure fig:igs-triangle {fig=s20-igs-triangle width=0.55}
Her adımda dört parçaya bölünen bir üçgen. Her düzeyde bir küçük üçgen koyu, biri açık renkli, biri beyazdır ve üstteki yeniden bölünür. Koyu parçalar bütünün $\frac14 + \frac1{16} + \frac1{64} + \dots$ kadarıdır.
:::

## Bir parabolün alanı

Arşimet, bir parabol ile bir kiriş arasındaki alanı buldu. Parabolün Kareleştirilmesi adlı eserinde alanı üçgenlerle doldurur (@fig:igs-parabola). Biz de aynısını $y = x^2$ parabolü için yapalım.

::: figure fig:igs-parabola {fig=s20-igs-parabola width=0.9}
$y = x^2$ parabolü ve $x = -1$ ile $x = 1$ arasındaki kiriş. (a) İlk üçgenin üçüncü köşesi, kirişin orta noktasının tam altında, parabolün $x = 0$ noktasındadır. (b) İki yeni üçgen, kalan iki parçayı doldurur. Her birinin üçüncü köşesi, kendi kirişinin orta noktasının tam altındadır. Alanları $1$ ve $\frac18 + \frac18 = \frac14$ olur.
:::

::: theorem thm:igs-parabola (Parabol dilimi)
$p < q$ olsun ve $T$, köşeleri $y = x^2$ üzerinde $x = p$, $x = \frac{p + q}{2}$ ve $x = q$ noktalarında bulunan üçgen olsun. O zaman $T$ üçgeninin alanı $\frac{(q - p)^3}{8}$ olur. $(p, p^2)$ noktasından $(q, q^2)$ noktasına giden kiriş ile parabol arasındaki bölgenin alanı da $T$ alanının $\frac43$ katıdır, yani $\frac{(q - p)^3}{6}$ olur.
:::

::: proof
$w = q - p$ ve $c = \frac{p + q}{2}$ olsun. Kiriş $y = (p + q)x - pq$ doğrusudur ve kirişin yüksekliği ile parabolün yüksekliği arasındaki fark $(x - p)(q - x)$ olur. $x = c$ noktasında bu fark $\frac{w^2}{4}$ olur. Bu düşey doğru parçası $T$'yi genişlikleri toplamı $w$ olan iki üçgene böler, bu yüzden $T$'nin alanı $\frac12 \cdot \frac{w^2}{4} \cdot w = \frac{w^3}{8}$ olur.

Bölge, kiriş ile $y = 2cx - c^2$ doğrusu arasında kalır. Bu doğru kirişe paraleldir ve parabole $x = c$ noktasında değer, çünkü $x^2 - (2cx - c^2) = (x - c)^2 \ge 0$ olur. Demek ki bölge, düşey kenarları $p$ ve $q$ noktalarında olan bir paralelkenarın içinde kalır ve bu paralelkenarın alanı $w \cdot \frac{w^2}{4} = \frac{w^3}{4}$ olur. Bu, $T$'nin alanının iki katıdır.

Şimdi bölgeyi adım adım dolduralım. 1. adım $T$'yi koyar. 2. adım, kalan iki parçanın her birine, genişliği $\frac{w}{2}$ olan aynı türden bir üçgen koyar. Bu yüzden her birinin alanı $T$'nin alanının $\frac18$'i, ikisinin alanı birlikte $\frac14$'üdür. Sonraki her adım aynı işi yapar. $n$ adım sonra üçgenlerin alanı şudur:
$$ P_n = T\left(1 + \frac14 + \dots + \frac{1}{4^{n-1}}\right) = \frac43\,T\left(1 - \frac{1}{4^n}\right), $$
burada $T$ aynı zamanda $T$ üçgeninin alanını da gösterir. Geriye her biri $\frac{w}{2^n}$ genişliğinde $2^n$ parça kalır ve paralelkenar sayesinde her birinin alanı en çok $\frac{1}{4}\left(\frac{w}{2^n}\right)^3$ olur. Böylece bölgenin $U$ alanı için $P_n \le U \le P_n + \frac{2T}{4^n}$ olur. İki sınır da $\frac43 T$'den en çok $\frac{4T}{3 \cdot 4^n}$ kadar farklıdır, $U$ da öyle. Bu her $n$ için doğrudur ve bu sayılar her pozitif sayıdan küçük hâle gelir. Demek ki $U = \frac43 T = \frac{w^3}{6}$ olur.
:::

@fig:igs-parabola içindeki resimde kiriş $x = -1$ ile $x = 1$ arasındadır, bu yüzden $T$'nin alanı 1 ve bölgenin alanı $\frac43$ olur. Arşimet sonsuz bir seri toplamadı. 23. önermesi sonlu bir özdeşliktir: $A, B, C, \dots, Z$ alanlarının her biri bir sonrakinin dört katıysa $A + B + C + \dots + Z + \frac13 Z = \frac43 A$ olur. Ardından 24. önermesi, olmayana ergi yoluyla iki ispatla, alanın $\frac43 A$'dan ne büyük ne de küçük olabileceğini gösterir [@heath1897, s. 249-252]. $\frac13 Z$ terimi, $r = \frac14$ için @sec:igs-formula içindeki $\frac{ar^n}{1 - r}$ farkıdır.

## Uzunluğu sonsuz bir eğri

::: example ex:igs-koch (Koch kar tanesi)
Kenarı $s$ ve alanı $A_0$ olan bir eşkenar üçgenle başlayın. Her adımda her kenarı üç eşit parçaya bölün ve orta parçanın üzerine dışa doğru bir eşkenar üçgen kurun (@fig:igs-koch). Her kenar, her biri üçte bir uzunluğunda dört kenara dönüşür. $n$ adım sonra uzunluğu $\frac{s}{3^n}$ olan $3 \cdot 4^n$ kenar vardır, bu yüzden çevre uzunluğu $3s\left(\frac43\right)^n$ olur. @thm:gsq-size gereğince bu uzunluk sınırsız büyür.

$n$. adım, her birinin kenarı $\frac{s}{3^n}$ ve dolayısıyla alanı $\frac{A_0}{9^n}$ olan $3 \cdot 4^{n-1}$ küçük üçgen ekler. $n$. adımın eklediği alan $\frac{3 \cdot 4^{n-1}}{9^n} A_0 = \frac{A_0}{3}\left(\frac49\right)^{n-1}$ olur. Bütün adımlar birlikte şunu ekler:
$$ \frac{A_0}{3}\left(1 + \frac49 + \frac{16}{81} + \dots\right) = \frac{A_0}{3} \cdot \frac{9}{5} = \frac35 A_0. $$
Böylece kar tanesinin alanı $\frac85 A_0$ olur ama kenarının sonlu bir uzunluğu yoktur.
:::

::: figure fig:igs-koch {fig=s20-igs-koch width=1}
Kar tanesinin ilk dört biçimi: üçgen ve bir, iki, üç adım sonraki biçimler. Çevre uzunlukları $3s$, $4s$, $\frac{16}{3}s$ ve $\frac{64}{9}s$, alanlar ise $A_0$, $\frac43 A_0$, $\frac{40}{27}A_0$ ve $\frac{376}{243}A_0$ olur.
:::

::: check chk:igs-pictures
1. @ex:igs-race örneğinde $v = 10$, $w = 1$ ve $d = 120$ olsun. İlk üç yakalama uzaklığını yazın. Aşil kaplumbağayı nerede ve ne zaman yakalar?
2. @thm:igs-parabola teoremini kullanarak $y = x^2$ parabolü ile $x = 1$'den $x = 4$'e giden kiriş arasındaki alanı bulun.
3. Kar tanesinin iki adım sonraki $\frac{40}{27}A_0$ alanını kontrol edin.
:::

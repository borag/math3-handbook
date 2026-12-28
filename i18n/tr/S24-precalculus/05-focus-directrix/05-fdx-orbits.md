---
title: "Yörüngeler, yankılar ve teleskoplar"
source: content/S24-precalculus/05-focus-directrix/05-fdx-orbits.md
source_hash: "e9dcf17e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yansıma özellikleri ve dış merkezlik, yalnızca kâğıt üzerindeki eğrilerle ilgili bilgiler değildir. Gezegenler elipsler üzerinde hareket eder, kuyruklu yıldızlar elipsler, paraboller ve hiperboller üzerinde hareket eder, mühendisler de odakların çevresinde odalar, aynalar ve tıbbi cihazlar kurar. Bu kısım bu kullanımlardan bazılarını bir araya getiriyor.

## Kepler'in birinci yasası

1609'da Johannes Kepler, Mars gözlemleri üzerindeki yıllarca süren çalışmasının sonucunu yayımladı [@oconnor1999ke]. Mars'ın yörüngesi, Yunanlılardan beri herkesin varsaydığı gibi bir çember değildir. Güneş'in bir odakta bulunduğu bir elipstir. Kepler aynısını her gezegen için söyledi ve bu onun birinci yasasıdır. Isaac Newton 1687'de bunun kendi çekim yasasından çıktığını gösterdi [@oconnor2000n]. Yalnızca Güneş'in çekimi altında hareket eden bir cisim, Güneş'in bir odakta bulunduğu bir konik üzerinde gider. İspat için analiz gerekir ama sonucu şimdiden kullanabiliriz.

Hangi koniğin ortaya çıkacağı cismin hızına bağlıdır. Bir gezegen ya da geri dönen bir kuyruklu yıldız elips üzerinde hareket eder. Güneş'ten sonsuza kadar kurtulacak kadar hızlı bir cisim hiperbol üzerinde hareket eder, parabol ise ikisi arasındaki sınır durumdur. Tabloda bazı dış merkezlikler var.

| cisim | Venüs | Dünya | Ay (Dünya çevresinde) | Mars | Merkür | Plüton | Halley kuyruklu yıldızı |
|---|---|---|---|---|---|---|---|
| $e$ | 0.007 | 0.017 | 0.055 | 0.093 | 0.206 | 0.249 | 0.967 |

Gezegenlerin yörüngeleri neredeyse yuvarlaktır. @sec:fdx-ellipse-hyperbola kısmındaki tabloya göre Merkür'ün yörüngesinde bile $\frac{b}{a} = \sqrt{1 - 0.206^2} \approx 0.979$ olur. Elipsi görünür kılan şey, merkezden $c = ae$ uzaklıkta duran Güneş'in konumudur.

## En yakın ve en uzak

::: proposition prop:fdx-perihelion (En yakın ve en uzak noktalar)
Bir cisim, yarı asal ekseni $a$ ve dış merkezliği $e$ olan bir elips üzerinde, Güneş bir odakta olacak biçimde hareket ediyor. Cismin Güneş'e uzaklığı asal eksenin bir ucunda en küçüktür ve orada $a(1 - e)$ değerine eşittir. Öbür ucunda en büyüktür ve orada $a(1 + e)$ değerine eşittir.
:::

::: proof
Elipsi standart konuma koyun ve Güneş $F_2 = (c, 0)$ noktasında olsun. @thm:con-ellipse-equation uyarınca elipsin bir $(x, y)$ noktasının $F_2$'ye uzaklığı $a - ex$'tir. Elips üzerinde $x$, $-a$ ile $a$ arasında değişir. Bu yüzden uzaklık, $(a, 0)$ tepe noktasında $a - ea$ değerinden, $(-a, 0)$ tepe noktasında $a + ea$ değerine kadar değişir.
:::

Bir gezegen için bu noktalar günberi ve günöteridir. Bu adlar Yunancada “Güneş'e yakın” ve “Güneş'ten uzak” anlamına gelen sözcüklerden gelir. İkisinin toplamı asal eksenin uzunluğu olan $2a$'dır.

::: example ex:fdx-earth (Dünya'nın yörüngesi)
Dünya için $a = 149.6$ milyon km ve $e = 0.0167$'dir. Günberide Güneş'e uzaklığı $149.6 \times 0.9833 \approx 147.1$ milyon km, günöteride $149.6 \times 1.0167 \approx 152.1$ milyon km'dir. Günberi, kuzey yarım kürenin kışında, ocak ayının başında gerçekleşir. Demek ki mevsimlerin nedeni uzaklık değişimi değildir, çünkü bu değişim yalnızca $\%3$ kadardır. Mevsimler, Dünya'nın ekseninin eğikliğinden gelir.
:::

::: example ex:fdx-halley (Halley kuyruklu yıldızı)
Halley kuyruklu yıldızı için $a = 17.8$ astronomik birim (au) ve $e = 0.967$'dir. Burada 1 au, Dünya'nın Güneş'e ortalama uzaklığıdır. En yakın uzaklığı $17.8 \times 0.033 \approx 0.59$ au'dur ve bu, Venüs'ün yörüngesinin içindedir. En uzak uzaklığı $17.8 \times 1.967 \approx 35$ au'dur ve bu, Neptün'ün yörüngesinin ötesindedir. Kepler'in üçüncü yasasına göre $a$ au cinsinden verildiğinde yıl cinsinden periyot $a^{3/2}$'dir ve $17.8^{3/2} \approx 75$ yıl eder. @fig:fdx-orbits yörüngeyi ölçekli çiziyor.
:::

::: figure fig:fdx-orbits {fig=s24-fdx-orbits width=0.55}
Halley kuyruklu yıldızının yörüngesi ölçekli çizilmiştir. Güneş $S$ bir odaktadır. Çemberler Dünya, Jüpiter, Satürn ve Neptün'ün neredeyse yuvarlak yörüngeleridir (yarıçaplar 1, 5.2, 9.5 ve 30.1 au). Kuyruklu yıldız Dünya'dan daha yakına gelir ve Neptün'ün ötesine gider.
:::

Edmond Halley, Newton'ın teorisini kullanarak 1531, 1607 ve 1682 kuyruklu yıldızlarının aynı elips üzerindeki tek bir cisim olduğunu gösterdi ve dönüşünü önceden bildirdi. Cisim, onun ölümünden sonra, 1758'de söylediği gibi geri geldi.

2017'de Hawaii'deki bir teleskop, bugün 'Oumuamua denen bir cisim buldu. Bu cisim Güneş'in yanından $e \approx 1.2$ olan bir hiperbol üzerinde geçti. Hiperbol üzerindeki bir cisim Güneş'in yanından bir kez geçer ve sonsuza kadar uzaklaşır. 'Oumuamua, Güneş sisteminin dışından geldiği bilinen ilk cisimdi.

## Fısıltı galerileri

Tabanı eliptik ve duvarları düzgün olan bir odanın garip bir özelliği vardır. Bir odakta söylenen fısıltı, metrelerce ötedeki öbür odakta duyulur, aradaki insanlar ise onu neredeyse hiç duymaz. @prop:fdx-ellipse-reflection bunun yarısını açıklar: $F_1$'den çıkıp duvara çarpan her ses ışını, @fig:fdx-gallery içindeki gibi $F_2$'ye yansır. Elipsin tanımı öbür yarısını açıklar. Böyle her yolun uzunluğu $PF_1 + PF_2 = 2a$'dır. Bu yüzden bütün yankılar aynı süreyi alır, birlikte varır ve toplanarak net bir ses oluşturur.

::: figure fig:fdx-gallery {fig=s24-fdx-gallery width=0.6}
Odakları $F_1$ ve $F_2$ olan eliptik bir oda. $F_1$'den çıkan ses duvara birçok noktada çarpar ve her yankı $F_2$'ye gider. Bütün yolların uzunluğu aynıdır: $2a$.
:::

::: example ex:fdx-gallery-room (Nerede durulmalı)
Eliptik bir odanın uzunluğu 30 m, genişliği 18 m'dir. O hâlde $a = 15$ ve $b = 9$ olur, dolayısıyla $c = \sqrt{225 - 81} = 12$'dir. Konuşan iki kişi uzun eksen üzerinde, merkezden 12 m uzakta, yani uç duvarlardan 3 m uzakta durmalıdır. Her yankı $2a = 30$ m yol alır. Saniyede 340 m hızla bu yaklaşık $0.09$ saniye sürer ve hepsi için aynıdır.
:::

Aynı fikir tıpta da kullanılır. Litotriptör, böbrek taşlarını ameliyatsız kırar. Eksen etrafında döndürülmüş yarım elips biçimindeki bir yansıtıcının bir odağında şok dalgası üretir. Hasta, taş öbür odakta kalacak biçimde yatar. Yansıyan bütün dalgalar orada buluşur, yoldaki doku ise dalganın yalnızca zayıf bir kısmını alır.

## Çanaklar ve teleskoplar

Bir televizyon uydusu yaklaşık 36 000 km uzaktadır. Bir çanağın genişliği boyunca uydudan gelen ışınlar paraleldir. Bu yüzden ekseni uyduya doğrultulmuş parabolik bir çanak, @thm:fdx-reflection gereğince onları odakta toplar. Bir radyo teleskop, çapı yüzlerce metreye varan bir çanakla aynı biçimde çalışır. Güneş ocağı, güneş ışığını odaktaki bir tencereye getirmek için parabolik bir ayna kullanır. El feneri ya da far bunu tersine kullanır: ampul odaktadır.

Büyük bir optik teleskop çoğu zaman iki ayna kullanır. Laurent Cassegrain'in 1672 tarihli tasarımında, bir yıldızdan gelen ışık büyük bir parabolik aynaya düşer ve odağı $F$'ye doğru gider. Oraya varmadan önce, bir odağı $F$'de olan, hiperbol biçimli küçük bir dışbükey aynaya çarpar. Bir hiperbolün bir odağına doğrultulmuş ışın, öbür odağa doğru yansır. Bu nokta, büyük aynanın ortasındaki bir deliğin arkasına yerleştirilir ve göz ya da kamera oradadır. İki ayna, uzun bir teleskopu kısa bir tüpün içine katlar.

::: check chk:fdx-orbits
1. Merkür için $a = 57.9$ milyon km ve $e = 0.206$'dır. Güneş'e en yakın ve en uzak uzaklıklarını bulun.
2. Bir fısıltı galerisi 26 m uzunluğunda ve 10 m genişliğindedir. İki kişi nerede durmalıdır?
3. Bir kuyruklu yıldız Güneş çevresinde bir parabol üzerinde hareket ediyor. Geri gelecek mi?
:::

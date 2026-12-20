---
title: Kutuların, prizmaların ve piramitlerin açınımları
source: content/S7-shapes-area-and-volume/11-nets-and-surface-area/03-nets-boxes-prisms-pyramids.md
source_hash: "2148f141"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düz yüzlü her cismin bir açınımı vardır. Bu kısımda kutuların, prizmaların ve piramitlerin açınımlarını çizeceksiniz ve ayrıtların birbirine uyduğunu kontrol etmeyi öğreneceksiniz.

## Bir kutunun açınımı

Bir kutunun dikdörtgen olan altı yüzü vardır. Bu yüzler üç çift oluşturur. Üst ve alt aynıdır, ön ve arka aynıdır, sol ve sağ aynıdır. @fig:nets-box-net, 6 cm uzunluğunda, 4 cm genişliğinde ve 2 cm yüksekliğinde bir kutuyu ve bu kutunun açınımlarından birini gösteriyor.

::: figure fig:nets-box-net {fig=s7-nets-box-net width=0.8}
(a) 6 cm uzunluğunda, 4 cm genişliğinde ve 2 cm yüksekliğinde bir kutu. (b) Kutunun bir açınımı. Her çiftin iki yüzü aynı tonda.
:::

Açınımı çizmek için alttan başlayın: 6 cm'ye 4 cm'lik bir dikdörtgen. Ön ve arka yüzleri onun uzun kenarlarına çizin. Bunlar 6 cm uzunluğunda ve 2 cm yüksekliğindedir. Sol ve sağ yüzleri onun kısa kenarlarına çizin. Bunlar 4 cm genişliğinde ve 2 cm yüksekliğindedir. En son üst yüzü, arka yüzün uzak tarafına çizin. Üst yüz alt yüzle aynıdır.

::: pitfall pit:nets-edges-fit (Ayrıtlar birbirine uymalıdır)
Bir açınımı katladığınızda iki kenar bir araya gelerek cismin bir ayrıtını oluşturur. Bu iki kenarın uzunluğu aynı olmalıdır. @fig:nets-box-net (b) içinde sol yüzün ön yüze komşu kenarı 2 cm'dir ve ön yüzün oradaki kenarı da 2 cm'dir. Sol yüzü 3 cm yüksekliğinde çizerseniz kenarı ön yüzün kenarına uymaz. Açınım katlanıp bir kutu olmaz.
:::

## Bir prizmanın açınımı

Bir prizmanın aynı çokgen olan iki ucu vardır ve ucun her kenarı için bir dikdörtgen vardır. Dikdörtgenleri bir sıra hâlinde yan yana dizin. Sonra sıranın her uzun kenarına bir uç yerleştirin. @fig:nets-prism-net, çadıra benzeyen bir üçgen prizmayı ve açınımını gösteriyor.

::: figure fig:nets-prism-net {fig=s7-nets-prism-net width=0.8}
(a) 8 cm uzunluğunda bir üçgen prizma. Uçları; kenarları 5 cm, 5 cm ve 6 cm, yüksekliği 4 cm olan üçgenlerdir. (b) Prizmanın bir açınımı: bir sırada üç dikdörtgen ve her yanında bir üçgen.
:::

Üç dikdörtgenin hepsi 8 cm uzunluğundadır, çünkü prizmanın uzunluğu budur. Genişlikleri üçgenin kenarlarıdır: 5 cm, 6 cm ve 5 cm. Bir sıradaki dikdörtgenler, $5 + 6 + 5 = 16$ cm genişliğinde tek bir uzun dikdörtgen oluşturur. Bu, üçgenin çevre uzunluğudur.

## Bir piramidin açınımı

Bir piramidin altta bir yüzü ve alt yüzün her kenarında bir üçgeni vardır. Alt yüzü çizin, sonra her kenarına bir üçgen çizin. Üçgenleri yukarı katladığınızda uçları tepede buluşur. @fig:nets-pyramid-net, bir kare piramidi ve açınımını gösteriyor.

::: figure fig:nets-pyramid-net {fig=s7-nets-pyramid-net width=0.85}
(a) Bir kare piramit. Taban kenarları 6 cm olan bir karedir ve her üçgenin, alt kenarının ortasından tepeye yüksekliği 5 cm'dir. (b) Piramidin bir açınımı: her kenarında bir üçgen bulunan, yıldız gibi bir kare. (c) Üçgenler çok kısa olduğu için katlanıp piramit olmayan bir şekil.
:::

Bir kare piramidin dört üçgeni aynıdır, bu yüzden açınımın da kare gibi dört [[line-of-symmetry|simetri doğrusu]] vardır. Üçgenlerin uçlarının buluşması için her üçgenin bir araya gelen iki kenarının uzunluğu aynı olmalıdır. @fig:nets-pyramid-net (c) içinde üçgenlerin yüksekliği 6 cm'lik bir alt kenar üzerinde 2 cm'dir. Üçgenleri yukarı katladığınızda uçları birbirine ulaşmaz, bu yüzden tepede bir boşluk kalır.

::: example ex:nets-tetra (Dört üçgenden bir piramit)
Kenarları 8 cm olan bir [[equilateral-triangle|eşkenar üçgen]] çizin. Her kenarın orta noktasını işaretleyin ve üç orta noktayı birleştirin. Kenarları 4 cm olan dört küçük eşkenar üçgen elde edersiniz. Üç köşedeki üçgenleri ortadaki üçgenin çevresinde yukarı katlayın. Uçları buluşur ve dört yüzü birbirinin aynısı olan bir üçgen piramit elde edersiniz.
:::

## Silindirler ve koniler

Bir silindirin eğri bir yüzeyi vardır ama onu yine de açabilirsiniz. Bir konserve kutusunun etiketini çıkarın. Etiket bir dikdörtgendir. Uzunluğu, kutunun tabanındaki [[circumference|çemberin uzunluğu]]dur; genişliği kutunun yüksekliğidir. Yani bir silindirin açınımı, her uzun kenarında bir daire bulunan bir dikdörtgendir. Bir koninin açınımı bir daire ile daha büyük bir dairenin bir [[sector|daire dilimi]]dir.

::: check chk:nets-boxes
1. Bir kutu 5 cm uzunluğunda, 3 cm genişliğinde ve 2 cm yüksekliğindedir. Altı yüzünün ölçülerini söyleyin.
2. Bir üçgen prizma 10 cm uzunluğundadır ve uçlarının kenarları 3 cm, 4 cm ve 5 cm'dir. Açınımında kaç dikdörtgen vardır ve ölçüleri nedir?
3. Bir piramidin açınımında alt yüz 5 kenarlıdır. Kaç üçgeni vardır?
4. Bir konserve kutusunun yarıçapı 4 cm ve yüksekliği 10 cm'dir. Etiketinin uzunluğu ne kadardır? 3.14 kullanın.
:::

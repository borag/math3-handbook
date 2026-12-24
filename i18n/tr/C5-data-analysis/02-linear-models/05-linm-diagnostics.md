---
title: "Gerçek veride tanılar"
source: content/C5-data-analysis/02-linear-models/05-linm-diagnostics.md
source_hash: "258e04e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P2 Bölüm 10, bir uyumu kontrol etmek için üç araç verdi: artık grafiği (@fig:ols-residual-plot), [[hat-value|şapka değerleri]] (@def:ols-hat-value) ve [[cooks-distance|Cook uzaklığı]] (@def:ols-cooks-distance). Burada bunları 392 otomobil üzerinde kullanırız.

## Artıklarda bir eğri

Yakıt ekonomisine beygir gücüne göre $\hat y = 39.936 - 0.1578\, \text{hp}$ doğrusunu uydurun. Model doğruysa artıklar, uyum değerlerine karşı, 0 çevresinde bir örüntü olmadan dağılır. @fig:linm-residuals böyle olmadığını gösterir.

::: figure fig:linm-residuals {fig=c5-linm-residuals width=0.85}
Yakıt ekonomisinin beygir gücüne göre doğrusunun artıkları, galon başına 3.6 milden 32.7 mile kadar değişen uyum değerlerine karşı. Noktaların çoğu iki uçta 0'ın üstünde, ortada 0'ın altındadır. Vurgulu eğri, ikinci dereceden uyum eksi doğrudur. Sol uçta 11.1'den 20.2 uyum değerinin yakınında $-2.35$'e düşer ve sağ uçta 5.4'e yükselir.
:::

Örüntü bir U'dur. Ortalama artık, beygir gücü 75'in altında olan 85 otomobil için $+2.82$, 75 ile 149 arasındaki 240 otomobil için $-1.33$, 150 ve üzerindeki 67 otomobil için $+1.17$'dir.

İki çare vardır. Bir taban açılımı eğrilik ekler: ikinci dereceden polinom $R^2 = 0.688$, @fig:linm-spline-fit içindeki spline 0.702 verir; doğru için bu değer 0.606'dır. Öngörücünün bir dönüşümü de yardımcı olur: $\hat y = 108.70 - 18.582 \log \text{hp}$ doğrusu için $R^2 = 0.668$'dir ve beygir gücünün her ikiye katlanışı galon başına 12.9 mile mal olur.

## Büyüyen bir yayılım

@fig:linm-residuals ikinci bir örüntü gösterir. Artıklar, uydurulan yakıt ekonomisinin yüksek olduğu sağ tarafta daha çok yayılır. Ağırlığa göre doğru için otomobilleri uyum değerine göre sıralayın ve 131, 130 ve 131 otomobillik üç gruba bölün. Artıkların örneklem standart sapmaları, en alt üçte birden en üst üçte bire doğru 2.67, 4.34 ve 5.35'tir.

Ortalamayla birlikte büyüyen bir yayılım, eşit varyans varsayımını bozar. Kestirici yansız kalır, ama P2'den gelen standart hataları yanlıştır. Varyanslar biliniyorsa [[weighted-least-squares|ağırlıklı en küçük kareler]] bir çaredir (@def:nlm-gls). Yanıtın ölçeğini değiştirmek bir başkasıdır.

## Yanıtın dönüşümleri

$y$ yakıt ekonomisi, galon başına bir uzaklıktır. 100 mil başına galon cinsinden $100/y$ yakıt tüketimi ise bunun çarpmaya göre tersinin 100 katıdır. Fizik, yakıt tüketiminin ağırlığa göre kabaca doğrusal olduğunu düşündürür, çünkü yuvarlanma direnci ve otomobili hızlandırmak için yapılan iş kütlesiyle birlikte büyür. $\log y$ logaritması iki ölçeğin arasındadır. Tablo, her yanıtın ağırlık, beygir gücü ya da ikisi üzerine uyumunu verir.

| yanıt | $R^2$, ağırlık | $R^2$, hp | $R^2$, ikisi |
| --- | --- | --- | --- |
| $y$ | 0.693 | 0.606 | 0.706 |
| $\log y$ | 0.767 | 0.689 | 0.788 |
| $100/y$ | 0.783 | 0.731 | 0.815 |

Bu $R^2$ değerleri farklı yanıtları ölçer. Galon başına mile geri dönüştürüldüğünde, $\log y$'nin ağırlık üzerine uyumu $R^2 = 0.711$, $100/y$'nin uyumu 0.697 verir; doğrudan uyum için bu değer 0.693'tür. Yayılım daha belirleyicidir. Otomobiller her uyumun uyum değerine göre aynı biçimde üç gruba ayrıldığında artıkların standart sapmaları şöyledir.

| yanıt | en alt üçte bir | orta üçte bir | en üst üçte bir | en büyük bölü en küçük |
| --- | --- | --- | --- | --- |
| $y$ | 2.67 | 4.34 | 5.35 | 2.0 |
| $\log y$ | 0.141 | 0.178 | 0.172 | 1.3 |
| $100/y$ | 0.591 | 0.777 | 0.916 | 1.5 |

Yakıt tüketimi örüntüyü tersine çevirir: artık en çok yayılanlar ağır otomobillerdir. En eşit yayılımı logaritma verir. Doğrusu, $x$ 1000 libre cinsinden olmak üzere, $\log y = 4.142 - 0.3505\, x$'tir; yani fazladan her 1000 libre yakıt ekonomisini yaklaşık $\%29.6$ düşürür. Yakıt tüketiminin doğrusu $100/y = -0.380 + 1.734\, x$'tir ve fiziğin düşündürdüğü gibi sabit terimi 0'a yakındır. Biz $y$'nin kendisini kullanmayı sürdürürüz, çünkü Huber uyumu ve kantil uyumları değişen bir yayılımı kendi yollarıyla ele alır.

## Şapka değerleri ve Cook uzaklığı

$y$'nin ağırlığa göre doğrusu için şapka değerlerinin toplamı $p = 2$'dir ve değerler 0.0026 ile 0.0191 arasındadır (@prop:ols-hat-value-bounds). En büyüğü, 5140 libreyle en ağır otomobil olan Pontiac Safari station wagon'unkidir. Yaygın bir kural, $h_{ii} > 2p/n = 0.0102$ olan otomobilleri işaretler; 23 otomobil bu sınırı aşar ve hepsi 4456 ile 5140 libre arasında, ağır uçtadır.

P2, Cook uzaklığını $e_i$ artığıyla $D_i = e_i^2 h_{ii} / (p s^2 (1 - h_{ii})^2)$ olarak yazdı (@eq:ols-cook-formula). En büyük beşi şunlardır.

| otomobil | $D_i$ | $h_{ii}$ | artık | ağırlık | mpg |
| --- | --- | --- | --- | --- | --- |
| Mazda GLC | 0.0383 | 0.0052 | 16.52 | 2110 | 46.6 |
| Honda Civic 1500 GL | 0.0299 | 0.0071 | 12.53 | 1850 | 44.6 |
| VW Rabbit C (dizel) | 0.0285 | 0.0054 | 14.03 | 2085 | 44.3 |
| VW Pickup | 0.0272 | 0.0051 | 14.07 | 2130 | 44.0 |
| VW Dasher (dizel) | 0.0244 | 0.0040 | 15.04 | 2335 | 43.4 |

Beşi de artığı büyük ve pozitif, şapka değeri küçük olan hafif otomobillerdir; ikisinin motoru dizeldir. Hiçbir $D_i$ 1'e yaklaşmaz. Bu otomobiller hata değildir, ama dosyada yakıtın türü için bir sütun yoktur. Bir model onları ne sessizce atmalı ne de uyumu yönlendirmelerine izin vermelidir; @sec:linm-robust bunu yapar.

::: check chk:linm-diagnostics
1. Bir artık grafiğindeki hangi örüntü modelin bir eğriyi kaçırdığını, hangi örüntü varyansın sabit olmadığını söyler?
2. Artığı büyük olan bir otomobilin Cook uzaklığı neden küçük olabilir?
3. $\log y$'nin $x$ üzerine uyumunda bir katsayı $-0.35$'tir. $x$ 1 arttığında $y$ yüzde kaç değişir?
:::

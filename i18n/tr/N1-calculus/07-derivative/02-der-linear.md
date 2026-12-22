---
title: En iyi doğrusal yaklaşım
source: content/N1-calculus/07-derivative/02-der-linear.md
source_hash: "86d5b1c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a$ noktasının yakınında, türevlenebilir bir fonksiyonun grafiği teğet doğrusuna yakındır. Ne kadar yakın olduğunu söylemek için $f$'nin $a + h$ noktasındaki değerini, teğet doğrunun değeri artı bir hata olarak yazalım:
$$ f(a + h) = f(a) + f'(a) h + E(h) . $$
$f(x) = x^2$ için hata $E(h) = (a + h)^2 - a^2 - 2ah = h^2$ olur. $h$ küçükken hata yalnızca küçük olmakla kalmaz, $h$'ye göre de küçüktür, çünkü $E(h)/h = h$ ifadesi 0'a yakınsar. Türevi belirleyen özellik budur.

::: proposition prop:linear-approximation (Doğrusal yaklaşım)
$f$, $a$ noktasını içeren bir açık aralıkta tanımlı olsun ve $L$ bir sayı olsun. O zaman $f$, ancak ve ancak $a + h$ aralıkta olacak biçimdeki $h$ değerleri için tanımlı ve şu koşulları sağlayan bir $\varepsilon$ fonksiyonu varsa $a$ noktasında türevlenebilir ve $f'(a) = L$ olur:
$$ f(a + h) = f(a) + L h + h \, \varepsilon(h) , \qquad \varepsilon(0) = 0 , \qquad \lim_{h \to 0} \varepsilon(h) = 0 . $$ {#eq:der-linear-approximation}
:::

::: proof
$f'(a) = L$ olsun. $h \ne 0$ için $\varepsilon(h) = \big(f(a + h) - f(a)\big)/h - L$ ve $\varepsilon(0) = 0$ alalım. O zaman @eq:der-linear-approximation eşitliği $h \ne 0$ için $\varepsilon$'nin tanımından doğar, $h = 0$ için de iki taraf $f(a)$'ya eşittir. @def:derivative gereğince $\varepsilon(h) \to L - L = 0$ olur. Tersine, $\varepsilon$ fonksiyonu @eq:der-linear-approximation içindeki gibi olsun. $h \ne 0$ için $h$'ye bölersek
$$ \frac{f(a + h) - f(a)}{h} = L + \varepsilon(h) , $$
buluruz ve bu ifade $L$'ye yakınsar. Demek ki $f'(a) = L$.
:::

::: lean prop:linear-approximation
:::

$\varepsilon(0) = 0$ ve $\varepsilon(h) \to 0$ koşulları birlikte, $\varepsilon$'nin 0'da sürekli olduğunu ve değerinin 0 olduğunu söyler. @sec:der-rules içindeki zincir kuralının ispatı $\varepsilon$'yi bu biçimde kullanır. $h\,\varepsilon(h)$ hata terimi $h$'ye göre küçüktür; Bölüm 9 bunu $o(h)$ diye yazar ve “$h$'nin küçük o'su” diye okur.

Bu önerme, teğet doğrunun neden $f$'nin $a$ noktasındaki **doğrusal yaklaşım**ı (linear approximation) olduğunu ve neden en iyisi olduğunu açıklar. $(a, f(a))$ noktasından geçen ve eğimi $M$ olan bir doğrunun hatası $f(a + h) - f(a) - Mh = (L - M)h + h\,\varepsilon(h)$ olur. Bu ifade $h$'ye bölününce $L - M$'ye yakınsar. Demek ki teğet doğru, hatası $h$'ye göre küçük olan ve $(a, f(a))$ noktasından geçen tek doğrudur. Diğer her doğrunun hatası, küçük $h$ için $|L - M|\,|h|$ büyüklüğündedir. @fig:der-linear-approximation karekök için hatayı gösteriyor.

::: figure fig:der-linear-approximation {fig=n1-linear-approximation width=0.8}
$\sqrt x$ fonksiyonunun grafiği ve $a = 4$ noktasındaki, eğimi $\tfrac14$ olan teğet doğrusu. $x = 4 + h$ noktasında teğet doğru $h/4$ kadar yükselir ve grafik, boyalı $|E(h)|$ hatası kadar onun altında kalır. Küçük $h$ için hata yaklaşık $h^2/64$'tür, yani $h$'den çok daha hızlı küçülür.
:::

::: example ex:der-estimates (Teğet doğrudan tahminler)
1. $\sqrt x$ fonksiyonunun $a = 4$ noktasında türevi, @ex:der-from-definition gereğince $1/(2\sqrt 4) = \tfrac14$'tür. Dolayısıyla $\sqrt{4 + h} \approx 2 + h/4$ olur. $h = 0.1$ için bu, $\sqrt{4.1} \approx 2.025$ verir; oysa $\sqrt{4.1} = 2.0248457\dots$ olup hata yaklaşık $0.00015$'tir. Hatayı sınırlamak için $(2 + h/4)^2 = 4 + h + h^2/16$ olduğuna dikkat edin. Böylece $h > 0$ için
$$ 0 < 2 + \frac h4 - \sqrt{4 + h} = \frac{h^2/16}{2 + h/4 + \sqrt{4 + h}} < \frac{h^2}{64} . $$
2. $(1 + h)^n$ için $h = 0$ noktasında, $x^n$ fonksiyonunun 1'deki türevi @prop:power-rule gereğince $n$'dir. Dolayısıyla $(1 + h)^n \approx 1 + nh$ olur. $1.001^{10}$ için bu $1.01$ verir; oysa $1.001^{10} = 1.0100451\dots$.
3. $1/x$ fonksiyonunun $a = 1$ noktasında türevi $-1$'dir, bu yüzden $1/(1 + h) \approx 1 - h$ olur. Hata $1/(1 + h) - (1 - h) = h^2/(1 + h)$ olup $h$'ye göre küçüktür.
:::

Yaklaşım $a$'nın yakınında iyidir, uzağında kötü olabilir. $\sqrt x$ fonksiyonunun 4'teki teğeti $\sqrt 9 \approx 2 + 5/4 = 3.25$ verir ve hata $0.25$'tir. Bölüm 9, $h^2$, $h^3$ ve daha yüksek kuvvetlerden terimler ekler ve $a$'dan belli bir uzaklıkta hata için sınırlar ispatlar.

@eq:der-linear-approximation biçimi, sonraki ciltlerin genişlettiği biçimdir. İki değişkenli bir fonksiyon için tek bir eğim yetmez; bir noktadaki türev bir doğrusal dönüşüm olur ve $Lh$, bu dönüşümün bir $h$ vektörüne uygulanması olur. @def:derivative içindeki fark bölümünün orada anlamı yoktur, çünkü bir vektöre bölemeyiz; ama “hata $h$'ye göre küçüktür” koşulunun hâlâ bir anlamı vardır.

Türevin ikinci bir biçimi hata terimini kullanmaz. $f$, $a$ noktasında türevlenebilirse $x \ne a$ için $\varphi(x) = \big(f(x) - f(a)\big)/(x - a)$ ve $\varphi(a) = f'(a)$ alalım. O zaman şu eşitlik sağlanır:
$$ f(x) - f(a) = \varphi(x)(x - a) \quad \text{şu değerlerin her biri için: } x , $$
ve $\varphi$, $a$'da süreklidir. Tersine, $a$'da sürekli böyle bir $\varphi$ varsa $f$, $a$'da türevlenebilirdir ve $f'(a) = \varphi(a)$ olur. Bu, Carathéodory biçimidir ve @exr:der-caratheodory zincir kuralını bununla ispatlar.

::: check chk:der-linear
1. $1/1.02$ değerini, $1/x$ fonksiyonunun 1'deki teğet doğrusuyla tahmin edin ve hatayı sınırlayın.
2. $f(x) = x^2$ için $a = 1$ noktasında, @eq:der-linear-approximation içindeki $\varepsilon(h)$'yi bulun.
3. $f(x) = |x|$ için 0 noktasında, @eq:der-linear-approximation içindeki gibi hiçbir $L$ sayısının ve hiçbir $\varepsilon$ fonksiyonunun var olmadığını gösterin.
:::

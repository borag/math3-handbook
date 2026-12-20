---
title: "Dik üçgeni çözmek"
source: content/S19-trigonometry/01-right-triangles/04-rtt-solve.md
source_hash: "3f1c91cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık merdiven sorusunu cevaplayabiliriz. Merdiven hipotenüstür ve 5 m uzunluğundadır. Duvardaki yükseklik ise $70^\circ$ açısının karşı kenarıdır. Demek ki yükseklik $5 \sin 70^\circ$ olur. Bu kısımda bir dik üçgenin bütün elemanlarını bu yolla buluyoruz. Ayrıca geriye doğru da gidiyoruz: kenarlardan açılara.

## Üçgeni çözmek ne demektir

Bir üçgenin altı elemanı vardır: üç kenar ve üç açı. Verilen elemanlardan altı elemanın hepsini bulmaya **üçgeni çözmek** denir. Dik üçgende bir açı $90^\circ$'dir. En az biri kenar olmak koşuluyla, iki eleman daha üçgeni belirler:

1. bir kenar ve bir dar açı ya da
2. iki kenar.

İki dar açı bir dik üçgeni belirlemez. $40^\circ$ ve $50^\circ$ açılı bütün dik üçgenler benzerdir ama herhangi bir büyüklükte olabilir.

## Bir kenar ve bir açı

Bir dar açı $A$ verildiğinde diğer dar açı $90^\circ - A$ olur. Kenarlar için Kısım 2'nin kurallarını kullanırız: karşı kenar $c \sin A$, komşu kenar $c \cos A$ olur. Karşı kenar da komşu kenarın $\tan A$ ile çarpımına eşittir.

::: example ex:rtt-ladder (Merdiven)
5 m uzunluğundaki bir merdiven, @fig:rtt-opening içindeki gibi yerle $70^\circ$ açı yapıyor. Hipotenüs $c = 5$'tir. Duvardaki yükseklik $70^\circ$ açısının karşı kenarıdır. Duvardan merdivenin ayağına olan uzaklık ise komşu kenardır:
$$ h = 5 \sin 70^\circ \approx 5 \cdot 0.9397 \approx 4.70 \text{ m}, \qquad d = 5 \cos 70^\circ \approx 1.71 \text{ m} . $$
Merdivenin üst ucundaki açı $90^\circ - 70^\circ = 20^\circ$'dir. Pisagor bağıntısıyla kontrol edin: $4.698^2 + 1.710^2 \approx 22.07 + 2.92 = 24.99 \approx 25 = 5^2$.
:::

Bildiğiniz kenarı ve istediğiniz kenarı içeren oranı seçin. Komşu kenarı biliyor ve karşı kenarı istiyorsanız tanjantı kullanın. Hipotenüsü biliyorsanız sinüsü ya da kosinüsü kullanın.

::: example ex:rtt-roof (Bir çatı)
Bir çatı $32^\circ$ açıyla yükseliyor ve yatay yarı genişliği 4.5 m. Çatının tepesi duvarların üstünden ne kadar yüksekte ve bir çatı kirişi ne kadar uzun?

Yarı genişlik $32^\circ$ açısının komşu kenarıdır. Yükseklik karşı kenardır, bu yüzden $h = 4.5 \tan 32^\circ \approx 4.5 \cdot 0.6249 \approx 2.81$ m olur. Kiriş hipotenüs $c$'dir ve $4.5 = c \cos 32^\circ$ olduğundan $c = \frac{4.5}{\cos 32^\circ} \approx \frac{4.5}{0.8480} \approx 5.31$ m bulunur.
:::

## İki kenar: açıyı bulmak

İki kenar verildiğinde üçüncü kenar Pisagor bağıntısından gelir. İki kenarın oranı da bir açının sinüsünü, kosinüsünü ya da tanjantını verir. Sonra açının kendisine ihtiyacımız olur. @cor:rtt-one-angle uyarınca, 0 ile 1 arasında verilen bir sinüse sahip tek bir dar açı vardır. Dolayısıyla sorunun tek bir cevabı vardır.

Hesap makinesi bu açıyı sin düğmesinin ikinci işleviyle bulur. Aynı biçimde cos ve tan düğmelerinin ikinci işlevleri, verilen bir kosinüse ya da tanjanta sahip dar açıyı verir. Bu düğmelerin üzerindeki yazılar, Bölüm 11'de açıklanan bir gösterimi kullanır. Burada düğmeleri yalnızca bir orandan açıya geri dönmek için kullanıyoruz.

::: example ex:rtt-ramp (Bir rampa)
@fig:rtt-ramp içindeki gibi, tekerlekli sandalyeler için bir rampa 6 m'lik yatay yol boyunca 0.5 m yükseliyor. Açısını ve uzunluğunu bulun.

Yükseklik, rampanın $A$ açısının karşısındadır, yatay yol ise komşudur. Böylece $\tan A = \frac{0.5}{6} \approx 0.08333$ olur. Tanjantın ikinci işlevi $A \approx 4.76^\circ$ verir. Uzunluk $\sqrt{6^2 + 0.5^2} = \sqrt{36.25} \approx 6.02$ m'dir. Birçok yapı kuralı yatayda her 12 birim için en çok 1 birim yükselme ister ve bu rampanın yükselmesi tam olarak budur: $\frac{0.5}{6} = \frac{1}{12}$.
:::

::: figure fig:rtt-ramp {fig=s19-rtt-ramp width=0.9}
Bir rampa, 6 m'lik yatay yol boyunca 0.5 m yükseliyor. $A$ açısı için $\tan A = \frac{1}{12}$ olur, yani $A \approx 4.76^\circ$. Düşey ölçek yatay ölçekle aynıdır.
:::

::: example ex:rtt-isosceles (Bir ikizkenar üçgenin açıları)
Bir üçgenin kenarları 10, 10 ve 12'dir. Açılarını ve alanını bulun.

Eşit iki kenarın arasındaki köşeden inen yükseklik, üçgeni hipotenüsü 10 ve bir dik kenarı 6 olan iki dik üçgene böler. $A$ taban açısının komşu kenarı 6'dır, bu yüzden $\cos A = \frac{6}{10} = 0.6$ ve $A \approx 53.13^\circ$ olur. Tepedeki açı $180^\circ - 2A \approx 73.74^\circ$'dir. Yükseklik $\sqrt{100 - 36} = 8$ olduğundan alan $\frac12 \cdot 12 \cdot 8 = 48$ olur.
:::

## Hesap makinesinde iki tuzak

::: pitfall pit:rtt-mode (Derece mi radyan mı)
Bir hesap makinesi açıları derece ya da radyan cinsinden ölçer. Radyan, Bölüm 6'da göreceğiniz bir birimdir. Radyan kipinde sin düğmesi ve ardından 70 yaklaşık 0.774 verir, 0.940 değil. Hesap makinesi hiçbir uyarı vermez. Her hesaptan önce kipi bildiğiniz bir değerle kontrol edin: derece kipinde $\sin 30^\circ = 0.5$ olmalıdır.
:::

::: pitfall pit:rtt-rounding (Yuvarlamayı sonda yapın)
Hesap makinesindeki tam değeri son adıma kadar koruyun ve yalnızca cevabı yuvarlayın. @ex:rtt-ramp içinde, $4.8^\circ$'ye yuvarlanmış açı, yüksekliği $6 \tan 4.8^\circ \approx 0.504$ m olarak geri verir, 0.5 m olarak değil. Bir açıdaki küçük bir hata, uzun bir kenarda büyük bir hataya yol açabilir.
:::

::: check chk:rtt-solve
1. Hipotenüsü 20 ve bir dar açısı $35^\circ$ olan bir dik üçgenin dik kenarlarını bulun.
2. Dik kenarları 7 ve 9 olan bir dik üçgenin dar açılarını bulun.
3. Bir uçurtma, yerle $50^\circ$ açı yapan 60 m uzunluğunda gergin bir iple uçuyor. İpi tutan el yerden 1.5 m yüksekte. Uçurtma ne kadar yüksekte?
:::

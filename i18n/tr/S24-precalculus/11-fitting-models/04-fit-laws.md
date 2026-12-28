---
title: "Yasalardan modeller"
source: content/S24-precalculus/11-fitting-models/04-fit-laws.md
source_hash: "16c6206b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar önce veri geldi ve verilere uyan bir fonksiyon aradık. Çoğu zaman bir şeyi ölçmeden önce yasayı biliriz: hız sabittir, para sabit bir yüzdeyle büyür, ışık bir kürenin üzerine yayılır. O zaman yasa bize modelin ailesini söyler ve bir ya da iki ölçüm sabitleri verir.

## Orantısal düşünme

Birçok yasa, bir niceliğin başka bir niceliğin bir kuvvetiyle orantılı olduğunu söyler. “Yol zamanla orantılıdır” sözü, $d = kt$ ile verilen [[proportional-relationship|doğru orantı]] demektir. “Alan, uzunluğun karesiyle orantılıdır” sözü $A = kL^2$ demektir. “Kuvvet, uzaklığın karesiyle ters orantılıdır” sözü $F = \frac{k}{r^2}$ demektir ve bu, S9'daki [[inverse-proportion|ters orantıyı]] genişletir. Üçü de üssü bilinen kuvvet modelleridir.

::: proposition prop:fit-one-point (Bir ölçüm sabiti belirler)
$y = k\,x^n$ olsun, üs $n$ bilinsin ve bir ölçüm $x_1 > 0$ için $y_1$ değerini versin. O zaman $k = \frac{y_1}{x_1^n}$ olur ve $x > 0$ için şu eşitlik geçerlidir:
$$ y = y_1 \left(\frac{x}{x_1}\right)^n \qquad \text{koşul: } x > 0. $$
:::

::: proof
Ölçüm $y_1 = k\,x_1^n$ verir, dolayısıyla $k = \frac{y_1}{x_1^n}$ olur. O zaman $y = \frac{y_1}{x_1^n}\,x^n = y_1\left(\frac{x}{x_1}\right)^n$ bulunur.
:::

Uygulamada ikinci biçim kullanılır. Hiçbir sabite ihtiyaç duymaz, yalnızca $\frac{x}{x_1}$ oranına ve üsse gerek vardır.

::: example ex:fit-free-fall (Serbest düşme)
Galileo, durgun hâlden düşen bir cismin aldığı yolun zamanın karesiyle orantılı olduğunu buldu [@galilei1914]. Yani $d = kt^2$. Bir köprüden bırakılan bir taş 2 saniyede $19.6$ metre düşer. 3 saniyede $19.6 \cdot \left(\frac32\right)^2 = 44.1$ metre düşer. $k = \frac{19.6}{4} = 4.9$ ile taş ilk dört saniyede sırayla $4.9$, $14.7$, $24.5$ ve $34.3$ metre düşer. Bunlar Galileo'nun gözlemlediği gibi $1 : 3 : 5 : 7$ oranındadır ve aralarındaki farkların hepsi $9.8$'dir. Yani $d$ tablosunun ikinci farkları sabittir; @thm:fit-quadratic teoremi de bunu öngörür.
:::

::: example ex:fit-inverse-square (Ters kare yasası)
Bir lamba ışığı her yöne eşit biçimde yayar. $r$ uzaklığında ışık, alanı $4\pi r^2$ olan bir kürenin üzerine yayılır. Böyle her küreden aynı miktarda ışık geçer, dolayısıyla metrekare başına şiddeti şudur:
$$ I = \frac{P}{4\pi r^2}, $$
burada $P$ lambanın gücüdür. Bu, $k = -2$ olan, $r$'ye bağlı bir kuvvet modelidir. $0.5$ metrede 400 lüks veren bir lamba, üç kat uzakta, yani $1.5$ metrede $400 \cdot 3^{-2} \approx 44$ lüks verir.
:::

## Büyüme ve azalma yasaları

Sabit bir yüzdeden söz eden yasa, S9'daki [[compound-interest|bileşik faizde]] ve S18'deki üstel modellerde olduğu gibi üstel bir model verir.

::: proposition prop:fit-percent (Sabit yüzde değişimi)
$Q$ niceliği, uzunluğu $h$ olan her dönemde aynı $p$ yüzdesiyle değişsin, yani $Q(t + h) = \left(1 + \frac{p}{100}\right) Q(t)$ olsun. O zaman $t = 0, h, 2h, \dots$ anlarında şu eşitlik geçerlidir:
$$ Q(t) = Q(0) \cdot b^t \qquad \text{burada } b = \left(1 + \frac{p}{100}\right)^{1/h}. $$
Azalma için $p$ negatiftir.
:::

::: proof
$Q(0), Q(h), Q(2h), \dots$ değerleri, ortak oranı $r = 1 + \frac{p}{100}$ olan bir geometrik dizi oluşturur, dolayısıyla $Q(jh) = Q(0)\,r^j$ olur. $t = jh$ alınca $r^j = r^{t/h} = \left(r^{1/h}\right)^t = b^t$ bulunur.
:::

$Q(0) \cdot b^t$ ifadesini tam dönemlerin arasında da kullanmak ayrı bir varsayımdır. Nüfuslara ve radyoaktif atomlara uyar.

Isaac Newton 1701'de bir soğuma yasası ortaya koydu: sıcak bir cisim, sıcaklığının çevresinin sıcaklığını aşan kısmıyla orantılı bir hızla soğur [@newton1701]. Yüzdelerle söylersek, bu fark her dakika kendisinin aynı oranını kaybeder.

::: proposition prop:fit-newton (Newton'un soğuma yasası)
Bir cisim $R$ sıcaklığındaki bir odada soğusun ve $T - R$ farkı her dakika aynı $b$ çarpanıyla küçülsün, $0 < b < 1$ olsun. O zaman tam dakikalar $t$ için şu eşitlik geçerlidir:
$$ T(t) = R + (T_0 - R)\,b^t, $$
burada $T_0$, $t = 0$ anındaki sıcaklıktır.
:::

::: proof
$E(t) = T(t) - R$ farkı $E(t + 1) = b\,E(t)$ eşitliğini sağlar. Yani $E(0), E(1), E(2), \dots$ ortak oranı $b$ olan bir geometrik dizidir ve $E(t) = E(0)\,b^t = (T_0 - R)\,b^t$ olur. $R$'yi eklemek formülü verir.
:::

@ex:fit-cooling örneğindeki kahve modeli, $R = 20$, $T_0 = 90$ ve $b = 0.968$ ile bu biçimdedir. Yasa, oda sıcaklığını neden çıkarmamız gerektiğini açıklar: yasa sıcaklıktan değil, oda sıcaklığıyla farktan söz eder.

## Birimleri kontrol etmek

Bir modelin iki tarafı aynı birime sahip olmalıdır, bir toplamın terimleri de öyle. $v$ km/sa cinsindeyken $d = 0.3v + 0.005v^2$ ifadesinde $0.3$ sayısının birimi, km/sa başına metredir. $a \cdot b^t$ ifadesinde $b$ çarpanı bir döneme aittir: yılda $\%3$, yıllık $b = 1.03$ demektir ama aylık $1.03^{1/12} \approx 1.0025$ olur. $\sin$ ve $\log$ fonksiyonlarının girdisi saf bir sayı olmalıdır. Birimler bir yasayı bile bulabilir.

::: example ex:fit-pendulum (Birimlerinden bir yasa)
Bir sarkacın bir salınımının süresi $T$'nin, metre cinsinden uzunluğu $L$'ye ve m/s² cinsinden yer çekimi $g$'ye bağlı olduğunu, başka hiçbir şeye bağlı olmadığını varsayalım. $T = C\,L^p\,g^q$ olsun ve $C$ saf bir sayı olsun. Birimler şunu verir:
$$ \text{s} = \text{m}^p \cdot \text{m}^q\,\text{s}^{-2q}. $$
Saniyeler $1 = -2q$, metreler $0 = p + q$ verir. Yani $q = -\frac12$ ve $p = \frac12$ olur, dolayısıyla $T = C\sqrt{\frac{L}{g}}$ bulunur. Demek ki birimler, sarkacın uzunluğu dört katına çıkınca periyodunun iki katına çıktığını gösterir. Fizik, küçük salınımlar için $C = 2\pi$ bulur.
:::

## Periyodik modeller

Yinelenen durumlar bir [[sinusoid|sinüs dalgası]] ister. Gün ışığı süresi, gelgitin yüksekliği ve yıl boyunca sıcaklık, sabit bir $P$ periyoduyla yükselir ve alçalır. Bir sinüs modeli şu biçimdedir:
$$ y = D + A\sin\left(\frac{2\pi}{P}(t - t_0)\right), $$
burada $D$ orta çizgi, $A > 0$ [[amplitude|genlik]], $P$ periyot ve $t_0$ ötelemedir (@sec:twf-waves kısmındaki gibi).

::: proposition prop:fit-sine (Bir sinüs modelini okumak)
Yukarıdaki sinüs modelinin en büyük değeri $D + A$, en küçük değeri $D - A$'dır. Dolayısıyla
$$ D = \frac{\max + \min}{2}, \qquad A = \frac{\max - \min}{2}. $$
Model orta çizgiyi $t = t_0$ anında yukarı doğru keser ve en büyük değerine çeyrek periyot sonra ulaşır.
:::

::: proof
Sinüs $[-1, 1]$ aralığındaki değerleri alır, dolayısıyla $y$ değerleri $[D - A, D + A]$ aralığında alır. $D + A = \max$ ve $D - A = \min$ eşitliklerini toplayıp çıkarmak $D$ ve $A$'yı verir. $t = t_0$ anında sinüsün girdisi 0'dır, orada sinüs 0'dır ve artar. $t = t_0 + \frac{P}{4}$ anında girdi $\frac{\pi}{2}$'dir ve orada sinüs 1'dir.
:::

::: example ex:fit-daylight (Londra'da gün ışığı)
Londra'da en uzun günde yaklaşık $16.6$ saat, en kısa günde yaklaşık $7.8$ saat gün ışığı vardır. Yani $D = 12.2$ ve $A = 4.4$ olur. Periyot $P = 365$ gündür. Gece ile gündüz, yılın yaklaşık 80. günü olan ilkbahar ekinoksunda hemen hemen eşit uzunluktadır, dolayısıyla $t_0 = 80$ olur ve $t$. gündeki gün ışığı süresi şudur:
$$ H(t) = 12.2 + 4.4\sin\left(\frac{2\pi}{365}(t - 80)\right). $$
121\. gün olan 1 Mayıs'ta model $12.2 + 4.4\sin(0.706) \approx 15.1$ saat verir.
:::

@fig:fit-daylight modeli bir yıl boyunca gösteriyor. En büyük değeri, 80. günden çeyrek periyot sonra, yaklaşık 171. günde, haziranın sonlarında gelir.

::: figure fig:fit-daylight {fig=s24-fit-daylight width=0.85}
Londra'daki gün ışığı süresi için @ex:fit-daylight içindeki sinüs modeli. Orta çizgi $12.2$ saattedir ve dalga onun altında ve üstünde $4.4$ saat salınır.
:::

## Bir model seçmek

Bir durumun anlatımı çoğu zaman modelinin ailesini söyler. Sabit bir hız doğru verir, hızın sabit bir değişim hızı ise, serbest düşmede olduğu gibi, ikinci dereceden bir fonksiyon verir. Sabit bir yüzde üstel bir fonksiyon verir. Bir düzeyin üzerindeki ve sabit bir yüzdeyle küçülen fark $L + (y_0 - L)\,b^t$ verir. Bir büyüklükle ölçeklenme kuvvet modeli verir, yinelenen bir durum ise sinüs modeli verir. Üstel gibi başlayıp bir tavanın altında düzleşen büyüme, @def:twf-logistic içindeki [[logistic-function|lojistik modeli]] gerektirir.

::: pitfall pit:fit-same-start (İlk değerler karar vermez)
Bir kasabada 10 000 kişi var. Bir plana göre kasaba yılda 500 kişi büyüyor, başka bir plana göre yılda $\%5$ büyüyor. İkisi de bir yıl sonra 10 500 verir. 10 yıl sonra 15 000 ve yaklaşık 16 300, 30 yıl sonra 25 000 ve yaklaşık 43 200 verirler. Başlangıçtaki birkaç değer iki modeli ayırt edemez ama büyümenin nedeni ayırt edebilir. Eğriye güvenmeden önce yasanın ne olduğunu sorun.
:::

::: check chk:fit-laws
1. Bir topun hacmi yarıçapının küpüyle orantılıdır. Yarıçapı 3 cm olan bir topun hacmi 113 cm³'tür. Yarıçapı 6 cm olan bir topun hacmini bulun.
2. Her nicelik için bir modelin ailesini söyleyin. (a) Dakikada 12 litre dolan bir depodaki su. (b) Ayda $\%1$ büyüyen bir borç. (c) Gelgitin yüksekliği. (d) Bir odada soğuyan bir fincan çay.
3. Bir nüfus yılda $\%4$ büyüyor. Aylık büyüme çarpanını bulun.
4. Bir sinüs modelinin en büyük değeri 25, en küçük değeri 5 ve periyodu 12 aydır. $D$ ve $A$'yı bulun.
:::

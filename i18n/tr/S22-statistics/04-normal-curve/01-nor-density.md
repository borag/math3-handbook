---
title: "Yoğunluk eğrileri"
source: content/S22-statistics/04-normal-curve/01-nor-density.md
source_hash: "14b43791"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de yoğunluk ölçeğiyle bir histogram çizdik. Bir sütunun yüksekliği, verinin o aralıktaki oranının aralığın genişliğine bölünmesiyle bulunur. O zaman her sütunun alanı, verinin o sütundaki oranıdır ve bütün sütunların alanları toplamı 1 eder. Veri çoğaldıkça ve sütunlar daraldıkça, böyle bir histogramın dış çizgisi çoğu zaman düzgün bir eğriye benzer. Bu kısımda sütunların yerine eğriyi kullanırız.

## Alan orandır

::: definition def:nor-density (Yoğunluk eğrisi)
Her $x$ için $f(x) \ge 0$ olan ve grafiği ile $x$ ekseni arasındaki toplam alan 1 olan bir $f$ fonksiyonunun grafiğine **yoğunluk eğrisi** denir. $a < b$ sayıları için, eğrinin altında $a$ ile $b$ arasındaki aralığın üzerinde kalan alan, eğrinin bu aralıktaki oranıdır.
:::

Her aralığın üzerindeki alan, değerlerin o aralıktaki oranına yakınsa, bir yoğunluk eğrisi bir veri listesini ya da rastgele bir niceliğin değerlerini betimler. Eğri bir modeldir. Tek bir değeri betimlemez ve histogramın küçük çıkıntılarını düzleştirir.

::: example ex:nor-bus (Otobüs beklemek)
Her 10 dakikada bir otobüs geliyor ve siz rastgele bir anda geliyorsunuz. Bekleme süreniz 0 ile 10 dakika arasında bir sayıdır ve bu aralığın hiçbir parçası, aynı uzunluktaki başka bir parçadan daha olası değildir. Yoğunluk eğrisi, $[0, 10]$ aralığının üzerinde $0.1$ yüksekliğindeki doğru parçasıdır (@fig:nor-density (a)). Altındaki bölge, alanı $10 \times 0.1 = 1$ olan bir dikdörtgendir. 2 ile 5 dakika arasındaki beklemelerin oranı $3 \times 0.1 = 0.3$ alanıdır. Yani zamanın yaklaşık %30'unda 2 ile 5 dakika arası beklersiniz.
:::

::: figure fig:nor-density {fig=s22-nor-density width=0.95}
(a) 0 ile 10 dakika arasındaki bir bekleme süresinin yoğunluk eğrisi. $[2, 5]$ üzerindeki alan 0.3'tür. (b) $[0, 2]$ üzerinde $y = \frac{x}{2}$ yoğunluk eğrisi. $\sqrt{2}$'nin solundaki alan $\frac12$'dir, bu yüzden $\sqrt{2}$ eğrinin ortancasıdır.
:::

::: example ex:nor-triangle (Eğimli bir eğri)
$0 \le x \le 2$ için $f(x) = \frac{x}{2}$ olsun, diğer bütün $x$ için $f(x) = 0$ olsun. Grafiğin altındaki bölge tabanı 2, yüksekliği 1 olan bir üçgendir, bu yüzden alanı $\frac12 \times 2 \times 1 = 1$ olur. Bu bir yoğunluk eğrisidir (@fig:nor-density (b)). $0 \le t \le 2$ için $t$'nin solundaki bölge, tabanı $t$ ve yüksekliği $\frac{t}{2}$ olan bir üçgendir, yani alanı $\frac{t^2}{4}$ olur. 0 ile 1 arasındaki oran $\frac14$, 1 ile 2 arasındaki oran $1 - \frac14 = \frac34$ olur. Burada büyük değerler küçük değerlerden daha yaygındır, çünkü eğri sağda daha yüksektir.
:::

::: pitfall pit:nor-height (Yükseklik bir oran değildir)
Bir yoğunluk eğrisinin yüksekliği bir oran değildir ve 1'den büyük olabilir. @ex:nor-triangle örneğinde $x = 2$ noktasındaki yükseklik 1'dir. $[0, \sqrt{2}]$ üzerindeki $y = x$ eğrisi ise sağ uçtaki yüksekliği $\sqrt{2} > 1$ olan bir yoğunluk eğrisidir. Yalnızca alanlar orandır. Kısa bir aralığın üzerindeki yüksek bir eğrinin alanı yine de küçük olabilir.
:::

## Tek değerler

Bir yoğunluk eğrisinin ne kadarı tek bir $c$ sayısının üzerinde yer alır? Cevap: hiçbir kısmı.

::: proposition prop:nor-point (Tek bir değerin oranı 0'dır)
$f$, her $x$ için $f(x) \le M$ olan bir yoğunluk eğrisi olsun. O zaman eğrinin altında tek bir $c$ sayısının üzerinde kalan alan 0'dır. Bu yüzden $a < b$ için $a \le x \le b$, $a < x < b$ ve $a \le x < b$ üzerindeki oranların hepsi eşittir.
:::

::: proof
Eğrinin altında $c$ sayısının üzerinde kalan bölge, $(c, 0)$ noktasından $(c, f(c))$ noktasına giden düşey bir doğru parçasıdır. $h > 0$ olsun. Doğru parçası, köşeleri $(c, 0)$ ve $(c + h, M)$ olan, alanı $Mh$ olan dikdörtgenin içinde kalır. Demek ki doğru parçasının alanı, her $h > 0$ için $A \le Mh$ olan bir $A \ge 0$ sayısıdır. $A > 0$ ve $M > 0$ ise $h = \frac{A}{2M}$ seçimi $A \le \frac{A}{2}$ verir ve bu yanlıştır. $M = 0$ ise $A \le 0$ olur. Dolayısıyla $A = 0$ olur. İkinci ifadedeki aralıklar $[a, b]$'den bir ya da iki tek sayı kadar farklıdır, bu yüzden alanları eşittir.
:::

Veri için bunun anlamı şudur: bir yoğunluk eğrisi “küçüktür” mü yoksa “en çok” mu yazdığımız sonucu değiştirmez. Tura sayısı gibi sayımlar için bu önemlidir ve @sec:nor-data kısmında bu konuya geri döneriz.

## Bir yoğunluk eğrisinin ortancası

Bir veri listesinde ortancanın her iki yanında değerlerin yarısı bulunur. Bir yoğunluk eğrisi için alanları kullanırız.

::: definition def:nor-median (Yoğunluk eğrisinin ortancası)
Eğrinin altında $m$'nin solundaki alanın $\frac12$ olduğu bir $m$ sayısına **yoğunluk eğrisinin ortancası** denir.
:::

O zaman $m$'nin sağındaki alan da $1 - \frac12 = \frac12$ olur. @ex:nor-triangle örneğinde $m$'nin solundaki alan $\frac{m^2}{4}$'tür. Bu alan $m^2 = 2$ olduğunda $\frac12$ eder, yani ortanca $\sqrt{2} \approx 1.41$'dir. Eğri sağda daha yüksek olduğu için ortanca, aralığın ortası olan 1'in sağında yer alır.

::: proposition prop:nor-symmetric-median (Simetrik bir eğrinin merkezi)
$f$, $x = c$ doğrusuna göre simetrik bir yoğunluk eğrisi olsun, yani her $t$ için $f(c - t) = f(c + t)$ olsun. O zaman $c$ eğrinin bir ortancasıdır.
:::

::: proof
$x = c$ doğrusuna göre yansıma $(c - t, y)$ noktasını $(c + t, y)$ noktasına gönderir. $f(c - t) = f(c + t)$ olduğundan, eğrinin altında $c$'nin solundaki bölgeyi eğrinin altında $c$'nin sağındaki bölgenin üzerine gönderir. Yansıma alanları değiştirmez, bu yüzden iki bölgenin alanı aynı $A$'dır. @prop:nor-point gereğince $x = c$ doğrusunun alanı 0'dır, dolayısıyla $A + A = 1$ ve $A = \frac12$ olur.
:::

::: remark rem:nor-mean
Bu kitaptaki yoğunluk eğrilerinin çoğunun bir ortalaması da vardır: eğrinin altındaki bölge düz bir metal levhadan kesilseydi dengede duracağı, $x$ eksenindeki noktadır. Tam tanımı için N1'de göreceğiniz analiz bilgisi gerekir. Histogramı eğriyi yakından izleyen bir veri listesinde, listenin ortalaması eğrinin ortalamasına yakındır. Simetrik bir eğrinin ortalaması varsa denge noktası merkezdir, bu yüzden ortalama ile ortanca eşittir. Sağda uzun bir kuyruğu olan bir eğride, Bölüm 2'deki verilerde olduğu gibi, ortalama genellikle ortancanın sağında yer alır.
:::

::: check chk:nor-density
1. $[0, 4]$ üzerinde $f(x) = 0.25$, başka yerlerde 0 olan fonksiyon bir yoğunluk eğrisi verir. Toplam alanın 1 olduğunu kontrol edin ve 1 ile 2.5 arasındaki oranı bulun.
2. $[0, 3]$ üzerinde $f(x) = 0.5$, başka yerlerde 0 olan fonksiyonun grafiği bir yoğunluk eğrisi midir? Nedenini söyleyin.
3. @ex:nor-bus örneğindeki bekleme süresinin yoğunluk eğrisinin ortancasını bulun.
:::

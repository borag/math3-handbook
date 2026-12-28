---
title: "Dünyadaki dalgalar"
source: content/S19-trigonometry/07-waves/05-wav-models.md
source_hash: "7bd31d74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dönme dolaptaki bir koltuğun yüksekliği, bir limandaki suyun derinliği ve gün ışığının süresi tekrar tekrar yükselir ve alçalır. Bu kısımda onları sinüzoitlerle modelleriz.

## Bir model nasıl kurulur

Dalga biçiminde tekrar eden bir niceliği modellemek için:

1. değişkeni ve birimini seçin, örneğin gece yarısından sonraki saat cinsinden $t$;
2. en büyük değer $M$'yi ve en küçük değer $m$'yi bulun, sonra $A = \frac{M - m}{2}$ ve $D = \frac{M + m}{2}$ değerlerini hesaplayın;
3. $T$ periyodunu bulun ve $B = \frac{2\pi}{T}$ değerini hesaplayın;
4. niceliğin en büyük olduğu bir zaman bulun ve bu zamanı $h$ olarak alıp kosinüsü kullanın; ya da niceliğin orta çizgiyi yukarı doğru kestiği bir zaman bulun ve sinüsü kullanın;
5. formülü verinin iki başka noktasında kontrol edin.

Bir model veriyi yalnızca yaklaşık olarak betimler. Gerçek dalgalar tam olarak sinüzoit değildir ve periyotları ile yükseklikleri bir dalgadan ötekine biraz değişir.

## Yine dönme dolap

::: example ex:wav-wheel (Alttan binmek)
Çoğu büyük dönme dolapta yolcular en alçak noktadan biner. Bizim dolabımızın yarıçapı 10 m, merkezi 12 m yükseklikte ve bir tam turu 8 dakikada atıyor. Koltuk altta, 2 m yükseklikte başlıyor. Koltuğun $t$ dakika sonraki yüksekliğini ve her turda 17 m'nin üstünde geçirdiği süreyi bulun.

Burada $M = 22$ ve $m = 2$, yani $A = 10$ ve $D = 12$ olur; $T = 8$ ise $B = \frac{\pi}{4}$ verir. $t = 0$ anında yükseklik en küçüktür. $-\cos$ fonksiyonu en küçük değerini 0'da aldığı için formül şudur:
$$ h(t) = 12 - 10\cos\frac{\pi t}{4} . $$
Kontrol edin: en üstte $h(4) = 12 - 10\cos\pi = 22$ olur ve çeyrek turdan sonra $h(2) = 12$ olur.

Koltuk, $\cos\frac{\pi t}{4} < -\frac12$ olduğunda 17 m'nin üstündedir. Bir turda, yani $0 \le \frac{\pi t}{4} < 2\pi$ için, kosinüs Bölüm 2'deki değerlere ve kosinüsün grafiğine göre yalnızca $\frac{2\pi}{3}$ ile $\frac{4\pi}{3}$ arasında $-\frac12$'nin altındadır. Bu, $\frac{8}{3} < t < \frac{16}{3}$ verir. Yani koltuk $\frac{8}{3}$ dakika boyunca 17 m'nin üstündedir. Bu, her turun üçte biridir.
:::

## Gelgit

Denizdeki bir limanda su günde yaklaşık iki kez yükselir ve alçalır (kabarma ve çekilme). Suyun en yüksek olduğu bir andan bir sonrakine geçen süre yaklaşık 12 saat 25 dakikadır. Gelgit Ay'ı izler ve Ay aynı yerin üstüne her gün biraz daha geç gelir.

::: example ex:wav-tide (Gelgit modeli)
Bir limanda su, saat 3'te en yüksek düzeyine ulaşır ve derinlik 4.6 m olur. Sonra saat 9'u 12 geçe en alçak düzeyine iner ve derinlik 0.8 m olur. Bir model bulun ve öğle vaktindeki derinliği hesaplayın.

$t$, gece yarısından sonraki saat olsun. O zaman $M = 4.6$ ve $m = 0.8$ olur, yani $A = 1.9$ ve $D = 2.7$. En yüksek düzeyden en alçak düzeye kadar geçen süre yarım periyottur, $6.2$ saat. Böylece $T = 12.4$ ve $B = \frac{2\pi}{12.4}$ olur. Derinlik $t = 3$ anında en büyüktür, bu yüzden $h = 3$ ile kosinüsü kullanırız:
$$ d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4} . $$
Öğle vaktinde $t = 12$ olur ve hesap makinesi $d(12) \approx 2.7 + 1.9 \cdot (-0.151) \approx 2.41$ m verir. Su yükselmektedir: en alçak düzeyine saat 9'u 12 geçe inmişti ve bir sonraki en yüksek düzeyine gece yarısından $15.4$ saat sonra, yani öğleden sonra saat 3'ü 24 geçe ulaşır. @fig:wav-tide içindeki resim modeli bir gün için gösteriyor.
:::

::: figure fig:wav-tide {fig=s19-wav-tide width=0.85}
Suyun derinliğinin $d(t) = 2.7 + 1.9\cos\frac{2\pi(t - 3)}{12.4}$ modeli. Orta çizgi $d = 2.7$ kesikli çizgiyle gösterilmiştir.
:::

2 m suya ihtiyaç duyan bir tekne ancak $d(t) \ge 2$ olduğu sürece limana girebilir. Grafikte bu, dalganın $d = 2$ doğrusunun yukarısında kaldığı yerdir. Bu zamanları hesapla bulmak için kosinüslü bir denklem çözmemiz gerekir. Bu, Bölüm 12'nin konusudur. Şimdilik yaklaşık zamanları grafikten okuyabiliriz.

## Gündüz süresi

Ekvatordan uzakta günler yazın uzun, kışın kısadır. Günün uzunluğu her yıl tekrar eder ve yıl boyunca grafiği, periyodu 365 gün olan bir sinüzoide yakındır.

::: example ex:wav-daylight (Gündüz süresi)
$21^\circ$ kuzey enleminde en uzun gün 21 Haziran civarındadır ve bu günde yaklaşık 13.3 saat gün ışığı vardır. En kısa gün ise 21 Aralık civarında yaklaşık 10.7 saattir. Ekinoks günlerinde, 21 Mart ve 23 Eylül civarında, gündüz de gece de yaklaşık 12'şer saattir.

$t$, yılın kaçıncı günü olduğunu göstersin ve 1 Ocak için $t = 1$ olsun. O zaman $A = 1.3$, $D = 12$ ve $B = \frac{2\pi}{365}$ olur. Gün uzunluğu 21 Mart'ta, yani 80. günde, 12 saattir ve artmaktadır. Bu yüzden $h = 80$ ile sinüs şunu verir:
$$ L(t) = 12 + 1.3\sin\frac{2\pi(t - 80)}{365} . $$
En büyük değerini çeyrek yıl sonra, $t = 80 + 91.25 \approx 171$ gününde, yani 20 Haziran'da alır; bu, gerçek günden bir gün öncedir. 15 Mayıs'ta, 135. günde, model $L(135) \approx 12 + 1.3 \cdot 0.81 \approx 13.1$ saat verir.
:::

Bu modelin sayıları yaklaşıktır ama ana özellikleri gösterir: gün uzunluğu en hızlı ekinoksların yakınında, yani sinüzoidin orta çizgiyi kestiği yerde değişir ve en yavaş en uzun ve en kısa günlerin yakınında değişir.

::: check chk:wav-models
1. @ex:wav-tide örneğinde su öğleden sonra saat 3'ü 24 geçe en yüksek düzeyindedir. Bundan sonra en alçak düzeyine saat kaçta iner? O zaman derinlik kaçtır?
2. Bir yay, bir ağırlığı 20 cm ile 50 cm yükseklikleri arasında aşağı yukarı hareket ettiriyor ve saniyede 3 tam salınım yapıyor. $t = 0$ anında ağırlık en üsttedir. Yüksekliğini saniye cinsinden $t$'nin bir fonksiyonu olarak yazın.
3. @ex:wav-daylight örneğinde model, 355. gün olan 21 Aralık için ne veriyor?
:::

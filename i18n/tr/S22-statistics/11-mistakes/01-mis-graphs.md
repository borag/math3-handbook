---
title: "Yanıltan grafikler"
source: content/S22-statistics/11-mistakes/01-mis-graphs.md
source_hash: "80723552"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafik sayıları uzunluklara ve alanlara dönüştürür. Göz de eksenlerdeki sayıları değil, bu uzunlukları ve alanları karşılaştırır. 1954 yılında yazar Darrell Huff bu tür hileleri küçük bir kitapta topladı: *How to Lie with Statistics* [@huff1954]. Kitabın “The Gee-Whiz Graph” bölümü kesik eksenleri, “The One-Dimensional Picture” bölümü ise iki yönde büyüyen resimleri anlatır. Bu kısım, her iki hileyi biraz cebirle açıklıyor.

## Kesik eksen

Okuyucu bir sütun grafiğindeki iki sütunu uzunluklarının oranına bakarak karşılaştırır. Bu yalnızca her sütun 0'dan başlıyorsa işe yarar.

::: definition def:mis-truncated (Kesik eksen)
Bir sütun grafiğinin değer ekseni 0 yerine $c > 0$ sayısından başlıyorsa grafiğin **kesik eksen**i vardır. O zaman $v$ değeri için çizilen sütunun uzunluğu $v$ değil, $v - c$ olur.
:::

::: example ex:mis-sales (Biraz artan satışlar)
Bu örnekteki sayılar gerçek veri değildir. Bir dükkân dört yılda 52, 53, 54 ve 55 bin ürün satıyor. Satışlar 3 bin artıyor, yani $\frac{3}{52} \approx \%5.8$ oranında (@fig:mis-axis). Sol grafikte eksen 0'dan başlıyor ve dört sütun neredeyse eşit görünüyor. Sağ grafikte eksen 51'den başlıyor. İlk sütunun çizilen uzunluğu $52 - 51 = 1$, son sütunun çizilen uzunluğu $55 - 51 = 4$ olur. Son sütun ilkinin 4 katı yüksekliğinde görünür.
:::

::: figure fig:mis-axis {fig=s22-mis-axis width=1}
Bir dükkânın dört yıldaki satışları (örnek veri): 52, 53, 54 ve 55 bin ürün. (a) Eksen 0'dan başlıyor. (b) Eksen 51'den başlıyor ve %5.8'lik artış 4 katına çıkmış gibi görünüyor.
:::

Sağdaki grafik yanlış bir sayı göstermez ama göz uzunlukları okur ve uzunluklar yanlıştır. Kesik eksen, bir artışı her zaman daha büyük gösterir.

::: proposition prop:mis-truncated (Kesik eksen artışı daha büyük gösterir)
$0 < c < a < b$ olsun. $a$ ve $b$ değerleri için $c$'den başlayan bir eksende çizilen iki sütunun uzunluklarının oranı için şu eşitsizlik geçerlidir:
$$ \frac{b - c}{a - c} > \frac{b}{a} . $$
$c$, $a$'ya yaklaştıkça çizilen uzunlukların oranı sınırsız büyür.
:::

::: proof
$a - c$ ve $a$ paydalarının ikisi de pozitiftir. Bu yüzden iki kesri farkları üzerinden karşılaştırabiliriz:
$$ \frac{b - c}{a - c} - \frac{b}{a} = \frac{a(b - c) - b(a - c)}{a(a - c)} = \frac{c(b - a)}{a(a - c)} . $$
Burada $c > 0$, $b - a > 0$, $a > 0$ ve $a - c > 0$ olduğundan fark pozitiftir. İkinci iddia için, $b - c$ payı en az $b - a > 0$ kadardır ve $a - c$ paydası 0'a yaklaşır. Böylece oran sınırsız büyür.
:::

Demek ki grafiği çizen kişi etkinin büyüklüğünü seçebilir. 52 ve 55 değerlerinde eksen 51.9'dan başlatılırsa oran 31 olur.

“0'dan başlayın” kuralı, bir büyüklüğü gösteren sütunlar ve alanlar için geçerlidir. Bir çizgi grafiği değerleri eksenine göre noktalar olarak gösterir. Bu yüzden 36 °C ile 40 °C arasındaki vücut sıcaklığı grafiği, ekseninde açık etiketler varsa dürüsttür.

## İki yönde büyüyen resimler

Bir gazete bir sayıyı sütun yerine küçük bir resimle gösterebilir, örneğin bir para çuvalı ya da bir ev.

::: definition def:mis-pictogram (Şekil grafiği)
Bir sayıyı bir resmin büyüklüğüyle gösteren grafiğe **şekil grafiği** denir. Dürüst bir şekil grafiğinde resmin alanı ya da küçük bir resmin eşit kopyalarının sayısı, sayıyla orantılıdır.
:::

Sık yapılan hata, resmi sayıyla orantılı olarak daha uzun çizip biçimini korumaktır. O zaman resim genişlikte de büyür.

::: proposition prop:mis-area (Alanlar kareyle büyür)
Düzlemsel bir şekil her yönde $k > 0$ çarpanıyla büyütülürse alanı $k^2$ ile çarpılır. Bir cisim her yönde $k$ çarpanıyla büyütülürse hacmi $k^3$ ile çarpılır.
:::

::: proof
Kenarları $u$ ve $v$ olan bir dikdörtgen için büyütülmüş dikdörtgenin kenarları $k u$ ve $k v$ olur. Alanı $k u \cdot k v = k^2 u v$'dir. Her düzlemsel resim ince bir ızgaradaki küçük karelerle örtülebilir ve büyütme her küçük kareyi alanı $k^2$ katı olan bir kareye dönüştürür. Böylece toplam alan $k^2$ ile çarpılır. Kenarları $u$, $v$ ve $w$ olan bir kutu için $k u \cdot k v \cdot k w = k^3 u v w$ hacmi $k^3$ ile çarpılır. Küçük küplerle aynı akıl yürütme, her cisim için iddiayı verir.
:::

::: example ex:mis-wages (İki maaş, iki para çuvalı)
Huff iki ülkedeki marangozların haftalık maaşlarını karşılaştırır: 60 dolar ve 30 dolar. İkinci ülke gerçek değildir [@huff1954]. Bir sütun grafiği aynı genişlikte iki sütun çizer ve uzunlukları 2'ye 1'dir. Bir şekil grafiği ise büyük maaş için iki katı uzunlukta bir para çuvalı çizer. @prop:mis-area gereğince çuvalın alanı o zaman 4 katına çıkar. Çuval gölgelendirilmiş bir cisim olarak çizilirse hacmi 8 katı olan bir çuval gibi görünür. @fig:mis-pictogram içindeki resim sütunları ve kareleri gösteriyor.
:::

::: figure fig:mis-pictogram {fig=s22-mis-pictogram width=1}
@ex:mis-wages örneğindeki 60 ve 30 dolarlık maaşlar. (a) Aynı genişlikte iki sütun, yükseklikleri 2'ye 1. (b) Kenarları 2'ye 1 olan iki kare, alanları 4'e 1.
:::

İki kat yüksekliğindeki bir resim, yüksekliğiyle “iki kat”, alanıyla “dört kat” der ve çoğu okuyucu alanı görür. Dürüst bir şekil grafiği alanı sayıyla orantılı yapar. Sayı iki katına çıktığında bu, kenarlar için $\sqrt{2} \approx 1.41$ çarpanı demektir. Daha basit dürüst bir seçenek, tek bir küçük resmi tekrarlamaktır: 60 dolar için iki çuval, 30 dolar için bir çuval.

::: pitfall pit:mis-3d (Kutu olarak çizilen sütunlar)
Perspektifle kutu olarak çizilmiş bir sütun grafiği, şekil grafiğiyle aynı sorunu taşır. Göz, yüksekliklerin yanında kutuların üstlerini ve yanlarını da görür. 0'dan başlayan bir eksen üzerindeki düz sütunları okumak daha kolaydır.
:::

Her grafik için şunları sorun: uzunluk ya da alan neyi gösteriyor, her eksen nereden başlıyor ve hangi veriler eksik?

::: check chk:mis-graphs
1. Bir sütun grafiği 80 ve 90 değerlerini 70'ten başlayan bir eksende gösteriyor. Çizilen uzunlukların oranını ve gerçek oranı bulun.
2. Bir şekil grafiği iki kasabanın nüfusunu aynı evin iki kopyasıyla gösteriyor ve evlerden biri ötekinin 3 katı yüksekliğinde. Yükseklik nüfuslar için hangi oranı gösterir, alan hangi oranı gösterir?
3. Ekmek fiyatının çizgi grafiği, 20 ile 24 lira arasındaki fiyatları 19 ile 25 lira arasındaki bir eksende gösteriyor. Bu grafik yanıltıcı mıdır? Açıklayın.
:::

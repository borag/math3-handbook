---
title: Sabit bir çarpım
source: content/S9-ratio-and-rate/11-inverse-proportion/02-constant-product.md
source_hash: "6c14f02c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bisikletli, bir kasabadan diğerine 120 km yol gidiyor. 20 km/sa hızla yolculuk 6 saat sürer. 40 km/sa hızla 3 saat sürer. 60 km/sa hızla 2 saat sürer. Her durumda hız çarpı zaman, yani yol, $120$ eder. Bisikletli daha hızlı gittiğinde yol değişmez: yol daha az saate paylaştırılır. @fig:ivp-trip hızları ve süreleri bir tabloda gösteriyor.

::: figure fig:ivp-trip {fig=s9-ivp-trip width=0.9}
Dört farklı hızla 120 km'lik bir yolculuk. Hız bir sayıyla çarpılınca (tablonun üstündeki oklar), süre aynı sayıya bölünür (tablonun altındaki oklar). Her sütunda hız çarpı zaman 120'dir.
:::

Boyacılar, kurabiyeler ve yolculuk aynı örüntüyü izler. Her hikâyede iki nicelik vardır ve çarpımları sabittir: 24 saatlik boyama, 12 kurabiye, 120 km. Bu örüntünün bir adı var.

## Tanım

::: definition def:ivp-inverse (Ters orantı) {lean="none: a name for a pattern in a story, which a learner tests on a table of values"}
İkisi de 0'dan büyük olan $x$ ve $y$ niceliklerinin birbirine karşılık gelen her değer çifti için çarpımı aynı $c$ sayısı ise bu iki nicelik **ters orantı**lıdır:
$$x \times y = c.$$
$c$ sayısı sabit çarpımdır. $x$ ile $y$ arasında **ters orantı** vardır da deriz.
:::

Sabit çarpım, hikâyedeki işin, yolun ya da yiyeceğin tamamıdır. Boyacılarda bu, işin kendisidir: 24 saatlik boyama. Yolculukta yoldur: 120 km. Bir yiyecek stokunda yiyeceğin kendisidir ve “bir kişinin kaç günlük yiyeceği” olarak sayılır.

$x \times y = c$ eşitliğinden her $x$ için $y$'yi bulabilirsiniz: iki tarafı $x$'e bölün, $y = c \div x$ olur. Aynı biçimde $x = c \div y$ olur. Yani sabit çarpımı ve iki niceliğin birini biliyorsanız diğerini bulabilirsiniz.

::: example ex:ivp-c-from-pair (Sabiti bulun, sonra eksik değeri)
Beş pompa bir havuzu 12 saatte boşaltıyor. Bütün pompalar aynı. 6 pompa havuzu ne kadar sürede boşaltır?

Sabit çarpım $5 \times 12 = 60$ pompa-saattir. Bu, havuzun gerektirdiği iştir. Altı pompa bu işi paylaşır, bu yüzden her biri $60 \div 6 = 10$ saat çalışır. 6 pompa havuzu 10 saatte boşaltır.
:::

::: example ex:ivp-not-inverse (Ters orantılı olmayan bir durum: iki kız kardeşin yaşları)
Ayşe 4 yaşında, kız kardeşi 10 yaşında. Gelecek yıl 5 ve 11, ondan sonraki yıl 6 ve 12 yaşında olacaklar. Çarpımlar $4 \times 10 = 40$, $5 \times 11 = 55$ ve $6 \times 12 = 72$'dir. Bunlar aynı değildir, bu yüzden yaşlar ters orantılı değildir. Burada fark sabit kalır: kız kardeş her zaman 6 yaş büyüktür. İki yaş da artar, yani bu bir “biri artınca öteki azalır” hikâyesi bile değildir.
:::

## İki katına çıkınca yarıya iner

@fig:ivp-trip içindeki oklar bir kuralı gösteriyor. 20 km/sa hızdan 40 km/sa hıza geçerken hız 2 ile çarpılır, süre 6 saatten 3 saate iner: 2'ye bölünür. 40 km/sa hızdan 60 km/sa hıza geçerken hız $1.5$ ile çarpılır, süre 3 saatten 2 saate iner: $1.5$'e bölünür.

::: proposition prop:ivp-double-half (Birini çarpın, ötekini bölün)
$x$ ve $y$ ters orantılı olsun. $x$, 0'dan büyük bir $n$ sayısıyla çarpılırsa $y$, $n$'ye bölünür. Özel olarak, $x$ iki katına çıkarsa $y$ yarıya iner.
:::

::: proof
$c$ sabit çarpım olsun, yani $x \times y = c$. $x$'in yeni değeri $n \times x$'tir ve $y$'nin yeni değeri onunla aynı $c$ çarpımını vermelidir. Demek ki yeni $y$, $c \div (n \times x)$ sayısıdır. Şimdi $y \div n$ sayısını deneyelim: $(n \times x) \times (y \div n) = x \times y = c$, çünkü $n$ ile çarpmak ve $n$'ye bölmek birbirini götürür. $n \times x$ ile $c$ çarpımını veren yalnızca bir sayı vardır, bu yüzden yeni $y$, $y \div n$'dir.
:::

İspat çarpımı kullanır. Kuralı bir dikdörtgenin alanıyla da görebilirsiniz. Girişteki alan modeli, bir boyacının bir saatlik çalışması için bir kare kullanır. O zaman ekip bir dikdörtgendir: boyacı sayısı genişliği, saat sayısı yüksekliği, iş de alanı olur.

4'e 6'lık dikdörtgeni, @fig:ivp-double-half içindeki gibi bir üst yarıya ve bir alt yarıya kesin. Her yarının genişliği 4, yüksekliği 3'tür. İki yarıyı yan yana koyun. Yeni dikdörtgenin genişliği 8, yüksekliği 3'tür. Kareler aynı karelerdir, bu yüzden alan hâlâ 24'tür. Genişlik iki katına çıktı, yükseklik yarıya indi. Hikâyede: 8 boyacı, 4 boyacının işini yarı sürede yapar.

::: figure fig:ivp-double-half {fig=s9-ivp-double-half width=0.9}
Genişliği iki katına çıkarmak yüksekliği yarıya indirir. (a) Genişliği 4 kare, yüksekliği 6 kare olan bir dikdörtgen, kesikli çizgi boyunca iki yarıya kesilmiş. (b) İki yarı yan yana: genişlik 8 kare, yükseklik 3 kare. Hiçbir kare kaybolmadı ya da eklenmedi, bu yüzden alan ikisinde de 24'tür.
:::

## Çözümlü bir örnek

::: example ex:ivp-worked-product (Boşlukları olan bir tablo)
$x$ ve $y$ nicelikleri ters orantılıdır. Tabloyu doldurun.

| $x$ | 2 | 3 | 5 | ? |
| --- | --- | --- | --- | --- |
| $y$ | 15 | ? | ? | 1 |

Adım 1. Tamamlanmış bir çift bulun. İlk sütunda $x = 2$ ve $y = 15$ var.

Adım 2. Sabit çarpımı bulun: $c = 2 \times 15 = 30$.

Adım 3. $x = 3$ için: $y = 30 \div 3 = 10$. $x = 5$ için: $y = 30 \div 5 = 6$.

Adım 4. $y = 1$ için: $x = 30 \div 1 = 30$.

Adım 5. Her sütunu kontrol edin: $2 \times 15$, $3 \times 10$, $5 \times 6$ ve $30 \times 1$ hep 30 eder.
:::

::: pitfall pit:ivp-direct-method (Ters orantılı bir hikâyede doğru orantı yöntemi)
“4 boyacı 6 saatte bitiriyor. O hâlde 8 boyacı 12 saatte bitirir.” Bu cevap, boyacılar iki katına çıktığı için süreyi de iki katına çıkarıyor. Bu, doğru orantının kuralıdır. Burada boyacı sayısı artınca süre azalır, bu yüzden süre inmelidir. Hesaplamadan önce cevabın daha büyük mü yoksa daha küçük mü olması gerektiğini sözle söyleyin. Sonra sabit çarpımı bulun: $4 \times 6 = 24$ ve $24 \div 8 = 3$ saat.
:::

::: check chk:ivp-product
1. $x$ ve $y$ nicelikleri ters orantılıdır ve $x = 6$ iken $y = 8$'dir. $x = 4$, $x = 12$ ve $x = 16$ iken $y$'yi bulun.
2. Bir araba, 80 km/sa hızla yaptığı yolculukta 3 saat harcıyor. 60 km/sa hızla ne kadar sürer? Sabit çarpım kaçtır ve hikâyede ne anlama gelir?
3. 3'e 8 karelik bir dikdörtgen çizin. Onu kesin ve parçaları birleştirerek 6'ya 4'lük bir dikdörtgen yapın. Bu, bu kısımdaki hangi kuralı gösterir?
:::

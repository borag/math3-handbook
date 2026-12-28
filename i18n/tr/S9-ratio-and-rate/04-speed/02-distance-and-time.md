---
title: Yol, hız ve zaman
source: content/S9-ratio-and-rate/04-speed/02-distance-and-time.md
source_hash: "75f4244a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tren sabit 90 km/sa hızla gidiyor. 3 saatte ne kadar yol alır? 450 km için ne kadar zamana ihtiyacı var? Her soru yol, hız ve zaman niceliklerinden ikisini verir ve üçüncüsünü sorar. Bu kısımda üçünü de tekrar eden gruplardan bulacaksınız.

## Üç bağıntı

Sabit hızla yapılan bir yolculuğu, her saat için bir kutu olan eşit kutulardan bir şerit gibi düşünün. Her kutu bir saatlik yolu taşır ve bu yol hızdır. @fig:spd-three-facts (a), 60 km/sa hızla 3 saatlik bir yolculuğu gösteriyor: 60 km'lik üç kutu.

::: figure fig:spd-three-facts {fig=s9-spd-three-facts width=1}
(a) 60 km/sa hızla 3 saatlik bir yolculuk, her saat için bir tane olmak üzere üç eşit kutu olarak. Bütün şerit $3 \times 60 = 180$ km eder. (b) Üç bağıntı için bir anımsatıcı. Bulmak istediğiniz niceliği kapatın, öbür ikisi onu nasıl bulacağınızı gösterir.
:::

Şerit üç bağıntıyı aynı anda gösterir. Bütün şerit yoldur. Her kutu hızdır. Kutu sayısı zamandır.

::: proposition prop:spd-three-facts (Yol, hız ve zaman)
Sabit hızla yapılan bir yolculukta, hızın birimleri yolun ve zamanın birimleriyle uyumluysa:

$$ \begin{gathered} \text{yol} = \text{hız} \times \text{zaman}, \\ \text{zaman} = \text{yol} \div \text{hız}, \\ \text{hız} = \text{yol} \div \text{zaman}. \end{gathered} $$
:::

::: proof
Önce 3 gibi doğal sayıda saati alalım. Her saat, 1 saatlik ve kilometre cinsinden hız kadar bir gruptur. Bu yüzden 3 saat hızdan 3 grup verir, yani $3 \times$ hız eder (@prop:rat-groups). Bir saatin bir parçası için eşit sürelerin eşit yollar verdiği bilgisini kullanırız. Yarım saat, bir saatin iki eşit yarısından biridir, bu yüzden yolu hızın yarısıdır. 2.5 saatlik süre 2 saat ile yarım saattir, bu yüzden yolu hızdan 2 grup ile yarım gruptur, yani $2.5 \times$ hız eder. Demek ki yol, hız çarpı zamandır.

Öbür iki bağıntı şeritten çıkar. Zamanı bulmak için hız kadar kaç kutunun yolu doldurduğunu sorarız. Bu, “kaç grup” anlamındaki bölmedir: zaman, yolun hıza bölümüdür. Hızı bulmak için yolu saatlere eşit olarak paylaştırırız. Bu, “her grupta ne kadar” anlamındaki bölmedir: hız, yolun zamana bölümüdür. Her durumda bölme, ilk bağıntıdaki çarpmanın ters işlemidir.
:::

Birimler uyumlu olmalıdır, çünkü 60 km/sa her saatte 60 km demektir: saat cinsinden bir zamanla çarpılır, dakika cinsinden bir zamanla değil. Zaman dakika cinsindeyse önce saate çevirin.

@fig:spd-three-facts (b) içindeki üçgen üç bağıntıyı tek bir resimde toplar. Bulmak istediğiniz niceliği kapatın. Yolu kapatırsanız hızı zamanın yanında görürsünüz: çarpın. Zamanı ya da hızı kapatırsanız yolu öbürünün üstünde görürsünüz: bölün. Üçgen yalnızca bir anımsama yoludur. Asıl neden kutulardan oluşan şerittir. Üçgeni unutursanız birkaç kutu çizin ve sorun: bir kutu nedir, kaç kutu var, bütün şerit nedir?

::: example ex:spd-three-uses (Tren)
Tren sabit 90 km/sa hızla gidiyor.

- 3 saatte $90 \times 3 = 270$ km yol alır.
- 450 km için $450 \div 90 = 5$ saate ihtiyacı vardır, çünkü 90 km'lik 5 kutu 450 km'yi doldurur.
- 2.5 saatte $90 \times 2.5 = 225$ km yol alır: 90 km'lik iki kutu ve 45 km'lik yarım kutu.
- İkinci bir tren 2 saatte 150 km gidiyor. Hızı $150 \div 2 = 75$ km/sa'tir, yani 90 km/sa değildir.
:::

::: example ex:spd-not-steady (Hızı sabit olmayan bir yolculuk)
Bir otobüs, çok duraklı bir kasabadan geçerek ilk saatinde 30 km gidiyor. İkinci saatinde ana yolda 80 km gidiyor. Yolculuk 2 saatte 110 km. Otobüs ilk yarım saatte ne kadar yol aldı?

@prop:spd-three-facts içindeki bağıntılar buna cevap vermez. Bunlar sabit hız ister, yani her saatin aynı büyüklükte bir kutu olmasını. Burada iki kutu 30 km ve 80 km'dir, bu yüzden şerit eşit kutulardan oluşmaz. $110 \div 2 = 55$ km/sa bölmesi bir sayı verir ama otobüs iki saatin hiçbirinde 55 km gitmedi ve $55 \times 0.5 = 27.5$ km ilk yarım saatin yolu değildir. Otobüs o sürenin 10 dakikasında bir durakta beklemiş olabilir. 55 km/sa sayısı yolculuğun ortalama hızıdır ve @sec:average-speed bunu açıklar.
:::

## Saat ve dakika

Gerçek süreler çoğu zaman 1 saat 30 dakika gibi saat ve dakika cinsindendir. Hız km/sa cinsindeyse zaman saat cinsinden olmalıdır. @fig:spd-time-line dakikaları ve saatleri bir çift sayı doğrusu olarak gösteriyor.

::: figure fig:spd-time-line {fig=s9-spd-time-line width=1}
Üst doğruda dakikalar, alt doğruda saatler. 60 dakika 1 saattir, bu yüzden 20 dakika bir saatin $\tfrac{1}{3}$'idir, 30 dakika 0.5 saattir ve 90 dakika 1.5 saattir.
:::

Dakikayı saat olarak yazmak için dakikayı 60'a bölün. Böylece 45 dakika, $\tfrac{45}{60} = \tfrac{3}{4}$ saat, yani 0.75 saat eder. Ama 20 dakika, $\tfrac{20}{60} = \tfrac{1}{3}$ saat eder ve bu ondalık gösterim sonlanmaz: 0.3333 saat, 3'ler sürüp gider. Böyle bir süreyi kesir olarak tutun.

::: example ex:spd-minutes (Dakika cinsinden süreler)
- Bir otobüs 45 km/sa hızla 20 dakika gidiyor. Süre $\tfrac{1}{3}$ saattir, bu yüzden yol $45 \div 3 = 15$ km'dir.
- Bir araba 80 km/sa hızla 1 saat 15 dakika gidiyor. Süre $1 + \tfrac{15}{60} = 1.25$ saattir, bu yüzden yol $80 \times 1.25 = 100$ km'dir.
:::

Tersine, saati dakikaya çevirmek için 60 ile çarpın. 0.4 saatlik süre $0.4 \times 60 = 24$ dakikadır. 2.25 saatlik süre 2 saat ile $0.25 \times 60 = 15$ dakikadır, yani 2 saat 15 dakikadır.

::: example ex:spd-how-long (Ne kadar sürer?)
Mai'nin teyzesi bir göle sabit 90 km/sa hızla 75 km gidiyor. Yolculuk saat ve dakika olarak ne kadar sürer?

Adım 1. Bağıntıyı seçin. Yolu ve hızı biliyorsunuz, zamanı istiyorsunuz: zaman $=$ yol $\div$ hız.

Adım 2. Uyumlu birimlerle bölün. Hız km/sa, yol km cinsinden olduğu için zaman saat cinsinden çıkar: $75 \div 90 = \tfrac{75}{90} = \tfrac{5}{6}$ saat.

Adım 3. Saati dakikaya çevirin. 60 ile çarpın: $\tfrac{5}{6} \times 60 = 50$ dakika.

Adım 4. İlk bağıntıyla kontrol edin. $\tfrac{5}{6}$ saat olan 50 dakikada araba $90 \times \tfrac{5}{6} = 75$ km gider. Yolculuk 50 dakika sürer.
:::

::: pitfall pit:spd-one-thirty (1 saat 30 dakika, 1.30 saat değildir)
130 km'lik bir yolculuk 1 saat 30 dakika sürer. Leo 1.30 saat yazıyor ve hızı $130 \div 1.3 = 100$ km/sa buluyor. Ama 1.30 saat ile 1.3 saat aynı sayıdır ve 0.3 saat, $0.3 \times 60 = 18$ dakikadır. Yani 1.3 saat, 1 saat 18 dakika eder. Noktadan sonraki rakamlar bir saatin onda birlerini ve yüzde birlerini sayar, dakikaları değil. Otuz dakika yarım saattir, bu yüzden 1 saat 30 dakika, 1.5 saat eder ve hız $130 \div 1.5 \approx 86.7$ km/sa olur.
:::

::: check chk:spd-distance-time
1. Bir gemi sabit 24 km/sa hızla 5 saat gidiyor. Ne kadar yol alır?
2. Bir bisikletli 18 km/sa sabit hızla 54 km gidiyor. Ne kadar zaman harcar?
3. 1 saat 45 dakika ve 40 dakika sürelerini saat olarak yazın.
4. Bir araba sabit hızla 2 saat 30 dakika içinde 210 km gidiyor. Hızını bulun.
5. Bir hesap makinesi bir yolculuğun 3.2 saat sürdüğünü söylüyor. Süreyi saat ve dakika olarak yazın.
:::

---
title: Bir depremin büyüklüğü
source: content/S18-exponentials-and-logarithms/11-log-scales/04-lsc-earthquakes.md
source_hash: "6c0b2408"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sismograf, yerin sarsıntısını dalgalı bir çizgi olarak çizer. Küçük bir deprem aletin kalemini milimetreden daha az oynatır. Aynı uzaklıktaki büyük bir deprem ise kalemi öyle uzağa oynatır ki çizgi kâğıdın dışına çıkar. 1935'te Charles Richter, Pasadena'daki sismoloji laboratuvarında, Güney Kaliforniya'daki her deprem için büyüklüğünü gösteren tek bir sayı istedi [@richter1935]. Ölçtüğü genlikler birçok büyüklük mertebesini kapsıyordu, bu yüzden onların logaritmasını kullandı.

## Richter'in tanımı

Richter tek tür bir sismograf kullandı ve her okumayı depremin merkez üssünden 100 km uzaklığa göre düzeltti. Ölçeğini bu uzaklık için yazıyoruz.

::: definition def:lsc-magnitude (Bir depremin büyüklüğü)
$A$, bir depremin merkez üssünden 100 km uzaktaki standart bir sismografın çizdiği en büyük genlik olsun ve milimetre cinsinden verilsin. Bir **depremin büyüklüğü** şudur:
$$ M = \log \frac{A}{A_0}, \qquad A_0 = 0.001\ \mathrm{mm}. $$
:::

100 km uzaklıkta kalemi 1 mm oynatan bir depremin büyüklüğü $\log \frac{1}{0.001} = \log 1000 = 3$ olur. 10 mm oynatanın büyüklüğü 4 olur. @fig:lsc-seismogram iki kaydı aynı ölçekte gösteriyor. Başka uzaklıklar için sismolog $A$ değerini bir tabloyla düzeltir, çünkü dalgalar yolda zayıflar.

::: figure fig:lsc-seismogram {fig=s18-lsc-seismogram width=1}
Merkez üssünden 100 km uzakta aynı ölçekte çizilmiş iki kayıt. (a) En büyük genlik 1 mm'dir, yani $M = 3$. (b) En büyük genlik 10 mm'dir, yani $M = 4$.
:::

::: proposition prop:lsc-amplitude (Büyüklük 1 artınca genlik 10 katına çıkar)
İki depremin büyüklükleri $M_1$ ve $M_2$, 100 km'deki genlikleri $A_1$ ve $A_2$ olsun. O zaman şu eşitlikler geçerlidir:
$$ M_1 - M_2 = \log \frac{A_1}{A_2}, \qquad \frac{A_1}{A_2} = 10^{M_1 - M_2}. $$
Yani büyüklükteki her 1'lik adım genliği 10 ile çarpar.
:::

::: proof
Bölüm kuralına (@thm:logl-quotient) göre $M_1 - M_2 = (\log A_1 - \log A_0) - (\log A_2 - \log A_0) = \log A_1 - \log A_2 = \log \frac{A_1}{A_2}$ olur. İkinci formül @prop:logd-cancel ile çıkar.
:::

Referans değeri $A_0$ farkın içinde kaybolur. Büyüklük negatif olabilir: 100 km'de $A = 0.0001$ mm olan çok küçük bir sarsıntının büyüklüğü $M = -1$'dir. Formüle göre büyüklüğün bir üst sınırı yoktur, ama yer kabuğundaki fayların boyutu buna bir sınır koyar. Kaydedilmiş en büyük deprem, 1960'ta Şili'de olmuştur ve büyüklüğü yaklaşık 9.5'tir.

::: pitfall pit:lsc-twice
“8 büyüklüğündeki bir deprem 4 büyüklüğündekinin iki katı güçlüdür.” Hayır. Fark 4 adımdır, bu yüzden birincinin genliği ikincinin genliğinin $10^4 = 10\,000$ katıdır. Logaritmik bir ölçekte “büyüklük 2 katı ise deprem de 2 katı güçlüdür” gibi cümleler kurulamaz.
:::

## Bir depremin enerjisi

Genlik her şeyi anlatmaz. Büyük bir deprem daha uzun süre ve daha geniş bir alanda da sarsar. 1950'lerde Beno Gutenberg ve Richter, büyüklüğü dalgaların $E$ enerjisine bağladı [@gutenberg1956]. Joule cinsinden bağıntıları yaklaşık olarak şudur:
$$ \log E = 1.5 M + 4.8. $$

::: proposition prop:lsc-energy (Büyüklük 1 artınca enerji yaklaşık 32 katına çıkar)
İki depremin büyüklükleri $M_1$ ve $M_2$ ise enerjilerinin oranı şudur:
$$ \frac{E_1}{E_2} = 10^{1.5 (M_1 - M_2)}. $$
Büyüklükteki bir adım enerjiyi $10^{1.5} \approx 31.6$ ile, iki adım $10^3 = 1000$ ile çarpar.
:::

::: proof
İki bağıntıyı birbirinden çıkarın: $\log E_1 - \log E_2 = 1.5 M_1 - 1.5 M_2$. Bölüm kuralına göre $\log \frac{E_1}{E_2} = 1.5 (M_1 - M_2)$ olur ve @prop:logd-cancel oranı verir. Son olarak $10^{1.5} = 10\sqrt{10} \approx 31.6$.
:::

Demek ki büyüklük 1 artınca enerji yaklaşık 32 katına, 2 artınca yaklaşık $32 \cdot 32 \approx 1000$ katına çıkar. @fig:lsc-energy bu çarpanları bloklarla çiziyor.

::: figure fig:lsc-energy {fig=s18-lsc-energy width=0.7}
Bir depremin enerjisi bloklarla. $M$ büyüklüğü için bir blok, $M + 1$ için 32 blok, $M + 2$ için $32 \cdot 32 = 1024$ blok, yani yaklaşık 1000 blok.
:::

::: example ex:lsc-japan-haiti (Japonya ve Haiti)
Ocak 2010'daki Haiti depreminin büyüklüğü 7.0'dı. Mart 2011'de Japonya açıklarındaki deprem ilk olarak 9.0 büyüklüğünde bildirildi. Bu değerlerle ikisini karşılaştırın. (USGS kataloğu şimdi Japonya için 9.1 veriyor [@usgs2026].)

Fark 2'dir. @prop:lsc-amplitude önermesine göre genlik oranı $10^2 = 100$, @prop:lsc-energy önermesine göre enerji oranı $10^3 = 1000$'dir. Bazı kitaplar Japonya depreminin “100 kat daha güçlü” olduğunu söyler [@abramson2021]. Bu genlik için doğrudur, enerji ise yaklaşık 1000 katıydı. İki depremi karşılaştırırken hangi oranı kastettiğinizi söyleyin.
:::

::: example ex:lsc-magnitude-6 (6 büyüklüğünde bir deprem)
6 büyüklüğündeki bir depremin enerjisini bulun.

Bağıntı $\log E = 1.5 \cdot 6 + 4.8 = 13.8$ verir, yani $E = 10^{13.8} \approx 6.3 \cdot 10^{13}$ joule olur. Bu, 1945'te Hiroşima'yı yok eden atom bombasının enerjisine yakındır. Bombanın enerjisi yaklaşık 15 kiloton TNT'ye, yani $6.3 \cdot 10^{13}$ joule'e eşdeğerdi [@malik1985]. 9 büyüklüğündeki bir depremin enerjisi bunun $10^{4.5} \approx 32\,000$ katıdır.
:::

Enerji kuralı bize şunu da söyler: enerjiyi iki katına çıkarmak büyüklüğe yalnızca $\frac{\log 2}{1.5} \approx 0.2$ ekler. Bu yüzden bir haberin büyüklüğü 6.8'den 7.0'a çıkarması, enerjinin ilk tahminin yaklaşık iki katı olduğunu söyler.

## Dünya ne sıklıkla sarsılır

Küçük depremler sık, büyük depremler nadirdir. @fig:lsc-count, bütün Dünya için bir yıldaki yuvarlatılmış sayıları gösteriyor. Bölüm 10'daki gibi bir [[semi-log-graph|yarı logaritmik grafiktir]]: düşey eksen logaritmik bir ölçektir. Noktalar bir doğruya yakındır: büyüklük 1 artınca depremlerin sayısı yaklaşık onda birine iner.

::: figure fig:lsc-count {fig=s18-lsc-count width=0.9}
Bütün Dünya'da yılda olan depremler, 1990 ile 2019 yıllarının yuvarlatılmış ortalamaları [@usgs2026]. Büyüklüğü 5 ile 5.9 arasında olan yaklaşık 1500, 6 ile 6.9 arasında olan yaklaşık 140 deprem vardır. Büyüklüğü 7 ile 7.9 arasında olan yaklaşık 14, 8 ya da daha büyük olan yaklaşık 1 deprem vardır. Düşey eksen logaritmiktir.
:::

Richter ölçeği en büyük depremler için işlemez. Yaklaşık 7'den büyük depremlerde bu ölçek doyar: enerji çok artsa bile okunan büyüklük neredeyse hiç artmaz. 1979'da Thomas Hanks ve Hiroo Kanamori, fayın boyutundan ve fay boyunca olan kaymadan hesaplanan moment büyüklüğünü tanımladı [@hanks1979]. Bu da bir logaritmadır ve orta büyüklükteki depremlerde Richter ölçeğiyle uyuşur. Haberler bugün bu büyüklüğü bildirir.

::: check chk:lsc-earthquakes
1. 100 km uzaktaki standart bir sismograf 25 mm genlik çiziyor. Büyüklüğü bulun.
2. 5.5 büyüklüğündeki bir depremi 3.5 büyüklüğündekiyle genlik ve enerji bakımından karşılaştırın.
3. 6 büyüklüğündeki kaç deprem, 7 büyüklüğündeki bir depremin enerjisini verir?
4. Enerji 10 ile çarpıldığında büyüklük ne kadar artar?
:::

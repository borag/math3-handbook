---
title: Yıldızlar ve müzik
source: content/S18-exponentials-and-logarithms/11-log-scales/05-lsc-stars-music.md
source_hash: "9689d913"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki logaritmik ölçek daha var ve ikisi de desibelden çok daha eskidir. Gökbilimciler yıldızları yaklaşık iki bin yıldır parlaklıklarına göre sıralıyor, müzisyenler de gamlarını frekans oranlarından kuruyor. İkisi de logaritma kullanır ve ikisi de logaritmanın tabanının ve ölçeğin yönünün birer seçim olduğunu gösterir.

## Yıldızların kadirleri

Eski gökbilimciler gözle görülen yıldızları altı sınıfa ayırdı. En parlak yıldızlar birinci kadirden, en sönük yıldızlar altıncı kadirdendi. Göz parlaklığı, kulağın sesi değerlendirdiği gibi, oranlarla değerlendirir. Bu yüzden eşit kadir adımları kabaca eşit parlaklık çarpanlarıydı. 1856'da Norman Pogson yıldızları aletlerle ölçtü ve sayılarla yazılan açık bir kural önerdi: beş kadir adımı, parlaklıkta 100 çarpanıdır [@pogson1856].

$F_1$ ve $F_2$ iki yıldızın parlaklığı olsun. Parlaklığı, ışıklarının Dünya'da bir metrekareye ulaşan gücü olarak ölçelim. $m_1$ ve $m_2$ de bu yıldızların kadirleri olsun. Pogson kuralı şudur:
$$ m_1 - m_2 = -2.5 \log \frac{F_1}{F_2}, \qquad \frac{F_1}{F_2} = 10^{-0.4 (m_1 - m_2)}. $$
Eksi işareti ölçeği tersine çalıştırır: daha parlak bir yıldızın kadiri daha küçüktür. $m_1 - m_2 = -5$ için oran $10^{2} = 100$ olur, Pogson'ın istediği de budur.

::: proposition prop:lsc-pogson (Pogson oranı)
Bir yıldız ötekinden bir kadir daha parlaksa, ondan Dünya'ya ulaşan ışık, ötekinden ulaşanın $100^{1/5} = 10^{0.4} \approx 2.512$ katıdır.
:::

::: proof
Kuralda $m_1 - m_2 = -1$ yazın: üs kurallarına göre $\frac{F_1}{F_2} = 10^{0.4} = (10^2)^{1/5} = 100^{1/5}$ bulunur. Hesap makinesi $10^{0.4} \approx 2.512$ verir.
:::

Böylece altıncı kadirden birinci kadire giden zincir $1, 2.51, 6.31, 15.8, 39.8, 100$ olur. Ölçek eski uçlarının ötesine de uzanır. Gökyüzündeki en parlak cisimlerin kadirleri negatiftir; @fig:lsc-stars bunu gösteriyor.

::: figure fig:lsc-stars {fig=s18-lsc-stars width=1}
Gökyüzündeki bazı cisimlerin Dünya'dan görülen yuvarlatılmış kadirleri. Daha parlak cisimler solda. Karanlık bir gecede gözle görülen en sönük yıldızların kadiri yaklaşık 6'dır.
:::

::: example ex:lsc-sun-moon (Güneş ve dolunay)
Güneş'in kadiri $-26.7$, dolunayın kadiri $-12.7$. Güneş'in parlaklığı, dolunayın parlaklığının kaç katıdır?

Fark $m_1 - m_2 = -26.7 - (-12.7) = -14$ olur. Oran $10^{0.4 \cdot 14} = 10^{5.6} \approx 400\,000$ bulunur.
:::

::: pitfall pit:lsc-backwards
Yıldız ölçeğinde büyük sayı daha sönük yıldız demektir. Kadiri $-1.5$ olan Sirius'un parlaklığı, kadiri $2.0$ olan Kutup Yıldızı'nın parlaklığının $10^{0.4 \cdot 3.5} \approx 25$ katıdır. Eksi işaretini unutursanız $\frac{1}{25}$ çarpanını bulursunuz ve Kutup Yıldızı daha parlak görünür.
:::

## Yarım sesler ve sentler

Bir müzik notası, $f$ frekanslı bir titreşimdir ve frekans hertz (saniyedeki titreşim sayısı) cinsinden verilir. Orkestra 440 Hz'lik la (A4) notasına göre akort edilir. Bir oktav yukarıdaki la (A5) notasının frekansı bunun iki katıdır, yani 880 Hz. Bugünün piyanoları oktavı 12 eşit yarım sese böler. Burada eşit, oranları eşit demektir, çünkü kulak frekans oranlarını değerlendirir: her yarım ses frekansı $2^{1/12} \approx 1.0595$ ile çarpar. @fig:lsc-semitones, bu iki la notası arasındaki, ikisi de dâhil, 13 notayı gösteriyor. Hertz cinsinden adımları yaklaşık 26'dan yaklaşık 49'a büyür ama kulağa eşit gelir.

::: figure fig:lsc-semitones {fig=s18-lsc-semitones width=0.85}
440 Hz'lik la (A4) notasının $n$ yarım ses üstündeki notanın $f = 440 \cdot 2^{n/12}$ Hz frekansı. $n$'deki eşit adımlar $f$'yi $2^{1/12}$ ile çarpar. Düşey eksen 400'den başlar.
:::

Buna göre $f_1$ frekansından $f_2$ frekansına kadar yarım ses sayısı şudur:
$$ n = 12 \log_2 \frac{f_2}{f_1} = 12 \, \frac{\log(f_2/f_1)}{\log 2}, $$
burada ikinci eşitlik [[change-of-base|taban değiştirmeden]] gelir. Müzisyenler her yarım sesi 100 sente böler. Bu yüzden oktav 1200 sent eder ve $f_1$'den $f_2$'ye aralık $1200 \log_2 \frac{f_2}{f_1}$ sent eder. Bu, tabanı 2 olan desibel benzeri bir ölçektir: 2 çarpanı 12 yarım sestir, tıpkı 10 çarpanının 10 dB olması gibi.

::: example ex:lsc-piano (Bir piyanonun aralığı)
Bir piyanonun en pest notası 27.5 Hz, en tiz notası yaklaşık 4186 Hz'dir. Aralarında kaç yarım ses ve kaç oktav vardır?

$12 \log_2 \frac{4186}{27.5} = 12 \cdot \frac{\log 152.2}{\log 2} \approx 12 \cdot 7.25 = 87$ hesaplanır. Demek ki aralık 87 yarım ses, yani yaklaşık 7.25 oktavdır. Piyanoda $87 + 1 = 88$ nota vardır.
:::

Bölüm 7'de $\log_2 3$ sayısının irrasyonel olduğunu ispatlamıştık (@prop:logd-irrational). Bu yüzden eşit yarım seslerle saf beşli ($\frac32$) tam olarak elde edilemez. Sent cinsinden saf beşli $1200 \log_2 1.5 \approx 701.96$, piyanonun beşlisi ise 700'dür. Yaklaşık 2 sentlik fark, çoğu dinleyicinin fark edemeyeceği kadar küçüktür.

## Hepsinin ortak yanı

Bu bölümdeki bütün ölçekler bir oranı logaritmasıyla ölçer. Hepsinde sabit bir sayı eklemek, niceliği sabit bir çarpanla çarpar. Düzey 10 dB artınca güç 10 katına çıkar; pH 1 artınca derişim onda birine iner. Depremin büyüklüğü 1 artınca genlik 10 katına çıkar. Kadir 1 artınca parlaklık $\frac{1}{2.512}$ ile, bir yarım ses yukarı çıkınca frekans $2^{1/12}$ ile çarpılır. Her ölçeğin sıfırı seçilmiş bir referans değeridir.

::: check chk:lsc-stars-music
1. Vega'nın kadiri 0, bir yıldızın kadiri 5. Hangisi daha parlaktır? Onun parlaklığı ötekinin parlaklığının kaç katıdır?
2. Venüs'ün kadiri $-4.6$ olabilir. Onu kadiri $-1.5$ olan Sirius ile karşılaştırın.
3. 440 Hz'ten 660 Hz'e kaç yarım ses vardır?
4. 440 Hz'in 3 yarım ses üstündeki frekans kaçtır?
:::

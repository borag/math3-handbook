---
title: "Dalgalar: sinüs ve kosinüs grafikleri"
source: content/S19-trigonometry/07-waves/index.md
source_hash: "6ab1c165"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'teki dönme dolabın yarıçapı 10 m, merkezi de yerden 12 m yüksekliktedir. Dolap 8 dakikada bir tam dönüş yapsın. Bir koltuk merkezle aynı yükseklikten başlar ve yukarı çıkar. $t$ dakika sonra dolap bir tam dönüşün $\frac{t}{8}$ kadarını döner. Bu, radyan cinsinden $\frac{2\pi t}{8} = \frac{\pi t}{4}$ açısıdır. Bölüm 5'e göre koltuğun o andaki yüksekliği, metre cinsinden, şudur:
$$ h(t) = 12 + 10\sin\frac{\pi t}{4} $$
@fig:wav-opening içindeki resim bu yüksekliği ilk 16 dakika için gösteriyor.

::: figure fig:wav-opening {fig=s19-wav-opening width=0.85}
Dolaptaki bir koltuğun yüksekliği. 12 m'den 22 m'ye çıkar, 2 m'ye düşer ve 8 dakikada yeniden 12 m'ye gelir. Sonra aynı dalga tekrarlanır.
:::

Grafik bir dalgadır. Her 8 dakikada bir tekrarlanır, $h = 12$ doğrusunun 10 m yukarısına ve aşağısına salınır ve $y = \sin x$ grafiğiyle aynı biçimdedir. Bu bölümde sinüsün, kosinüsün ve tanjantın grafiklerini çizeceğiz ve özelliklerini ispatlayacağız. Sonra S17'deki gibi sinüsün grafiğini uzatıp öteleyeceğiz ve bu türden her dalgayı elde edeceğiz. Bu biçimdeki dalgalar gelgitleri, gündüz süresini, sesi ve alternatif akımı anlatır.

::: note {for=teachers}
Kısım 1, $y = \sin x$ ve $y = \cos x$ grafiklerini birim çemberden çizer, periyodik fonksiyonları tanımlar ve $2\pi$'nin en küçük periyot olduğunu, değerlerin $[-1, 1]$ aralığını doldurduğunu ispatlar. Kısım 2, genliği $|A|$ ve periyodu $\frac{2\pi}{B}$ olan $y = A\sin Bx$ fonksiyonunu inceler. Kısım 3 ötelemeleri ekler ve bir grafikten formül okur. Kısım 4 tanjantı çizer ve düşey asimptotları S17'deki tanımla ispatlar. Kısım 5 verilerden modeller kurar. En sık görülen hata $\sin(Bx - c)$ ifadesinin faz kaymasıdır: grafik $c$ kadar değil, $\frac{c}{B}$ kadar kayar. Öğrencilerden her formülü grafiğin iki noktasında kontrol etmelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $y = \sin x$, $y = \cos x$ ve $y = \tan x$ grafiklerini çizmek ve bunlardan sıfırları, en büyük ve en küçük değerleri, artan oldukları aralıkları okumak;
2. periyodik fonksiyonun ve periyodun ne olduğunu açıklamak ve sinüsün periyodunun $2\pi$ olduğunu ispatlamak;
3. $y = A\sin\big(B(x - h)\big) + D$ fonksiyonunun genliğini, periyodunu, orta çizgisini ve faz kaymasını bulmak ve grafiğini çizmek;
4. bir dalga için formülü grafiğinden ya da bir veri tablosundan bulmak;
5. $x = \frac{\pi}{2} + k\pi$ doğrularının tanjant grafiğinin düşey asimptotları olduğunu ispatlamak.

## Başlamadan önce

Bölüm 6'dan bir gerçek sayının sinüsüne, kosinüsüne ve tanjantına (@def:rad-trig), $t + 2k\pi$ için kurallara (@prop:rad-repeat) ve @prop:rad-symmetry içindeki simetri kurallarına ihtiyacınız var. Bölüm 1'den @prop:rtt-increasing gerekir: dar açılarda daha büyük bir açının sinüsü ve tanjantı da daha büyüktür. S17'den grafiklerin dönüşümleri (@thm:tr-horizontal, @thm:tr-vertical-stretch, @thm:tr-horizontal-stretch, @thm:tr-combined), [[odd-function|tek]] ve [[even-function|çift]] fonksiyonlar (@def:eo-odd, @def:eo-even) ve düşey asimptotlar (@def:rfn-vertical) gerekir.

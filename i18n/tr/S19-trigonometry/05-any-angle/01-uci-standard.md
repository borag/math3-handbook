---
title: "Dönen açılar"
source: content/S19-trigonometry/05-any-angle/01-uci-standard.md
source_hash: "c5a46aa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir saatin yelkovanı bir saatte $360^\circ$, iki saatte $720^\circ$ döner. Çeyrek tur geri çevirdiğiniz bir vida ters yönde $90^\circ$ döner. Bu örneklerde açı, yönü olan bir dönme miktarıdır. Bir üçgenin açısı hiçbir zaman $180^\circ$'den büyük olmaz ama dönme miktarının bir sınırı yoktur. Bu kısımda böyle açıları koordinat düzlemine yerleştiririz.

## Standart konum

Her açıyı sabit bir ışından ölçeriz: pozitif $x$ ekseninden. Orijinden çıkıp orijin etrafında dönen bir ışın, bu ışının üzerinde başlar ve başka bir ışının üzerinde durur.

::: definition def:uci-standard (Standart konumdaki açı)
Köşesi orijin $O$ olan ve pozitif $x$ ekseninden başlayan açı **standart konum**dadır. Pozitif $x$ ekseni açının başlangıç kenarıdır. Dönmenin durduğu ışın bitiş kenarıdır. Pozitif açı saat yönünün tersine, negatif açı saat yönüne döner. Yönü böyle belirtilmiş açıya yönlü açı denir.
:::

İşaret kuralı S12'deki kuraldır: pozitif bir açıyla dönme saat yönünün tersinedir (@def:mov-turn). @fig:uci-standard standart konumda üç açı gösteriyor. $120^\circ$ açısı saat yönünün tersine döner, pozitif $y$ eksenini geçer ve ikinci bölgede durur. $-45^\circ$ açısı saat yönüne döner ve dördüncü bölgede durur. $405^\circ$ açısı bir tam dönüş yapar, sonra $45^\circ$ daha döner.

::: figure fig:uci-standard {fig=s19-uci-standard width=1}
Standart konumda üç açı: (a) $120^\circ$, (b) $-45^\circ$, (c) $405^\circ = 360^\circ + 45^\circ$. Başlangıç kenarı pozitif $x$ eksenidir ve ok, bitiş kenarına doğru dönmeyi gösterir.
:::

Standart konumdaki bir açının bitiş kenarı bir bölgedeyse açı o bölgede bulunur. Yani $120^\circ$ ikinci bölgede, $-45^\circ$ dördüncü bölgede bulunur. Bitiş kenarı bir eksen üzerindeyse, yani $0^\circ$, $90^\circ$, $180^\circ$ ve $270^\circ$ için, açı hiçbir bölgede değildir. Bu açılara eksen açıları deriz.

## Bitiş kenarı aynı olan açılar

$45^\circ$ ve $405^\circ$ açıları aynı ışının üzerinde durur. $-45^\circ$ ve $315^\circ$ açıları da öyledir: $45^\circ$ saat yönünde dönmek, $315^\circ$ saat yönünün tersine dönmekle aynı yerde biter, çünkü $45 + 315 = 360$. Bitiş kenarı aynı olan açılardan yalnızca biri $0^\circ \le \theta < 360^\circ$ koşulunu sağlar. Bu $\theta$ değerine açının esas ölçüsü denir: $405^\circ$ açısının esas ölçüsü $45^\circ$, $-45^\circ$ açısının esas ölçüsü $315^\circ$'dir.

::: definition def:uci-coterminal (Esas ölçüleri eşit açılar)
Standart konumdaki iki açının bitiş kenarı aynıysa bu açılar **esas ölçüleri eşit açılar**dır.
:::

::: proposition prop:uci-coterminal (Esas ölçüleri eşit açıların farkı tam dönüşlerdir)
$\alpha$ ve $\beta$ açılarının esas ölçüleri, ancak ve ancak bir $k$ tam sayısı için $\beta = \alpha + k \cdot 360^\circ$ ise eşittir.
:::

::: proof
$360^\circ$ ya da $-360^\circ$ ile bir tam dönüş her ışını kendisine geri getirir. Bu yüzden $\beta = \alpha + k \cdot 360^\circ$ ise $\beta$ açısı, $\alpha$ açısının ardından $|k|$ tam dönüştür ve aynı ışının üzerinde durur.

Tersine, $\alpha$ ve $\beta$ açılarının esas ölçüleri eşit olsun ve $\gamma = \beta - \alpha$ diyelim. $\alpha$ kadar dönmenin ardından $\gamma$ kadar dönmek, $\beta$ kadar dönmektir. Demek ki $\gamma$ kadar dönme, $\alpha$ açısının bitiş kenarını kendisine götürür. $\gamma$'yı 360'a kalanlı bölelim: bir $k$ tam sayısı ve $0 \le \rho < 360^\circ$ için $\gamma = k \cdot 360^\circ + \rho$. Tam dönüşler ışını oynatmaz, bu yüzden $\rho$ kadar dönme de ışını kendisine götürür. $0^\circ$ ile $360^\circ$ arasında olan (bu iki değere eşit olmayan) bir açıyla dönmek, orijinden çıkan her ışını başka bir ışına götürür. Öyleyse $\rho = 0$ ve $\beta = \alpha + k \cdot 360^\circ$.
:::

Demek ki her açı için, bitiş kenarı aynı olan ve $0^\circ \le \theta < 360^\circ$ koşulunu sağlayan tek bir $\theta$ açısı, yani tek bir esas ölçü vardır. Esas ölçüyü bulmak için sonuç bu aralığa girene kadar $360^\circ$ ekleyin ya da çıkarın.

::: example ex:uci-coterminal (Esas ölçüleri eşit açıları bulmak)
(a) $1000^\circ = 2 \cdot 360^\circ + 280^\circ$ olduğundan $1000^\circ$ ile $280^\circ$ açılarının esas ölçüleri eşittir ve dördüncü bölgededir.

(b) $-200^\circ + 360^\circ = 160^\circ$ olduğundan $-200^\circ$ açısı ikinci bölgededir.

(c) $60^\circ$ ile esas ölçüleri eşit olan açılar $\ldots, -660^\circ, -300^\circ, 60^\circ, 420^\circ, 780^\circ, \ldots$ açılarıdır. Bunlardan yalnızca $60^\circ$, $0^\circ$ ile $360^\circ$ arasındadır.
:::

::: pitfall pit:uci-negative-quadrant (Negatif açıyı yanlış bölgeye koymak)
$-120^\circ$ açısı ikinci bölgede değildir. Pozitif $x$ ekseninden saat yönüne döner, negatif $y$ eksenini geçer ve üçüncü bölgede durur. $-120^\circ$ açısının esas ölçüsü $-120^\circ + 360^\circ = 240^\circ$'dir. Bu da bunu doğrular. Bölgeyi söylemeden önce dönmeyi çizin.
:::

## Dönmek ve saymak

Standart konumdaki bir açı, bitiş kenarından fazlasını kaydeder. @fig:uci-opening içindeki dönme dolap $30^\circ$ ya da $390^\circ$ döner ve koltuk aynı yerde durur. Ama ikinci durumda koltuk bir tur daha atmıştır. Koltuğun konumu için yalnızca bitiş kenarı önemlidir. Bu yüzden bu bölümde bitiş kenarının bir noktasına bağlı olan her şey, örneğin sinüs ve kosinüs, esas ölçüleri eşit açılarda aynı değeri alır.

::: example ex:uci-clock (Yelkovan)
Saat tam 3'te saatin yelkovanı 12'yi gösterir. Saatin merkezini orijine, 3'ü pozitif $x$ eksenine koyarız, böylece yelkovan $90^\circ$ açısıyla başlar. Bir dakikada saat yönüne $6^\circ$ döner, yani $-6^\circ$ kadar. Saat 3'ü 25 geçe $-150^\circ$ dönmüştür ve $90^\circ - 150^\circ = -60^\circ$ konumunda durur. Bu açı dördüncü bölgededir ve yelkovan 5'i gösterir. Saat 5'i 25 geçe iki tam dönüş daha yapmıştır, toplamda $-870^\circ$ dönmüştür ve yine 5'i gösterir.
:::

::: check chk:uci-standard
1. Her açı hangi bölgededir: $200^\circ$, $-30^\circ$, $480^\circ$, $-400^\circ$?
2. $-1000^\circ$ açısının esas ölçüsünü bulun.
3. $-75^\circ$ ve $645^\circ$ açılarının esas ölçüleri eşit midir? Nedenini açıklayın.
:::

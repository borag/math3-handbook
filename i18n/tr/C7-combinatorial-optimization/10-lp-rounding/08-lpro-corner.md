---
title: "Bir köşede az kesir"
source: content/C7-combinatorial-optimization/10-lp-rounding/08-lpro-corner.md
source_hash: "8da8614d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki makine dört iş yapmalı. Bir iş bir makinede çalışır ve makineler farklıdır: tabloda saatler var. Bütün işler en erken ne zaman bitebilir?

| | İş 1 | İş 2 | İş 3 | İş 4 |
| --- | ---: | ---: | ---: | ---: |
| Makine 1 | 4 | 6 | 2 | 6 |
| Makine 2 | 7 | 7 | 7 | 5 |

Genel olarak $m$ makine ve $n$ iş vardır ve $p_{ij} \ge 0$, $j$ işinin $i$ makinesindeki süresidir. Süreler tam sayıdır. Olanaksız ikilileri dışarıda bırakabiliriz, ama her işin en az bir olası makinesi vardır. Bir planın *tamamlanma süresi*, makinelerin yüklerinin en büyüğüdür ve tamamlanma süresi en küçük, yani $\operatorname{opt}$ olan bir plan istiyoruz. Bu problem NP-zordur.

## Doğru program

Bir program için ilk düşünce, yükler en çok $T$ olmak koşuluyla $T$'yi minimize etmektir. Bu çok zayıftır. $m$ makinenin her birinde $m$ saat süren bir iş $m$ eşit parçaya bölünebilir. O zaman her makine bir saat çalışır ve $T = 1$ olur, oysa iş $m$ saat gerektirir. Bir makinede $T$ saatten uzun süren bir iş, tamamlanma süresi $T$ olan bir planda orada çalışamaz. Bu yüzden böyle ikilileri yasaklarız. Verilen bir $T$ tam sayısı için şunun bir çözümünü isteriz:
$$ \sum_i x_{ij} = 1 \ \text{ her iş için: } j, \qquad \sum_j p_{ij} x_{ij} \le T \ \text{ her makine için: } i, \qquad x \ge 0 , $$ {#eq:lpro-jobs}
burada yalnızca $p_{ij} \le T$ olan ikililerin bir bilinmeyeni vardır. Tamamlanma süresi $\operatorname{opt}$ olan bir plan, $T = \operatorname{opt}$ için bir çözümdür. $T$ için bir çözüm varsa $T + 1$ için de vardır. Demek ki $T^*$, bir çözümü olan en küçük tam sayı olsun. $T^* \le \operatorname{opt}$'tur.

Bizim işlerimiz için $T^* = 9$'dur. 1 ve 3 numaralı işler 1 numaralı makineye gider. 2 ve 4 numaralı işler bölünür: $\frac14$'ü 1 numaralı, $\frac34$'ü 2 numaralı makinede. Yükler $4 + 2 + \frac14 (6 + 6) = 9$ ve $\frac34 (7 + 5) = 9$'dur. Yalnızca iki iş bölünmüştür. Bir köşe alırsak bu bir rastlantı değildir.

## Bölünmüş işlerin çizgesi

Bir $x$ çözümü için bir $B$ çizgesi çizin. Köşeleri işler ve makinelerdir; $x_{ij} > 0$ ise $ij$ bir ayrıttır. Yalnızca bir ayrıtı olan bir iş *bütündür*, iki ya da daha çok ayrıtı olan bir iş *bölünmüştür*. @fig:lpro-jobs örneğin çizgesini gösterir.

::: figure fig:lpro-jobs {fig=c7-lpro-jobs width=0.95}
(a) $T = 9$ için politop köşesinin $B$ çizgesi; makineler kare, işler dairedir. 1 ve 3 numaralı işler bütündür. Bölünmüş 2 ve 4 numaralı işler ile iki makine bir döngü oluşturur. (b) Kalın ayrıtlar, bölünmüş işleri örten bir eşlemedir. Bütün olan işlerle birlikte bu, yükleri 12 ve 7 olan bir plandır.
:::

::: lemma lem:lpro-split-jobs (Her bölünmüş iş kendi makinesini alır) {lean="none: a step in the proof of the theorem"}
$x$, @eq:lpro-jobs sisteminin çözümlerinin kümesinin bir köşesi olsun.

1. $B$'nin her ayrıt kümesinin eleman sayısı en çok uçlarının sayısı kadardır.
2. $B$'nin, bölünmüş işlerin hepsini örten bir eşlemesi vardır.
:::

::: proof
*Madde 1.* Bir $E'$ ayrıt kümesinin eleman sayısının uçlarının sayısından fazla olduğunu varsayın. $ij \in E'$ için, hepsi birden 0 olmayan ve her $j$ işi için $\sum_i z_{ij} = 0$, $E'$'nün uçlarındaki her $i$ makinesi için $\sum_j p_{ij} z_{ij} = 0$ olan $z_{ij}$ sayıları arıyoruz. Bunlar bilinmeyenlerden az sayıda denklemdir, dolayısıyla böyle bir $z$ vardır. Öbür bütün ikililer için $z_{ij} = 0$ koyun. O zaman küçük bir $\varepsilon > 0$ için $x + \varepsilon z$ ve $x - \varepsilon z$, @eq:lpro-jobs sisteminin çözümleridir: bütün toplamlar aynı kalır ve değişen bir eleman pozitiftir. Demek ki $x$ köşe değildir.

*Madde 2.* $J'$ bölünmüş işlerden oluşan bir küme ve $N(J')$, $B$'deki komşularının kümesi olsun. $E'$, $J'$'deki bütün ayrıtların kümesi olsun. Her bölünmüş işin en az iki ayrıtı vardır, dolayısıyla $2 \lvert J' \rvert \le \lvert E' \rvert$'dir. Madde 1 gereğince $\lvert E' \rvert \le \lvert J' \rvert + \lvert N(J') \rvert$'dir. O hâlde $\lvert N(J') \rvert \ge \lvert J' \rvert$'dir. Bu her $J'$ için geçerlidir, dolayısıyla Hall teoremi (@thm:hall) gereğince bölünmüş işlerin hepsini örten bir eşleme vardır.
:::

Madde 1, $B$'nin her bileşeninin bir ağaç olduğunu ya da tam olarak bir döngüsü olduğunu söyler. $m$ makine varsa, iş sayısı ne olursa olsun, en çok $m$ iş bölünmüştür.

::: theorem thm:lpro-scheduling (Lenstra, Shmoys ve Tardos) {lean="none: the statement is about an algorithm and corners of a program; checked by the Go tests"}
$T = T^*$ için @eq:lpro-jobs sisteminin çözümlerinin bir $x$ köşesini alın. Bütün olan her işi kendi makinesine, bölünmüş her işi de @lem:lpro-split-jobs lemmasının bir eşlemesindeki makinesine verin. Bu planın tamamlanma süresi en çok şudur:
$$ 2 T^* \le 2 \operatorname{opt} . $$
Plan polinom zamanda bulunabilir.
:::

::: proof
$i$ bir makine olsun. Bütün olan işleri için $x_{ij} = 1$'dir, dolayısıyla toplam süreleri en çok $\sum_j p_{ij} x_{ij} \le T^*$'dır. Eşleme $i$'ye en çok bir $j$ işi daha verir. $ij$ ikilisinin programda bir bilinmeyeni vardır, dolayısıyla $p_{ij} \le T^*$'dır. Birlikte yük en çok $2 T^*$'dır.

*Süre.* Her işi en hızlı makinesine verin. Tamamlanma süresi en çok bu sürelerin toplamı olan $W$'dir, dolayısıyla $0 \le T^* \le W$'dir. $T^*$'ı bu aralığı yarıya bölerek, $O(\log (W + 2))$ programla buluruz. Her birinin büyüklüğü polinomdur ve polinom zamanda, örneğin elipsoit yöntemiyle (Kısım 2.8), karara bağlanır. Bir çözüm az sayıda adımda bir köşeye dönüşür. $x$'in 0 olduğu yerde 0 olan ve bütün denklemler ile $T^*$'a eşit olan bütün yükleri koruyan bir $z \ne 0$ yönü ararız. Böyle bir yön olduğu sürece $z$ ya da $-z$ boyunca gideriz. Bir eleman daha 0 olduğunda ya da bir yük daha $T^*$'a eşit olduğunda dururuz. Çözümler kümesi sınırlıdır, dolayısıyla bu olur. En çok $mn + m$ adım vardır. Bir eşlemeyi bulmak kolaydır.
:::

Örnekte plan 2 numaralı işi 2 numaralı makineye, 4 numaralı işi 1 numaralı makineye verir. Yükler $4 + 2 + 6 = 12$ ve 7'dir. 12 olan tamamlanma süresi $2 T^* = 18$'den küçüktür ve 16 planın hepsi üzerinde arama, onun optimal olduğunu gösterir.

İspat neredeyse hiçbir şeyi yuvarlamaz. Bir köşe denklemlerle belirlenir ve 0 olan elemanların dışında bunlardan yalnızca $n + m$ tane vardır. Demek ki işlerin çoğu bütündür. Genel olarak: *bir programın az satırı varsa köşelerinde az kesir vardır.*

## Biraz yuvarlayın ve yeniden çözün

Çok kesirli bir köşenin yine de büyük bir elemanı olabilir. O zaman bunu yukarı yuvarlar ve programı kalanı için çözeriz. Buna [yinelemeli yuvarlama]{.idx} denir. En ünlü durum, arızalara dayanması gereken bir ağdır. Her $\{s, t\}$ köşe çiftinin, en az 0 olan bir $r(s, t)$ tam sayı gereksinimi vardır. $s$ ile $t$ arasında, ortak ayrıtı olmayan en az $r(s, t)$ yol içeren en ucuz bir ayrıt kümesi arıyoruz. 0 ve 1 gereksinimleri için bu, Steiner ormanı problemidir. $g(U)$, $U$'nun ayırdığı bir çiftin en büyük gereksinimi olsun. Menger teoremi gereğince program şudur:
$$ \min \sum_e c_e x_e \quad \text{kısıtlar:} \quad x(\delta(U)) \ge g(U) \ \text{ her küme için: } U \text{, burada } \emptyset \ne U \subsetneq V , \qquad 0 \le x_e \le 1 . $$ {#eq:lpro-network}

::: theorem thm:lpro-jain (Jain, yalnızca ifade) {lean="none: stated with its source"}
@eq:lpro-network programının bir çözümü olsun ve en az bir gereksinim pozitif olsun. O zaman çözümlerinin kümesinin her köşesinin bir $x_e \ge \frac12$ elemanı vardır. Bu, bazı ayrıtlar satın alındığında ve $g(U)$ sayıları $\delta(U)$'daki satın alınmış ayrıtlar kadar azaltıldığında ortaya çıkan programlar için de, bu sayılardan bazıları pozitif olduğu sürece, doğrudur.
:::

İspat [@jain2001] içindedir. Bizim işler için yaptığımız gibi sayar, ama sayım için iç içe kümelerden oluşan bir aileye ihtiyaç duyar. Sonuç kolaydır. Programı çözün, $x_e \ge \frac12$ olan bütün ayrıtları satın alın, sayıları azaltın ve bunu yineleyin. Her ayrıt, programdaki parçasının en çok iki katına satın alınır ve $x$'in geri kalanı sonraki program için hâlâ olurludur. Demek ki toplam maliyet en çok $2L$'dir.

::: check chk:lpro-corner
1. Örneğin çizgesindeki öbür eşlemeyi bulun. Hangi tamamlanma süresini verir?
2. 3 makine ve 100 iş var. Bir köşenin en az kaç işi bütündür?
3. Bir iş 5 makinenin her birinde 5 saat sürüyor. $T^*$ nedir?
4. Yalnızca $p_{ij} \le T$ olan ikililerin bir bilinmeyeni olduğu kuralı olmasaydı teoremin ispatı nerede başarısız olurdu?
:::

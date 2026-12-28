---
title: "Postacı"
source: content/C7-combinatorial-optimization/05-weighted-matchings/08-wmat-t-join.md
source_hash: "535c9746"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir postacı, haritamızın A kasabasından yola çıkıyor. On iki yolun her birinden en az bir kez geçmesi ve A'ya dönmesi gerekiyor. Bütün yollar birlikte 57 km'dir. 57 km'lik bir yürüyüş var mı? Böyle bir yürüyüş her yolu tam olarak bir kez kullanırdı.

Her kasabadaki yolları sayın. Yürüyüş bir kasabayı ziyaret ettiğinde içeri girer ve dışarı çıkar. Bu yüzden her yolu bir kez kullanan bir yürüyüş için her kasabada çift sayıda yol gerekir. Ama A, D, E ve H'nin üçer yolu var. Demek ki postacı bazı yolları iki kez kullanmak zorundadır. Hangilerini?

## T-birleşimleri

$J$, iki kez kullandığı yolların kümesi olsun. Bu yolların her birini ikinci kez çizersek bütün kasabaların derecesi çift olmalıdır. Demek ki $J$'nin A, D, E ve H'de tek sayıda, öbür her kasabada çift sayıda yolu olmalıdır.

::: definition def:wmat-t-join (T-birleşimi) {lean="none: Mathlib has the degree sum formula, but no T-joins"}
$G = (V, E)$ bir çizge ve $T \subseteq V$ olsun. $T$, $(V, J)$ çizgesinde derecesi tek sayı olan bütün köşelerin kümesiyse bir $J \subseteq E$ kümesine **T-birleşimi** (T-join) denir.
:::

Bazı örnekleri zaten biliyorsunuz. $s$'den bir $t \ne s$ köşesine giden bir yolun ayrıtları, $T = \{s, t\}$ için bir $T$-birleşimidir. Bir mükemmel eşleme, $T = V$ için bir $T$-birleşimidir. Boş küme $T = \emptyset$ için bir $T$-birleşimidir; her döngü de öyledir. Daha büyük bir örnek @fig:wmat-t-join içindedir.

::: figure fig:wmat-t-join {fig=c7-wmat-t-join width=0.8}
Bir ızgarada kalın çizilmiş bir $T$-birleşimi. Dört dolu kare $T$'nin köşeleridir. $T$-birleşimi, ortak ayrıtı olmayan düz bir yoldan, kesikli bir yoldan ve noktalı bir döngüden oluşur.
:::

$X$ ve $Y$ kümelerinden tam olarak birinde olan bütün elemanların kümesine $X \mathbin{\triangle} Y$ yazarız. Bir kuralı tekrar tekrar kullanırız:
$$ J \text{ bir } T\text{-birleşimi ve } J' \text{ bir } T'\text{-birleşimi} \implies J \mathbin{\triangle} J' \text{ bir } (T \mathbin{\triangle} T')\text{-birleşimi} . $$ {#eq:wmat-join-sum}
Çünkü her köşede $J \mathbin{\triangle} J'$'deki derece, iki derecenin toplamından her ortak ayrıt için 2 çıkarılarak bulunur.

::: lemma lem:wmat-join-paths (Bir T-birleşimindeki yollar) {lean="none: Mathlib has no T-joins"}
$J$ bir $T$-birleşimi olsun. O zaman $G$'nin her bileşeninde $T$'nin çift sayıda köşesi vardır ve $J$, $T$'nin köşelerini ikişer ikişer birleştiren, ortak ayrıtı olmayan $\lvert T \rvert / 2$ yol içerir.
:::

::: proof
$(V, J)$ çizgesinin her $K$ bileşeninde derecelerin toplamı çifttir. Demek ki $K$, derecesi tek sayı olan çift sayıda köşe içerir. $G$'nin bir bileşeni böyle bileşenlerin birleşimidir ve bu ilk iddiayı verir. $T$ boş değilse $s \in T$ alın. $(V, J)$'deki bileşeni başka bir $t \in T$ köşesini ve bu yüzden $J$'de $s$'den $t$'ye giden bir $P$ yolunu içerir. @eq:wmat-join-sum gereğince $J \setminus P = J \mathbin{\triangle} P$ kümesi, ayrıtı daha az olan bir $T \setminus \{s, t\}$-birleşimidir. $T$ boş olana kadar bununla devam edin.
:::

Sonda geriye kalanın bütün dereceleri çifttir. @fig:wmat-t-join yolları ve böyle bir kalanı gösteriyor.

## Bir en ucuz T-birleşimi

Postacı için bir en ucuz $T$-birleşimine ihtiyacımız var. Lemma ne yapacağımızı söyler. Yollar $T$'nin köşelerini ikişer ikişer birleştirir ve her yolun uzunluğu en az bir en kısa yolunki kadardır. Demek ki en iyi çiftleri ararız ve bu bir en ucuz mükemmel eşlemedir.

::: theorem thm:wmat-t-join (En ucuz T-birleşimleri) {lean="none: Mathlib has no T-joins"}
$G$, maliyetleri $c \ge 0$ olan bir çizge ve $T$, $G$'nin her bileşeninde çift sayıda köşesi olan bir küme olsun. $d(s, t)$, $s$ ile $t$ arasındaki bir en kısa yolun uzunluğu olsun. $K$, $T$ üzerinde, $T$'nin $G$'de aynı bileşende olan herhangi iki köşesi için maliyeti $d(s, t)$ olan bir $st$ ayrıtı bulunan çizge olsun. $N$, $K$'nin bir en ucuz mükemmel eşlemesi olsun ve her $st \in N$ için bir $P_{st}$ en kısa yolu seçin. O zaman bütün bu yolların ayrıt kümelerinin simetrik farkı bir en ucuz $T$-birleşimidir ve maliyeti $d(N)$'dir.
:::

::: proof
$K$ çizgesinin bir mükemmel eşlemesi vardır, çünkü $T$'nin her bileşende çift sayıda köşesi vardır. $J$ yolların simetrik farkı olsun. @eq:wmat-join-sum gereğince bu bir $T$-birleşimidir. $J$'nin her ayrıtı yollardan en az birindedir ve hiçbir maliyet negatif değildir, bu yüzden $c(J) \le d(N)$'dir.

$J'$ herhangi bir $T$-birleşimi olsun. @lem:wmat-join-paths gereğince $T$'nin köşelerini ikişer ikişer birleştiren, ortak ayrıtı olmayan yollar içerir. Bu çiftler $K$'nin bir $N'$ mükemmel eşlemesini oluşturur, çünkü bir yolun uçları aynı bileşendedir. $J'$'nün öbür ayrıtlarının maliyeti en az 0'dır. Demek ki $c(J') \ge d(N') \ge d(N) \ge c(J)$ olur. Bu, $J$'nin bir en ucuz $T$-birleşimi olduğunu ispatlar. $J' = J$ ile $c(J) = d(N)$ elde ederiz.
:::

En kısa yollardan ikisi, maliyeti pozitif olan bir ayrıtı paylaşırsa simetrik farkın maliyeti $d(N)$'den küçük olur. Teorem, bir en ucuz eşleme için bunun olamayacağını söyler. Uzaklıklar @thm:gra-floyd-warshall gereğince $O(n^3)$ adım sürer. Eşleme @thm:wmat-edmonds-weighted gereğince $O(\lvert T \rvert^4)$ adım sürer. Teorem $T = \{s, t\}$ için bir en kısa yol, üçgen eşitsizliğini sağlayan bir tam çizgede $T = V$ için de bir en ucuz mükemmel eşleme verir.

*Negatif maliyetler.* Şimdi bazı maliyetler negatif olsun. $E^-$ maliyeti negatif olan bütün ayrıtların kümesi, $T^-$ de $(V, E^-)$'de derecesi tek sayı olan köşelerin kümesi olsun. $E^-$ ile başlayın ve onu düzeltin. @eq:wmat-join-sum gereğince $J$ kümesi, ancak ve ancak $J \mathbin{\triangle} E^-$ bir $(T \mathbin{\triangle} T^-)$-birleşimiyse bir $T$-birleşimidir. Maliyetler için şu geçerlidir:
$$ c(J) = c(E^-) + \sum_{e \in J \triangle E^-} \lvert c_e \rvert . $$ {#eq:wmat-join-negative}
Bunu her ayrıt için kontrol edebilirsiniz: $J$'de olmayan bir negatif ayrıt $c(E^-)$'de sayılır ve toplam onu geri alır. Demek ki problemi $T \mathbin{\triangle} T^-$ kümesi için $\lvert c_e \rvert$ maliyetleriyle çözeriz ve cevabın $E^-$ ile simetrik farkını alırız. @exr:wmat-negative-join alıştırmasında, optimal $T$-birleşimleri için, işareti ne olursa olsun bütün maliyetlerde işleyen bir test bulacaksınız.

::: pitfall pit:wmat-negative-path (Yönü olmayan negatif ayrıtlar)
@thm:gra-floyd-warshall ile bulunan uzaklıklar, maliyeti negatif olan yönsüz ayrıtlarda işe yaramaz. Bir program böyle bir ayrıt boyunca gidip gelebilir ve istediği kadar aşağı inebilir. $T \mathbin{\triangle} T^-$ üzerinden giden yol bundan kaçınır. Negatif ayrıtları olan ama negatif döngüsü olmayan yönsüz bir çizgede bir en kısa yol, bir en ucuz $T$-birleşimidir.
:::

## Yürüyüş

::: theorem thm:wmat-postman (Postacının yürüyüşü) {lean="none: Mathlib has Euler walks, but no T-joins"}
$G = (V, E)$, en az bir ayrıtı olan ve uzunlukları $c \ge 0$ olan bağlantılı bir çizge olsun. $T$, derecesi tek sayı olan köşelerin kümesi olsun. Her ayrıtı en az bir kez kullanan kapalı bir yürüyüşün en küçük uzunluğu şudur:
$$ c(E) + \min \{ c(J) : J \text{ bir } T\text{-birleşimi} \} . $$ {#eq:wmat-postman}
$J$ bir en ucuz $T$-birleşimiyse $J$'nin ayrıtlarını tam olarak iki kez, bütün öbür ayrıtları tam olarak bir kez kullanan kapalı bir yürüyüş vardır ve onun uzunluğu budur.
:::

::: proof
Kapalı bir yürüyüş $e$ ayrıtını tam olarak $k_e \ge 1$ kez kullansın. Yürüyüş her köşeye, ondan çıktığı kadar girer. Demek ki $k_e$'nin bir köşedeki ayrıtlar üzerinden toplamı çifttir. $J'$, $k_e$'si çift olan ayrıtların kümesi olsun. Bir $v$ köşesinde $J'$'nün ayrıtlarının sayısının paritesi, $k_e - 1$'in $v$'deki ayrıtlar üzerinden toplamının paritesiyle aynıdır. Bu toplamın paritesi de $v$'nin derecesinin paritesiyle aynıdır. Demek ki $J'$ bir $T$-birleşimidir. $J'$'nün her ayrıtı en az iki kez, öbür her ayrıt en az bir kez kullanılır. Demek ki uzunluk en az $c(E) + c(J')$'dür ve bu da en az @eq:wmat-postman içindeki sayı kadardır.

Şimdi $J$ bir en ucuz $T$-birleşimi olsun. Böyle bir birleşim vardır, çünkü bağlantılı bir çizgede $\lvert T \rvert$ çifttir. $G$'ye $J$'nin her ayrıtının paralel bir kopyasını ekleyin. Yeni çizgede her derece çifttir ve çizge bağlantılıdır. @thm:euler-trail gereğince her ayrıtı bir kez kullanan kapalı bir yürüyüşü vardır. Bu, $G$'de iddia edildiği gibi bir yürüyüştür.
:::

Böyle bir yürüyüş bulmaya **Çinli postacı problemi** (Chinese postman problem) denir. Bu ad, soruyu 1960'ta soran Kwan Mei-Ko'yu onurlandırır [@kwan1962].

::: example ex:wmat-postman (On iki yol)
Burada $T = \{A, D, E, H\}$'dir. Uzaklıklar $d(A, H) = 5$, $d(D, E) = 4$, $d(A, E) = 9$, $d(D, H) = 8$, $d(A, D) = 11$ ve $d(E, H) = 4$'tür. Üç eşleştirmenin maliyetleri şunlardır:
$$ AH, DE: \ 5 + 4 = 9, \qquad AE, DH: \ 9 + 8 = 17, \qquad AD, EH: \ 11 + 4 = 15 . $$
Demek ki postacı AH ve DE yollarını iki kez kullanır ve yürüyüş $57 + 9 = 66$ km'dir. @fig:wmat-postman bir tanesini gösteriyor: A, H, A, C, D, E, H, B, C, F, G, D, E, B, A.
:::

::: figure fig:wmat-postman {fig=c7-wmat-postman width=0.85}
On iki yolun hepsinden geçen bir en kısa yürüyüş. Sayılar 14 adımın sırasını, oklar da yönleri verir. AH ve DE yollarının ikişer sayısı vardır ve bu yollar, biri düz biri kesikli olmak üzere çift çizgiyle çizilmiştir.
:::

::: check chk:wmat-t-join
1. Bir çizge dört köşeli bir yoldur ve $T$'de bu yolun birinci ve üçüncü köşeleri vardır. Bütün $T$-birleşimlerini bulun.
2. Postacı A'dan başlayıp herhangi bir kasabada bitirebilsin. Şimdi hangi yolları iki kez kullanmak zorundadır ve yürüyüş ne kadar uzundur?
3. @thm:wmat-t-join ispatı $c \ge 0$ koşulunu nerede ister?
4. İki kez çizilen ayrıtlarla birlikte çizge neden bağlantılıdır?
:::

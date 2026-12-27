---
title: Kaç çizgede üçgen yoktur?
source: content/D7-extremal-combinatorics/12-hypergraph-containers/01-hcon-opening.md
source_hash: "360964b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İlk sayılar

$n \ge 1$ olsun. $[n]$ köşe kümesi üzerinde $2^{\binom n2}$ çizge vardır. $n \le 7$ için bir program bunların hepsine bakabilir (@sec:hcon-computing). Program şu sayıları bulur.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| bütün çizgeler | 1 | 2 | 8 | 64 | 1024 | $32\,768$ | $2\,097\,152$ |
| üçgen içermeyen | 1 | 2 | 7 | 41 | 388 | 5789 | $133\,501$ |
| iki parçalı | 1 | 2 | 7 | 41 | 376 | 5177 | $103\,237$ |

İki parçalı bir çizgede üçgen yoktur, bu yüzden son satır en çok üstündeki satır kadardır. $n = 5$ için fark 12'dir. Bunlar, $[5]$ üzerindeki 5 uzunluğunda 12 döngüdür. $n = 7$ için üçgen içermeyen çizgelerin yaklaşık yüzde 77'si iki parçalıdır.

Sayılar nasıl büyür? $T_2(n)$ Turán çizgesinin her alt çizgesi iki parçalıdır. Bu çizgenin $\lfloor n^2/4 \rfloor$ ayrıtı vardır, bu yüzden en az
$$ 2^{\lfloor n^2/4 \rfloor} $$ {#eq:hcon-lower}
tane $[n]$ üzerinde üçgen içermeyen çizge vardır. Mantel teoremi (@thm:tur-mantel) gereğince üçgen içermeyen hiçbir çizgenin $\lfloor n^2/4 \rfloor$ sayısından fazla ayrıtı yoktur. Ama bu, böyle çizgelerin sayısı için yalnızca zayıf bir üst sınır verir. $\binom n2$ ikiliden oluşan bir kümenin, $\lfloor n^2/4 \rfloor$ elemanlı alt kümelerinin sayısı $2^{n^2/4}$ sayısından çok daha fazladır; bu sayı, $n$'nin bir kuvveti olan bir çarpan farkıyla $2^{\binom n2}$ olur.

@fig:hcon-counts, sayıların ikili logaritmalarını $\binom n2$ ile bölünmüş olarak gösterir. @eq:hcon-lower sınırı, hiçbir değerin $\frac12$'nin altında olmadığını söyler. Değerler $\frac12$'ye yakınsar mı?

::: figure fig:hcon-counts {fig=d7-hcon-counts width=0.8}
$n = 2, \dots, 7$ için $\log_2 F / \binom n2$ değerleri. Burada $F$, $[n]$ üzerinde üçgen içermeyen çizgelerin sayısı (dolu noktalar) ya da $[n]$ üzerindeki iki parçalı çizgelerin sayısıdır (içi boş noktalar). İki değer $n \le 4$ için eşittir. Kesikli doğrunun yüksekliği $\frac12$'dir; bu, $n \to \infty$ için her iki dizinin limitidir (@thm:hcon-count).
:::

## Kısa bir liste

Elimizde $[n]$ üzerindeki $M$ çizgeden oluşan bir liste olduğunu ve üçgen içermeyen her çizgenin listedeki bir çizgenin alt çizgesi olduğunu varsayalım. Listedeki her çizgenin en çok $\big( \frac14 + \varepsilon \big) n^2$ ayrıtı olduğunu da varsayalım. $m$ ayrıtlı bir çizgenin, aynı köşelere sahip $2^m$ alt çizgesi vardır. Bu yüzden üçgen içermeyen çizgelerin sayısı en çok şudur:
$$ M \cdot 2^{(1/4 + \varepsilon) n^2} . $$ {#eq:hcon-short-list}
$M = 2^{o(n^2)}$ ise bu, @eq:hcon-lower alt sınırına yakındır. Bu yüzden kısa bir liste arıyoruz.

::: example ex:hcon-five (Beş köşe)
Üçgen içermeyen bir çizgeye her yeni ayrıt bir üçgen oluşturuyorsa *maksimal* denir. Üçgen içermeyen her çizge maksimal bir çizgenin içinde bulunur, bu yüzden maksimal olanlar bir liste oluşturur. Beş köşe üzerinde izomorfizma farkıyla bunlardan üç tane vardır: $K_{1,4}$ yıldızı, $K_{2,3}$ çizgesi ve $C_5$ döngüsü. Köşelere ad verilince 5 yıldız, 10 tane $K_{2,3}$ çizgesi ve 12 döngü vardır. Demek ki 27 çizge, 388 çizgenin hepsini içerir.
:::

Listedeki bütün çizgelerin üçgen içermemesi gerekiyorsa en kısa liste maksimal çizgelerdir, çünkü her maksimal çizge listede olmak zorundadır. Ama bu liste fazla uzundur.

::: proposition prop:hcon-many-maximal (Birçok maksimal çizge)
$n$, 4'ün bir katı olsun. O zaman $[n]$ üzerindeki üçgensiz çizgelerden oluşan ve $[n]$ üzerindeki bütün üçgensiz çizgeleri birlikte içeren her listenin en az $2^{n^2/8}$ üyesi vardır.
:::

::: proof
$[n]$ kümesini $n/4$ tane $\{x_i, x_i'\}$ ikilisine ve $n/2$ tane $y_j$ köşesine ayıralım. Her $i$ için $x_i$ köşesini $x_i'$ köşesine birleştirelim. Her $i$ ve her $j$ için $y_j$ köşesini, $x_i$ ve $x_i'$ köşelerinden yalnız birine birleştirelim. Böyle $\frac n4 \cdot \frac n2$ seçim vardır, bu yüzden $2^{n^2/8}$ çizge elde ederiz. Hiçbirinde üçgen yoktur: bir üçgen $y_j$ köşelerinden en çok birini içerir, çünkü bunlar birbirine birleştirilmemiştir. Bu yüzden üçgen, öteki köşeler arasından birleştirilmiş iki köşe içerir ve bunlar bir $i$ için $x_i$ ile $x_i'$ olur. Ama hiçbir $y_j$ bunların her ikisine birden birleştirilmemiştir.

$G_1 \ne G_2$ bu çizgelerden ikisi olsun. En az bir $i$ ve $j$ için $y_j$ köşesi, bu çizgelerin birinde $x_i$ köşesine, ötekinde $x_i'$ köşesine birleştirilmiştir. Hem $G_1$ hem $G_2$ çizgesini içeren bir çizge $x_i x_i' y_j$ üçgenini içerir. Bu yüzden listenin her üyesi, $2^{n^2/8}$ çizgenin en çok birini içerir.
:::

Demek ki kısa bir listedeki çizgelerin üçgenleri olmak zorundadır. Az sayıda üçgenleri olabilir. $D = 0$ ile @lem:tstb-far gereğince, $\big( \frac14 + \varepsilon \big) n^2$ sayısından fazla ayrıtı olan bir çizgenin en az $\frac{\varepsilon}{6} n^3$ üçgeni vardır. Bu yüzden $\frac{\varepsilon}{6} n^3$ sayısından az üçgeni olan bir çizgenin en çok $\big( \frac14 + \varepsilon \big) n^2$ ayrıtı vardır ve @eq:hcon-short-list onun için işe yarar.

Artık ne istediğimizi söyleyebiliriz. Her $\varepsilon > 0$ için, $[n]$ üzerinde her birinin $\varepsilon n^3$ sayısından az üçgeni olan $2^{o(n^2)}$ çizgelik bir liste arıyoruz. Bu çizgeler birlikte $[n]$ üzerindeki bütün üçgensiz çizgeleri içermelidir. @cor:hcon-number bu listeyi en çok $n^{C n^{3/2}}$ çizgeyle verir; burada $C$ yalnızca $\varepsilon$'a bağlıdır.

## Fikir

Bu kadar az çizge nasıl yeterli olabilir? $[n]$ üzerinde üçgen içermeyen bir $I$ çizgesi, ikililerden oluşan bir kümedir. “$xy$ ikilisi $I$ çizgesinin bir ayrıtı mı?” biçiminde sorular sorarız. Her soruyu, öncekilerin yanıtlarından sonra seçeriz ve birçok üçgende bulunan ikilileri yeğleriz.

Her “evet” yanıtı yararlıdır. $xy$ ve $xz$ ayrıt ise $yz$ ayrıt değildir. Bu yüzden birkaç “evet” yanıtından sonra başka birçok ikili dışlanır ve onları sormamız gerekmez. Her “hayır” yanıtı başka bir biçimde yararlıdır: birçok üçgende bulunan bir ikiliyi çıkarır. Bütün ikililerin sabit bir oranını dışlamak için az sayıda “evet” yanıtı yeter. Yalnızca bu ayrıtları yazarız. Bunlar küçük bir $S \subseteq I$ kümesi oluşturur; bu kümeye *parmak izi* denir. Dışlanmayan ikililer *kapsayıcı*yı oluşturur.

İşin özü, $S$'nin her şeyi belirlemesidir. $S$'yi biliyorsak bütün soruları yineleyebiliriz, çünkü yanıt ancak ve ancak $S$'nin elemanları için “evet” olur. Bu yüzden en çok küçük $S$ kümelerinin sayısı kadar kapsayıcı vardır. Listenin kısa olmasının bütün nedeni budur.

Yöntem, üçgenlerin geometrisine hiç gerek duymaz. Bir nokta kümesi, burada ikililer, ve bir yasak alt küme sistemi, burada üçgenler, gerektirir. @sec:hcon-graphs, iki noktalı yasak alt kümeleri ele alır; bunlar bir çizgenin ayrıtlarıdır. @sec:hcon-lemma ve @sec:hcon-proof genel durumu ele alır. @sec:hcon-main kilometre taşını ispatlar; yöntemin kullanımları ise @sec:hcon-counting ile @sec:hcon-applications arasındaki kısımlardadır (bu ikisi dâhil).

::: check chk:hcon-opening
1. $[4]$ üzerinde üçgen içermeyen 41 çizge vardır. $[4]$ üzerinde kaç tane maksimal çizge vardır ve bunlar hangileridir?
2. En çok $\big( \frac14 + \varepsilon \big) n^2$ ayrıtlı çizgelerden oluşan bir liste, $2^{n^2/4}$ üyesi varsa neden yararlı değildir?
3. @prop:hcon-many-maximal ispatında, $2^{n^2/8}$ çizgenin her biri maksimal midir?
:::

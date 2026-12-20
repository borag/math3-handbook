---
title: En kısa yollar
source: content/D1-discrete-mathematics/16-asymptotics/06-shortest-paths.md
source_hash: "e3e9e5ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yol haritası, ayrıtlarının uzunlukları olan bir çizgedir. Bir kentten diğer bütün kentlere en kısa güzergâhı bulmak için genişlik öncelikli arama yetmez: o ayrıtları sayar ve daha çok ayrıtlı bir güzergâh daha kısa olabilir. 1956'da E. W. Dijkstra, bu problemi yaklaşık yirmi dakikalık bir düşünmeyle çözen bir yöntem buldu ve onu 1959'da yayımladı [@dijkstra1959]. Bu yöntem bugün de güzergâh planlayıcılarının temelidir.

## Ağırlıklı uzaklıklar

$G$, her $e$ ayrıtının bir $w(e) \ge 0$ ağırlığı olduğu Bölüm 11'deki ağırlıklı çizgeler gibi bir çizge olsun. Bir yürüyüşün uzunluğu, ayrıtlarının ağırlıklarının toplamıdır; her ayrıt, yürüyüşün onu kullandığı kadar sayılır. $d_w(s, v)$ uzaklığı, $s$'den $v$'ye giden bir yürüyüşün en küçük uzunluğudur. $s$'den çıkan hiçbir yürüyüş $v$'ye ulaşmıyorsa $d_w(s, v) = \infty$ olur. Bütün ağırlıklar 1 ise bu, @def:graph-distance içindeki uzaklıktır.

En küçük bir uzunluk vardır. $s$'den $v$'ye giden bir yürüyüş, $s$'den $v$'ye giden bir yol içerir (@prop:walk-contains-path) ve bu yolun ayrıtları yürüyüşün ayrıtlarından bazılarıdır. Ağırlıklar negatif olmadığı için yol, yürüyüşten uzun değildir. Yolların sayısı sonludur, bu yüzden bunlardan birinin uzunluğu en küçüktür ve hiçbir yürüyüş ondan kısa değildir. Böyle bir yol bir en kısa yoldur.

En kısa yolların yararlı bir özelliği vardır: bir en kısa yolun her parçası, uçları arasında bir en kısa yoldur. Bir parça daha kısa bir yürüyüşle değiştirilebilseydi bütün yol kısalırdı. Özellikle, $s$'den $v$'ye giden bir en kısa yolun son ayrıtı $uv$ ise şu doğrudur:
$$ d_w(s, v) = d_w(s, u) + w(uv) . $$ {#eq:asy-last-edge}

## Algoritma

Dijkstra algoritması köşeleri $s$'ye uzaklıklarının sırasıyla bulur. Uzaklıkları bilinen, bitmiş köşelerden oluşan bir $F$ kümesi tutar ve diğer her $v$ köşesi için geçici bir $D(v)$ uzaklığı tutar: şimdiye dek bulunan, $v$'ye giden en iyi yürüyüşün uzunluğu. Her turda, geçici uzaklığı en küçük olan bitmemiş köşeyi bitirir, sonra bu köşeden çıkan ayrıtlara bakar.

::: algorithm alg:dijkstra (Dijkstra algoritması)
Girdi: $w(e) \ge 0$ ağırlıklı bir çizge ve bir $s$ köşesi.

1. $D(s) = 0$ ve $v \ne s$ için $D(v) = \infty$ olsun; $F = \emptyset$ olsun
2. $D(v) < \infty$ olan bir $v \notin F$ köşesi olduğu sürece:
3. $\quad$ böyle köşeler arasından $D(u)$ değeri en küçük olan bir $u$ köşesini seçin ve $u$'yu $F$'ye ekleyin
4. $\quad$ $v \notin F$ olan her $uv$ ayrıtı için:
5. $\quad\quad$ $D(u) + w(uv) < D(v)$ ise $D(v) = D(u) + w(uv)$ ve $P(v) = u$ olsun
6. $D$ ve $P$'yi döndürün
:::

Satır 5'e $uv$ ayrıtını gevşetme denir: $u$'ya şimdiye dek bulunan yürüyüş, ardından $uv$ ayrıtı, $v$'ye giden daha iyi bir yürüyüştür. $P(v)$ köşesi, bu yürüyüşte $v$'den önceki köşedir. @fig:dijkstra-steps, altı köşeli bir çizge üzerinde bir çalıştırmayı gösteriyor.

::: figure fig:dijkstra-steps {fig=d1-dijkstra-steps width=1.0}
Dijkstra algoritmasının $s$'den dört karede çalışması. Bitmiş köşelerin içi doludur ve her köşenin yanında geçici $D$ uzaklığı yazılıdır. $P(v)$'den $v$'ye giden ayrıtlar kalın çizilir ve bir önceki kareden beri düşen bir uzaklık renklidir. (a) $s$ bittikten sonra. (b) $b$ bittikten sonra: $a$'nın uzaklığı 4'ten 3'e düşer. (c) $a$ ve $c$ bittikten sonra. (d) Sonunda; kalın ayrıtlar en kısa yollardan oluşan bir ağaç kurar.
:::

Bu çalıştırmada algoritma sırasıyla $s$ (0), $b$ (1), $a$ (3), $c$ (8), $d$ (10) ve $t$ (13) köşelerini bitirir. Dört geçici uzaklık düşer. $b$ bitince $D(a)$ 4'ten 3'e, $a$ bitince $D(c)$ 9'dan 8'e düşer. $c$ bitince $D(d)$ 11'den 10'a, $d$ bitince $D(t)$ 14'ten 13'e düşer. $t$'den $P$ boyunca geri giden yol $t, d, c, a, b, s$ olur ve uzunluğu $3 + 2 + 5 + 2 + 1 = 13$'tür.

::: theorem thm:dijkstra-correct (Dijkstra algoritması doğrudur)
$G$, $w(e) \ge 0$ ağırlıklı sonlu bir çizge ve $s$ bir köşe olsun. Dijkstra algoritması durduğunda her $v$ köşesi için $D(v) = d_w(s, v)$ olur. $D(v) < \infty$ olan her $v \ne s$ için, $v$'den $P$ boyunca geri giden yürüyüş $s$'ye ulaşır ve tersine çevrilince $s$'den $v$'ye giden bir en kısa yoldur.
:::

::: proof
$s$'den $v$'ye giden bir yürüyüşün, $v$ dışındaki bütün köşeleri $F$ içindeyse ona $F$-yürüyüşü diyelim. Algoritmanın üç değişmezi koruduğunu gösteririz.

(I1) $D(v) < \infty$ ise $D(v)$, $s$'den $v$'ye giden bir yürüyüşün uzunluğudur. $v \ne s$ için bu yürüyüş $P(v)$'den $v$'ye giden ayrıtla biter ve $P(v) \in F$ olmak üzere $D(v) = D(P(v)) + w(P(v) v)$ olur. Özellikle $D(v) \ge d_w(s, v)$.

(I2) Her $u \in F$ için $D(u) = d_w(s, u)$.

(I3) $F \ne \emptyset$ iken $v \notin F$ için $D(v)$, $s$'den $v$'ye giden bir $F$-yürüyüşünün en küçük uzunluğudur; böyle bir yürüyüş yoksa $\infty$'dur.

Başlangıçta $F$ boştur, $D(s) = 0$ ayrıtsız yürüyüşün uzunluğudur ve üçü de doğrudur. $u$'nun $F$'ye eklendiği bir tura bakın.

Önce $D(u) = d_w(s, u)$ olduğunu gösterelim. İlk turda $u = s$ ve $D(s) = 0$'dır. Sonraki bir turda, $s$'den $u$'ya giden herhangi bir $W$ yürüyüşünü alın. $s$ ilk bitirildiği için $W$, $F$ içinde başlar ve $F$ dışında biter. $y$, onun $F$ dışındaki ilk köşesi olsun. $W$'nin $s$'den $y$'ye giden parçası bir $F$-yürüyüşüdür, bu yüzden (I3) gereğince uzunluğu en az $D(y)$'dir ve satır 3'teki $u$ seçimi nedeniyle $D(y) \ge D(u)$'dur. $W$'nin geri kalanının uzunluğu, ağırlıklar negatif olmadığı için en az 0'dır. Böylece $W$'nin uzunluğu en az $D(u)$'dur ve (I1) gereğince $D(u)$ bir yürüyüşün uzunluğudur. Yani $D(u) = d_w(s, u)$ olur ve (I2), $F \cup \{u\}$ için de doğrudur.

@exr:asy-dijkstra-invariant, (I3) değişmezinin turdan sonra da doğru olduğunu ve döngü durduğunda $P$ boyunca geri giden yürüyüşlerin en kısa yollar olduğunu gösterir.
:::

::: lean thm:dijkstra-correct
:::

::: pitfall pit:asy-negative-weights (Negatif ağırlıklar)
İspat, $W$'nin geri kalanının negatif olmadığını söylediği yerde $w(e) \ge 0$ koşulunu kullanır. Bu koşul olmazsa algoritma başarısız olabilir. $s$, $a$, $b$ köşelerini ve $w(sa) = 2$, $w(sb) = 3$, $w(ab) = -2$ ağırlıklarını alın. Algoritma önce $s$'yi, sonra $D(a) = 2$ ile $a$'yı, sonra $D(b) = 0$ ile $b$'yi bitirir. Oysa $s, b, a$ yolunun uzunluğu $3 - 2 = 1 < 2$'dir. (Bu çizgede $a, b, a, b, \dots$ yürüyüşünün uzunluğu hatta istenildiği kadar negatif olabilir, bu yüzden $d_w$ tanımlı değildir.)
:::

## Çalışma süresi

Çizgenin $n$ köşesi ve $m$ ayrıtı olsun. Döngü en çok $n$ kez çalışır. Satır 3 bitmemiş bütün köşelere bakıyorsa her turda en çok $n$ adım alır. Bütün çalışmada satır 4 ve 5, her ayrıta, her uçtan bir kez olmak üzere en çok iki kez bakar. Bu yüzden bu basit sürüm $O(n^2 + m) = O(n^2)$ adım alır, çünkü $m \le \binom{n}{2}$'dir.

Yol haritası gibi ayrıtları az bir çizge için, en küçük $D(u)$'yu bulmanın daha hızlı bir yolu işe yarar. Bir [ikili yığın]{.idx}, $(D(v), v)$ ikililerini düzey düzey doldurulmuş bir ikili ağaçta tutar. Ağacın her köşesi, $D$ değeri çocuklarınınkilerden büyük olmayan bir ikili taşır, bu yüzden kök en küçüğünü taşır. Bir ikili eklemek ve kökü çıkarmak, ikilileri yalnızca kökten bir yaprağa giden tek bir yol boyunca oynatır. $N$ köşeli, düzey düzey doldurulmuş bir ikili ağacın yüksekliği $\lfloor \log_2 N \rfloor$'dir (bkz. @prop:tree-binary-height), bu yüzden bu işlemlerin her biri $O(\log N)$ adım alır. `examples/D1/dijkstra` içindeki `ShortestPaths` fonksiyonu Go kütüphanesinin yığınını kullanır. $D(v)$ düştüğünde yeni bir ikili ekler ve bitmiş köşelerin eski ikililerini atlar.

Satır 5'teki her gevşetme bir ikili ekler; bu yüzden yığın en çok $1 + 2m$ ikili alır ve her ikili bir kez çıkarılır. $\log(2m + 1) = O(\log n)$ olduğundan çalışma süresi $O((n + m) \log n)$'dir. Bir milyon kenti ve birkaç milyon yolu olan bir yol haritası için bu, $10^{12}$ yerine $10^7$'nin birkaç katı kadar adımdır.

::: check chk:asy-dijkstra
1. @fig:dijkstra-steps içinde $bc$ ayrıtının ağırlığını 8'den 4'e değiştirin. Hangi uzaklıklar değişir ve algoritma köşeleri hangi sırayla bitirir?
2. Algoritma neden bitmiş bir $v$ köşesi için $D(v)$'yi hiç değiştirmez?
3. Bütün ağırlıklar 1 iken Dijkstra algoritması köşeleri hangi sırayla bitirir? Genişlik öncelikli aramayla karşılaştırın.
:::

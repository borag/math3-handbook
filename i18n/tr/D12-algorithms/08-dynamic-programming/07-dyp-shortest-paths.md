---
title: Dinamik program olarak en kısa yollar
source: content/D12-algorithms/08-dynamic-programming/07-dyp-shortest-paths.md
source_hash: "9a1afe34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bölüm 6'nın üç tablosu

Bölüm 6'daki en kısa yol algoritmaları birer dinamik programdır ve çalışma sürelerini alt problemleri açıklar.

- Döngüsüz bir çizgede $v$ köşesinin alt problemi, $s$'den $v$'ye olan uzaklıktır ve yayları $v$'ye giren yaylardır. Topolojik sıra (@def:gra-topological) alt problem çizgesinin bir sırasıdır ve @alg:gra-dag-paths tabloyu $O(n + m)$ adımda doldurur.
- Döngüler varsa köşelere olan uzaklıklar birbirine bağlıdır ve alt problem çizgesinde bir döngü olurdu. Bellman-Ford bir yay sayısı ekler: $d_k(v)$, $s$'den $v$'ye giden ve en çok $k$ yay içeren bir yürüyüşün en küçük ağırlığı olsun. O zaman $d_k(v) = \min\bigl(d_{k-1}(v), \min_{(u, v)} (d_{k-1}(u) + w(u, v))\bigr)$ olur ve negatif döngü yoksa $k \le n - 1$ yeterlidir. Bu, her biri $m$ gevşetmeden oluşan $n$ tur yapan @alg:gra-bellman-ford algoritmasıdır.
- Floyd-Warshall iç köşeleri kısıtlar. $d_k(i, j)$, iç köşeleri $\{1, \dots, k\}$ içinde kalan ve $i$'den $j$'ye giden bir yolun en küçük ağırlığı olsun. Böyle en iyi bir yol $k$'yi ya bir kez kullanır ya hiç kullanmaz, bu yüzden $d_k(i, j) = \min\bigl(d_{k-1}(i, j), d_{k-1}(i, k) + d_{k-1}(k, j)\bigr)$ olur. Tabloda $n^3$ eleman vardır ve her biri $O(1)$ adımda bulunur (@alg:gra-floyd-warshall).

Her durumda yeni $k$ parametresi, @sec:dyp-intervals içinde önekler için $j$'nin yaptığı gibi, alt problem çizgesinin döngülerini keser.

## Optimallik ilkesi

Bu bölümün bütün ispatları aynı özelliği kullanır: optimal bir çözümün bir parçası, bir alt problemin optimal bir çözümüdür. Bellman buna optimallik ilkesi dedi [@bellman1957]. Yollar için ilke şöyle ifade edilir.

::: proposition prop:dyp-optimality (En kısa yolların alt yolları)
$G$, yay ağırlıkları olan ve negatif ağırlıklı döngüsü bulunmayan yönlü bir çizge olsun. $P$, $s$'den $t$'ye giden bir en kısa yol ise ve $u$, $P$ üzerinde $v$'den önce geliyorsa, $P$'nin $u$'dan $v$'ye olan parçası $u$'dan $v$'ye giden bir en kısa yoldur.
:::

::: proof
$P$'yi $P_1 P_2 P_3$ olarak yazın; $P_2$, $u$'dan $v$'ye olan parça olsun. $u$'dan $v$'ye giden bir $Q$ yolunun ağırlığı $P_2$'ninkinden küçük olsaydı, $P_1 Q P_3$ yürüyüşünün ağırlığı $P$'ninkinden küçük olurdu. Bir köşeyi tekrar eden $s$'den $t$'ye bir yürüyüş bir döngü içerir ve hiçbir döngü negatif olmadığından döngüyü çıkarmak ağırlığı artırmaz. Yürüyüş bir yol olana kadar bunu yineleyin. Bu, $s$'den $t$'ye $P$'den daha hafif bir yol verir ve bu yanlıştır.
:::

::: lean prop:dyp-optimality
:::

İlke, en uzun basit yol için geçersizdir; bu, hiçbir köşesi tekrar etmeyen ve yay sayısı en büyük olan yoldur. $s$'den $t$'ye giden en uzun bir basit yol, $u$'dan $v$'ye giden en uzun yol olmayan bir $u$-$v$ parçası içerebilir. Ayrıca iki en uzun parça bir köşeyi paylaşabileceğinden basit bir yol oluşturacak biçimde birleşmeyebilir (@exr:dyp-longest-path). Alt problemler artık bağımsız değildir: $u$'dan $v$'ye en iyi güzergâh, yolun geri kalanının kullandığı köşelere bağlıdır. Bu köşeleri hatırlamak için durum, @thm:dyp-held-karp içindeki gibi bir küme tutmalıdır ve tablo üstel büyüklüğe ulaşır. Döngüsüz bir çizgede hiçbir yol bir köşeyi tekrar edemez, ilke yeniden geçerli olur ve en uzun yol $O(n + m)$ adım alır.

::: check chk:dyp-shortest-paths
1. Bütün ağırlıkları 1 olan $s \to a \to b \to c$ yolu için $k = 0, 1, 2, 3$ değerlerinde $d_k(v)$'yi yazın.
2. @prop:dyp-optimality önermesinin ispatı hiçbir döngünün negatif olmadığını nerede kullanır?
:::

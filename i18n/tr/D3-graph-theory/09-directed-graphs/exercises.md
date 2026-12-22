---
title: Alıştırmalar
source: content/D3-graph-theory/09-directed-graphs/exercises.md
source_hash: "6b237fa1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dig-topological-count {level=1}
$D$ yönlü döngüsüz bir çizge olsun. $D$'nin ancak ve ancak yönlü bir Hamilton yolu varsa tek bir topolojik sırası olduğunu gösterin.
:::

::: exercise exr:dig-strong-components {level=1 compute=true}
Yaylar $12$, $21$, $23$, $34$, $45$, $53$, $46$, $67$, $78$ ve $86$'dır. Güçlü bileşenleri ve yoğunlaştırmayı bulun. Cevabınızı `examples/D3/digraph` içindeki `Strong` ve `Condensation` ile kontrol edin.
:::

::: exercise exr:dig-scores {level=1 compute=true}
Beş köşeli turnuvaların puan dizilerini @thm:dig-landau-scores ile listeleyin ve listeyi `Landau` ile kontrol edin. Bunlardan hangileri güçlü turnuvalara aittir?
:::

::: exercise exr:dig-transitive-triangle {level=2}
Bir turnuvanın ancak ve ancak uzunluğu 3 olan bir yönlü döngüsü yoksa geçişli olduğunu gösterin.
:::

::: exercise exr:dig-count-n4 {level=2 compute=true}
$\{1, 2, 3, 4\}$ köşe kümesi üzerinde $2^6 = 64$ turnuva vardır. @fig:dig-landau içindeki dört puan dizisinin her birinin kaç turnuvanın puan dizisi olduğunu sayın. Sayıları `Scores` ve 64 turnuva üzerinde bir döngüyle kontrol edin.
:::

::: exercise exr:dig-unique-path {level=2}
Geçişli bir turnuvanın tek bir Hamilton yolu olduğunu gösterin.
:::

::: exercise exr:dig-de-bruijn-3-2 {level=2}
$B(3, 2)$ çizgesini çizin, bir Euler devresi bulun ve $k = 3$ ve $n = 2$ için bir de Bruijn dizisi yazın. Bunu `DeBruijn(3, 2)` ile karşılaştırın.
:::

::: exercise exr:dig-three-kings {level=2}
$T$, hiçbir köşenin diğerlerinin hepsini yenmediği bir turnuva olsun. $T$'nin en az üç kralı olduğunu gösterin. İpucu: $u$ bir köşe tarafından yenilmişse, $u$'yu yenen köşeler üzerindeki alt turnuvanın bir kralı $T$'nin de kralıdır.
:::

::: exercise exr:dig-robbins-dfs {level=3}
$G$, köprüsü olmayan bağlantılı bir çizge olsun. Bir $r$ kökünden derinlik öncelikli arama yapın, her ağaç ayrıtını $r$'den uzağa, diğer her ayrıtı $r$'ye doğru yönlendirin. Sonucun güçlü bağlantılı olduğunu gösterin. Bu, `examples/D3/digraph` içindeki `Orient` fonksiyonudur.
:::

::: exercise exr:dig-camion-direct {level=3}
$n \ge 3$ köşeli, güçlü bağlantılı bir $T$ turnuvasının bir Hamilton döngüsü olduğunu doğrudan bir ispatla gösterin. Önce $T$'nin yönlü bir döngüsü olduğunu gösterin, en uzun olanı alın ve uzunluğunun $n$ olduğunu gösterin.
:::

::: exercise exr:dig-strong-scores {level=3}
$s_1 \le \dots \le s_n$, bir $T$ turnuvasının puan dizisi olsun. $T$'nin ancak ve ancak $1 \le k < n$ için $s_1 + \dots + s_k > \binom{k}{2}$ ise güçlü bağlantılı olduğunu gösterin.
:::

::: exercise exr:dig-richardson-strong {level=3}
$D$, uzunluğu tek sayı olan yönlü döngüsü olmayan güçlü bağlantılı bir yönlü çizge olsun. Bir $r$ köşesi seçin. $r$'den bir $v$ köşesine giden bütün yönlü yürüyüşlerin uzunluklarının paritesinin aynı olduğunu gösterin. Sonra $r$'den çift uzaklıktaki köşelerin kümesinin bir çekirdek olduğunu gösterin.
:::

::: exercise exr:dig-insertion-count {level=3}
Bir algoritma, $n$ köşeli bir turnuvanın bir Hamilton yolunu buluyor. Turnuvayı yalnızca iki köşe arasındaki oyunu kimin kazandığını sorarak öğreniyor. En kötü durumda en az $\log_2 n!$ kez sorduğunu gösterin. İpucu: geçişli bir turnuvanın cevap vereceği gibi cevap verin.
:::

::: exercise exr:dig-robbins-paper {level=4}
H. E. Robbins'in makalesini [@robbins1939] okuyun. Makalenin çözdüğü trafik problemini yazın ve ispatını @thm:dig-robbins ispatıyla karşılaştırın.
:::

::: exercise exr:dig-landau-paper {level=4}
H. G. Landau'nun puan yapıları üzerine makalesini [@landau1953] okuyun. Hayvan toplulukları hakkındaki hangi soru onu puan dizilerine götürdü? @thm:dig-landau-scores için kendi ispatını, Hall teoremiyle yapılan ispatla karşılaştırın.
:::

::: exercise exr:dig-semi-kernel-paper {level=4}
V. Chvátal ve L. Lovász'ın notunu [@chvatal1974] okuyun. Teoremlerini @def:dig-semi-kernel biçimine çevirin ve ispatlarını @thm:dig-semi-kernel ispatıyla karşılaştırın.
:::

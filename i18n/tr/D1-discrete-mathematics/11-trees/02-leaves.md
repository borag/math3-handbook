---
title: Yapraklar ve ağaçlarda tümevarım
source: content/D1-discrete-mathematics/11-trees/02-leaves.md
source_hash: "77876a12"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çok köşeli bir ağacın uçlarında, ötesine hiçbir şeyin gitmediği köşeler vardır. Bu yapraklar, tümevarımla yapılan ispatların tutamağıdır: bir yaprağı çıkarın, geriye kalan daha küçük bir ağaçtır.

## Yapraklar

::: definition def:leaf (Yaprak)
Bir çizgenin derecesi 1 olan köşesine **yaprak** (leaf) denir. Bir ağacın yaprak olmayan köşesine [iç köşe]{.idx} denir.
:::

::: lean def:leaf
:::

::: proposition prop:tree-two-leaves (İki yaprak)
$n \ge 2$ köşeli her ağacın en az iki yaprağı vardır.
:::

::: proof
$(v_0, v_1, \dots, v_k)$, $T$ ağacındaki en uzun yollardan biri olsun. $T$ bağlantılı olduğu ve bir ayrıtı bulunduğu için $k \ge 1$ olur. $v_k$ köşesinin $v_{k-1}$'den farklı bir $w$ komşusu olduğunu varsayalım. $w$ yolun üzerindeyse, örneğin $i < k - 1$ için $w = v_i$ ise, $(v_i, v_{i+1}, \dots, v_k, v_i)$ bir döngüdür ve ağaçta döngü bulunmaz. $w$ yolun üzerinde değilse, $(v_0, \dots, v_k, w)$ daha uzun bir yoldur. İkisi de olanaksızdır, bu yüzden $\deg v_k = 1$ olur. Aynı biçimde $\deg v_0 = 1$ olur ve $v_0 \ne v_k$ olur.
:::

::: lean prop:tree-two-leaves
:::

İkinci bir ispat saymaya dayanır. @thm:handshake gereğince ve $m = n - 1$ olduğundan derecelerin toplamı $2n - 2$ eder. $T$ bağlantılı ve $n \ge 2$ olduğu için her derece en az 1'dir. Derecelerden en çok biri 1 olsaydı toplam en az $1 + 2(n - 1) = 2n - 1$ olurdu. Aynı sayım daha fazlasını verir: $\ell$ yaprak varsa şu eşitlik geçerlidir:
$$ \sum_{v} (\deg v - 2) = 2(n - 1) - 2n = -2 , $$ {#eq:tree-leaf-sum}
ve her yaprak toplama $-1$ katar. Böylece yaprak sayısı şudur:
$$ \ell = 2 + \sum_{\deg v \ge 3} (\deg v - 2) . $$
Bir ağacın derecesi 3 ya da daha büyük olan köşesi yoksa, yani ağaç bir yol ise, ağacın tam olarak iki yaprağı vardır. @fig:tree-leaves içindeki resim, 7 yaprağı olan bir ağacı ve bir en uzun yolu gösterir.

::: figure fig:tree-leaves {fig=d1-tree-leaves width=0.6}
12 köşeli bir ağaç. 7 yaprak içi boş çizilmiştir. Derecesi en az 3 olan dört köşenin dereceleri 3, 3, 4 ve 3'tür ve $2 + 1 + 1 + 2 + 1 = 7$ verir. Uzunluğu 5 olan bir en uzun yol renklidir ve iki ucu da yapraktır.
:::

## Ağaçlarda tümevarım

::: proposition prop:tree-remove-leaf (Bir yaprağı çıkarmak)
$T$, $n \ge 2$ köşeli bir ağaç ve $v$ bir yaprağı olsun. O zaman $T - v$, $n - 1$ köşeli bir ağaçtır. Tersine, $T'$ bir ağaçsa ve $w$ yeni bir köşe olarak $T'$ ağacının bir köşesine bağlanırsa, ortaya çıkan çizge bir ağaçtır.
:::

::: proof
$T$ döngü içermediği için $T - v$ de döngü içermez. $x$, $y$, $T - v$ çizgesinin köşeleri olsun. $T$ içinde $x$'ten $y$'ye giden yol $v$'den geçmez, çünkü bir yolun iç köşesinin yol üzerinde iki komşusu vardır ve $v$'nin yalnızca bir komşusu vardır. Demek ki yol $T - v$ içindedir ve $T - v$ bağlantılıdır. Karşıt için, yeni çizge bağlantılıdır ve $T'$ çizgesinin $n'$ köşesi varsa yeni çizgenin $n' + 1$ köşesi ve $n'$ ayrıtı vardır. Bu yüzden @thm:tree-characterizations gereğince bir ağaçtır.
:::

::: lean prop:tree-remove-leaf
:::

Böylece her ağaç, tek bir köşeden başlayarak yapraklar birer birer eklenerek kurulur ve bütün ağaçlar hakkındaki bir önerme $n$ üzerinden tümevarımla ispatlanabilir. Adımda $n + 1$ köşeli bir $T$ ağacı alınır, bir $v$ yaprağı çıkarılır, $T - v$ ağacına tümevarım hipotezi uygulanır ve $v$ yerine konur.

::: example ex:tree-two-colours (Ağaç iki parçalıdır)
$n$ üzerinden tümevarımla, bir $T$ ağacının köşelerinin siyah ve beyaza, her ayrıt iki farklı rengi birleştirecek biçimde boyanabileceğini ispatlayalım. $n = 1$ için yapılacak bir şey yoktur. $n \ge 2$ için $v$, komşusu $u$ olan bir yaprak olsun. $T - v$ ağacını tümevarım hipotezine göre boyayın ve $v$'ye $u$'da olmayan rengi verin. Tek yeni ayrıt $uv$'dir ve iki farklı rengi birleştirir.
:::

::: pitfall pit:tree-build-up (Çıkarın, eklemeyin)
$n$ köşeli bir ağaçtan başlayıp bir yaprak ekleyen bir tümevarım adımı, önermeyi yalnızca bu adımın kurduğu ağaçlar için ispatlar. Burada bunlar @prop:tree-remove-leaf gereğince bütün ağaçlardır, ama başka çizge sınıflarında aynı örüntü başarısız olur. Güvenli bir adım, büyüklüğü $n + 1$ olan keyfî bir nesneden başlar ve onu küçültür.
:::

::: check chk:tree-leaves
1. Bir ağacın 3 köşesinin derecesi 3, 2 köşesinin derecesi 4'tür ve diğer bütün köşeleri yapraktır. Kaç yaprağı vardır ve kaç köşesi vardır?
2. $n \ge 3$ köşeli bir ağacın en çok kaç yaprağı olabilir? Hangi ağaçlarda olur?
3. $n \ge 3$ için $K_{1,n-1}$ yıldızının merkezinin, yaprak olmayan tek köşe olduğunu gösterin.
:::

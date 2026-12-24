---
title: "Sonsuza gitmek"
source: content/G17-geometric-group-theory/05-ends-of-groups/01-gend-opening.md
source_hash: "e306871e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, köşeleri $V$ olan bir çizge ve $K \subseteq V$ sonlu bir küme olsun. $K$'nin köşelerini ve bu köşelerdeki bütün ayrıtları sildiğimizde geriye kalan çizgeyi $X \setminus K$ ile gösteririz. Bu çizge bileşenlere ayrılır ve bir bileşeni, köşelerinin kümesi olarak düşünürüz. Bileşenlerin bazıları sonlu, bazıları sonsuzdur. Kaç tanesinin sonsuz olduğunu soruyoruz.

::: example ex:gend-first (Üç grup)
**Tam sayılar.** $X$, $\mathbb{Z}$'nin $1$ üretecine göre Cayley çizgesi olsun ve $K = \{ -n, \dots, n \}$ olsun. O zaman $X \setminus K$ çizgesinin iki bileşeni vardır: $n$'den büyük sayılar ve $-n$'den küçük sayılar. Her sonlu küme böyle bir $K$'nin içinde kalır. Bu yüzden sonlu bir küme hiçbir zaman ikiden fazla sonsuz bileşen bırakmaz.

**Düzlem kafesi.** $X$, $\mathbb{Z}^2$'nin Cayley çizgesi olsun ve $K$, noktalardan oluşan $[-n, n]^2$ karesi olsun. $K$'nin dışında karenin çevresini dolaşabilirsiniz, bu yüzden $X \setminus K$ bağlantılıdır. $K = \{ (p, q) : \max(|p|, |q|) = n \}$ halkası için iki bileşen vardır, ama bunlardan biri halkanın içidir ve sonludur.

**Serbest grup.** $X$, $F_2$'nin $a, b$ tabanına göre Cayley çizgesi olsun; bu çizge $T_4$ ağacıdır. $K = B(n)$ olsun. Uzunluğu $n + 1$ olan her $g$ elemanı için, indirgenmiş kelimesi $g$ ile başlayan elemanlar bir bileşen oluşturur ve $B(n)$'nin dışındaki her eleman bu bileşenlerden birine aittir. Uzunluğu $n + 1$ olan $4 \cdot 3^n$ indirgenmiş kelime vardır, bu yüzden $4 \cdot 3^n$ sonsuz bileşen vardır.
:::

Ağacın sonsuz sayıda ucu vardır, çünkü $4 \cdot 3^n$ sayısının bir sınırı yoktur. Bir grup, her büyük sonlu küme için tam olarak üç sonsuz bileşen bırakabilir mi? Bir çizge bunu yapabilir: üç ışını bir noktada birleştirin. Ama bir Cayley çizgesi her köşesinden bakıldığında aynı görünür ve @fig:gend-three bunun $3$ sayısını neden dışladığını gösterir.

::: figure fig:gend-three {fig=g17-gend-three width=0.95}
Üç uç, bir dördüncüsünü verir. Solda sonlu bir $K$ kümesi üç sonsuz bileşen bırakır. Sağda grubun bir $g$ elemanı $K$'yi birinci bileşen $C$'nin derinliklerine taşır; $C$, kesikli çizginin sağındaki kısımdır. $gK$'nin çevresinde yine üç sonsuz bileşen vardır. Bunlardan biri $K$'yi içerir, öbür ikisi, $D_1$ ve $D_2$, $C$'nin içinde kalır. Böylece $K$ ve $gK$ birlikte en az dört sonsuz bileşen bırakır.
:::

::: example ex:gend-generators (Başka üreteçler)
$\mathbb{Z}$'yi $1$ ve $2$ üreteçleriyle alın. Bu kez $0$ köşesinin silinmesi çizgeyi ayırmaz, çünkü $-1$'den $1$'e giden ayrıt kalır. $\{ 0, 1 \}$ kümesinin silinmesi ise ayırır ve daha büyük aralıklar önceki gibi iki sonsuz bileşen bırakır. Demek ki bir $K$ kümesi tek başına az şey söyler. Önemli olan, bütün büyük sonlu kümeler için davranıştır.
:::

Kısım 5.2-5.4'te sonlu köşe kümelerini sileriz, çünkü bu, metriğe uygundur. Kısım 5.5'ten itibaren sonlu ayrıt kümelerini sileriz, çünkü ayrıtları saymak daha kolaydır. Yerel sonlu bir çizgede iki yol da aynı uçları görür: sonlu bir köşe kümesinin yalnızca sonlu sayıda ayrıtı, sonlu bir ayrıt kümesinin de yalnızca sonlu sayıda uç noktası vardır.

::: check chk:gend-opening
1. $\mathbb{Z}$'nin $1$ ve $3$ üreteçlerine göre Cayley çizgesinden $0$, $1$ ve $2$'yi sildikten sonra çizgenin kaç sonsuz bileşeni olur?
2. $\mathbb{Z}/2 * \mathbb{Z}/3$ grubunun Cayley çizgesinden (@exr:wmet-triangle-tree) bir köşe silin. Geriye kaç bileşen kalır?
3. $\mathbb{Z}^2$'nin Cayley çizgesinde, silinmesi geriye tam olarak beş bileşen bırakan sonlu bir köşe kümesi bulun.
:::

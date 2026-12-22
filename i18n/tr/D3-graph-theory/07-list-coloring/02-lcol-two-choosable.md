---
title: 2-seçilebilir çizgeler
source: content/D3-graph-theory/07-list-coloring/02-lcol-two-choosable.md
source_hash: "e60f1a0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi çizgeler 2-seçilebilirdir? 2-seçilebilir bir çizge, @prop:lcol-choice-bounds gereğince iki parçalıdır, ama $K_{3,3}$ bunun yeterli olmadığını gösterir. Erdős, Rubin ve Taylor tam cevabı buldu [@erdos1979]. Cevaba göre 2-seçilebilir çizgeler azdır ve incedir.

## Göbek

Derecesi 1 olan bir köşenin tek bir komşusu vardır. Komşu hangi rengi alırsa alsın, 2 boyutlu bir listede köşe için yine bir renk kalır. Bu yüzden derecesi 1 olan köşeler önemli değildir ve onları çıkarırız.

::: definition def:lcol-core (Göbek)
$G$ bağlantılı bir çizge olsun. Derecesi 1 olan bir köşeyi çıkarın. Çizgede derecesi 1 olan bir köşe ve birden çok köşe olduğu sürece bunu tekrarlayın. $G$'den geriye kalan çizgeye [göbek]{.idx} denir.
:::

::: lean def:lcol-core
:::

Bir ağaç tek bir köşeye kadar küçülür, bu yüzden bir ağacın göbeği $K_1$'dir. $G$'nin bir döngüsü varsa göbek, $G$'nin her köşesinin derecesinin en az 2 olduğu en büyük alt çizgesidir. Böyle alt çizgelerin hepsinin birleşimi de bunlardan biridir ve derecesi 1 olan bir köşenin çıkarılması bu birleşimin hiçbir köşesine dokunmaz. Yani göbek, çıkarma sırasına bağlı değildir.

::: lemma lem:lcol-core (Göbek karar verir) {lean="none: Mathlib has no list coloring; the reduction to the core is long"}
Bağlantılı bir çizge, ancak ve ancak göbeği 2-seçilebilir ise 2-seçilebilirdir.
:::

::: proof
Göbek bir alt çizgedir ve $G$'nin listelerden bir boyaması göbeği de boyar. Tersine, göbeği kendi listelerinden boyayın. Sonra çıkarılan köşeleri çıkarılış sırasının tersiyle geri koyun. Her köşe geri gelirken tam olarak bir komşusu zaten yerindedir, bu yüzden iki renginden biri boştur.
:::

## Erdős, Rubin ve Taylor teoremi

$a, b, c \ge 1$ olsun ve bunlardan en çok biri 1'e eşit olsun. $\theta_{a,b,c}$ çizgesi, uzunlukları $a$, $b$ ve $c$ olan ve yalnızca uçlarını paylaşan üç yolla birleştirilmiş $x$ ve $y$ köşelerinden oluşur. Yani $\theta_{2,2,2}$, $K_{2,3}$'tür ve $\theta_{1,2,2}$, bir ayrıtı çıkarılmış $K_4$'tür.

::: theorem thm:lcol-ert (2-seçilebilir çizgeler) {lean="none: rests on lem:lcol-core and the list coloring of theta graphs; the proof is long"}
Bağlantılı bir çizge, ancak ve ancak göbeği $K_1$, çift uzunlukta bir döngü $C_{2m+2}$ ya da bir $m \ge 1$ için $\theta_{2,2,2m}$ ise 2-seçilebilirdir.
:::

$K_1$, uzunluğu çift sayı olan döngüler ve $\theta_{2,2,2}$ çizgelerinin 2-seçilebilir olduğunu ispatlıyoruz. $K_1$ için bu açıktır. $m \ge 2$ için $\theta_{2,2,2m}$ ispatı ve başka hiçbir göbeğin 2-seçilebilir olmadığının ispatı [@erdos1979] içindedir. İkinci kısım, öbür her göbek üzerinde kötü listeler kurar. Uzunluğu tek sayı olan bir döngü 2-boyanabilir bile değildir. Bir köşede ya da bir yolla birleşen iki döngü kötü listeler kabul eder, $\theta_{2,2,2m}$ dışındaki teta çizgeleri de öyle.

::: proposition prop:lcol-even-cycle (Çift uzunlukta döngüler 2-seçilebilirdir) {lean="none: Mathlib has no list coloring; the proof for even cycles is long"}
Uzunluğu çift olan her döngü 2-seçilebilirdir.
:::

::: proof
Döngü $v_1 v_2 \dots v_{2n}$ olsun ve $L$ her köşeye 2 boyutlu bir liste versin. Bütün listeler eşitse, örneğin $\{\alpha, \beta\}$ ise, indisi tek sayı olan köşelere $\alpha$'yı, diğerlerine $\beta$'yı verin. Uzunluk çift olduğu için bu boyama uygundur.

Aksi hâlde ardışık iki köşenin listeleri farklıdır. Döngüyü $L(v_1) \ne L(v_{2n})$ olacak şekilde numaralandırın. İki liste de 2 boyutludur, bu yüzden $L(v_1)$ içinde $L(v_{2n})$ içinde olmayan bir $\alpha$ rengi vardır. $v_1$'e $\alpha$ rengini verin. Sonra $v_2, v_3, \dots, v_{2n}$ köşelerini bu sırayla boyayın. $i \le 2n - 1$ olan her $v_i$'nin boyanmış tek bir komşusu vardır, $v_{i-1}$, bu yüzden iki renginden biri boştur. Son köşe $v_{2n}$'in boyanmış iki komşusu vardır, $v_{2n-1}$ ve $v_1$. Ama $c(v_1) = \alpha$ rengi $L(v_{2n})$ içinde değildir, bu yüzden yalnızca $v_{2n-1}$ bir rengi engeller ve $v_{2n}$ diğer rengi alır.
:::

Uzunluğun çift ya da tek olması yalnızca bütün listeler eşit olduğunda devreye girer. Bu, uzunluğu tek sayı olan döngüleri açıklar: eşit listelerle başarısız olurlar ve yalnızca onlarla.

::: proposition prop:lcol-k23 ($K_{2,3}$ 2-seçilebilirdir) {lean="none: Mathlib has no list coloring; the case analysis is long"}
$\theta_{2,2,2} = K_{2,3}$ çizgesi 2-seçilebilirdir.
:::

::: proof
$x$ ve $y$ derecesi 3 olan iki köşe olsun, $w_1, w_2, w_3$ da her biri $x$ ve $y$'ye komşu olan orta köşeler olsun. Bütün listeler 2 boyutlu olsun.

Önce $L(x)$ ve $L(y)$ listelerinin ortak bir $\alpha$ rengi olduğunu varsayın. Komşu olmayan $x$ ve $y$ köşelerinin ikisine de $\alpha$'yı verin. O zaman her $w_i$ için yalnız bir renk engellenmiştir ve listesinde başka bir renk vardır.

Şimdi $L(x)$ ve $L(y)$ listelerinin ayrık olduğunu varsayın. $\sigma \in L(x)$ ve $\tau \in L(y)$ olan dört $(\sigma, \tau)$ ikilisi vardır ve her ikilide $\sigma \ne \tau$'dur. $x$ köşesi $\sigma$'yı, $y$ köşesi $\tau$'yu alırsa, bir $w_i$ orta köşesi tam olarak $L(w_i) = \{\sigma, \tau\}$ olduğunda sıkışır. $L(x)$ ve $L(y)$ ayrık olduğu için $L(w_i)$ kümesi $(\sigma, \tau)$ ikilisini belirler, bu yüzden her orta köşe en çok bir ikili için sıkışır. Üç orta köşe dört ikiliden en çok üçünü engeller. Hiçbir orta köşenin engellemediği bir ikili seçin, sonra her $w_i$'ye boş bir renk verin.
:::

Dört orta köşeyle sayım işe yaramaz. $L(x) = \{1, 2\}$ ve $L(y) = \{3, 4\}$ listeleri ile $\{1, 3\}$, $\{1, 4\}$, $\{2, 3\}$, $\{2, 4\}$ orta listeleri dört ikilinin hepsini engeller, bu yüzden $K_{2,4}$ 2-seçilebilir değildir. @fig:lcol-theta bu listeleri ve yanında teoremin 2-seçilebilir olduğunu söylediği bir $\theta_{2,2,4}$ çizgesini gösteriyor.

::: figure fig:lcol-theta {fig=d3-lcol-theta width=0.8}
Solda: hiçbir boyamayı kabul etmeyen 2 boyutlu listelere sahip $K_{2,4}$. Soldaki $x$ köşesinin ve sağdaki $y$ köşesinin listeleri ayrıktır ve $x$ ile $y$ için dört renk ikilisinin her biri bir orta köşenin listesidir. Sağda: listeleri olan $\theta_{2,2,4}$ ve bu listelerden bir boyama, kalın yazıyla.
:::

`examples/D3/listcolor` içindeki program bu olguları arama yoluyla kontrol eder. `BadLists`, $K_{3,3}$ ve $K_{2,4}$ için kötü listeler bulur. `Choosable` ise küçük paletlerle $C_4$, $C_6$, $K_{2,3}$ ve $\theta_{2,2,4}$ için hiç kötü liste bulmaz.

::: check chk:lcol-two-choosable
1. $abcd$ 4-döngüsü, $d e f$ yolu ve $f g h$ üçgeninden oluşan çizgenin göbeğini bulun. Çizge 2-seçilebilir mi?
2. $C_5$ üzerinde hiçbir boyamayı kabul etmeyen 2 boyutlu listeler verin. Ayrıca $C_5$ üzerinde bütün listelerin farklı olduğu ve bir boyamayı kabul eden 2 boyutlu listeler verin.
3. @prop:lcol-even-cycle ispatında $v_1$ neden $L(v_{2n})$ içinde olmayan bir renk almalıdır?
:::

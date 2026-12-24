---
title: Teoremin sınırları
source: content/D3-graph-theory/07-list-coloring/05-lcol-voigt.md
source_hash: "dbde24f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Thomassen teoremi düzlemsel çizgeler için 5 boyutlu listeler verir. Dört renk teoremi ise bütün listeler eşit olduğunda 4 renk verir. 4 boyutlu listeler yeter mi? Voigt 1993'te yetmediğini gösterdi [@voigt1993]. Onun örneğinde 238 köşe vardır. Biz, Gutner'in [@gutner1996] tarzındaki bir düzenekle kurulmuş daha küçük bir örnek veriyoruz.

## 4-seçilebilir olmayan bir düzlemsel çizge

::: theorem thm:lcol-voigt (Voigt teoremi) {lean="none: needs an explicit planar graph with many vertices and a proof that it is planar"}
4-seçilebilir olmayan bir düzlemsel çizge vardır.
:::

İspat, küçük bir düzlem çizgesinin, yani düzeneğin, birçok kopyasını birleştirir. Düzeneğin dış yüzünde $u$ ve $v$ adlı iki köşe vardır. $u$ ve $v$ verilen iki renge sahip olduğunda düzeneğin hiçbir boyaması yoktur. @fig:lcol-voigt düzeneği gösterir.

::: figure fig:lcol-voigt {fig=d3-lcol-voigt width=0.9}
$a$ ve $b$ renkleri için düzenek. $x_1 x_2 x_3$ ve $y_1 y_2 y_3$ üçgenleri kalın çizilmiştir. Her köşe kendi listesiyle gösterilir. $u$ köşesi $a$ rengini, $v$ köşesi $b$ rengini aldığında $w$ köşesi 1 ya da 2 rengini alır. $w = 1$ ise sol üçgende yalnızca 3 ve 4 renkleri kalır, $w = 2$ ise sağ üçgende yalnızca 5 ve 6 kalır.
:::

::: proof
$a$ ve $b$, $\{1, \dots, 6\}$ kümesinde olmayan iki renk olsun. $G_{a,b}$ düzeneğinin köşeleri $u, v, w, x_1, x_2, x_3, y_1, y_2, y_3$ ve ayrıtları şunlardır:

- $x_1 x_2 x_3$ ve $y_1 y_2 y_3$ üçgenleri;
- $w$ köşesinin $u$, $v$, $x_1$, $x_3$, $y_1$ ve $y_3$ köşelerine bağlanan ayrıtları;
- $u$ köşesinin $x_1$, $x_2$, $y_1$ ve $y_2$ köşelerine bağlanan ayrıtları;
- $v$ köşesinin $x_2$, $x_3$, $y_2$ ve $y_3$ köşelerine bağlanan ayrıtları.

@fig:lcol-voigt içindeki çizim, çizgenin $u$ ve $v$ dış yüzde olacak biçimde düzlemsel olduğunu gösterir. $u$ ve $v$ dışındaki yedi köşenin listelerinin boyutu 4'tür:
$$ L(w) = \{a, b, 1, 2\}, \quad L(x_1) = \{a, 1, 3, 4\}, \quad L(x_2) = \{a, b, 3, 4\}, \quad L(x_3) = \{b, 1, 3, 4\}, $$
ve $L(y_i)$, $L(x_i)$ listesinde 1, 3, 4 yerine 2, 5, 6 yazılarak elde edilir.

$G_{a,b}$ için $u$'ya $a$ rengini, $v$'ye $b$ rengini veren hiçbir $L$-boyamasının olmadığını gösteririz. $w$ köşesi $u$ ve $v$ ile komşudur, bu yüzden rengi 1 ya da 2'dir. Rengi 1 olsun. $x_1$ köşesi $u$ ve $w$ ile komşudur, bu yüzden $a$ ya da 1 rengini alamaz. $x_2$ köşesi $u$ ve $v$ ile komşudur, bu yüzden $a$ ya da $b$ rengini alamaz. $x_3$ köşesi $v$ ve $w$ ile komşudur, bu yüzden $b$ ya da 1 rengini alamaz. Böylece $x_1 x_2 x_3$ üçgeninin üç köşesi de renklerini $\{3, 4\}$ kümesinden almak zorundadır ve bu olanaksızdır. $w$ köşesinin rengi 2 ise aynı gerekçe, 5 ve 6 renkleriyle $y_1 y_2 y_3$ üçgeni için geçerlidir.

Şimdi $P = \{7, 8, 9, 10\}$ olsun. $P$ içindeki farklı renklerden oluşan 12 sıralı $(a, b)$ ikilisinin her biri için $G_{a,b}$ düzeneğinin bir kopyasını alın. 12 kopyanın hepsini $u$ ve $v$ köşelerinde birleştirin ve $uv$ ayrıtını ekleyin. Elde edilen $H$ çizgesinin $2 + 12 \cdot 7 = 86$ köşesi vardır. $H$ düzlemseldir: her kopyayı $u$ ile $v$ arasında kendi bölgesine çizin, bölgeler yan yana dursun, $uv$ ayrıtını da bir bölgeye daha çizin. $u$ ve $v$ köşelerine $P$ listesini verin, her kopyanın öbür köşelerine de düzenekteki listelerini verin.

$H$'nin her listesinin boyutu 4'tür. $H$'nin bir $L$-boyamasında komşu $u$ ve $v$ köşeleri, $P$ içinden iki farklı renk olan $a$ ve $b$ renklerini alır. O zaman $G_{a,b}$ kopyasının, gösterdiğimiz gibi, hiçbir boyaması yoktur. Demek ki $H$ 4-seçilebilir değildir.
:::

`examples/D3/listcolor` içindeki bir arama, düzeneğin $u = a$ ve $v = b$ iken boyamasının olmadığını, ama $u = b$ ve $v = a$ iken bir boyamasının olduğunu doğrular. Bu yüzden $H$ için her sıralı ikiliye bir kopya gerekir.

## Üçgensiz çizgeler

$H$ çizgesinde birçok üçgen vardır ve argüman onlara ihtiyaç duyar: her düzenek iki renkli bir üçgenle biter. Üçgensiz düzlemsel çizgelerin ayrıtları daha azdır ve daha kısa listeler yeter. Kratochvíl ve Tuza aşağıdaki sınırı belirtti [@kratochvil1994].

::: proposition prop:lcol-triangle-free (Üçgensiz düzlemsel çizgeler) {lean="none: needs Euler's formula for plane graphs, which Mathlib does not have"}
Üçgeni olmayan her düzlemsel çizge 4-seçilebilirdir.
:::

::: proof
$H$, böyle bir çizgenin bir alt çizgesi olsun. $H$ düzlemseldir ve üçgeni yoktur. $H$'nin derecesi en çok 3 olan bir köşesi olduğunu gösteririz. $H$'nin bir bileşenini alın. Bileşenin en çok iki köşesi varsa dereceleri en çok 1'dir. Aksi hâlde @prop:planar-edge-bound bileşen için $m \le 2n - 4$ verir. Dereceleri toplamı en çok $4n - 8 < 4n$ olur ve bir köşenin derecesi en çok 3'tür. Böylece çizge 3-dejeneredir (@def:vcol-degenerate), boyama sayısı en çok 4'tür ve @prop:lcol-choice-bounds iddiayı verir.
:::

Voigt ayrıca 3-seçilebilir olmayan üçgensiz bir düzlemsel çizge de buldu, bu yüzden 4 sınırı iyileştirilemez. Grötzsch teoremine göre bu çizgeler 3-boyanabilir, yani burada da listeler daha çok renk ister.

## Yönlendirmeler ve Alon-Tarsi teoremi

Düzlemsel iki parçalı bir çizgenin üçgeni yoktur, bu yüzden 4-seçilebilirdir. Üçüncü bir yöntem, bu çizgeler için 3 boyutlu listeler verir. Yöntem yönlü çizgeleri kullanır (@def:kcon-directed-graph).

::: definition def:lcol-orientation (Yönlendirme)
$V(G)$ üzerinde, $G$'nin her $uv$ ayrıtı için $uv$ ve $vu$ yaylarından tek birini içeren ve başka yay içermeyen bir $D$ yönlü çizgesine $G$'nin bir **yönlendirme**si (orientation) denir. $D$ içinde $v$ köşesinin çıkış derecesini $\deg^{+}_D(v)$ ile yazarız.
:::

::: lean def:lcol-orientation
:::

@prop:lcol-choice-bounds içindeki $\operatorname{ch}(G) \le \operatorname{col}(G)$ sınırı köşelerin bir sırasını kullanır ve her köşe yalnızca kendinden öncekileri görür. Yönlendirme daha genel bir araçtır. Her ayrıtı sonraki uçtan önceki uca doğru yönlendirin. O zaman $\deg^{+}_D(v)$, $v$'nin kendinden önceki komşularının sayısıdır ve $\deg^{+}_D(v) + 1$ boyutlu listeler yeter. Bir sıradan elde edilen yönlendirmede yönlü döngü yoktur. Alon ve Tarsi, yönlü döngülere izin veren bir koşul buldu [@alon1992].

$D$'nin bir [Euler alt çizgesi]{.idx}, her köşenin kuyruğu olduğu yay sayısının başı olduğu yay sayısına eşit olduğu bir $F$ yay kümesidir. Boş küme de bir Euler alt çizgesidir. $|F|$ çift ya da tek olduğuna göre $F$'ye çift ya da tek deyin.

::: theorem thm:lcol-alon-tarsi (Alon-Tarsi teoremi) {lean="none: Mathlib has the Combinatorial Nullstellensatz, but the graph polynomial and the count of Eulerian subgraphs are a long proof"}
$D$, $G$'nin bir yönlendirmesi olsun ve $D$'nin çift Euler alt çizgelerinin sayısı tek olanların sayısından farklı olsun. $L$, her $v$ köşesi için $|L(v)| > \deg^{+}_D(v)$ olan bir liste ataması olsun. O zaman $G$'nin bir $L$-boyaması vardır.
:::

İspat, $D$'nin $uv$ yayları üzerinden $\prod (x_u - x_v)$ polinomunu inceler. Burada vermiyoruz; [@alon1992] içindedir.

$D$'de yönlü döngü yoksa boş kümeden başka Euler alt çizgesi yoktur. Bir tane çift Euler alt çizgesi vardır, tek olan yoktur ve teorem açgözlü sınırı yeniden verir. İki parçalı bir çizgede her Euler alt çizgesi, ortak yayı olmayan yönlü döngülerin birleşimidir ve her döngünün uzunluğu çifttir. Bu yüzden her Euler alt çizgesi çifttir, tek olan yoktur ve teorem her yönlendirme için geçerlidir.

::: corollary cor:lcol-planar-bipartite (Düzlemsel iki parçalı çizgeler) {lean="none: needs Euler's formula for plane graphs and the Alon-Tarsi theorem"}
Her düzlemsel iki parçalı çizge 3-seçilebilirdir.
:::

::: proof
$G$ düzlemsel ve iki parçalı olsun. Bir önceki paragrafa göre, her köşe için $\deg^{+}_D(v) \le 2$ olan bir yönlendirme bulmak yeter. $n'$ köşeli bir alt çizgenin $2n'$'den az ayrıtı vardır. Bunu görmek için, üçgeni olmayan ve en az üç köşeli her bileşene @prop:planar-edge-bound uygulayın. Daha küçük bir bileşenin en çok bir ayrıtı vardır. Böylece boş olmayan her $S$ ayrıt kümesi $|S|/2$'den çok köşeye değer. Şimdi her köşeye iki yer verin. @thm:hall gereğince her ayrıtı uçlarından birindeki bir yere gönderen bir eşleme vardır ve her ayrıtı o uçtan uzağa doğru yönlendiririz. Ayrıntılar @exr:lcol-planar-bipartite alıştırmasındadır.
:::

::: check chk:lcol-voigt
1. Düzenekte $u$ köşesi $b$ rengini, $v$ köşesi $a$ rengini alsın. Bir $L$-boyaması bulun.
2. $H$ çizgesi neden $uv$ ayrıtına ihtiyaç duyar?
3. 4-döngüsünün çıkış dereceleri en çok 1 olan bir yönlendirmesi olduğunu gösterin ve Alon-Tarsi teoremiyle 2-seçilebilir olduğunu gösterin.
:::

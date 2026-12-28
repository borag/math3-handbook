---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/08-matroids/exercises.md
source_hash: "0499793a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mati-double-edge-ranks {level=1}
Bir çizgenin 1, 2, 3 köşeleri, 1 ile 2 arasında iki paralel $a, b$ ayrıtı, bir $c = 23$ ayrıtı ve bir $d = 13$ ayrıtı vardır. 16 ayrıt kümesinin hepsinin rankını, bütün devreleri ve bütün tabanları bulun.
:::

::: exercise exr:mati-cycle-dual {level=1}
$M$, $n \ge 2$ ayrıtlı bir döngünün matroidi olsun. $M^*$'ın tabanlarını, rank fonksiyonunu ve devrelerini bulun. $M^*$ hangi çizgenin matroididir?
:::

::: exercise exr:mati-not-a-matroid {level=1}
Bir yolun, bu sırayla üç $a, b, c$ ayrıtı vardır. Bir ayrıtlar kümesine, bir eşlemeyse bağımsız deyin. Bunun bir matroid olmadığını gösterin. Açgözlü algoritmanın başarısız olduğu ağırlıklar verin ve aileyi iki bölüntü matroidinin ortak bağımsız kümeleri olarak yazın.
:::

::: exercise exr:mati-arboricity-k7 {level=1}
$K_7$'nin ağaçsallığının 4 olduğunu gösterin ve onu örten dört orman bulun. $K_n$'nin ağaçsallığı nedir?
:::

::: exercise exr:mati-circuit-elimination {level=2}
$C_1 \neq C_2$, bir matroidin ortak bir $e$ elemanı olan iki devresi olsun.

1. $(C_1 \cup C_2) - e$'nin bir devre içerdiğini gösterin.
2. $f \in C_1 \setminus C_2$ olsun. $(C_1 \cup C_2) - e$'de $f$'yi içeren bir devre bulunduğunu gösterin.
:::

::: exercise exr:mati-rank-to-independent {level=2}
$r$, @thm:mati-rank-axioms teoreminin üç özelliğini taşıyan bir fonksiyon olsun ve $r(S) = \lvert S \rvert$ ise $S$'ye bağımsız deyin. Bunun bir matroid verdiğini ve $r$'nin onun rank fonksiyonu olduğunu gösterin. $r(S + e) \le r(S) + 1$ ile başlayın, sonra @lem:mati-no-gain lemmasını üç özellikten ispatlayın.
:::

::: exercise exr:mati-common-representatives {level=2}
$A_1, \dots, A_n$ ve $B_1, \dots, B_n$, $E$'nin alt kümeleri olsun. $i \in I$ olan $A_i$'lerin birleşimine $A(I)$, aynı biçimde $B(J)$ yazarız. Her $i$ için bir tane olmak üzere $A_i$ kümelerini ve başka bir sırayla $B_j$ kümelerini de temsil eden $n$ farklı eleman arıyoruz.

1. @prop:mati-rado ve @exr:mati-transversal alıştırmasının matroidiyle gösterin: bunlar ancak ve ancak bütün $I, J \subseteq \{1, \dots, n\}$ için $\lvert A(I) \cap B(J) \rvert \ge \lvert I \rvert + \lvert J \rvert - n$ ise vardır.
2. $nd$ çocukluk bir sınıf spor için $d$ çocukluk $n$ takıma, müzik için başka bir biçimde $d$ çocukluk $n$ takıma ayrılıyor. İki türden her takımda bunlardan biri bulunacak biçimde $n$ çocuk seçilebileceğini gösterin.
:::

::: exercise exr:mati-arborescence {level=2}
$D$, $n$ köşeli ve bir $r$ kökü olan bir yönlü çizge olsun. $r$ köklü yönlü ağaçları, çizgesel bir matroid ile bir bölüntü matroidinin ortak tabanları olarak betimleyin. Sonra @cor:mati-common-base sonucundan, her köşeye $r$'den ulaşılabiliyorsa böyle bir köklü yönlü ağacın var olduğunu çıkarın.
:::

::: exercise exr:mati-greedy-half {level=2}
$w \ge 0$ ağırlıklar ve $M_1$, $M_2$, $E$ üzerinde matroidler olsun. Elemanları azalan ağırlıkla gözden geçirin ve küme iki matroidde de bağımsız kalıyorsa elemanı alın. Sonucun ağırlığının, en ağır bir ortak bağımsız kümenin ağırlığının en az yarısı olduğunu gösterin. Yarıdan çok fazla olmadığı bir örnek bulun.
:::

::: exercise exr:mati-red-edges {level=2}
Bağlantılı bir çizgenin her ayrıtı kırmızı ya da mavidir. $p$, bir kapsayan ağaçtaki kırmızı ayrıtların en küçük, $q$ en büyük sayısı olsun. $p \le k \le q$ olan her $k$ için tam olarak $k$ kırmızı ayrıtlı bir kapsayan ağaç olduğunu gösterin. $p$ ve $q$ için rank fonksiyonuyla formüller bulun.
:::

::: exercise exr:mati-dual-minors {level=2}
$E$ üzerindeki her $M$ matroidi ve her $S \subseteq E$ için $(M \setminus S)^* = M^* / S$ ve $(M / S)^* = M^* \setminus S$ olduğunu gösterin. Bu, bir düzlem çizgesinin $e$ ayrıtı ve $e^*$ ayrıtı hakkında ne söyler?
:::

::: exercise exr:mati-edge-connected {level=2}
$G$, $2k$-ayrıt-bağlantılı bir çizge olsun. $G$'nin ortak ayrıtı olmayan $k$ kapsayan ağacı olduğunu ve bunun herhangi $k$ ayrıtın çıkarılmasından sonra da doğru olduğunu gösterin. $k \ge 2$ için, böyle $k$ ağacı olmayan $(2k - 1)$-ayrıt-bağlantılı bir çizge bulun.
:::

::: exercise exr:mati-shannon {level=3 source=lehman1964}
Kesen ve Birleştiren adlı iki oyuncu, en az iki köşeli bağlantılı bir çizge üzerinde oynar. Sırayla hamle yaparlar ve Kesen başlar. Kesen, sabitlenmemiş bir ayrıtı çıkarır. Birleştiren bir ayrıtı sabitler ve onu daha sonra kimse çıkaramaz. Sonunda sabitlenen ayrıtlar bir kapsayan ağaç içeriyorsa Birleştiren kazanır. Birleştiren'in ancak ve ancak çizgenin ortak ayrıtı olmayan iki kapsayan ağacı varsa bir kazanma stratejisi olduğunu gösterin.
:::

::: exercise exr:mati-base-exchange-edges {level=3}
$B \neq B'$, bir matroidin tabanları olsun.

1. $x \in B \setminus B'$ olsun. $B - x + y$ ve $B' - y + x$'in ikisi de taban olacak biçimde bir $y \in B' \setminus B$ elemanı olduğunu gösterin.
2. $\chi^B$'den $\chi^{B'}$'ye giden doğru parçasının ancak ve ancak $\lvert B \setminus B' \rvert = 1$ ise @cor:mati-bases içindeki taban politopunun bir ayrıtı olduğunu gösterin.
:::

::: exercise exr:mati-transversal {level=3}
$G$, tarafları $X$ ve $Y$ olan iki parçalı bir çizge olsun. Bir eşlemenin örttüğü $I \subseteq X$ kümelerinin ailesini, rankı en çok 1 olan $\lvert Y \rvert$ matroidin birleşimi olarak yazın. Bunun bir matroid olduğu sonucuna varın, rank fonksiyonunu bulun ve Hall teoremini çıkarın.
:::

::: exercise exr:mati-weighted-algorithm {level=4}
Bu alıştırma, Kısım 8.8'in algoritmasının doğru olduğunu ispatlar. $I$, $k$ elemanlı bir ortak bağımsız küme ve $w = w_1 + w_2$ olsun. $i = 1, 2$ için $I$, $M_i$'nin $k$ elemanlı bağımsız kümeleri arasında en büyük $w_i$ ağırlığını taşısın. $I = \emptyset$ için $w_1 = w$ alın. $M_1$'in bir $y \to x$ yayının uzunluğu $w_1(y) - w_1(x)$, $M_2$'nin bir $x \to y$ yayının uzunluğu $w_2(y) - w_2(x)$ olsun.

1. Bu uzunlukların negatif olmadığını gösterin. Bir $x_0$ başlangıcından bir $x_m$ bitişine giden bir yol için, yaylarının toplamına $-w_1(x_0) - w_2(x_m)$ ekleyin. Kısım 8.8'in uzunluğunu elde ettiğinizi gösterin.
2. $d(e)$, bir $x_0$ başlangıcından $e$'ye giden bütün yollar üzerinden, $-w_1(x_0)$ artı yayların toplamının minimumu olsun. Yol yoksa büyük bir sayı alın. $w_1' = w_1 + d$ ve $w_2' = w_2 - d$ olsun. Her $y \to x$ yayı için $w_1'(x) \le w_1'(y)$ ve her $x \to y$ yayı için $w_2'(x) \le w_2'(y)$ olduğunu, algoritmanın yolu üzerinde eşitlik olduğunu gösterin.
3. Bir bitişe ulaşılabilsin. Her $x$ başlangıcı için $w_1'(x) \le 0$ ve her $y \in I$ için $w_1'(y) \ge 0$ olduğunu gösterin. $M_1$'in hiçbir bağımsız kümesinin $w_1'$ ağırlığının $I$'nınkinden büyük olmadığı sonucuna varın. $M_2$ için karşılık gelen ifade nedir?
4. Yolun uzunluğu en küçük, böyle yollar arasında yay sayısı da en az olsun. @lem:mati-exchange ile $I'$'nün iki matroidde de bağımsız olduğunu gösterin.
5. $I'$'nün $k + 1$ elemanlı en ağır bir ortak bağımsız küme olduğunu ve bunu $w_1'$ ile $w_2'$'nün ispatladığını gösterin.
:::

::: exercise exr:mati-random-rainbow {level=2 compute=true}
10 köşeli ve $m$ ayrıtlı rastgele çizgeler alın ve her ayrıta 9 renkten rastgele birini verin. $m = 15, 20, 25, 30, 40$ için 1000 çizgenin kaçının bağlantılı olduğunu ve 9 rengin hepsini taşıdığını sayın. Bunların kaçının bütün renkleri içeren bir kapsayan ağacı vardır? Ayrıtların sırasıyla yapılan açgözlü seçim ne sıklıkla bir tane bulur?
:::

::: exercise exr:mati-lean-bound {level=2 lean=true}
Mathlib'de bir $M$ matroidinde bir $S$ kümesinin rankı `M.eRk S` olarak vardır. @thm:mati-intersection teoreminin kolay yarısını Lean ile ifade edip ispatlayın: her ortak bağımsız $I$ kümesi ve her $S$ için $\lvert I \rvert \le r_1(S) + r_2(E \setminus S)$.
:::

## Konuşalım

- *Anlatın.* Bir arkadaşınız için açılış çizgesini renkleriyle çizin. Arkadaşınız, hiçbiri sığmayana kadar bisiklet yollarını birer birer seçsin. Sonra birlikte bir değiştirmeler zinciri bulun.
- Bir kasaba, firmaların adil seçimi için kurallar istiyor. Hangi kurallar bölüntü matroidleridir? Hangi kurallar fazladır?
- Bir sertifika, programınıza güvenmeyen birini ikna eder. Böyle bir ispatı başka nerede istersiniz?
- Proje: Tanıdığınız bir ağ alın, örneğin bir parkın yolları. Ortak ayrıtı olmayan kaç kapsayan ağacı vardır ve bunun nedeni hangi bölüntüdür?

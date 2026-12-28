---
title: Matroid politopu
source: content/C7-combinatorial-optimization/08-matroids/04-mati-polytope.md
source_hash: "ccdc7de2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir üçgenin $a, b, c$ ayrıtlarının ağırlıkları 5, 3, 2 olsun. En ağır bir orman arıyoruz. Açgözlü algoritma $a$'yı, sonra $b$'yi alır ve $c$'yi reddetmek zorundadır. Değer 8'dir. Neden daha iyi bir orman yoktur? D12 bir değiştirmeyle cevap verdi. Şimdi Bölüm 2'deki gibi sayılarla bir cevap istiyoruz.

Her $F$ ormanının $\{a\}$'da en çok 1, $\{a, b\}$'de en çok 2 ve $\{a, b, c\}$'de en çok 2 ayrıtı vardır. Bu üç eşitsizliği 2, 1 ve 2 ile çarpın. $F$'nin $x$ geliş vektörü için sol taraf
$$ 2 x_a + (x_a + x_b) + 2 (x_a + x_b + x_c) = 5 x_a + 3 x_b + 2 x_c , $$
olur, sağ taraf ise $2 \cdot 1 + 1 \cdot 2 + 2 \cdot 2 = 8$'dir. Demek ki hiçbir orman 8'den ağır değildir. Üç çarpan, sıralanmış ağırlıkların $5 - 3$, $3 - 2$ ve $2 - 0$ farklarıdır. Bu her matroid için işler.

## Açgözlü algoritma bir dual çözüm bulur

Bir $x \in \mathbb{R}^E$ vektörü için, $e \in S$ olan $x_e$'lerin toplamına $x(S)$ yazarız; ağırlıklar için de aynı biçimde $w(I)$ yazarız. Bağımsız bir $I$ kümesi her $S$ için $\lvert I \cap S \rvert \le r(S)$'yi sağlar. Demek ki geliş vektörü şu sistemi çözer:
$$ x_e \ge 0 \ \ (e \in E), \qquad x(S) \le r(S) \ \ (S \subseteq E) . $$ {#eq:mati-system}

::: theorem thm:mati-polytope (Edmonds: matroid politopu) {lean="none: Mathlib has no polytopes of matroids; checked by the Go tests"}
$M$, $E$ üzerinde, rank fonksiyonu $r$ olan bir matroid olsun. @eq:mati-system sistemi tümüyle dual tam sayılıdır ve çözümleri, bağımsız kümelerin geliş vektörlerinin dışbükey örtüsünü oluşturur. Bu politopa $M$'nin **matroid politopu** (matroid polytope) denir.
:::

İspatın iki adımı vardır. Açgözlü algoritmadan tam sayılı bir dual çözüm okuruz, sonra da Bölüm 2'nin sonuçlarını uygularız.

::: proof
*Adım 1: dual çözüm.* $w$ her eleman için bir tam sayı ağırlık olsun. Elemanları $w(e_1) \ge \dots \ge w(e_k) > 0$ olacak ve öbür elemanların ağırlığı en çok 0 olacak biçimde sıralayın. $S_i = \{e_1, \dots, e_i\}$ olsun. Açgözlü algoritma $e_1, \dots, e_k$'yi sırayla gözden geçirir ve küme bağımsız kaldıkça elemanı alır. $I$ onun sonucu olsun. $i$. adımdan sonra $I \cap S_i$ kümesi $S_i$'nin maksimal bir bağımsız alt kümesidir: önce reddedilmiş bir eleman daha sonra eklenemez. Demek ki her $i$ için $\lvert I \cap S_i \rvert = r(S_i)$'dir. Şöyle tanımlayın:
$$ y_{S_i} = w(e_i) - w(e_{i+1}) \ \ (i < k), \qquad y_{S_k} = w(e_k) , $$ {#eq:mati-chain-dual}
ve bütün öbür kümeler için $y_S = 0$ olsun. Bu sayılar tam sayıdır ve negatif değildir. $j \le k$ için, $e_j \in S$ olan $y_S$'lerin toplamı $y_{S_j} + \dots + y_{S_k} = w(e_j)$'dir. Demek ki
$$ w(I) = \sum_{j : \, e_j \in I} \ \sum_{i \ge j} y_{S_i} = \sum_{i=1}^{k} y_{S_i} \lvert I \cap S_i \rvert = \sum_{i=1}^{k} y_{S_i} \, r(S_i) . $$

Şimdi $x$, @eq:mati-system sisteminin herhangi bir çözümü olsun. $e_k$'den sonraki elemanlar $w x$'e pozitif hiçbir şey katmaz, dolayısıyla şu geçerlidir:
$$ w x \le \sum_{j=1}^{k} w(e_j) x_{e_j} = \sum_{i=1}^{k} y_{S_i} \, x(S_i) \le \sum_{i=1}^{k} y_{S_i} \, r(S_i) = w(I) . $$ {#eq:mati-greedy-bound}
Demek ki $\chi^I$ optimaldir. $y_S$ sayıları, $e_k$'den sonraki her $e$ için $-x_e \le 0$'ın çarpanı olan $-w(e)$ ile birlikte, dual programın bir optimal çözümüdür. Bunlar tam sayıdır. Demek ki sistem tümüyle dual tam sayılıdır.

*Adım 2: politop.* Sistem $0 \le x_e \le r(\{e\}) \le 1$ verir, dolayısıyla çözümler $[0, 1]^E$'de sınırlı bir çokyüzlü oluşturur. $r(S)$ sağ tarafları tam sayıdır, dolayısıyla bütün köşeleri tam sayı noktalarıdır (@thm:pldy-tdi). $[0, 1]^E$'nin bir tam sayı noktası, bir $F$ kümesi için $\chi^F$'dir ve $S = F$ için @eq:mati-system, $\lvert F \rvert \le r(F)$ verir. Demek ki $F$ bağımsızdır. Şimdi @cor:pldy-right-system, çokyüzlünün, $F$'si bağımsız olan $\chi^F$ vektörlerinin dışbükey örtüsü olduğunu söyler.
:::

$y_S > 0$ olan kümeler, her biri bir sonrakinin içinde olan bir $S_1 \subset S_2 \subset \dots$ zinciri oluşturur. Bunu aklınızda tutun. Kısım 8.8'de iki matroidin birlikte çalışmasını bu zincirler sağlar.

@fig:mati-polytope, bir üçgenin çizgesi için politopu gösterir.

::: figure fig:mati-polytope {fig=c7-mati-polytope width=0.6}
Ayrıtları $a, b, c$ olan bir üçgenin matroid politopu. Bu, $x_a + x_b + x_c \le 2$ eşitsizliğinin kesip attığı $abc$ köşesi çıkarılmış birim küptür. Yedi köşe ormanlardır. Renkli yüz $ab$, $ac$, $bc$ kapsayan ağaçlarına aittir.
:::

Üçgen için gereken eşitsizlikler, $x \ge 0$ ile birlikte yalnızca $x_e \le 1$ ve $x(E) \le 2$'dir. $\{a, b\}$'nin eşitsizliği başka iki eşitsizliğin toplamıdır. Genel olarak $2^{\lvert E \rvert}$ eşitsizliğin birçoğu gereksizdir, ama yine de üstel sayıda eşitsizlik gerekli olabilir. Bunun zararı yoktur, çünkü açgözlü algoritma politop üzerinde listeye bakmadan optimizasyon yapar. O zaman @thm:pldy-gls gereğince ayırma da yapabiliriz: verilen bir $x$ için, polinom zamanda, $x(S) > r(S)$ olan bir küme bulabilir ya da böyle bir küme olmadığını öğrenebiliriz.

## Tabanlar

::: corollary cor:mati-bases (Taban politopu) {lean="none: a face of the matroid polytope"}
$M$'nin tabanlarının geliş vektörlerinin dışbükey örtüsü, @eq:mati-system sisteminin $x(E) = r(E)$ olan çözümlerinin kümesidir. Bu, matroid politopunun bir yüzüdür. İşaretleri ne olursa olsun bütün ağırlıklar için, negatif ağırlıklarda durmayan açgözlü algoritma en ağır bir taban bulur.
:::

::: proof
$x(E) \le r(E)$ eşitsizliği politop üzerinde geçerlidir, dolayısıyla eşitlik bir yüz verir (@thm:pldy-faces). Bir yüzün köşeleri politopun köşeleridir, dolayısıyla $F$'si bağımsız ve $\lvert F \rvert = r(E)$ olan $\chi^F$ vektörleridir. Bunlar tabanlardır. Son cümle için bütün ağırlıklara, hepsi pozitif olacak biçimde bir $t$ sayısı ekleyin. Her taban $t \, r(E)$ kazanır. Demek ki en ağır tabanlar aynıdır ve elemanların sırası aynıdır. Adım 1 gereğince açgözlü algoritma yeni ağırlıklar için en ağır bir bağımsız küme bulur. Bu küme maksimal olduğundan bir tabandır.
:::

$n$ köşeli bağlantılı bir çizgenin matroidi için bu, Bölüm 3'ün kapsayan ağaç politopudur (@thm:spst-tree-polytope). Orada eşitsizlikler, köşelerden oluşan $U$ kümeleri için $x(E[U]) \le \lvert U \rvert - 1$ idi; burada ise ayrıtlardan oluşan $S$ kümeleri için $x(S) \le r(S)$ vardır. İki sistem uyuşur. $U_1, \dots, U_p$, $(V, S)$ çizgesinin bileşenleri olsun. O zaman $r(S) = \sum_i (\lvert U_i \rvert - 1)$'dir ve $S$, $E[U_i]$ kümelerinin birleşiminin içindedir. Demek ki $S$'nin eşitsizliği, $U_i$'lerin eşitsizlikleri ile bazı $-x_e \le 0$ eşitsizliklerinin toplamıdır. $U$'nun eşitsizliği $S = E[U]$'nunkinden çıkar, çünkü $r(E[U]) \le \lvert U \rvert - 1$'dir.

::: example ex:mati-base-weights (Negatif bir ağırlık)
Üçgenin ağırlıkları $5, -1, -3$ olsun. En ağır orman, değeri 5 olan $\{a\}$'dır. En ağır taban, değeri 4 olan $\{a, b\}$'dir. Tabanlar için dual çözümde $x(E) = 2$ denkleminin $y_E = -3$ sayısı negatif olabilir. Öbür ikisi $y_{\{a\}} = 5 - (-1) = 6$ ve $y_{\{a, b\}} = -1 - (-3) = 2$'dir. Toplam $6 \cdot 1 + 2 \cdot 2 - 3 \cdot 2 = 4$'tür.
:::

::: check chk:mati-polytope
1. Bir üçgenin $4, 4, 1$ ağırlıkları için @eq:mati-chain-dual dual çözümünü bulun. Hangi kümelerin sayısı 0'dır?
2. İki tabanın ağırlığı aynıdır ve bu, en büyük ağırlıktır. Elemanlarının ağırlıkları, sıraladığınızda aynı olmak zorunda mıdır?
3. Bir bölüntü matroidinin matroid politopunu hangi eşitsizlikler betimler? Bütün $S$ kümeleri gerekir mi?
4. $x = (\tfrac{2}{3}, \tfrac{2}{3}, \tfrac{2}{3})$ noktası üçgenin politopundadır. Onu ağaçların geliş vektörlerinin bir ortalaması olarak yazın.
:::

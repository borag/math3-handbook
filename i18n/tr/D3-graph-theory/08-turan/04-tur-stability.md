---
title: Kararlılık
source: content/D3-graph-theory/08-turan/04-tur-stability.md
source_hash: "fefb5a84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mantel teoremi, üçgen içermeyen bir çizgenin en çok $n^2/4$ ayrıta sahip olduğunu ve bu sınıra yalnızca tek bir çizgenin ulaştığını söyler. Üçgen içermeyen ve neredeyse $n^2/4$ ayrıtı olan bir çizge $K_{n/2, n/2}$'ye yakın mıdır? Bölüm 5, üçgen içermeyen ve kromatik sayısı büyük çizgeler kurdu (@cor:vcol-triangle-free). Yani bu tür çizgeler iki parçalı olmaktan uzak olabilir. Bu kısım, büyük bir en küçük derecenin bunları dışarıda bıraktığını gösterir.

## Bir derece koşulu

::: theorem thm:tur-andrasfai (Üçgenler için Andrásfai, Erdős ve Sós)
$G$, $n$ köşeli, üçgen içermeyen ve en küçük derecesi $\delta(G) > 2n/5$ olan bir çizge olsun. O zaman $G$ iki parçalıdır.
:::

::: proof
$G$'nin iki parçalı olmadığını varsayalım. @thm:bipartite-odd-cycle gereğince $G$'nin, uzunluğu tek sayı olan bir döngüsü vardır. $C$, uzunluğu tek sayı olan en kısa döngü olsun ve uzunluğu $\ell = 2k + 1$ olsun. $G$ üçgen içermediği için $\ell \ge 5$'tir.

Önce, $C$'nin kirişi yoktur. Bir kiriş $C$'yi iki daha kısa döngüye bölerdi. Uzunlukları toplamı $\ell + 2$ olduğundan bunlardan birinin uzunluğu tek sayı olurdu. Bu yüzden $C$'nin her köşesinin $C$ üzerinde tam olarak iki komşusu vardır.

İkinci olarak, $C$'nin dışındaki her $w$ köşesinin $C$ üzerinde en çok iki komşusu vardır. $a$ ve $b$, $w$'nin $C$ üzerindeki iki komşusu olsun. Bunlar $C$'yi uzunlukları $p$ ve $q$ olan iki yola böler ve $p + q = \ell$ olur. Dolayısıyla $p$ ve $q$'dan biri tek sayı, öbürü çift sayıdır. Uzunluğu tek sayı olan yol, $a w b$ yolu ile birlikte, kendisinden iki ayrıt daha uzun ve uzunluğu yine tek sayı olan bir döngü oluşturur. Bu döngü $C$'den kısa değildir. Bu yüzden uzunluğu tek sayı olan yolun uzunluğu en az $\ell - 2$'dir ve uzunluğu çift sayı olanınki en çok 2'dir. Uzunluk 0 olamaz, yani 2'dir: $w$'nin $C$ üzerindeki herhangi iki komşusu, $C$ boyunca 2 uzaklıktadır. $C$ boyunca ikişer ikişer 2 uzaklıkta olan üç köşe $\ell = 6$ gerektirirdi, bu ise çifttir. Bu yüzden $w$'nin $C$ üzerinde en çok iki komşusu vardır.

Şimdi $C$'nin köşelerindeki ayrıtları sayalım:
$$ \sum_{v \in C} \deg v \le 2\ell + 2(n - \ell) = 2n . $$
Ama her derece $2n/5$'ten büyüktür, bu yüzden toplam $\ell \cdot 2n/5 \ge 2n$ değerinden büyüktür. Bu çelişki teoremi ispatlar.
:::

::: lean thm:tur-andrasfai
:::

## Sınır keskindir

::: proposition prop:tur-blowup ($C_5$'in şişirilmesi)
$t \ge 1$ olsun. 5-döngünün her köşesini $t$ köşeli bir bağımsız kümeyle değiştirin ve bir kümenin her köşesini döngüde sonraki kümenin her köşesine bağlayın. Bu çizgenin $n = 5t$ köşesi vardır, üçgen içermez ve her derece $2t = 2n/5$'tir. İki parçalı değildir.
:::

::: proof
İki köşe yalnızca kümeleri $C_5$'in komşu köşelerinden geliyorsa komşudur. Bir üçgen, $C_5$'in ikişer ikişer komşu üç köşesinden gelirdi ve $C_5$'te böyle köşeler yoktur. Her köşenin iki komşu kümenin her birinde $t$ komşusu vardır. Her kümeden birer köşe alınca bir 5-döngü elde edilir, bu yüzden çizge iki parçalı değildir.
:::

::: lean prop:tur-blowup
:::

Bu çizge, @fig:tur-blowup içindeki resimde çizilen, $C_5$'in [şişirilme]{.idx}sidir. Bu nedenle @thm:tur-andrasfai içindeki $2/5$ sabiti küçültülemez. Teoremin ayrıtlar cinsinden ne söylediğine dikkat edin. $\delta > 2n/5$ olan bir çizgenin $n^2/5$'ten çok ayrıtı vardır. Bu, Mantel'in $n^2/4$ değerinin çok altındadır. En küçük derece üzerindeki bir koşul, ayrıt sayısı üzerindeki bir koşuldan daha güçlüdür ve kesin yapıyı verir.

::: figure fig:tur-blowup {fig=d3-tur-blowup width=0.4}
$C_5$'in, parçaları 2 köşeli olan şişirilmesi. Her köşe, iki komşu parçanın dört köşesine bağlıdır, bu yüzden $\delta = 4 = 2n/5$. Çizge üçgen içermez ve kalın 5-döngü onun iki parçalı olmadığını gösterir.
:::

## Genel ifade

Aynı makale, bütün $r$ değerleri için $K_{r+1}$'i ele alır [@andrasfai1974].

::: remark rem:tur-andrasfai-general (Andrásfai, Erdős ve Sós)
$r \ge 2$ olsun. $n$ köşeli, $K_{r+1}$ içermeyen ve şu koşulu sağlayan bir çizge $r$-boyanabilirdir:
$$ \delta(G) > \frac{3r - 4}{3r - 1}\, n $$
$r = 2$ için sabit $2/5$'tir. $C_5$'in, parçaları $a$ köşeli olan şişirilmesini ve $T_{r-2}(3a(r-2))$ çizgesini alın, birinin her köşesini ötekinin her köşesine bağlayın. Bu çizge $(3r-1)a$ köşe üzerinde $(3r-4)a$ dereceli düzenlidir, $K_{r+1}$ içermez ve $r + 1$ renk gerektirir. Dolayısıyla sabit keskindir.
:::

İkinci bir kararlılık türü dereceleri değil ayrıtları sayar. Erdős ve Simonovits, $K_{r+1}$ içermeyen ve $t_r(n) - o(n^2)$ ayrıtlı bir çizgenin, $o(n^2)$ ayrıt eklenip çıkarılarak $T_r(n)$'e dönüştürülebileceğini ispatladı. Yani ekstremale yakın çizgeler, ekstremal çizgeye yakındır. D7 Ekstremal Kombinatorik, Bölüm 1 bunu, değişikliklerin sayısı için açık bir sınırla ispatlar.

::: check chk:tur-stability
1. @thm:tur-andrasfai ispatı neden uzunluğu tek sayı olan herhangi bir döngüye değil, bunların en kısasına ihtiyaç duyar?
2. Petersen çizgesinin üçgen içermediğini ve iki parçalı olmadığını gösterin. Bu neden @thm:tur-andrasfai ile çelişmez?
3. 6 köşeli, üçgen içermeyen, $\delta = 2$ olan ve iki parçalı olmayan bir çizge bulun.
:::

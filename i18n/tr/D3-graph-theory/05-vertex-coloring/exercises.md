---
title: Alıştırmalar
source: content/D3-graph-theory/05-vertex-coloring/exercises.md
source_hash: "ad17b13f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:vcol-degeneracy-small {level=1}
$K_{2,2,2}$ oktahedronunun, $3 \times 3$ ızgaranın ve $K_{3,5}$ çizgesinin dejenerelik değerini, boyama sayısını ve kromatik sayısını bulun.
:::

::: exercise exr:vcol-mycielski-path {level=1}
$P_3$, $v_1 v_2 v_3$ yolu olsun. $M(P_3)$ çizgesini çizin, köşelerini ve ayrıtlarını sayın ve $\chi(M(P_3))$ ile $\omega(M(P_3))$ değerlerini bulun. $M(P_3)$ içinde uzunluğu 5 olan bir döngü bulun.
:::

::: exercise exr:vcol-poly-small {level=1 compute=true}
$K_4 - e$ çizgesinin ve yalnız bir köşeyi paylaşan iki üçgenden oluşan [papyon]{.idx} çizgesinin kromatik polinomlarını silme ve daraltma ile hesaplayın. İki sonucu da `examples/D3/coloring` içindeki `ChromaticPolynomial` ile kontrol edin.
:::

::: exercise exr:vcol-petersen-girth {level=2}
1. Petersen çizgesini $\{1, \dots, 5\}$ kümesinin 2 elemanlı alt kümeleriyle tanımlayın; iki alt küme ayrık olduğunda komşu olsun. Çizgenin uzunluğu 3 ya da 4 olan bir döngüsü olmadığını gösterin. Böylece çevresi 5'tir.
2. Çevresi en az 5 olan 3-düzenli bir çizgenin en az 10 köşesi olduğunu gösterin.
:::

::: exercise exr:vcol-edges-bound {level=2}
@thm:vcol-szekeres-wilf teoremini kullanarak $m$ ayrıtlı her çizge için şunu gösterin:
$$ \chi(G) \le \frac{1}{2} + \sqrt{2m + \frac{1}{4}} . $$
Eşitlik hangi çizgeler için sağlanır?
:::

::: exercise exr:vcol-critical-connected {level=2}
$G$, $k$-kritik bir çizge olsun.

1. $G$ çizgesinin bağlantılı olduğunu gösterin.
2. Her $v$ köşesi ve her $e$ ayrıtı için $\chi(G - v) = \chi(G - e) = k - 1$ olduğunu gösterin.
3. $k \ge 4$ olsun. Brooks teoremini kullanarak $(k - 1)$-düzenli, $k$-kritik bir çizgenin $K_k$ olduğunu gösterin.
:::

::: exercise exr:vcol-wheel-polynomial {level=2 compute=true}
$W_n$, dış döngüsünde $n$ köşe bulunan tekerlek çizgesi olsun. Şunu gösterin:
$$ P(W_n, k) = k \bigl( (k - 2)^n + (-1)^n (k - 2) \bigr) . $$
Buradan çift ve tek $n$ için $\chi(W_n)$ değerini çıkarın. Formülü $3 \le n \le 8$ için `ChromaticPolynomial` ve `examples/D1/coloring` içindeki `Wheel(n)` çizgesiyle kontrol edin.
:::

::: exercise exr:vcol-components {level=2}
1. Ayrık bir birleşimin kromatik polinomunun, parçaların polinomlarının çarpımı olduğunu gösterin.
2. $G$, $n$ köşeli bağlantılı bir çizge olsun. $P(G, k)$ polinomunda $k$'nin katsayısı $c_1$ için $(-1)^{n-1} c_1 > 0$ olduğunu gösterin.
3. $G$ çizgesinin bileşen sayısının, $c_i \ne 0$ olan en küçük $i$ olduğunu çıkarın.
:::

::: exercise exr:vcol-critical-small {level=2 compute=true}
`examples/D1/coloring` içindeki `ChromaticNumber` programını kullanın.

1. $W_5$ çizgesinin ve @fig:vcol-hajos içindeki Moser iğinin $\chi = 4$ olduğunu ve herhangi bir ayrıt çıkarılınca $\chi = 3$ olduğunu kontrol edin.
2. Ayrıtlar üzerindeki bu testin iki çizgenin de 4-kritik olduğunu neden gösterdiğini açıklayın.
3. Dış döngüsünün uzunluğu çift sayı olan hiçbir tekerleğin neden 4-kritik olmadığını açıklayın.
:::

::: exercise exr:vcol-zykov {level=3}
@thm:vcol-zykov teoremini ispatlayın. Alt sınır için $k$ renkli bir boyama alın ve $x_i$ köşesinin rengi $x_1, \dots, x_{i-1}$ köşelerinde bulunmayacak biçimde $x_1, x_2, \dots$ köşelerini sırayla seçin.
:::

::: exercise exr:vcol-hajos-critical {level=3}
$G_1$ ve $G_2$, $k \ge 3$ için $k$-kritik çizgeler olsun. Hajós birleşimlerinin $k$-kritik olduğunu ispatlayın.
:::

::: exercise exr:vcol-chordal-polynomial {level=3 compute=true}
$v_1, \dots, v_n$, $G$ çizgesinin bir mükemmel eleme sıralaması olsun. $d_i$, $v_i$ köşesinin sıralamada ondan sonra gelen komşularının sayısı olsun.

1. $P(G, k) = \prod_{i=1}^{n} (k - d_i)$ olduğunu ispatlayın. Yani kirişli bir çizgenin kromatik polinomunun yalnızca tam sayı kökleri vardır.
2. @fig:vcol-chordal içindeki çizge için $P(G, k)$ polinomunu hesaplayın ve `ChromaticPolynomial` ile kontrol edin.
3. $C_4$ çizgesinin kirişli olmadığını polinomundan gösterin.
:::

::: exercise exr:vcol-interval-chordal {level=3}
1. Bir aralık çizgesinde sağ ucu en solda olan aralığın simpleksel köşe olduğunu gösterin. Buradan aralık çizgelerinin kirişli olduğunu çıkarın.
2. $S$, $K_{1,3}$ yıldızının her ayrıtının ortasına bir yeni köşe konarak elde edilen ağaç olsun. $S$ çizgesinin kirişli olduğunu ama aralık çizgesi olmadığını gösterin.
:::

::: exercise exr:vcol-brooks-paper {level=4}
R. L. Brooks teoremini şu biçimde ifade etti [@brooks1941]. $G$, $\Delta(G) = \Delta \ge 3$ olan ve $K_{\Delta + 1}$ içermeyen bir çizge olsun. $\chi(G) \le \Delta$ olduğunu ispatlayın. $\Delta \ge 3$ koşulunun gerekli olduğunu bir örnekle gösterin.
:::

::: exercise exr:vcol-lovasz-paper {level=4}
Lovász'ın ispatı [@lovasz1975] uzaklığa göre sıralamaya ihtiyaç duymaz. $x, y, z$, @lem:vcol-lovasz-triple içindeki gibi olsun ve $T$, $G - y - z$ çizgesinin kökü $x$ olan herhangi bir kapsayan ağacı olsun.

1. $y$, sonra $z$, sonra $G - y - z$ köşelerinin, her köşenin $T$ içindeki ebeveyninden önce geldiği herhangi bir sıralaması ile açgözlü algoritmanın en çok $\Delta$ renk kullandığını gösterin.
2. Tam olmayan 3-bağlantılı bir çizgenin bu yolla $O(n + m)$ sürede boyanabileceğini gösterin.
:::

::: exercise exr:vcol-mycielski-critical {level=4 compute=true}
Mycielski yapısının [@mycielski1955] kritikliği koruduğunu ispatlayın: $G$, $k \ge 2$ için $k$-kritik ise $M(G)$ çizgesi $(k + 1)$-kritiktir. $v_i v_j$, $u_i v_j$ ve $u_i w$ biçimindeki üç tür ayrıtı tek tek ele alın. Grötzsch çizgesinin 4-kritik olduğunu programla kontrol edin.
:::

::: exercise exr:vcol-erdos-independence {level=4}
@thm:vcol-erdos-girth teoreminin ispatını $g = 3$ için, Erdős'ün makalesindeki [@erdos1959] gibi kullanın. Her $\varepsilon > 0$ ve her yeterince büyük $N$ için, $N$ köşeli ve $\alpha(G) < N^{2/3 + \varepsilon}$ olan üçgensiz bir çizge bulunduğunu gösterin.
:::

::: exercise exr:vcol-dirac-small {level=4}
Dirac'ın [@dirac1952b] anlayışıyla, tam olarak $k + 1$ köşeli hiçbir $k$-kritik çizge olmadığını ispatlayın. Önce $\chi(G) = n - 1$ ise $\overline{G}$ çizgesinin bir yıldız ve yalıtılmış köşelerden oluştuğunu gösterin. 6 köşeli bir 4-kritik çizge verin.
:::

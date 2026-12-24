---
title: "Renklerin rastgele ayrılması"
source: content/D4-probabilistic-method/01-first-moment/05-fmm-list.md
source_hash: "29f9a466"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir [[list-coloring|liste boyamasında]] her $v$ köşesinin izin verilen renklerden oluşan kendi $L(v)$ listesi vardır ve komşu köşeler farklı renkler alır. [[choice-number|Seçim sayısı]] $\operatorname{ch}(G)$, büyüklüğü $k$ olan listelerin her ataması için $G$'nin böyle bir boyamasının bulunduğu en küçük $k$'dir. İki parçalı bir çizgenin kromatik sayısı en çok 2'dir, ama D3 seçim sayısının büyük olabileceğini gösterdi (@thm:lcol-bipartite-not-choosable). Bu kısım $\operatorname{ch}(K_{n,n})$'yi $1 + o(1)$ çarpanı farkıyla bulur.

## Üst sınır

$K_{n,n}$'de her sol köşe her sağ köşeye komşudur. Bu yüzden bir boyama ancak ve ancak hiçbir renk iki tarafta birden kullanılmıyorsa uygundur. Bu, önce hangi renklerin sola, hangilerinin sağa gidebileceğine karar vermeyi düşündürür.

::: theorem thm:fmm-list-knn (Erdős, Rubin ve Taylor) {lean="none: list colorings are not in Mathlib, and the proof needs a random split of the colors"}
$k \ge 1$ ve $n < 2^{k-1}$ olsun. O zaman $K_{n,n}$ [[k-choosable-graph|k-seçilebilirdir]]. Dolayısıyla her $n \ge 1$ için $\operatorname{ch}(K_{n,n}) \le \log_2 n + 2$.
:::

::: proof
$L$, her köşeye en az $k$ renkli bir liste versin. Listeleri küçültmek bir boyama bulmayı yalnızca zorlaştırır, bu yüzden her listenin tam olarak $k$ rengi olduğunu varsayabiliriz. Listelerin birleşimindeki her rengi hilesiz bir parayla, birbirinden bağımsız olarak sola ya da sağa gönderin. Listesindeki hiçbir renk sola gitmemişse bir sol köşeye, listesindeki hiçbir renk sağa gitmemişse bir sağ köşeye kötü deyin. Her köşe $2^{-k}$ olasılıkla kötüdür. $X$, kötü köşelerin sayısı olsun. @eq:fmm-mean-count gereğince
$$
\mathbb{E} X = 2n \, 2^{-k} < 1.
$$
@eq:fmm-first-moment gereğince kötü köşesi olmayan bir ayırma vardır. Her sol köşeye listesinin sola giden bir rengini, her sağ köşeye listesinin sağa giden bir rengini verin. Komşu iki köşe farklı taraflardadır, bu yüzden renkleri farklıdır. Bu, uygun bir $L$-boyamasıdır.

İkinci iddia için $k = \lfloor \log_2 n \rfloor + 2$ olsun. O zaman $2^{k-1} = 2 \cdot 2^{\lfloor \log_2 n \rfloor} > n$ olur, dolayısıyla $\operatorname{ch}(K_{n,n}) \le k \le \log_2 n + 2$.
:::

İspat hızlı bir rastgele algoritma verir: biri işe yarayana kadar ayırma çekin. Her çekiliş en az $1 - 2n 2^{-k}$ olasılıkla işe yarar. `examples/D4/propertyb` paketinin `Split` fonksiyonu bunu yapar.

@fig:fmm-list, teoremin sınırındaki bir durumu gösteriyor. 3 renkli listelerle $K_{4,4}$ için kötü köşelerin beklenen sayısı $8/8 = 1$'dir, bu yüzden ispat hiçbir şey vermez. Yine de altı rengin 64 ayırmasından 19'unda kötü köşe yoktur.

::: figure fig:fmm-list {fig=d4-fmm-list width=0.95}
$\{0, \dots, 5\}$'ten 3 renkli listelerle $K_{4,4}$ için renklerin rastgele bir ayırması. (a) Sol listeler $\{0,1,2\}$, $\{0,3,4\}$, $\{1,3,5\}$, $\{2,4,5\}$, sağ listeler $\{0,1,3\}$, $\{0,2,5\}$, $\{1,4,5\}$, $\{2,3,4\}$ ve $0, 1, 2$'yi sola gönderen ayırma. Her köşe kendi tarafında bir renk bulur; bu, solda $0, 0, 1, 2$, sağda $3, 5, 4, 3$ renklerini verir. (b) Kötü köşe sayılarına göre 64 ayırma: 0'dan 4'e kadar kötü köşesi olan ayırmaların sayısı sırasıyla 19, 30, 13, 0 ve 2'dir. Kesikli çizilen beklenen değer tam olarak 1'dir.
:::

## Alt sınır

B özelliği olmayan bir hiperçizge, her ayırmayı yenen listeler verir.

::: proposition prop:fmm-list-lower (Bir hiperçizgeden listeler) {lean="none: needs list colorings, which are not in Mathlib"}
$H$, $m$ ayrıtlı ve B özelliği olmayan $k$-düzgün bir hiperçizge olsun. O zaman $K_{m,m}$ $k$-seçilebilir değildir. Dolayısıyla her $n \ge m(k)$ için $\operatorname{ch}(K_{n,n}) > k$.
:::

::: proof
$E_1, \dots, E_m$, $H$'nin ayrıtları olsun ve $H$'nin noktalarını renk olarak kullanın. $i$ numaralı sol köşe $u_i$'ye ve $i$ numaralı sağ köşe $w_i$'ye $E_i$ listesini verin. $c$'nin her $i$ için $c(u_i), c(w_i) \in E_i$ olan uygun bir boyama olduğunu varsayalım ve $R$, sol tarafta kullanılan renklerin kümesi olsun.

Her $E_i$ ayrıtı $c(u_i) \in R$ rengini içerir. Her $w_j$ sağ köşesi her sol köşeye komşudur, bu yüzden $c(w_j) \notin R$ olur ve $E_j$, $R$'nin dışında bir nokta içerir. Demek ki $H$'nin noktalarının, $R$'yi kırmızı, geri kalanı mavi yapan boyamasında tek renkli ayrıt yoktur; bu, $H$'nin seçimiyle çelişir. Dolayısıyla bu listelerden uygun bir boyama yoktur.

$n \ge m(k)$ için $K_{n,n}$ çizgesi $K_{m(k),m(k)}$'yi içerir. Bu alt çizgenin köşelerine yukarıdaki listeleri, öteki köşelere herhangi $k$ renk verin. $K_{n,n}$'nin bu listelerden uygun bir boyaması, alt çizgeyi de boyardı. Demek ki $K_{n,n}$ $k$-seçilebilir değildir.
:::

$2k - 1$ nokta üzerindeki tam $k$-düzgün hiperçizge D3'ün örneğini, $m = \binom{2k-1}{k}$ olan $K_{m,m}$'yi verir (@thm:lcol-bipartite-not-choosable). @prop:fmm-m3 içindeki Fano düzlemi $k = 3$ için daha iyisini yapar: $K_{7,7}$ 3-seçilebilir değildir, oysa D3 $K_{10,10}$'a ihtiyaç duymuştu.

## $K_{n,n}$'nin seçim sayısı

Şimdi iki sınırı birleştirin. @thm:fmm-property-b-upper gereğince $m(k) < k^2 2^k$. Büyük bir $n$ verildiğinde $k$, $k^2 2^k \le n$ olan en büyük tam sayı olsun. O zaman $n \ge m(k)$ olur ve @prop:fmm-list-lower $\operatorname{ch}(K_{n,n}) > k$ verir. $(k+1)^2 2^{k+1} > n$ olduğundan $k + 1 + 2\log_2(k + 1) > \log_2 n$ olur, dolayısıyla büyük $n$ için $k \ge \log_2 n - 3 \log_2 \log_2 n$. @thm:fmm-list-knn ile birlikte
$$
\log_2 n - 3 \log_2 \log_2 n < \operatorname{ch}(K_{n,n}) \le \log_2 n + 2,
$$
elde edilir ve böylece $\operatorname{ch}(K_{n,n}) = (1 + o(1)) \log_2 n$ olur. Bu, D3'ün @thm:lcol-bipartite-not-choosable teoreminden sonra açık bıraktığı soruyu yanıtlar [@erdos1979].

::: check chk:fmm-list
1. @thm:fmm-list-knn, $\operatorname{ch}(K_{3,3})$ için hangi sınırı verir?
2. @thm:fmm-list-knn teoreminin ispatında her listeyi neden tam olarak $k$ renge küçültebiliriz?
3. @fig:fmm-list içindeki renklerin hangi ayırmalarında 4 kötü köşe vardır?
:::

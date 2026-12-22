---
title: Yollar ve boyamalar
source: content/D3-graph-theory/09-directed-graphs/05-dig-gallai-roy.md
source_hash: "f021834b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rédei teoremi, $K_n$'nin her yönlendirmesinde $n$ köşeli bir yönlü yol olduğunu söyler. $n$ sayısı $K_n$'nin kromatik sayısıdır ve bu bir rastlantı değildir. Bir $D$ yönlü çizgesi için $\ell(D)$, $D$ içindeki bir yönlü yolun yay sayısıyla ölçülen en büyük uzunluğu olsun.

## Gallai-Roy teoremi

::: theorem thm:dig-gallai-roy (Gallai-Roy teoremi) {lean="none: the Digraph library of Mathlib has no directed paths; the proof is long"}
Her $G$ çizgesi için şu eşitlik geçerlidir:
$$ \chi(G) = 1 + \min_{D} \ell(D) , $$
burada $D$, $G$'nin bütün yönlendirmeleri üzerinde dolaşır. Yani $G$'nin her yönlendirmesinde $\chi(G)$ köşeli bir yönlü yol vardır ve bir yönlendirmede bundan daha uzun yönlü yol yoktur.
:::

::: proof
Önce $\ell(D) \le \chi(G) - 1$ olan bir yönlendirme bulalım. $G$'nin $1, \dots, k$ renkleriyle bir uygun boyamasını alın. Burada $k = \chi(G)$ olsun. Her ayrıtı küçük renkten büyük renge doğru yönlendirin. Bir yönlü yol boyunca renkler artar, bu yüzden bir yolun en çok $k$ köşesi vardır.

Şimdi $D$, $G$'nin herhangi bir yönlendirmesi olsun. $G$'yi $\ell(D) + 1$ renkle boyayacağız. $D$'nin yönlü döngü içermeyen ve olabildiğince büyük bir $A$ yay kümesini seçin. $D_A$, yay kümesi $A$ olan yönlü çizge olsun. Bir $v$ köşesi için $c(v)$, $D_A$ içinde $v$'de biten en uzun yönlü yolun köşe sayısı olsun. $D_A$'nın bir yolu $D$'nin de bir yoludur, bu yüzden $1 \le c(v) \le \ell(D) + 1$ olur.

$D_A$ içinde her yönlü yürüyüş bir yoldur, çünkü bir köşeyi tekrarlayan yürüyüş yönlü bir döngü içerir. $uv$, $D$'nin bir yayı olsun ve $P$, $D_A$ içinde $u$'da biten en uzun yol olsun. $uv \in A$ ise $P$ ve ardından $v$, $D_A$'nın bir yürüyüşüdür. Dolayısıyla bir yoldur ve $c(v) \ge c(u) + 1$ olur. $uv \notin A$ ise $A$'nın seçimi gereğince $uv$'yi $A$'ya eklemek yönlü bir döngü oluşturur. Yani $D_A$ içinde $v$'den $u$'ya giden yönlü bir $Q$ yolu vardır. Şimdi $D_A$ içinde $v$'de biten en uzun yol ve ardından $Q$ bir yürüyüştür. Dolayısıyla bir yoldur ve $c(u) \ge c(v) + 1$ olur. Her iki durumda da $c(u) \ne c(v)$ olur. Böylece $c$, en çok $\ell(D) + 1$ renkli bir uygun boyamadır ve $\chi(G) \le \ell(D) + 1$ bulunur.
:::

B. Roy 1967'de, T. Gallai 1968'de teoremi birbirlerinden bağımsız olarak buldu [@roy1967; @gallai1968]. @fig:dig-gallai-roy kolay yarıyı bir tekerlek üzerinde gösteriyor. $K_n$ için teorem Rédei teoremini bir kez daha verir.

::: corollary cor:dig-redei-again (Rédei teoremi yeniden) {lean="none: rests on the Gallai-Roy theorem"}
$n$ köşeli her turnuvanın bir Hamilton yolu vardır.
:::

::: proof
Bir $T$ turnuvası $K_n$'nin bir yönlendirmesidir ve $\chi(K_n) = n$ olur. @thm:dig-gallai-roy gereğince $\ell(T) \ge n - 1$ olur, yani $T$'nin $n$ köşeli bir yönlü yolu vardır.
:::

::: figure fig:dig-gallai-roy {fig=d3-dig-gallai-roy width=0.5}
$W_5$ tekerleği: bir merkez köşe, bir 5-döngüye bağlanmıştır. $\chi = 4$ olur. Boyama 1'den 4'e kadar renkleri kullanır, renkler sayılarla gösterilmiştir ve her ayrıt küçük renkten büyük renge doğru yönlenir. Kalın $1 \to 2 \to 3 \to 4$ yolu, dört köşeli, en uzun yönlü yoldur.
:::

Teorem bir minimaks formülüdür ama $\chi(G)$'yi hesaplamak için hızlı bir yol vermez, çünkü minimum $2^m$ yönlendirme üzerinden alınır. `examples/D3/digraph` içindeki test iki yarıyı da küçük çizgelerde kontrol eder. Bütün yönlendirmeleri dolaşır, döngüsüz olanlar için `LongestPath` ile $\ell(D)$'yi bulur ve sonucu Bölüm 5'teki kromatik polinomdan gelen $\chi(G)$ ile karşılaştırır.

## Döngüsüz yönlendirmeler

İspattaki boyamadan gelen yönlendirme döngüsüzdür. Tersine, döngüsüz bir $D$ yönlendirmesi, $A$ bütün yayların kümesi alınarak ispattaki $c$ boyamasını verir. Bölüm 5'te Stanley teoremi (@thm:vcol-stanley) verilmişti: $n$ köşeli bir $G$ çizgesinin döngüsüz yönlendirmelerinin sayısı $a(G)$, $(-1)^n P(G, -1)$'dir. Artık bunu ispatlayabiliriz. $G/e$'nin $e$'nin iki ucunu birleştirdiğini ve iki ayrıt paralel hâle geldiğinde birini tuttuğunu hatırlayın.

::: proposition prop:dig-acyclic-recursion (Silme ve daraltmayla döngüsüz yönlendirmeler) {lean="none: needs acyclic orientations and edge contraction, which Mathlib does not have"}
Bir $G$ çizgesinin her $e$ ayrıtı için $a(G) = a(G - e) + a(G / e)$ olur.
:::

::: proof
$e = uv$ olsun ve $O$, $G - e$'nin döngüsüz bir yönlendirmesi olsun. $O$'ya $uv$ yayını eklemek, ancak ve ancak $O$ içinde $v$'den $u$'ya yönlü bir yol varsa yönlü bir döngü oluşturur. $vu$ yayını eklemek, ancak ve ancak $O$ içinde $u$'dan $v$'ye bir yol varsa yönlü bir döngü oluşturur. İkisi birden olamaz, çünkü iki yol birlikte $O$ içinde kapalı bir yürüyüş oluşturur. Dolayısıyla $O$, $G$'nin döngüsüz bir yönlendirmesine bir ya da iki yolla genişler. Ancak ve ancak $O$ içinde $u$ ile $v$ arasında hiçbir yönde yönlü yol yoksa iki yolla genişler.

Böyle bir $O$, $G/e$'nin bir yönlendirmesini verir. $w$ birleşmiş köşe olsun. $x$ hem $u$'ya hem $v$'ye komşuysa iki ayrıt tek bir $wx$ ayrıtı olur ve $O$ bunları aynı yönde yönlendirir: aksi hâlde $O$ içinde $u \to x \to v$ ya da $v \to x \to u$ yolu bulunurdu. $G/e$'nin bu yönlendirmesi döngüsüzdür, çünkü $w$'den geçen yönlü bir döngü, $O$ içinde $u$ ile $v$ arasındaki yönlü bir yoldan ya da $O$'nun yönlü bir döngüsünden gelirdi. Tersine, $G/e$'nin döngüsüz bir yönlendirmesi $O$'yu geri verir. Bu $O$ döngüsüzdür ve $u$ ile $v$ arasında yönlü yol içermez, çünkü $O$'nun yönlü bir döngüsü ya da böyle bir yol $G/e$ içinde kapalı bir yürüyüşe dönüşürdü. Böylece iki yolla genişleyen $O$ yönlendirmeleri, $G/e$'nin döngüsüz yönlendirmelerine karşılık gelir ve $a(G) = a(G - e) + a(G/e)$ olur.
:::

Şimdi @thm:vcol-stanley ayrıt sayısı üzerinden tümevarımla çıkar. Ayrıtsız bir çizgenin bir döngüsüz yönlendirmesi vardır ve $(-1)^n P(\overline{K_n}, -1) = (-1)^n (-1)^n = 1$ olur. Bir $e$ ayrıtı için @eq:vcol-deletion-contraction şunu verir:
$$ (-1)^n P(G, -1) = (-1)^n P(G - e, -1) + (-1)^{n-1} P(G/e, -1) , $$
çünkü $G/e$'nin $n - 1$ köşesi vardır. Tümevarımla sağ taraf $a(G - e) + a(G/e) = a(G)$ olur. `examples/D3/digraph` testi rastgele küçük çizgelerin döngüsüz yönlendirmelerini sayar ve sayıyı kromatik polinomla karşılaştırır.

::: check chk:dig-gallai-roy
1. 5-döngünün $\ell(D) = 2$ olan bir yönlendirmesini bulun. Hiçbir yönlendirmenin neden $\ell(D) = 1$ olmadığını açıklayın.
2. $P(C_4, k) = (k - 1)^4 + (k - 1)$ alarak @thm:vcol-stanley ile $C_4$'ün döngüsüz yönlendirmelerini sayın.
3. Bir $G$ çizgesinin, her köşesinin kaynak ya da kuyu olduğu bir yönlendirmesi vardır. @thm:dig-gallai-roy, $G$ hakkında ne söyler?
:::

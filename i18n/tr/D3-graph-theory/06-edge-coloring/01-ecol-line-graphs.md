---
title: Ayrıt boyamalar ve ayrıt çizgeleri
source: content/D3-graph-theory/06-edge-coloring/01-ecol-line-graphs.md
source_hash: "c89f124f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, $k$ renkle bir $G$ çizgesinin ayrıt boyamasını, ayrıtlardan $\{1, \dots, k\}$ kümesine giden ve ortak ucu olan iki ayrıta farklı renkler veren bir fonksiyon olarak tanımladı (@def:edge-coloring). Her renk sınıfı bir eşlemedir. Kromatik indeks $\chi'(G)$, böyle bir boyamanın var olduğu en küçük $k$ sayısıdır. Bu bölümde çizgeler basittir. Yalnızca çoklu ayrıtlara izin veren @sec:ecol-multigraphs bunun dışındadır.

## Ayrıt çizgesi

Bir $G$ çizgesinin ayrıt boyaması, başka bir çizgenin köşe boyamasıdır.

::: definition def:ecol-line-graph (Ayrıt çizgesi)
$G$, en az bir ayrıtı olan bir çizge olsun. Köşeleri $G$'nin ayrıtları olan ve iki köşesi, bu iki ayrıtın ortak bir ucu olduğunda komşu olan $L(G)$ çizgesine $G$'nin **ayrıt çizgesi** (line graph) denir.
:::

::: lean def:ecol-line-graph
:::

@fig:ecol-line-graph boğa çizgesini ve onun ayrıt çizgesini gösteriyor. Boğa çizgesinde bir üçgen vardır ve ayrıt çizgesinde de bir üçgen vardır. $G$'nin her $v$ köşesi, $L(G)$ içinde bir klik verir. Bu klik, $v$'deki $d(v)$ ayrıttan oluşur. $G$'nin bir $uv$ ayrıtının $L(G)$ içinde $d(u) + d(v) - 2$ komşusu vardır. Çünkü $u$ ya da $v$ üzerindeki diğer her ayrıt onunla bir uç paylaşır ve hiçbir ayrıt onunla iki ucu birden paylaşmaz.

::: figure fig:ecol-line-graph {fig=d3-ecol-line-graph width=0.8}
Boğa çizgesi $G$ ve onun ayrıt çizgesi $L(G)$. $L(G)$'nin köşeleri $G$'nin ayrıtlarının renklerini taşır. $G$'nin ayrıt boyaması uygun olduğu için $L(G)$'nin boyaması da uygundur.
:::

::: theorem thm:ecol-line-chromatic (Ayrıt boyamalar, ayrıt çizgesinin boyamalarıdır)
$G$, en az bir ayrıtı olan bir çizge olsun. $G$'nin ayrıtları üzerinde tanımlı bir fonksiyon, ancak ve ancak $L(G)$'nin uygun bir köşe boyaması ise $G$'nin bir ayrıt boyamasıdır. Yani $\chi'(G) = \chi(L(G))$.
:::

::: proof
İki koşul da ortak ucu olan iki ayrıta farklı renkler verildiğini söyler.
:::

::: lean thm:ecol-line-chromatic
:::

Böylece D1'in ve Bölüm 5'in köşe boyamaları hakkındaki sonuçları ayrıt çizgelerine uygulanır. İlki açgözlü sınırdır.

::: proposition prop:ecol-greedy-bound (Ayrıtlar için açgözlü sınır) {lean="none: this library has only the lower bound, not the greedy upper bound"}
En az bir ayrıtı olan her $G$ çizgesi için $\Delta(G) \le \chi'(G) \le 2\Delta(G) - 1$ olur.
:::

::: proof
En büyük dereceli bir köşedeki $\Delta(G)$ ayrıt $L(G)$ içinde bir klik oluşturur, bu yüzden farklı renkler gerektirir. Üst sınır için, $L(G)$'nin her $uv$ köşesinin derecesi $d(u) + d(v) - 2 \le 2\Delta(G) - 2$'dir. @thm:greedy-bound gereğince, $L(G)$'nin açgözlü boyaması en çok $\Delta(L(G)) + 1 \le 2\Delta(G) - 1$ renk kullanır.
:::

Üst sınır gerçeğin çok uzağındadır. $L(G)$'nin bir kliği, ikişer ikişer bir uç paylaşan ayrıtlardan oluşan bir kümedir. Böyle bir küme ya tek bir köşede bulunur ya da bir üçgen oluşturur. Bunu @exr:ecol-line-k4 ile göstereceksiniz. Bu yüzden $\Delta(G) \ge 3$ olduğunda $\omega(L(G)) = \Delta(G)$ olur. O zaman Vizing teoremi, bir ayrıt çizgesi $H$ için $\chi(H) \le \omega(H) + 1$ olduğunu söyler. Genel çizgeler için Bölüm 5, $\chi$ değerinin $\omega$ değerinin çok üstünde olabildiğini gösterdi.

Ayrıt çizgesinin $m$ köşesi ve en çok $\sum_v \binom{d(v)}{2}$ ayrıtı vardır. Bu yüzden programlarda `examples/D3/edgecolor` içinde olduğu gibi $G$'nin ayrıtlarını doğrudan boyarız ve `LineGraph` fonksiyonunu yalnızca testlerde kullanırız.

## Ayrıtlar için Menger teoremi

Bölüm 1, ayrıtlar için Menger teoremini ispatladı (@thm:kcon-menger-edge) ve @exr:kcon-line-graph, köşeler için olan biçimden ikinci bir ispat istedi. İşte o ispat.

::: proposition prop:ecol-menger-edge (Köşeler için Menger teoreminden ayrıtlar için Menger teoremi) {lean="none: needs the line graph and Menger's theorem, and Menger's theorem is not in Mathlib"}
$x$ ve $y$, $G$'nin iki farklı köşesi olsun. $G'$, $G$'ye iki yeni köşe $x'$ ve $y'$ ile iki yeni ayrıt $a = x'x$ ve $b = yy'$ eklenerek elde edilen çizge olsun. O zaman:

1. $G$'nin bir $F$ ayrıt kümesi, ancak ve ancak $F$, $L(G')$ içinde $a$ ile $b$'yi ayırıyorsa, $G$ içindeki $x$'ten $y$'ye giden her yolu keser;
2. $G$ içinde $x$'ten $y$'ye $k$ ayrıt-ayrık yol, ancak ve ancak $L(G')$ içinde $a$'dan $b$'ye $k$ iç ayrık yol varsa vardır.

Böylece @thm:kcon-menger, $L(G')$ içindeki $a$ ve $b$ için uygulandığında @thm:kcon-menger-edge sonucunu verir.
:::

::: proof
$x \ne y$ olduğu için $a$ ve $b$ köşeleri $L(G')$ içinde komşu değildir. $G$ içindeki, $e_i = w_{i-1} w_i$ ayrıtlarıyla $x = w_0, w_1, \dots, w_r = y$ yolu, $L(G')$ içinde $a, e_1, \dots, e_r, b$ yolunu verir, çünkü ardışık ayrıtlar bir uç paylaşır. Tersine, $a, f_1, \dots, f_s, b$, $L(G')$ içinde bir yol olsun. O zaman $f_1$, $x$'i içerir, $f_s$, $y$'yi içerir ve ardışık ayrıtlar bir uç paylaşır. Bu yüzden $f_1, \dots, f_s$ ayrıtları, $G$'nin $x$ ve $y$'yi içeren bağlantılı bir alt çizgesini oluşturur ve bu alt çizge $x$'ten $y$'ye bir yol içerir.

Madde 1 şöyle çıkar: $x$'ten $y$'ye $F$'den kaçınan bir yol, $a$'dan $b$'ye $F$'den kaçınan bir yol verir ve tersi de doğrudur. Madde 2 için, $G$ içindeki ayrıt-ayrık yollar, iç köşe kümeleri ayrık olan $L(G')$ yollarını verir. Tersine, $L(G')$ içindeki iç ayrık yollar $G$'nin ayrık ayrıt kümelerini kullanır ve içerdikleri $G$ yolları ayrıt-ayrıktır. $L(G')$'nin bir ayırıcı kümesi $a$'yı ya da $b$'yi içermez, bu yüzden $G$'nin bir ayrıt kümesidir. Böyle bir kümenin en küçük büyüklüğü, madde 1'e göre $x$'i $y$'den ayıran en az ayrıt sayısıdır. @thm:kcon-menger teoreminin 2. maddesine göre bu sayı, $x$'ten $y$'ye giden en çok ayrıt-ayrık yol sayısına eşittir.
:::

::: check chk:ecol-line-graphs
1. $L(K_{1,4})$ ve $L(P_5)$ çizgelerini çizin. Burada $P_5$ beş köşeli yoldur.
2. Bir çizgenin dereceleri $3, 3, 2, 2, 2$ ve ayrıt sayısı altıdır. Ayrıt çizgesinin kaç ayrıtı vardır?
3. @prop:ecol-menger-edge içindeki $L(G')$ çizgesi, $x$ ve $y$ köşelerindeki ayrıtlar yerine neden yeni $a$ ve $b$ ayrıtlarına ihtiyaç duyar?
:::

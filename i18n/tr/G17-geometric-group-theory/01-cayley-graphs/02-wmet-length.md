---
title: Kelime uzunluğu
source: content/G17-geometric-group-theory/01-cayley-graphs/02-wmet-length.md
source_hash: "c851c416"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grup üzerindeki uzaklık gruba saygı göstermelidir: iki elemanı soldan aynı elemanla çarparsanız uzaklıkları aynı kalmalıdır. Bir üreteç kümesi böyle bir uzaklık verir ve kümenin seçimi pek az önem taşır.

## Uzunluk ve uzaklık

$S$, $G$'nin bir üreteç kümesi olsun. $S$ üzerinde bir kelime, harfleri $s \in S$ elemanları ya da onların biçimsel tersleri $s^{-1}$ olan sonlu bir $w = x_1 x_2 \cdots x_k$ dizisidir (@def:pres-word). Uzunluğu $\ell(w) = k$'dir. Kelime, harflerinin $G$ içindeki çarpımını adlandırır ve boş kelime $1$'i adlandırır.

$S$ kümesi $1$'i, hem $s$'yi hem $s^{-1}$'i ve mertebesi $2$ olan elemanları içerebilir. $S$'ye $1$'i ya da bir $s^{-1}$ tersini eklemek hiçbir uzunluğu, hiçbir uzaklığı ve hiçbir yuvarı değiştirmez.

::: definition def:wmet-word-length (Kelime uzunluğu)
$S$, $G$'nin bir üreteç kümesi olsun. Bir $g \in G$ elemanının $|g|_S$ **kelime uzunluğu** (word length), $S$ üzerinde $g$'yi adlandıran bir kelimenin en küçük uzunluğudur. $S$ belli ise $|g|$ yazarız.
:::

::: definition def:wmet-word-metric (Kelime metriği)
$S$'nin **kelime metriği** (word metric), $G \times G$ üzerindeki $d_S(g, h) = |g^{-1} h|_S$ fonksiyonudur. $S$ belli ise $d$ yazarız. $1$ merkezli $n$ yarıçaplı yuvar $B(n) = \{ g \in G : |g| \le n \}$ kümesidir ve $b(n)$ onun elemanlarının sayısıdır.
:::

::: proposition prop:wmet-word-metric (Uzunluk için kurallar)
Bütün $g, h, k \in G$ için aşağıdakiler geçerlidir.

1. $|g| = 0$ ancak ve ancak $g = 1$ ise doğrudur, $|g^{-1}| = |g|$ ve $|gh| \le |g| + |h|$ olur.
2. $d$, $G$ üzerinde bir metriktir ve $d(kg, kh) = d(g, h)$ olur.
3. $S$ sonlu ve $m$ elemanlı ise $b(n) \le (2m + 1)^n$ olur. Dolayısıyla her yuvar sonludur.
:::

::: proof
Yalnızca boş kelimenin uzunluğu $0$'dır. $x_1 \cdots x_k$ kelimesi $g$'yi adlandırıyorsa $x_k^{-1} \cdots x_1^{-1}$ kelimesi $g^{-1}$'i adlandırır, bu yüzden $|g^{-1}| \le |g|$ olur ve eşitlik simetriden çıkar. $g$ için bir kelimenin ardından $h$ için bir kelime yazılırsa $gh$ için bir kelime elde edilir. Bu, madde 1'i ispatlar. Dolayısıyla $d$ bir metriktir; üçgen eşitsizliği $g^{-1}k = (g^{-1}h)(h^{-1}k)$ eşitliğinden gelir. Ayrıca $(kg)^{-1}(kh) = g^{-1}h$ olur. Madde 3 için, $B(n)$'nin her elemanı, $s$'lerden, $s^{-1}$'lerden ve $1$'den oluşan kümeden alınan $n$ çarpanın çarpımıdır ve bu kümenin en çok $2m + 1$ elemanı vardır.
:::

Madde 2, $G$'nin $(G, d)$ üzerinde soldan çarpma yoluyla izometrilerle etki ettiğini söyler. $k$ ile sağdan çarpma her elemanı aynı miktarda, $d(g, gk) = |k|$ kadar hareket ettirir ama uzaklıkları koruması gerekmez. $F_2$ içinde $d(1, a) = 1$ olur ve $b$ ile sağdan çarpmadan sonra uzaklık $d(b, ab) = |b^{-1} a b| = 3$ olur.

## Üreteçleri değiştirmek

::: proposition prop:wmet-change-generators (İki sonlu üreteç kümesi)
$S$ ve $T$, $G$'nin sonlu üreteç kümeleri olsun. O zaman öyle bir $C \ge 1$ sabiti vardır ki şu geçerlidir:
$$ \frac1C \, d_S(g, h) \le d_T(g, h) \le C \, d_S(g, h) \quad \text{şu elemanların hepsi için: } g, h \in G . $$ {#eq:wmet-change-generators}
$C$ olarak $1$'in, $s \in S$ olmak üzere $|s|_T$ sayılarının ve $t \in T$ olmak üzere $|t|_S$ sayılarının en büyüğünü alabiliriz.
:::

::: proof
$|g|_S = k$ olsun ve $x_1 \cdots x_k$, $g$ için $S$ üzerinde bir kelime olsun. Her harf için $|x_i|_T \le C$ olur, bu yüzden $|g|_T \le |x_1|_T + \dots + |x_k|_T \le Ck$ olur. Dolayısıyla $|g|_T \le C |g|_S$ ve simetriden $|g|_S \le C |g|_T$ olur. Her ikisini de $g^{-1}h$'ye uygulayın.
:::

::: example ex:wmet-change-z (Yeniden tam sayılar)
$\mathbb{Z}$ içinde $S = \{1\}$ ve $T = \{2, 3\}$ olsun. O zaman $|1|_T = 2$, $|2|_S = 2$ ve $|3|_S = 3$ olur, dolayısıyla $C = 3$ olur. İspatın iki yarısı, @sec:wmet-opening kısmındaki daha iyi $|n|_T \le 2|n|_S$ ve $|n|_S \le 3 |n|_T$ sınırlarını verir.
:::

::: pitfall
İki metriğin oranı sınırlıdır ama farkı sınırlı değildir: örnekte $|n|_S - |n|_T$ yaklaşık $\frac23 n$'dir. Ayrıca $S$ ve $T$ sonlu olmalıdır. $T = G$ alınırsa $1$ dışındaki her elemanın uzunluğu $1$ olur.
:::

@eq:wmet-change-generators gereğince yuvarlar $b_T(n) \le b_S(Cn)$ ve $b_S(n) \le b_T(Cn)$ eşitsizliklerini sağlar.

::: check chk:wmet-length
1. $\mathbb{Z}$ içinde $S = \{0, 1, -1\}$ ise $b(3)$ kaçtır?
2. $G$ sonlu ve $S = G$ olsun. Kelime metriğini betimleyin.
3. $(1\ 2)$ ve $(2\ 3)$ transpozisyonları $S_3$'ü üretir. $(1\ 3)$'ün uzunluğunu bulun.
:::

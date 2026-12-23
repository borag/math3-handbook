---
title: Matematikte karar verilemeyen problemler
source: content/F5-computability/07-reductions/07-rice-mathematics.md
source_hash: "5abfc991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kelimeler matematiğin birçok alanında karşımıza çıkar ve onlarla birlikte karar verilemeyen problemler de çıkar. Bu kısım bunlardan ikisini adlandırır, sonra karar verilemeyen bir problemin tek bir soru hakkında ne söylediğini sorar.

## Matrisler

Tam sayı elemanlı kare matrislerden oluşan sonlu bir küme verilsin. Bu matrislerin, tekrarlara izin verilerek alınan bir çarpımı sıfır matrisine eşit midir? Böyle bir kümeye *ölümlü* denir. Örneğin şu ikili ölümlüdür:
$$ A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 1 & 1 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 1 & 0 \\ 1 & 0 & 0 \end{pmatrix} $$
$B A B B A B = 0$ olur ve daha kısa hiçbir çarpım $0$ değildir (@fig:rice-mortality). $A$ matrisinin determinantı $-1$'dir, bu yüzden kuvvetleri hiçbir zaman $0$ olmaz. $B$ tekildir ama $B^4 = -B$ olduğundan $B$'nin her kuvveti $\pm B$, $\pm B^2$ ya da $\pm B^3$'tür ve bunların hiçbiri $0$ değildir. Sıfıra ulaşmak için iki matris de gerekir.

::: figure fig:rice-mortality {fig=f5-rice-mortality width=1.0}
$B$, $B A$, $B A B$ çarpımları, $B A B B A B$'ye kadar, her adımda sağa bir çarpan daha eklenerek. Çarpımın rankı $2$'den $1$'e, sonra $0$'a düşer. Her matris, elemanlarının bir ızgarası olarak çizilmiştir ve sıfırlar boş bırakılmıştır.
:::

::: theorem thm:rice-mortality (Paterson; ispatsız) {lean="none: the book states this result without a proof"}
Tam sayı elemanlı $3 \times 3$ matrislerden oluşan her sonlu kümenin ölümlü olup olmadığına karar veren bir algoritma yoktur.
:::

Paterson bunu 1970'te Post eşleme probleminden bir indirgemeyle ispatladı. $2 \times 2$ matrislerin sonlu kümeleri için soru açıktır.

## Tam sayılarda denklemler

Hilbert'in 1900 tarihli onuncu problemi, $x^2 - 2 y^2 = 1$ gibi tam sayı katsayılı bir polinom denkleminin tam sayılarda çözümü olup olmadığına karar veren bir yöntem istiyordu. Matiyasevich 1970'te, Davis, Putnam ve Robinson'ın çalışmasını tamamlayarak, böyle bir yöntemin olmadığını ispatladı. İspat, listelenebilir her kümenin, sabit bir $p(a, x_1, \dots, x_k) = 0$ polinom denkleminin doğal sayılarda çözümü olduğu $a$ değerlerinin kümesi olduğunu gösterir [@matiyasevich1970]. Küme olarak $K$ alınırsa, her bilinmeyen $x$ yerine $a^2 + b^2 + c^2 + d^2$ konduğunda $K$'dan bu probleme bir indirgeme elde edilir, çünkü Lagrange'a göre dört karenin toplamları doğal sayılardır. Bölüm 13 bunu ispatlar.

## Her seferinde tek bir soru

Karar verilemeyen bir problem, hepsini cevaplayan tek bir yöntemi olmayan bir sorular ailesidir. Her sorunun bir cevabı vardır. Sabit her $e$ için ya $e \in K$ ya da $e \notin K$ olur, bu yüzden “cevap $1$” ve “cevap $0$” programlarından biri “$e \in K$ mi?” sorusunu doğru cevaplar, hangisi olduğunu bilmesek de. Eksik olan, bütün sorulara birden uyan bir yöntemdir.

Tek bir soru yine de erişilemez olabilir. Bir programın listeleyebildiği ve yeterli aritmetiği içeren tutarlı bir teori alın. Bölüm 9, öyle $P_e$ programları olduğunu gösterir ki $P_e$ programı $e$ girdisinde durmaz, ama teori bunu ispatlayamaz.

::: check chk:rice-mathematics
1. $A$ yukarıdaki matris olmak üzere $\{ A \}$ kümesi ölümlü müdür? $\{ B \}$ kümesi ölümlü müdür?
2. Her $e$ için, sabit çıktılı bir program “$e \in K$ mi?” sorusunu cevaplar. Bu neden @thm:halt-halting ile çelişmez?
3. “$x^2 - 2y^2 = 1$ denkleminin tam sayılarda çözümü var mı?” sorusuna karar verilebilir mi?
:::

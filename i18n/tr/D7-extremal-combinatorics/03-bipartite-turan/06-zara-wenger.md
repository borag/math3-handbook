---
title: Noktalardan ve doğrulardan çizgeler
source: content/D7-extremal-combinatorics/03-bipartite-turan/06-zara-wenger.md
source_hash: "75668194"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yaklaşık $n^{1 + 1/k}$ ayrıtı olan ve $C_{2k}$ içermeyen çizgeler istiyoruz. $k = 2$ için bir düzlemin noktaları ve doğruları bunu yapar. Daha yüksek boyutlu bir uzayda noktalar ve *bütün* doğrular fazla sayıda döngü verir, çünkü uzaydaki her düzlemin kendi üçgenleri vardır. R. Wenger birkaç yönün yettiğini buldu [@wenger1991]. Onun çizgelerini noktalar ve doğrularla betimliyoruz.

## Kuruluş

$p$ bir asal ve $k \ge 2$ olsun. Noktalar, $\mathbb{F}_p^k$ uzayının $p^k$ vektörüdür. $z \in \mathbb{F}_p$ için şöyle tanımlayalım:
$$ \gamma(z) = (1, z, z^2, \dots, z^{k-1}) . $$
Yönü $\gamma(z)$ olan bir doğru, $x$ bir nokta olmak üzere, bir $\{x + t \, \gamma(z) : t \in \mathbb{F}_p\}$ kümesidir. Her doğrunun $p$ noktası vardır ve her noktadan, $p$ yönün her biri için bir doğru geçer. Böylece her yön için $p^{k-1}$ doğru, toplamda da $p^k$ doğru vardır. $W_k(p)$ çizgesinin köşeleri noktalar ve doğrulardır ve bir nokta, kendisinden geçen doğrulara komşudur. @fig:zara-wenger, $k = 2$ ve $p = 3$ için doğruları gösteriyor.

::: figure fig:zara-wenger {fig=d7-zara-wenger width=1}
$\mathbb{F}_3^2$ düzleminin dokuz noktası ve yönü (a)'da $(1, 0)$, (b)'de $(1, 1)$, (c)'de $(1, 2)$ olan doğrular. Her panelde üç ayrı biçemle çizilmiş üç doğru vardır. Kareden çıkan bir doğru karşı kenardan geri gelir. $(1, 2)$ yönü $(1, -1)$ ile aynıdır, çünkü 3 modülüne göre $2 = -1$ olur. $(0, 1)$ yönü kullanılmaz.
:::

::: theorem thm:zara-wenger (Kısa döngüsü olmayan noktalar ve doğrular)
$p$ bir asal ve $k \ge 2$ olsun. $W_k(p)$ çizgesi iki parçalıdır, $2 p^k$ köşesi vardır, her köşenin derecesi $p$'dir ve $p^{k+1}$ ayrıt vardır. $j \le k$ koşulunu sağlayan $j \in \{2, 3, 5\}$ için bu çizge hiçbir $C_{2j}$ döngüsü içermez.
:::

Çizgedeki bir döngü, uzayda adımları verilen yönlerde olan kapalı bir yürüyüştür. Bağımsız yönler birbirini götüremez. Bu yüzden her yön en az iki kez geçmelidir ve adım sayısı küçük bir tek sayı olduğunda buna yer yoktur.

::: proof
Sayılar yukarıda verildi: $p^k$ noktanın her birinin derecesi $p$'dir, $p^k$ doğrunun her birinin derecesi de öyledir.

*Bağımsızlık.* $w_1, \dots, w_r$, $\mathbb{F}_p$ cisminin farklı elemanları ve $r \le k$ olsun. $s_i \in \mathbb{F}_p$ olmak üzere $s_1 \gamma(w_1) + \dots + s_r \gamma(w_r) = 0$ olsun. Bu denklemin koordinatları, $h = 0, \dots, k - 1$ için $\sum_i s_i w_i^h = 0$ olduğunu söyler. Dolayısıyla derecesi en çok $k - 1$ olan her $f$ polinomu için $\sum_i s_i f(w_i) = 0$ olur. Derecesi $r - 1$ olan $f(X) = \prod_{l \ne i} (X - w_l)$ polinomunu alalım. Geriye yalnızca $s_i f(w_i)$ terimi kalır ve $f(w_i) \ne 0$ olur. O hâlde her $i$ için $s_i = 0$ olur.

*Bir döngü.* $2 \le j \le k$ olmak üzere uzunluğu $2j$ olan bir döngü $x_1, \dots, x_j$ noktalarından ve $L_1, \dots, L_j$ doğrularından geçsin; öyle ki, indisler $j$ modülüne göre alındığında, $L_i$ doğrusu $x_i$ ve $x_{i+1}$ noktalarını içersin. $L_i$ doğrusunun yönü $\gamma(z_i)$ olsun. O zaman $t_i \ne 0$ olmak üzere $x_{i+1} - x_i = t_i \, \gamma(z_i)$ olur. Bütün farkların toplamı sıfırdır:
$$ t_1 \gamma(z_1) + \dots + t_j \gamma(z_j) = 0 . $$ {#eq:zara-closed}
$L_i$ ve $L_{i+1}$ doğruları farklıdır ve $x_{i+1}$ noktasını paylaşır, bu yüzden $j$ modülüne göre her $i$ için $z_i \ne z_{i+1}$ olur. @eq:zara-closed eşitliğinde aynı yöndeki terimleri bir araya toplayalım. En çok $j \le k$ farklı yön vardır, dolayısıyla bağımsızlık gereğince her yöne ait $t_i$'lerin toplamı 0'dır. Hiçbir $t_i$ 0 olmadığından, $z_1, \dots, z_j$ arasındaki her değer en az iki kez geçer.

*Durumlar.* $j = 2$ için $z_1$ ve $z_2$ değerleri farklıdır, dolayısıyla hiçbiri iki kez geçmez. $j = 3$ için üç konumun herhangi ikisi döngüsel sıralamada komşudur, dolayısıyla üç değer birbirinden farklıdır. $j = 5$ için en çok iki farklı değer vardır, çünkü her biri en az iki kez geçer. Komşuların değerleri farklıdır, bu yüzden iki değer 5 konumlu bir döngü boyunca dönüşümlü olarak sıralanır. 5 tek sayı olduğu için bu olanaksızdır.
:::

$j = 4$ için değerler dönüşümlü olabilir ve öyle de olur: $W_k(p)$, her $k \ge 2$ için $C_8$ içerir (@exr:zara-eight-cycle). $j \ge 6$ için değerler $a, b, c, a, b, c$ ve benzeri biçimlerde olabilir, dolayısıyla argüman orada da durur.

::: example ex:zara-wenger-three (İki çizge)
$k = 2$ ve $p = 3$ için 9 nokta, 9 doğru, 18 köşe ve 27 ayrıt vardır ve $C_4$ yoktur. @sec:zara-opening kısmının diliyle bu, 9 satırı ve 9 sütunu olan, 27 tane 1 içeren ve dikdörtgeni olmayan bir matristir. En büyük sayı $z(9, 9; 2, 2) = 29$'dur.

$k = 3$ ve $p = 5$ için 250 köşe ve 625 ayrıt vardır; $C_4$ yoktur, $C_6$ da yoktur. @thm:zara-bondy-simonovits ile verilen sınır $24 \cdot 250^{4/3} \approx 37\,798$ olur. 250 köşeli bir çizgenin en çok 31 125 ayrıtı vardır, dolayısıyla sınır bu $n$ için hiçbir şey söylemez. Teorem büyük $n$ için mertebe hakkındadır ve sabiti en iyi sabitten uzaktır.
:::

::: corollary cor:zara-three-orders (Üç çift döngü için mertebe)
$k \in \{2, 3, 5\}$ olsun. $n \to \infty$ iken şu geçerlidir:
$$ \left( 2^{-1 - 1/k} - o(1) \right) n^{1 + 1/k} \le \operatorname{ex}(n, C_{2k}) < 8k \, n^{1 + 1/k} . $$
:::

::: proof
Üst sınır @thm:zara-bondy-simonovits ile verilir. $n = 2p^k$ için $W_k(p)$ çizgesinin $p^{k+1} = (n/2)^{1 + 1/k} = 2^{-1 - 1/k} \, n^{1 + 1/k}$ ayrıtı vardır. Diğer $n \ge 2^{k+1}$ sayıları için $2p^k \le n$ koşulunu sağlayan en büyük $p$ asalını alalım ve yalıtılmış köşeler ekleyelim. @cor:zara-k33 ispatındaki gibi $p \ge (1 - o(1)) (n/2)^{1/k}$ olur.
:::

## Diğer k değerleri için bilinenler

C. T. Benson, çevresi 8 ve çevresi 12 olan, aynı $n^{4/3}$ ve $n^{6/5}$ mertebelerine sahip çizgeleri daha 1966'da buldu [@benson1966]. Çevresi 12 olan çizgesi $C_4, C_6, C_8, C_{10}$ döngülerinin hiçbirini içermez, bu yüzden $C_8$ içeren $W_5(p)$ çizgesinden daha iyidir. Bu çizge $C_8$ için bilinen en iyi alt sınırı da verir:
$$ c_1 \, n^{6/5} \le \operatorname{ex}(n, C_8) \le c_2 \, n^{5/4} \qquad (n \ge 2) $$
Burada $c_1, c_2 > 0$ sabitlerdir. $C_8$ için gerçek üssün ne olduğu çözülmemiştir. Genel $k$ için bilinen en iyi çizgeler F. Lazebnik, V. A. Ustimenko ve A. J. Woldar'a aittir [@lazebnik1995]. Bu çizgelerin çevresi $2k$'den büyüktür ve ayrıt sayıları en az $n^{1 + 2/(3k - 3 + \varepsilon)}$ ile bir sabitin çarpımı kadardır; burada tek $k$ için $\varepsilon = 0$, çift $k$ için $\varepsilon = 1$ olur. Bu sonuçları ispatsız veriyoruz.

::: check chk:zara-wenger
1. $W_2(5)$ çizgesinin kaç köşesi ve kaç ayrıtı vardır? Ayrıt sayısını @thm:zara-reiman ile verilen sınırla $n = 25$ için karşılaştırın.
2. İspat neden $j \le k$ olmasını gerektirir?
3. $W_5(p)$ çizgesi $C_{10}$ içermez. Bir $C_6$ içerir mi? Çevresi 10'dan büyük müdür?
:::

---
title: "Parayla yuvarlama"
source: content/C7-combinatorial-optimization/10-lp-rounding/04-lpro-random.md
source_hash: "bc26c3f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki anahtar, $x$ ve $y$, ile dört dilek alın: “$x$ ya da $y$”, “$x$ ya da değil $y$”, “değil $x$ ya da $y$”, “değil $x$ ya da değil $y$”. Anahtarların her konumu tam olarak bir dileği bozar. İkisi de açıksa son dilek gerçekleşmez. Demek ki dört dilekten en çok üçü sağlanabilir ve her konum üçünü sağlar. Yüzlerce anahtar ve binlerce dilek için iyi bir konumu nasıl buluruz?

::: definition def:lpro-max-sat (En büyük sağlanabilirlik) {lean="none: Mathlib has no optimization problem for formulas"}
$x_1, \dots, x_n$ Boole değişkenleri ve ağırlıkları $w_1, \dots, w_m \ge 0$ olan $C_1, \dots, C_m$ tümceleri verilsin. Bir tümce, “ya da” ile birleştirilmiş, içinde hiçbir değişkenin iki kez geçmediği, $x_i$ ya da $\neg x_i$ literallerinden oluşan boş olmayan bir kümedir. **En büyük sağlanabilirlik problemi** (maximum satisfiability problem), sağlanan tümcelerin toplam ağırlığı en büyük olacak biçimde doğruluk değerleri arar.
:::

Tümceler üzerindeki koşul yalnızca düzen içindir. $x_i$ ve $\neg x_i$'yi içeren bir tümce her zaman doğrudur, dolayısıyla ağırlığını sayar ve onu sileriz. Boş bir tümce hiçbir zaman doğru değildir ve onu da sileriz. Bütün tümceler birlikte doğru olabiliyorsa formül sağlanabilirdir ve buna karar vermek NP-tamdır.

## Hilesiz bir para

Her değişken için hilesiz bir para atın. $k$ literalli bir tümce yalnızca $k$ paranın hepsi onun aleyhine düşerse yanlıştır. Bunun olasılığı $2^{-k}$'dir. Demek ki tümce $1 - 2^{-k}$ olasılıkla doğrudur ve bu en az $\frac12$'dir. Bir toplamın beklenen değeri, beklenen değerlerin toplamıdır (@thm:linearity-expectation-finite). Demek ki doğru tümcelerin beklenen ağırlığı şudur:
$$ \sum_{j=1}^{m} w_j \bigl( 1 - 2^{-k_j} \bigr) \ge \frac12 \sum_{j=1}^{m} w_j , $$ {#eq:lpro-fair}
burada $k_j$, $C_j$'nin literallerinin sayısıdır. Para tümcelere hiç bakmaz ve beklenen değerde $\frac12$ oranına ulaşır. Uzun tümceler onun için kolaydır. Kötü durum tek literalli bir tümcedir.

## Para olarak program

$P_j$, $x_i$'nin $C_j$'de olduğu $i$'lerin kümesi, $N_j$ de $\neg x_i$'nin $C_j$'de olduğu $i$'lerin kümesi olsun. Programın her değişken için bir $y_i$ sayısı ve her tümce için bir $z_j$ sayısı vardır:
$$ \max \sum_{j} w_j z_j \quad \text{kısıtlar:} \quad \sum_{i \in P_j} y_i + \sum_{i \in N_j} (1 - y_i) \ge z_j , \quad 0 \le y_i \le 1, \quad 0 \le z_j \le 1 . $$ {#eq:lpro-sat-program}
Doğruluk değerleri olurlu bir nokta verir: doğru için $y_i = 1$, yanlış için $y_i = 0$, doğru bir tümce için $z_j = 1$ koyun. Demek ki programın $L$ değeri optimum için bir *üst* sınırdır. Dört dilek için program $y = (\frac12, \frac12)$ ve $z = (1, 1, 1, 1)$'i seçer. Değeri 4'tür, optimum ise 3'tür.

$\frac12$ eşiğiyle yuvarlamak burada kötü bir düşünce olurdu, çünkü iki taraftan birini destekleyen hiçbir şey yoktur. Bunun yerine $y_i$'yi bir olasılık olarak okuruz. $x_i$, bütün $i$'ler için bağımsız olarak, $y_i$ olasılıkla doğru olsun. Buna **rastgele yuvarlama** (randomized rounding) denir.

Bu para $k$ literalli bir tümce için ne kadar iyidir? $q_1, \dots, q_k$, literallerinin doğru olma olasılıkları olsun; bunlar $y_i$ ya da $1 - y_i$'dir. Programda $q_1 + \dots + q_k \ge z_j$'dir. $z_j = 1$ ve $k = 1$ ise tümce kesinlikle doğrudur. $k = 2$ ise en kötü durum, olasılığı $\frac34$ olan $q = (\frac12, \frac12)$'dir. Büyük $k$ için en kötü durumda $q_l = \frac1k$'dir ve olasılık $1 - \frac1e \approx 0.632$'ye yakındır. Kısa tümceler bu para için kolaydır. Demek ki @fig:lpro-coins içinde görüldüğü gibi iki para birbirinin zayıf olduğu yerde güçlüdür.

::: figure fig:lpro-coins {fig=c7-lpro-coins width=0.9}
$z_j = 1$ için, $k$ literalli bir tümcenin doğru olma olasılığının alt sınırları. Kareli kesikli çizgi hilesiz paradır, $1 - 2^{-k}$. Üçgenli noktalı çizgi programın parasıdır, $1 - (1 - \frac1k)^k$. Daireli düz çizgi ikisinin ortalamasıdır. Hiçbir zaman $\frac34$'teki ince çizginin altında değildir ve $k = 1$ ile $k = 2$ için tam bu çizgiye düşer.
:::

::: theorem thm:lpro-max-sat (İki paranın iyisi) {lean="none: Mathlib has no optimization problem for formulas; checked by the Go tests"}
$C_1, \dots, C_m$, @def:lpro-max-sat içindeki gibi, ağırlıkları $w_j \ge 0$ olan tümceler olsun. $(y, z)$, @eq:lpro-sat-program programının bir optimal çözümü, $L$ de değeri olsun.

1. Hilesiz paralarla, doğru tümcelerin beklenen ağırlığı en az $\frac12 \sum_j w_j \ge \frac12 L$'dir.
2. $y_i$ olasılıklarıyla $k$ literalli bir tümce en az $\bigl( 1 - (1 - \frac1k)^k \bigr) z_j$ olasılıkla doğrudur. Doğru tümcelerin beklenen ağırlığı en az $(1 - \frac1e) L$'dir.
3. Bu iki beklenen değerden biri en az $\frac34 L$'dir. İkisini de çalıştırır ve daha iyi sonucu tutarsak beklenen ağırlık en az $\frac34 L$'dir.
:::

::: proof
*Madde 1*, $z_j \le 1$ ile birlikte @eq:lpro-fair eşitsizliğidir.

*Madde 2.* Paralar bağımsızdır ve tümcenin $k$ farklı değişkeni vardır. Demek ki $\prod_{l} (1 - q_l)$ olasılıkla yanlıştır. Negatif olmayan sayıların geometrik ortalaması en çok aritmetik ortalamaları kadardır ve $\sum_l q_l \ge z_j$'dir. O hâlde
$$ \prod_{l=1}^{k} (1 - q_l) \le \Bigl( \frac1k \sum_{l=1}^{k} (1 - q_l) \Bigr)^k \le \Bigl( 1 - \frac{z_j}{k} \Bigr)^k . $$
$g(z) = 1 - (1 - \frac zk)^k$ fonksiyonu $[0, 1]$ üzerinde içbükeydir, çünkü $(1 - \frac zk)^{k-1}$ türevi artmaz. İçbükey bir fonksiyon, herhangi iki noktası arasındaki kirişin üstündedir. $g(0) = 0$ ile bu $g(z) \ge z \, g(1)$ der ve bu ilk iddiadır. İkincisi için $1 - t \le e^{-t}$, $(1 - \frac1k)^k \le e^{-1}$ verir. Şimdi bütün tümceler üzerinden toplayın.

*Madde 3.* $a_k = 1 - 2^{-k}$ ve $b_k = 1 - (1 - \frac1k)^k$ olsun. İki beklenen değerin ortalaması, $k = k_j$ olmak üzere en az $\sum_j w_j \frac{a_k + b_k}{2} z_j$'dir; burada $a_k \ge a_k z_j$ eşitsizliğini kullandık. $k = 1$ için $a_1 + b_1 = \frac12 + 1 = \frac32$, $k = 2$ için $a_2 + b_2 = \frac34 + \frac34 = \frac32$'dir. $k \ge 3$ için $a_k + b_k \ge \frac78 + 1 - \frac1e > 1.5$'tir. Demek ki ortalama en az $\frac34 L$'dir ve iki değerin büyüğü en az ortalama kadardır. Daha iyi sonuç her durumda en az iki sonucun ortalaması kadardır, dolayısıyla onun beklenen ağırlığı da en az $\frac34 L$'dir.
:::

Dört dilek, $L$ ile karşılaştıran bir ispat için $\frac34$'ün sınır olduğunu gösterir: orada $\operatorname{opt} = 3 = \frac34 L$'dir.

## Para olmadan

Bir beklenen değer, tek bir çalışma için verilmiş bir söz değildir. Ama şans gerektirmeyen bir yöntem vardır. Yalnızca şunu kullanır: *bir* sonuç en az beklenen değer kadar iyidir ve beklenen değerleri hesaplayabiliriz.

$\mathbb{E}(p)$, $x_i$'ler bağımsız olarak $p_i$ olasılıklarla doğruysa beklenen ağırlık olsun. $C_j$ tümcesinin literalleri için $q_l = p_i$ ya da $q_l = 1 - p_i$ olmak üzere bunun için bir formülümüz vardır:
$$ \mathbb{E}(p) = \sum_{j=1}^{m} w_j \Bigl( 1 - \prod_{l \in C_j} (1 - q_l) \Bigr) . $$ {#eq:lpro-expected}
Şimdi $x_1$'e karar verin. $\mathbb{E}$'yi $p_1 = 1$ ve $p_1 = 0$ için hesaplayın, büyük olanı alın ve $x_2$ ile sürdürün.

```go file=examples/C7/approx/sat.go region=decide
q := append([]*big.Rat(nil), p...)
for v := range q {
    q[v] = rat(1)
    yes := Expected(clauses, q)
    q[v] = rat(0)
    no := Expected(clauses, q)
    if yes.Cmp(no) >= 0 {
        q[v] = rat(1)
    }
    values = append(values, q[v].Sign() > 0)
}
```

::: proposition prop:lpro-derandomize (Parayı kaldırmak) {lean="none: the statement is about an algorithm; checked by the Go tests"}
$p_1, \dots, p_n \in [0, 1]$ olsun. Yukarıdaki yöntem, doğru tümcelerinin ağırlığı en az $\mathbb{E}(p)$ olan doğruluk değerleriyle biter. Yalnızca o değişkeni içeren tümceleri yeniden hesaplarsak sayılarla $O(n + \sum_j k_j)$ işlem gerektirir. Rasyonel $p_i$ ve $w_j$ için kesin aritmetik polinom zamanda çalışır.
:::

::: proof
@eq:lpro-expected formülü her bir $p_i$'ye göre tek başına doğrusaldır, çünkü bir tümcede hiçbir değişken iki kez geçmez. Demek ki öbür olasılıklar sabitken
$$ \mathbb{E}(p) = p_i \mathbb{E}(p \text{, şununla: } p_i = 1) + (1 - p_i) \mathbb{E}(p \text{, şununla: } p_i = 0) . $$
Bu iki sayı, “$x_i$ doğrudur” ve “$x_i$ yanlıştır” için koşullu beklenen değerlerdir. Ağırlıklı ortalamaları $\mathbb{E}(p)$'dir, dolayısıyla büyüğü en az $\mathbb{E}(p)$'dir. Değer hiçbir zaman düşmez. $n$ adımdan sonra bütün $p_i$'ler 0 ya da 1'dir ve $\mathbb{E}$, doğru tümcelerin ağırlığıdır.

*Süre.* Her tümce için, zaten karar verilmiş bütün literallerin çarpanlarının çarpımını ve öbürlerinin, değişkenlerin sırasında sağdan sola çarpımlarını tutun. Bu çarpımlar $O(\sum_j k_j)$ işlem alır. $x_i$'ye karar verildiğinde $x_i$'yi içeren her tümce sabit sayıda işlem gerektirir. Rasyonel sayıların bir çarpımının basamak sayısı, sabit bir çarpan farkıyla, en çok çarpanlarınınkilerin toplamı kadardır. Demek ki bütün sayıların uzunluğu polinom kalır.
:::

Hilesiz parayla bu, program ve şans kullanmayan bir algoritma verir ve bu algoritma her zaman $\frac12 \sum_j w_j$'ye ulaşır. @eq:lpro-sat-program programını da kesin olarak çözer, $y$'sini olasılık olarak kullanır ve iki sonucun iyisini tutarsak her zaman $\frac34 L$'ye ulaşırız. Listedeki kod daha kısa ve daha yavaştır: her adımda bütün tümceleri yeniden hesaplar.

::: example ex:lpro-four-clauses (Dört dilek)
$p = (\frac12, \frac12)$ ve $\mathbb{E}(p) = 4 \cdot \frac34 = 3$ ile başlayın. $x$ doğruysa ilk iki tümce doğrudur, öbürleri ise $\frac12$ olasılıkla doğrudur. Bu $1 + 1 + \frac12 + \frac12 = 3$ verir ve “$x$ yanlıştır” da 3 verir. $x$'i doğru alın. O zaman $y$'nin doğru olması $1 + 1 + 1 + 0 = 3$ verir. Üç doğru tümceyle bitiririz.
:::

Küme örtüsünün de bir parası vardır: $x_i$ olasılıklarıyla paraları yaklaşık $\ln n$ kez atın ve hâlâ örtülmemiş olanı onarın (@exr:lpro-set-coins). Bir ağdaki birçok yol için para, bütün yaylarda aynı anda küçük yükler verir (@exr:lpro-routing).

::: check chk:lpro-random
1. Üç tümce veriliyor: ağırlıkları 2, 1, 1 olan $x$, $\neg x$ ve “$x$ ya da $y$”. Optimumu, hilesiz paranın değerini ve programın $L$ değerini bulun.
2. Bir formülün her birinde üç literal olan yedi tümcesi var. Yedisinin birlikte doğru olabileceğini hilesiz parayı kullanarak gösterin.
3. Bütün tümcelerde en az iki literal var. Hilesiz paranın oranı nedir?
:::

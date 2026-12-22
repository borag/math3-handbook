---
title: "Birinci moment ilkesi"
source: content/D4-probabilistic-method/01-first-moment/02-fmm-principle.md
source_hash: "abee6462"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:fmm-erdos-tournament teoreminin ispatında, bu cildin tekrar tekrar kullandığı bir kalıp vardır. Rastgele bir nesne seçeriz, onun kusurlarını sayarız ve bu sayının beklenen değerinin 1'den küçük olduğunu gösteririz.

## Sayımlar ve beklenen değerleri

$A_1, \dots, A_m$ bir olasılık uzayında olaylar olsun ve $X = \mathbf{1}_{A_1} + \dots + \mathbf{1}_{A_m}$ bunlardan gerçekleşenlerin sayısı olsun. Her [[indicator-variable|göstergenin]] beklenen değeri $\mathbb{E}\,\mathbf{1}_{A_i} = \mathbb{P}(A_i)$'dir. Beklenen değerin doğrusallığı gereğince (@thm:linearity-expectation ve sonlu bir uzay üzerinde @thm:linearity-expectation-finite)
$$
\mathbb{E} X = \mathbb{P}(A_1) + \dots + \mathbb{P}(A_m).
$$ {#eq:fmm-mean-count}
Bu eşitlik, bağımsız olsun ya da olmasın, bütün olaylar için geçerlidir ve $X$'in dağılımına hiç ihtiyacımız olmaz.

Sonlu bir uzay üzerindeki bir rastgele değişken, beklenen değerinden küçük olmayan bir değer de, beklenen değerinden büyük olmayan bir değer de alır (@prop:dp-first-moment). $\mathbb{E} X$'in var olduğu her olasılık uzayında da aynısı geçerlidir. Bir sayım için daha keskin bir biçim vardır. Bir sayım $\{0, 1, 2, \dots\}$ içinde değerler alır, bu yüzden $X > 0$ demek $X \ge 1$ demektir ve Markov eşitsizliği (@thm:markov-inequality) şunu verir:
$$
\mathbb{P}(X > 0) = \mathbb{P}(X \ge 1) \le \mathbb{E} X.
$$ {#eq:fmm-first-moment}
Demek ki $\mathbb{E} X < 1$ ise $\mathbb{P}(X = 0) > 0$ olur ve $A_i$ olaylarından hiçbirinin gerçekleşmediği bir sonuç vardır. Birleşim sınırı (@thm:union-bound), gerçekleşen olayların sayısı için @eq:fmm-first-moment eşitsizliğidir.

::: remark rem:fmm-method
**Birinci moment yöntemi** (first moment method), belli bir özelliğe sahip bir nesnenin var olduğunu dört adımda ispatlar. Birinci adımda nesnelerden oluşan bir olasılık uzayı seçin. İkinci adımda rastgele bir nesnenin kusurlarının sayısını göstergelerin toplamı $X$ olarak yazın. Üçüncü adımda $\mathbb{E} X$'i @eq:fmm-mean-count ile hesaplayın. Dördüncü adımda, $\mathbb{E} X < 1$ ise hiç kusuru olmayan bir nesnenin, $\mathbb{E} X \ge t$ ise en az $t$ iyi niteliği olan bir nesnenin var olduğu sonucuna varın. “Birinci” sözcüğü birinci moment $\mathbb{E} X$'i gösterir; Bölüm 3 ikinci moment $\mathbb{E} X^2$'yi kullanır.
:::

D1'deki büyük kesim ikinci biçimi kullanır: rastgele bir köşe kümesi her ayrıtı $1/2$ olasılıkla keser, bu yüzden ayrıtların en az yarısını kesen bir küme vardır (@prop:large-cut).

## Tek renkli klikler

$K_n$ tam çizgesinin her ayrıtını hilesiz bir parayla kırmızıya ya da maviye boyayın. 4 köşeli bir küme, 6 ayrıtının hepsi aynı renkte olduğunda tek renkli bir $K_4$ oluşturur ve bunun olasılığı $2 \cdot 2^{-6} = 1/32$'dir. $X$, tek renkli $K_4$'lerin sayısı olsun. @eq:fmm-mean-count gereğince
$$
\mathbb{E} X = \binom{n}{4} \frac{1}{32}.
$$
$n = 17$ için bu $2380/32 = 74.375$'tir. Demek ki $K_{17}$'nin en çok 74 tek renkli $K_4$ içeren bir boyaması vardır; en az 75 tane içeren bir boyaması da vardır. @fig:fmm-mean bu beklenen değeri gerçekle karşılaştırıyor.

::: figure fig:fmm-mean {fig=d4-fmm-mean width=0.95}
$K_{17}$'nin boyamalarındaki tek renkli $K_4$'lerin sayısı $X$. (a) Köşeleri $0, \dots, 16$ olan Paley boyaması: $i - j$, 17 modülünde sıfırdan farklı bir kare olduğunda $\{i, j\}$ ayrıtı kırmızı, öteki durumlarda mavidir. Bu boyamada tek renkli $K_4$ yoktur. (b) $X$'in 2000 rastgele boyamadaki dağılımı (numpy tohumu 2); $\mathbb{E} X = 74.375$ beklenen değeri kesikli çizilmiştir. Örneklemde $X = 0$ olan bir boyama yoktur.
:::

Aradaki fark büyüktür. $R(4,4) = 18$ olduğundan Paley boyaması vardır, ama 2000 boyamalık örneklemde (numpy tohumu 2) tek renkli $K_4$'lerin en küçük sayısı 31'dir. $X$'in sıfır olabildiğini ispatlamak için 1'den küçük bir beklenen değer gerekir ve burada beklenen değer her $n \ge 7$ için 1'den büyüktür.

## Ramsey sayıları

$R(k,k)$ [[ramsey-number|Ramsey sayısı]], $K_n$'nin ayrıtlarının kırmızı ve mavi her boyamasında tek renkli bir $K_k$ bulunmasını sağlayan en küçük $n$'dir. Erdős, $k \ge 3$ için $R(k,k) > 2^{k/2}$ eşitsizliğini boyamaları sayarak ispatladı (@thm:erdos-lower-bound), D1 de aynı ispatı rastgele bir çizgeyle verdi (@prop:dp-random-graph). Bu, birinci moment yöntemidir: $K_n$'nin rastgele bir boyamasındaki tek renkli $k$-kümelerin beklenen sayısı
$$
\mathbb{E} X = \binom{n}{k} 2^{1 - \binom{k}{2}},
$$ {#eq:fmm-ramsey-mean}
olur ve $\mathbb{E} X < 1$, tek renkli $K_k$ içermeyen bir boyama verir, dolayısıyla $R(k,k) > n$ olur. D1, $\binom{n}{k}$'yi $n^k/k!$ ile sınırladı, sonra $k!$ çarpanını attı. $k!$ için daha iyi bir sınır daha fazlasını verir.

::: proposition prop:fmm-ramsey-sharper (Daha keskin bir Ramsey sınırı) {lean="none: an asymptotic bound from Stirling-type estimates of `C(n, k)`; the proof is long, and Ramsey numbers are not in Mathlib"}
$k \ge 2$ olsun. O zaman şu koşulu sağlayan her $n$ tam sayısı için $R(k,k) > n$ olur:
$$
n \le 2^{-1/k} \frac{k \, 2^{k/2}}{e \sqrt{2}}.
$$
Dolayısıyla $k \to \infty$ iken $R(k,k) > (1 + o(1)) \, k \, 2^{k/2} / (e \sqrt{2})$ olur.
:::

::: proof
Önce, $k \ge 1$ için $k! > (k/e)^k$ olur, çünkü $e^k = \sum_{j \ge 0} k^j/j!$ kendi terimi $k^k/k!$'den büyüktür.

$n < k$ ise $K_n$ hiç $K_k$ içermez ve $R(k,k) > n$ olur. $n \ge k$ olsun. $K_n$'nin rastgele bir boyamasında tek renkli $k$-kümelerin beklenen sayısı @eq:fmm-ramsey-mean ile verilir. $\binom{n}{k} \le n^k/k!$ ve $k! > (k/e)^k$ ile
$$
\binom{n}{k} 2^{1 - \binom{k}{2}} < 2 \left(\frac{e n}{k}\right)^k 2^{-k(k-1)/2} = 2 \left(\frac{e n \, 2^{-(k-1)/2}}{k}\right)^k.
$$
$n$ üzerindeki sınır $e n \, 2^{-(k-1)/2}/k \le 2^{-1/k}$ olduğunu söyler, bu yüzden sağ taraf en çok $2 \cdot 2^{-1} = 1$'dir. Demek ki beklenen değer 1'den küçüktür ve @eq:fmm-first-moment gereğince $K_n$'nin tek renkli $K_k$ içermeyen bir boyaması vardır. Dolayısıyla $R(k,k) > n$ olur.

Böyle $n$'lerin en büyüğü, $2^{-1/k} k 2^{k/2}/(e\sqrt 2)$ sayısının tam kısmıdır ve en az bu sayının 1 eksiğidir. $2^{-1/k} \to 1$ olduğundan $R(k,k) > (1 + o(1)) k 2^{k/2}/(e\sqrt 2)$ elde ederiz.
:::

$k 2^{k/2}/(e\sqrt 2)$ eğrisi, $2^{k/2}$'nin $k/(e\sqrt 2) \approx 0.26 k$ katıdır; bu yüzden eğri $k \ge 4$ için $2^{k/2}$'nin üstündedir ve önerme $k = 5$'ten itibaren Erdős'ün sınırını geçer. @fig:fmm-ramsey sınırları karşılaştırıyor. Kesin beklenen değer @eq:fmm-ramsey-mean önermeden biraz daha iyisini verir: $\mathbb{E} X < 1$ olan en büyük $n$, $k = 4, 5, 6, 7$ için sırasıyla $6$, $11$, $17$ ve $27$, $k = 20$ için ise $5817$'dir.

::: figure fig:fmm-ramsey {fig=d4-fmm-ramsey width=0.85}
$k = 3, \dots, 20$ için $R(k,k)$ sınırları, 2 tabanında logaritmik ölçekte. Noktalar, $\binom{n}{k} 2^{1 - \binom{k}{2}} < 1$ olan en büyük $n$'lerdir. @prop:fmm-ramsey-sharper önermesindeki $k 2^{k/2}/(e\sqrt 2)$ eğrisini izlerler ve kesikli $2^{k/2}$ eğrisinin üstünde kalırlar. Üstteki eğri, @thm:ramsey-upper-bound teoremindeki $\binom{2k-2}{k-1}$ sınırıdır. İçi boş noktalar $k = 3, 4$ için $R(k,k) - 1$ değerini, $k = 5$ için ise bilinen aralığı gösterir.
:::

Bilinen değerler $R(3,3) = 6$ ve $R(4,4) = 18$'dir; ayrıca $43 \le R(5,5) \le 46$'dır. Bölüm 2, kötü klikleri silerek bir $\sqrt 2$ çarpanı kazandırır, Bölüm 5 de yerel lemmayla bir 2 çarpanı kazandırır [@spencer1977].

::: check chk:fmm-principle
1. $X$, $\{1, \dots, n\}$ kümesinin rastgele bir permütasyonunun sabit noktalarını saysın. $\mathbb{E} X$ kaçtır?
2. Bir $X$ sayımı için $\mathbb{E} X = 0.3$'tür. @eq:fmm-first-moment eşitsizliği $\mathbb{P}(X = 0)$ hakkında ne söyler?
3. $K_5$'in rastgele bir boyamasındaki tek renkli üçgenlerin beklenen sayısı kaçtır? Bu, $R(3,3) > 5$ olduğunu ispatlar mı?
:::

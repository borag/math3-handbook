---
title: "Ramsey sayıları ve aritmetik diziler"
source: content/D4-probabilistic-method/05-local-lemma/04-lll-ramsey.md
source_hash: "68c1d802"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K_n$'nin ayrıtlarının rastgele bir boyaması, her $k$ elemanlı köşe kümesi için bir olay verir. Böyle iki olay $K_n$'nin bir ayrıtını ancak $k$-kümelerin en az iki ortak köşesi varsa paylaşır ve bu nadirdir. J. Spencer 1977'de bunu, [[ramsey-number|Ramsey sayıları]] için alt sınırları iyileştirmekte kullandı [@spencer1977].

## Köşegen Ramsey sayıları

::: theorem thm:lll-ramsey ($R(k, k)$ için Spencer sınırı) {lean="none: rests on the local lemma, and Ramsey numbers are not in Mathlib"}
$k \ge 3$ ve $n \ge k$ olsun. Şu eşitsizlik geçerliyse:
$$ e \Big( \binom{k}{2} \binom{n}{k - 2} + 1 \Big) 2^{1 - \binom{k}{2}} \le 1 , $$ {#eq:lll-ramsey}
$R(k, k) > n$ olur. Bunun sonucu olarak, $k \to \infty$ iken $R(k, k) \ge \big( \sqrt{2}/e + o(1) \big) \, k \, 2^{k/2}$ olur.
:::

::: proof
$K_n$'nin her ayrıtını kırmızıya ya da maviye, bağımsız olarak ve düzgün dağılımla boyayın. $k$ köşeli bir $S$ kümesi için $A_S$, $S$'nin içindeki $\binom{k}{2}$ ayrıtın aynı renkte olması olayı olsun. O zaman $\mathbb{P}(A_S) = 2^{1 - \binom{k}{2}}$ olur. $A_S$ olayını $S$'nin içindeki ayrıtların renkleri belirler ve $S$ ile $T$ kümelerinin ortak bir ayrıtı ancak ve ancak $|S \cap T| \ge 2$ ise vardır. $|S \cap T| \ge 2$ olan bir $T \ne S$ kümesi, $S$'nin bir köşe ikilisini ve $k - 2$ başka köşe içerir, bu yüzden böyle kümelerin sayısı en çok $\binom{k}{2} \binom{n}{k-2}$'dir. @lem:lll-variables ve @cor:lll-symmetric gereğince @eq:lll-ramsey, $K_n$'nin tek renkli $K_k$ içermeyen bir boyamasını verir, dolayısıyla @def:ramsey-number gereğince $R(k, k) > n$ olur.

Asimptotik sınır için $c < \sqrt{2}/e$'yi sabitleyin ve $n = \lfloor c \, k \, 2^{k/2} \rfloor$ olsun. $\binom{k}{2} \le k^2/2$, $\binom{n}{k-2} \le n^{k-2}/(k-2)!$ ve $m! \ge (m/e)^m$ eşitsizliklerini kullanıyoruz. O zaman $n^{k-2} \le c^{k-2} k^{k-2} 2^{k(k-2)/2}$ olur ve 2'nin üslerinin toplamı $k(k-2)/2 + 1 - k(k-1)/2 = 1 - k/2$'dir. Demek ki
$$ e \binom{k}{2} \binom{n}{k-2} 2^{1 - \binom{k}{2}} \le e \, k^2 \, (ce)^{k-2} \Big( \frac{k}{k-2} \Big)^{k-2} 2^{-k/2} \le \frac{e^3}{2} \, k^2 \Big( \frac{ce}{\sqrt{2}} \Big)^{k-2} , $$
olur, çünkü $(1 + 2/(k-2))^{k-2} \le e^2$'dir. $ce/\sqrt{2} < 1$ olduğundan sağ taraf 0'a yakınsar. $e \, 2^{1 - \binom{k}{2}}$ terimi de 0'a yakınsar. Demek ki @eq:lll-ramsey bütün büyük $k$'ler için geçerlidir ve $R(k, k) > n \ge c \, k \, 2^{k/2} - 1$ olur.
:::

Birinci moment $R(k, k) > (1 + o(1)) \, k \, 2^{k/2}/(e \sqrt{2})$ (@prop:fmm-ramsey-sharper), silme ise $(1 + o(1)) \, k \, 2^{k/2}/e$ verir (@cor:altr-ramsey-asymptotic). Yerel lemma birincisine göre 2, ikincisine göre $\sqrt{2}$ çarpanı kazandırır. @thm:ramsey-upper-bound teoreminin $\binom{2k-2}{k-1}$ üst sınırı üstel olarak daha büyüktür, bu yüzden bu çarpan, aradaki boşluğun yanında küçüktür.

::: example ex:lll-ramsey-twenty ($k = 20$ için sınırlar)
$k = 20$ için, verilen bir 20-kümeyle en az iki ortak köşesi olan başka 20-kümelerin kesin sayısı şudur:
$$ d = \sum_{i=2}^{19} \binom{20}{i} \binom{n - 20}{20 - i} . $$
@eq:lll-symmetric koşulunda bu $d$ ile en büyük $n$, 7753'tür. Birinci moment @eq:fmm-ramsey-mean 5817 verir ve @eq:altr-ramsey-deletion silme sınırı $R(20, 20) > 7446$ verir. $k = 10$ için yerel lemma, birinci moment ve silme sırasıyla 104, 100 ve 115 verir; en iyisi silmedir. @fig:lll-ramsey, $17 \le k \le 100$ için en iyi sınırı yerel lemmanın verdiğini gösterir.
:::

::: figure fig:lll-ramsey {fig=d4-lll-ramsey width=1}
$4 \le k \le 100$ için üç $n < R(k, k)$ alt sınırı, $k \, 2^{k/2}$'ye bölünmüş: birinci moment (@eq:fmm-ramsey-mean), silme (@eq:altr-ramsey-deletion) ve yerel lemma. Yerel lemma, verilen bir $k$-kümeyle iki ya da daha çok ortak köşesi olan başka $k$-kümelerin kesin sayısı $d$'yi kullanır. Kesikli doğrular $1/(e\sqrt{2}) \approx 0.260$, $1/e \approx 0.368$ ve $\sqrt{2}/e \approx 0.520$ limitleridir. $17 \le k \le 100$ için en büyük sınırı yerel lemma verir ve $k = 100$'de oranlar 0.267, 0.370 ve 0.478'dir.
:::

## R(3, k) sayıları

$R(3, k)$ için iki tür kötü olayın büyüklükleri farklıdır: bir üçgenin 3 ayrıtı, bir $k$-kümenin $\binom{k}{2}$ ayrıtı vardır. Genel lemma onlara farklı ağırlıklar verir. Bölüm 2, $R(3, k) > \frac{1}{300} (k/\ln k)^{3/2}$ olduğunu silmeyle ispatladı (@prop:altr-r3k). Yerel lemma üssü 2'ye yükseltir.

::: proposition prop:lll-r3k ($R(3, k)$ için yerel lemma) {lean="none: rests on the local lemma"}
Her $n \ge 3$ tam sayısı için $R(3, \lceil 20 \sqrt{n} \ln n \rceil) > n$ olur. Bunun sonucu olarak, $k^2/(1700 \ln^2 k) \ge 3$ olan her $k \ge 2$ için $R(3, k) > k^2/(1700 \ln^2 k)$ olur.
:::

::: proof
$k = \lceil 20 \sqrt{n} \ln n \rceil$ olsun. $k \ge n$ ise $K_n$'nin bir ayrıtını kırmızıya, ötekileri maviye boyayın. Kırmızı üçgen yoktur; $k \ge n$ olduğundan ve bir ayrıt kırmızı olduğundan mavi $K_k$ da yoktur. O hâlde $k < n$ olsun.

$K_n$'nin her ayrıtını, bağımsız olarak, $p = 1/(5 \sqrt{n})$ olasılıkla kırmızıya boyayın. 3 köşeli bir $T$ kümesi için $A_T$, $T$'nin kırmızı bir üçgen oluşturması olayı olsun. $k$ köşeli bir $S$ kümesi için $B_S$, $S$'nin içindeki bütün ayrıtların mavi olması olayı olsun. O zaman
$$ \mathbb{P}(A_T) = p^3 , \qquad \mathbb{P}(B_S) = (1 - p)^{\binom{k}{2}} \le e^{-p \binom{k}{2}} . $$
İki olayı, kümelerinin iki ya da daha çok ortak köşesi olduğunda birleştirin; @lem:lll-variables gereğince bu, olayların bir bağımlılık çizgesidir. Bir $A_T$ olayının $3n$'den az $A_{T'}$ komşusu ve en çok $N = \binom{n}{k}$ tane $B_S$ komşusu vardır. $S$ ile iki ya da üç ortak köşesi olan bir üçgenin ya iki köşesi $S$'nin içinde, üçüncüsü dışındadır ya da üçü de $S$'nin içindedir. Demek ki bir $B_S$ olayının en çok $\binom{k}{2}(n - k) + \binom{k}{3} \le \binom{k}{2} n < k^2 n/2$ tane $A_T$ komşusu ve en çok $N$ tane $B_{S'}$ komşusu vardır.

Her $A_T$'ye $y = 5p^3$, her $B_S$'ye $z = 1/N$ ağırlığını verin. $k < n$ olduğundan $N \ge n \ge 3$ ve dolayısıyla $(1 - z)^N \ge 1/4$ olur. Bernoulli eşitsizliği gereğince $(1 - y)^{3n} \ge 1 - 15 p^3 n = 1 - \frac{3}{25 \sqrt{n}} \ge \frac{4}{5}$ olur. Demek ki $A_T$ için @eq:lll-general koşulu sağlanır:
$$ y (1 - y)^{3n} (1 - z)^N \ge 5p^3 \cdot \frac{4}{5} \cdot \frac{1}{4} = p^3 . $$
$B_S$ için, $0 \le y \le 1/2$ olduğunda geçerli olan $1 - y \ge e^{-2y}$ eşitsizliğini ve $N \le n^k$ eşitsizliğini kullanıyoruz:
$$ z (1 - y)^{k^2 n/2} (1 - z)^N \ge \frac{1}{4} \, n^{-k} e^{-y k^2 n} = \frac{1}{4} \exp\Big( -k \ln n - \frac{k^2}{25 \sqrt{n}} \Big) . $$
Bunun en az $e^{-p \binom{k}{2}} = \exp\big( -k(k - 1)/(10 \sqrt{n}) \big)$ olması için şu yeterlidir:
$$ \frac{k(k - 1)}{10 \sqrt{n}} - \frac{k^2}{25 \sqrt{n}} \ge k \ln n + \ln 4 , \quad \text{yani} \quad \frac{3k/50 - 1/10}{\sqrt{n}} \ge \ln n + \frac{\ln 4}{k} . $$
$k \ge 20 \sqrt{n} \ln n$ olduğundan $(3k/50)/\sqrt{n}$ terimi en az $1.2 \ln n$'dir. $n \ge 3$ için $k \ge 39$ ve $0.2 \ln n \ge 0.21 > 1/(10 \sqrt{n}) + \ln 4/k$ olur. Demek ki eşitsizlik geçerlidir ve @thm:lll-general, kırmızı üçgeni ve mavi $K_k$'si olmayan bir boyama verir. Dolayısıyla $R(3, k) > n$ olur.

Sonuç için $X = k^2/(1700 \ln^2 k) \ge 3$ ve $n = \lfloor X \rfloor \ge 3$ olsun. $X \le k^2$ olduğundan $\ln n \le 2 \ln k$ ve
$$ 20 \sqrt{n} \ln n \le 20 \cdot \frac{k}{\sqrt{1700} \ln k} \cdot 2 \ln k = \frac{40 k}{\sqrt{1700}} < k . $$
olur. Demek ki $k' = \lceil 20 \sqrt{n} \ln n \rceil \le k$'dir. Mavi $K_{k'}$ içermeyen bir boyama mavi $K_k$ da içermez, dolayısıyla $R(3, k) \ge R(3, k') > n$ ve $R(3, k) \ge n + 1 > X$ olur.
:::

1700 sabiti olabilecek en iyi sabitten çok uzaktır ve $R(3, k)$'nin gerçek mertebesi $k^2/\ln k$'dir [@alon2016]. İspat, genel lemmanın neden yararlı olduğunu gösterir: bütün olaylar için tek bir simetrik $p$ sınırının, olayları hem çok sayıda hem de olası olan üçgenleri kapsaması gerekirdi.

## Van der Waerden sayıları

$[n] = \{1, \dots, n\}$'nin iki renkli her boyamasında tek renkli $k$ terimli bir aritmetik dizi bulunmasını sağlayan en küçük $n$ için $W(k)$ yazın. Bu sayı @thm:van-der-waerden gereğince vardır.

::: proposition prop:lll-van-der-waerden ($W(k)$ için bir alt sınır) {lean="none: rests on the local lemma"}
Her $k \ge 2$ için
$$ W(k) > \Big\lfloor \frac{2^{k - 1} (k - 1)}{e k^2} \Big\rfloor . $$
:::

::: proof
$n$, sağ taraftaki tam sayı olsun; $n = 0$ ise ispatlanacak bir şey yoktur. $[n]$'yi iki renge, bağımsız olarak ve düzgün dağılımla boyayın ve $k$ terimli her $P \subseteq [n]$ dizisi için $A_P$, $P$'nin tek renkli olması olayı olsun; o zaman $\mathbb{P}(A_P) = 2^{1 - k}$ olur. $[n]$'nin içindeki bir $a, a + r, \dots, a + (k - 1) r$ dizisi için $r \le (n - 1)/(k - 1)$'dir. Sabit bir $x$ sayısı, her $r$ için en çok bir dizinin $t$ numaralı terimidir, bu yüzden $x$ en çok $k(n - 1)/(k - 1)$ dizidedir. $P$'nin $k$ terimi, $P$'nin kendisi de aralarında olmak üzere, en çok $k^2 (n - 1)/(k - 1)$ dizide bulunur. @lem:lll-variables gereğince, kesişen dizileri birleştiren çizge, $d + 1 < k^2 n/(k - 1)$ olan, olayların bir bağımlılık çizgesidir. O zaman
$$ e \, 2^{1 - k} (d + 1) < \frac{e k^2 n}{2^{k - 1} (k - 1)} \le 1 , $$
ve @cor:lll-symmetric, $[n]$'nin tek renkli $k$ terimli dizi içermeyen bir boyamasını verir.
:::

Sınır $2^k/(2ek)$ gibi büyür. Birinci moment yöntemi $2^{k/2} \sqrt{k}$ mertebesinde bir sınır verir (@chk:lll-ramsey). Küçük $k$ için birinci moment daha iyidir: tek renkli dizilerin beklenen sayısının 1'den küçük olduğu en büyük $n$, $k = 10$ için 100'dür; @prop:lll-van-der-waerden ise 16 verir. Yerel lemma $k = 18$'den itibaren daha iyidir; $k = 20$ için iki sınır 4473 ve 9161'dir. $k = 4$ için önerme 0 verir, oysa $W(4) = 35$'tir (@fig:lll-vdw).

::: figure fig:lll-vdw {fig=d4-lll-vdw width=1}
$[34]$'ün, tek renkli 4 terimli aritmetik dizi içermeyen iki renkli bir boyaması, 17'şer sayılık iki satırda. Geri izlemeli bir arama, 1'e birinci rengi verdiğinde ve birinci rengi ikinciden önce denediğinde ilk bu boyamayı bulur. Aynı arama $[35]$'in böyle bir boyamasını bulmaz, dolayısıyla $W(4) = 35$'tir.
:::

::: check chk:lll-ramsey
1. @thm:lll-ramsey neden $k = 4$ için hiçbir şey vermez?
2. @prop:lll-r3k önermesinin ispatında $B_S$'nin ağırlığı neden $A_T$'ninkinden bu kadar küçüktür?
3. $[n]$'deki $k$ terimli dizilerin sayısının $n^2/(2(k - 1))$'den küçük olduğunu gösterin ve birinci momentten $W(k) > \sqrt{(k - 1) \, 2^{k}}$ sonucunu çıkarın.
:::

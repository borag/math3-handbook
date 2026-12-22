---
title: "Çözümler"
source: content/D4-probabilistic-method/01-first-moment/solutions.md
source_hash: "1ff46842"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fmm-opening
1. Hayır. En üstteki oyuncu herkesi yener, bu yüzden yalnızca en üstteki oyuncudan oluşan kümeyi yenen bir oyuncu yoktur.
2. Öteki 5 oyuncunun her biri ikisini de $1/4$ olasılıkla, birbirinden bağımsız olarak yener, bu yüzden cevap $(3/4)^5 = 243/1024 \approx 0.237$'dir.
3. Bu olaylar ayrık oyun kümelerine, $v$ ile $K$ arasındaki ve $w$ ile $K$ arasındaki oyunlara bağlıdır ve farklı oyunların paraları bağımsızdır.
:::

::: answer chk:fmm-principle
1. Her nokta $1/n$ olasılıkla sabittir, dolayısıyla $\mathbb{E} X = n \cdot 1/n = 1$.
2. $\mathbb{P}(X > 0) \le 0.3$'tür, dolayısıyla $\mathbb{P}(X = 0) \ge 0.7$.
3. $\binom{5}{3} \cdot 2 \cdot 2^{-3} = 2.5$. Bu, $R(3,3) > 5$ olduğunu ispatlamaz, çünkü beklenen değer 1'den küçük değildir. Sınır yine de doğrudur: beşgen ve tümleyeni bunu gösterir.
:::

::: answer chk:fmm-property-b
1. Hayır. Tek noktalı bir ayrıt her boyamada tek renklidir.
2. Burada $k = 4$ ve $2^{k-1} = 8 > 7$'dir, bu yüzden @thm:fmm-property-b-lower uygulanır.
3. $v = 4$, $u = 2$ ve $p = 2\binom{2}{2}/\binom{4}{2} = 1/3$. O zaman $m = \lfloor 4 \ln 2 \cdot 3 \rfloor + 1 = \lfloor 8.32 \rfloor + 1 = 9$.
:::

::: answer chk:fmm-set-pairs
1. $\{1, \dots, 5\}$ üzerindeki sıra düzgün dağılımlıdır ve $5!$ sıranın $2! \, 3!$ tanesi $1, 2$'yi öne koyar. Demek ki cevap $12/120 = 1/10$'dur.
2. $A_i \cap B_i = \emptyset$ ve $i \ne j$ için $A_i \cap B_j = \{j\}$.
3. Her köşenin derecesi 2'dir, bu yüzden sınır $5/3$'tür ve 2 köşeli bir bağımsız küme vardır. Ayrıca $\alpha(C_5) = 2$'dir.
:::

::: answer chk:fmm-list
1. $3 < 2^{3-1} = 4$'tür, dolayısıyla $K_{3,3}$ 3-seçilebilirdir ve $\operatorname{ch}(K_{3,3}) \le 3$ olur.
2. Daha küçük listelerden bir boyama, baştaki listelerden de bir boyamadır.
3. Altı rengin hepsini bir tarafa gönderen iki ayırmada. O zaman öteki tarafın dört köşesinin hepsi kötüdür.
:::

::: answer chk:fmm-sum-free
1. $\{1, 4\}$: $2$, $5$ ve $8$ toplamları kümede değildir. $\{1, 3\}$, $\{2, 3\}$ ve $\{3, 4\}$ kümeleri de olur.
2. Burada $p = 5 = 3 \cdot 1 + 2$ ve $k = 1$'dir. $4$, $5 \equiv 0$ ve $6 \equiv 1$ toplamları $\{2, 3\}$'te değildir.
3. $x = 1$ için kalan sınıfları $2, 3, 5, 7, 11, 13$'tür ve $7$ ile $11$, $C$'dedir.
:::

::: answer chk:fmm-limits
1. $4!/2^3 = 3$.
2. Evet. $0.01$ olasılıkla $X = 10\,000$, öteki durumlarda $X = 0$ olsun. O zaman $\mathbb{E} X = 100$ ve $\mathbb{P}(X = 0) = 0.99$ olur.
3. $H$, sarkan bir köşesi olan $K_4$'tür, dolayısıyla $K_4$'ü içerir. $X > 0$ ise $G$, $H$'yi ve dolayısıyla $K_4$'ü içerir ve $Y > 0$ olur. Demek ki $\{X > 0\}$ olayı $\{Y > 0\}$'ın içindedir.
:::

## Alıştırmalar

::: solution exr:fmm-triangles-k6
Bir üçgen $2 \cdot 2^{-3} = 1/4$ olasılıkla tek renklidir, bu yüzden beklenen değer $\binom{6}{3}/4 = 5$'tir. Beklenen değer, her boyamada böyle bir üçgen olduğunu ispatlamaz. Yalnızca en az 5 tane içeren bir boyama bulunduğunu gösterir. Her boyamada bir tane bulunması $R(3,3) = 6$ olgusudur; D1'de güvercin yuvası ilkesiyle ispatlanır.
:::

::: solution exr:fmm-three-players
Öteki $n - 3$ oyuncunun her biri üçünü de $1/8$ olasılıkla, birbirinden bağımsız olarak yener, bu yüzden olasılık $(7/8)^{n-3}$'tür. $n = 19$ için beklenen değer $\binom{19}{3} (7/8)^{16} = 969 \cdot 0.118 \approx 114.4$'tür. Birleşim sınırı burada fazlasıyla yetersiz kalır, yine de $Q_{19}$'un başarısız bir 3-kümesi yoktur. Birleşim sınırı yeterli bir koşuldur ve çoğu zaman zayıf bir koşuldur.
:::

::: solution exr:fmm-count-ksets
$k$ farklı elemandan oluşan her sıralı liste bir $k$-küme verir ve her $k$-küme $k!$ listeden gelir. Demek ki bunların sayısı $n(n-1)\cdots(n-k+1)/k! \le n^k/k!$'dir. $e^k = \sum_j k^j/j! \ge k^k/k!$ olduğundan $1/k! \le (e/k)^k$ elde ederiz. $n = 21$ ve $k = 2$ için: $\binom{21}{2} = 210$, $n^2/2 = 220.5$ ve $(21e/2)^2 \approx 814.7$.
:::

::: solution exr:fmm-ramsey-ten
$2^{-1/10} \cdot 10 \cdot 2^5/(e\sqrt 2) \approx 0.933 \cdot 320/3.844 \approx 77.7$. Demek ki $R(10,10) > 77$; öteki sınır $R(10,10) > 2^5 = 32$ verir. Kesin beklenen değer $R(10,10) > 100$ verir.
:::

::: solution exr:fmm-size-sk
Her oyuncu için onu yenen oyuncuların sayısını alın; bu sayıların toplamı $\binom{n}{2}$'dir, dolayısıyla ortalamaları $(n-1)/2$'dir ve en çok $(n-1)/2$ oyuncuya yenilen bir $v$ vardır. $K \subseteq W$'nin $k - 1$ oyuncusu olsun. $K \cup \{v\}$ kümesinin, dışında bir $w$ ortak galibi vardır. O zaman $w$, $v$'yi yener, dolayısıyla $w \in W$'dir ve $w$, $K$'nin hepsini yener. Ayrıca $|W| \ge k$'dir: aksi hâlde $W \cup \{v\}$, bir $K'$ $k$-kümesinin içinde olur ve $K'$'nün ortak galibi $v$'yi yener, dolayısıyla $W \subseteq K'$ içinde olur; bu imkânsızdır. Demek ki $W$ üzerindeki turnuvanın $S_{k-1}$ özelliği vardır.

$f(k)$, $S_k$ özelliğine sahip bir turnuvanın oyuncu sayısının alabileceği en küçük değer olsun. Bir ya da iki oyuncunun hiçbir zaman $S_1$ özelliği yoktur, dolayısıyla $f(1) \ge 3$. Argüman $f(k-1) \le (n-1)/2$ verir, dolayısıyla $f(k) \ge 2f(k-1) + 1$. Tümevarımla $f(k) \ge 2^{k+1} - 1$. $k = 2$ için bu 7'dir ve $Q_7$ bu değere ulaşır.
:::

::: solution exr:fmm-r-colors
Her noktayı $r$ renkten biriyle, düzgün dağılımla ve birbirinden bağımsız olarak boyayın. Bir ayrıt $r \cdot r^{-k} = r^{1-k}$ olasılıkla tek renklidir. Tek renkli ayrıtların beklenen sayısı $|E| r^{1-k} < 1$'dir ve @eq:fmm-first-moment böyle bir ayrıtı olmayan bir boyama verir.
:::

::: solution exr:fmm-m-k-strict
$|E| = 2^{k-1}$ olsun ve $X$, rastgele bir boyamanın tek renkli ayrıtlarını saysın. O zaman $\mathbb{E} X = 1$'dir. Bütün noktaları kırmızı olan boyamada $X = 2^{k-1} \ge 2$ olur. Her boyamada $X \ge 1$ olsaydı $\mathbb{E} X > 1$ olurdu, çünkü her boyamanın olasılığı $2^{-|V|} > 0$'dır. Demek ki $X = 0$ olan bir boyama vardır. @thm:fmm-property-b-lower ile birlikte, en çok $2^{k-1}$ ayrıtlı her $k$-düzgün hiperçizgenin B özelliği vardır.
:::

::: solution exr:fmm-cyclic-triangles
Rastgele bir turnuvada 3 oyunculu bir küme, 3 oyununun 8 sonucundan 2'sinde, yani $1/4$ olasılıkla döngüseldir. Döngüsel üçgenlerin beklenen sayısı $\binom{n}{3}/4$'tür ve @prop:dp-first-moment gereğince en az bu kadar döngüsel üçgeni olan bir turnuva vardır.
:::

::: solution exr:fmm-bipartite-half
Her köşeyi hilesiz bir parayla iki taraftan birine koyun. Bir ayrıtın uçları $1/2$ olasılıkla farklı taraflardadır, bu yüzden böyle ayrıtların beklenen sayısı $m/2$'dir. Bunlardan en az $m/2$ tane veren bir ayırma vardır ve bu ayrıtlar iki parçalı bir alt çizge oluşturur. Bu, @prop:large-cut önermesinin ispatının başka sözcüklerle anlatımıdır.
:::

::: solution exr:fmm-sum-free-real
Sıfırdan farklı bir $b$ tam sayısı için $\alpha b$ sayısı, uzunluğu $|b|$ ve uçları tam sayı olan bir aralıkta düzgün dağılımlıdır, dolayısıyla kesirli kısmı $[0, 1)$'de düzgün dağılımlıdır. Kesirli kısım $1/3$ olasılıkla $(1/3, 2/3)$'tedir. Tutulan elemanların beklenen sayısı $n/3$'tür ve en az $n/3$ eleman tutan bir $\alpha$ vardır. Tutulan elemanlar için $b + b' = b''$ ise kesirli kısımlar $\{\alpha b\} + \{\alpha b'\} \equiv \{\alpha b''\} \pmod 1$ bağıntısını sağlar. Sol taraf $(2/3, 4/3)$'tedir; bu aralık 1 modülünde $(2/3, 1) \cup [0, 1/3)$'tür ve $(1/3, 2/3)$ ile kesişmez. Demek ki tutulan küme toplamsızdır. Bu ispat $> n/3$ değil, $\ge n/3$ verir.
:::

::: solution exr:fmm-property-b-best-v
@thm:fmm-property-b-upper teoreminin ispatı yalnızca, her rastgele $k$-kümenin her boyama altında en az $p_v$ olasılıkla tek renkli olmasını kullanır. Demek ki $m = \lfloor v \ln 2/p_v \rfloor + 1$ için $2^v e^{-p_v m} < 1$ ve $m(k) \le m$ olur. $k = 3$ için $v = 6, \dots, 12$ sınırları $42, 34, 39, 38, 42, 42, 46$'dır. En iyisi $v = 7$'dir; orada $p_7 = (1 + 4)/35 = 1/7$ ve $m = \lfloor 49 \ln 2 \rfloor + 1 = 34$ olur. Gerçek değer $m(3) = 7$'dir.
:::

::: solution exr:fmm-critical-graphs
$A_1, \dots, A_h$, köşelerin 2-kümeleri olarak ayrıtlar olsun ve $B_i$, $A_i$ çıkarılmış $G$'nin $b$ köşeli bir köşe örtüsü olsun. $G$'nin $b$ köşeli bir örtüsü olmadığından $B_i$, $A_i$ ile kesişmez. Öteki her $A_j$ ayrıtıyla kesişir. Demek ki $(A_i, B_i)$ ikilileri, $a = 2$ ile @thm:fmm-set-pairs teoreminin koşulunu sağlar ve $h \le \binom{b+2}{2}$ olur. $K_{b+2}$ tam çizgesi keskindir: en küçük örtüsünün $b + 1$ köşesi vardır ve bir $\{x, y\}$ ayrıtı çıkarılınca $x$ ile $y$ dışındaki bütün köşeler $b$ köşeli bir örtü oluşturur.
:::

::: solution exr:fmm-multipartite
Her rengi $r$ parçadan birine, düzgün dağılımla ve birbirinden bağımsız olarak gönderin. $j$ numaralı parçanın bir köşesi, $k$ renginin hiçbiri $j$ numaralı parçaya gitmediğinde kötüdür; bunun olasılığı $(1 - 1/r)^k$'dir. Kötü köşelerin beklenen sayısı $rn(1 - 1/r)^k < 1$'dir, dolayısıyla kötü köşesi olmayan bir atama vardır. Her köşe, listesinin kendi parçasına gönderilen bir rengini alır. Komşu köşeler farklı parçalardadır, bu yüzden renkleri farklıdır. $r = 2$ için bu @thm:fmm-list-knn teoremidir.
:::

::: solution exr:fmm-transitive
$t$, $2 \log_2 n + 1$'den büyük en küçük tam sayı olsun; $t > n$ ise ispatlanacak bir şey yoktur. $t$ oyunculu geçişli bir turnuvada, her oyuncunun sonrakilerin hepsini yendiği tam olarak bir sıra vardır. Demek ki rastgele bir turnuvanın $t$ oyunculu geçişli alt turnuvalarının beklenen sayısı $\binom{n}{t} t! \, 2^{-\binom{t}{2}} \le \big(n 2^{-(t-1)/2}\big)^t$'dir. $t - 1 > 2 \log_2 n$ olduğundan taban 1'den küçüktür, dolayısıyla beklenen değer de öyledir. $t$ oyunculu, dolayısıyla daha çok oyunculu hiçbir geçişli alt turnuvası olmayan bir turnuva vardır. Alt sınır için, ötekilerden en az $\lfloor n/2 \rfloor$ tanesini yenen bir oyuncu alın ve bunu onun yendiği kümenin içinde tekrarlayın.
:::

::: solution exr:fmm-tournament-constant
*İpucu.* $c = (1 + \varepsilon) \ln 2$ ile $n = c k^2 2^k$ olsun. İspattaki gibi, sınırın logaritması en çok $k \ln n - \ln k! - (n - k)2^{-k}$'dir. Burada $k \ln n = k^2 \ln 2 + 2k \ln k + O(k)$, $\ln k! = k \ln k - O(k)$ ve $n 2^{-k} = c k^2$'dir. Demek ki logaritma en çok $-\varepsilon (\ln 2) k^2 + k \ln k + O(k)$'dir ve bu, büyük $k$ için negatiftir. Daha büyük $n$ için fonksiyon önceki gibi azalır.
:::

::: solution exr:fmm-local-coloring
*İpucu.* Noktaları hilesiz paralarla boyayın ve $A_e$, $e$ ayrıtının tek renkli olması olayı olsun; $\mathbb{P}(A_e) = 2^{1-k}$'dir. $A_e$ olayı, $e$ ile kesişmeyen ayrıtların olaylarından bağımsızdır. $e \notin S$ olan her $S$ ayrıt kümesi için $\mathbb{P}(A_e \mid \bigcap_{f \in S} \overline{A_f}) \le 1/(d+1)$ olduğunu, $S$'yi $e$ ile kesişen ayrıtlara ve ötekilere ayırarak, $|S|$ üzerinden tümevarımla ispatlayın. O zaman $\mathbb{P}(\bigcap_e \overline{A_e}) \ge (1 - 1/(d+1))^{|E|} > 0$ olur. Bölüm 5 bu yerel lemmayı tam olarak ispatlar.
:::

::: solution exr:fmm-compute-s2
Arama, 6 oyunculu $32\,768$ turnuvadan $S_2$ özelliğine sahip olan 0 tane, 7 oyunculu $2\,097\,152$ turnuvadan ise 240 tane bulur. $Q_7$ testi $k = 2$ için doğru, $k = 3$ için yanlış döndürür; ikincisi @exr:fmm-size-sk alıştırmasından da çıkar, çünkü $S_3$ 15 oyuncu gerektirir. Bir $\{i, j\}$ ikilisinin ortak galipleri, $i - w$ ve $j - w$'nin sıfırdan farklı kareler olduğu $w$'lerdir. 7 oyuncunun her biri 3 oyuncuyu yener, bu da 3 ikili verir; dolayısıyla 21 ikili ile böyle $7 \cdot 3 = 21$ üçlü birebir eşlenir.
:::

::: solution exr:fmm-lean-union
Her terimi $q$ ile sınırlayın, sonra sabiti toplayın.

```lean
open MeasureTheory

example {Ω ι : Type*} [MeasurableSpace Ω] (μ : Measure Ω) (s : Finset ι) (A : ι → Set Ω)
    (q : ENNReal) (h : ∀ i ∈ s, μ (A i) ≤ q) :
    μ (⋃ i ∈ s, A i) ≤ s.card * q := by
  calc μ (⋃ i ∈ s, A i) ≤ ∑ i ∈ s, μ (A i) := measure_biUnion_finset_le s A
    _ ≤ ∑ i ∈ s, q := Finset.sum_le_sum h
    _ = s.card * q := by rw [Finset.sum_const, nsmul_eq_mul]
```
:::

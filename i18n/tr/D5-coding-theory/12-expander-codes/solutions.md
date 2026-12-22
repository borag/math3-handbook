---
title: "Çözümler"
source: content/D5-coding-theory/12-expander-codes/solutions.md
source_hash: "54afb0b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:expc-opening
1. Sütunundaki 1'lerin sayısı tek sayı olan konumları: 1, 2, 4 ve 7.
2. Çift ağırlık kodu için beş konum tek bir denetime bağlıdır. Tekrar kodu için $j$ denetimi, $j = 1, \dots, 4$ olmak üzere, $j$ ve $j + 1$ konumlarına bağlıdır. Bu çizge bir yoldur.
3. Uzaklık 1'dir, çünkü yalnızca bu konumunda 1 harfi bulunan kelime bir kod kelimesidir.
:::

::: answer chk:expc-ldpc
1. $m = 4 \cdot 600/6 = 400$. $c$ çift sayı olduğu için boyut en az $600 - 400 + 1 = 201$'dir.
2. Her satır simpleks kodunun sıfırdan farklı bir kelimesidir, dolayısıyla ağırlığı 4'tür. $H$'nin bir sütununun yedi toplamın hepsindeki elemanları, sıfırdan farklı bir doğrusal formun değerleridir, dolayısıyla bunların dördü 1'dir. Sınır, boyutun en az $7 - 7 + 1 = 1$ olduğunu verir, ama boyut 4'tür.
3. $500 \cdot 1000$ eleman arasında 5000 tane 1 vardır, dolayısıyla yoğunluk $0.01$'dir.
:::

::: answer chk:expc-expanders
1. Sınır $|N(S)| \ge 33 - 3 = 30$ verir, dolayısıyla en az $2 \cdot 30 - 33 = 27$ biricik komşu vardır. $\alpha = 3/4$ ile teorem $16.5$'ten çoğunu verir.
2. İkilinin 3 komşusu vardır, dolayısıyla $3 > 6\alpha$, yani $\alpha < 1/2$'dir.
3. $1/c < 0.1$, dolayısıyla $c \ge 11$.
:::

::: answer chk:expc-distance
1. $\gamma n = 20$'dir, dolayısıyla uzaklık en az 21'dir.
2. @thm:expc-random içinde $\alpha = 3/4 < 1 - 1/c$ gerekir. $c = 4$ için bu geçersizdir, dolayısıyla @thm:expc-random uygulanamaz.
3. $\lceil 7/3 \rceil = 3$ yeni denetim vardır. Bunların hepsi sağlanıyorsa toplamları olan eski denetim de sağlanır.
:::

::: answer chk:expc-flipping
1. $\gamma n/2 = 10$ hatayı.
2. Hayır. Sağlanmayan iki ve sağlanan iki denetimi vardır, algoritma ise sağlanmayanların daha çok olmasını ister.
3. Başlangıçta $\gamma n/2$'den çok hata vardı. İspat gereğince sonda $\gamma n$'den çok harf yanlıştır.
:::

::: answer chk:expc-spectral
1. $|e(S, T) - 14| \le 4$ olduğunu söyler. Gerçek değer 16'dır, çünkü bütün ikililer bağlıdır.
2. Ağırlığı çift sayı olan bütün kelimelerin kodu. O zaman $\delta_0 = 2/10 = 0.2$'dir ve bu $\lambda/d = 0.4$'ten küçüktür, dolayısıyla sınır negatiftir ve hiçbir şey söylemez.
3. Yalnızca oranın en az 0 olduğunu.
:::

::: answer chk:expc-limits
1. Üreteç matrisiyle kodlayan kodlayıcı. @prop:expc-spielman, doğrusal bir kodlayıcısı olan başka kodlar verir.
2. Bu sonuç çıkmaz. Bin örüntüden biri başarısız olabilir ve @pit:expc-single içindeki gibi, böyle örüntüler çok daha küçük bir hata sayısında var olabilir.
3. Alınan bir harfin yanlış olma olasılığı ve silinmiş bir harf.
:::

## Alıştırmalar

::: solution exr:expc-extended-tanner
1, 2 ve 4 konumlarının derecesi 2, 3, 5 ve 6 konumlarının derecesi 3, 7 konumunun derecesi 4 ve 8 konumunun derecesi 1'dir. Üç denetimin derecesi 4, birinin derecesi 8'dir. 8 konumlu $(2, 4)$-düzenli bir çizgenin 4 denetimi vardır. $c = 2$ çift sayı olduğu için kodunun boyutu, @prop:expc-ldpc-rate gereğince, en az $8 - 4 + 1 = 5$'tir, 4 değildir.
:::

::: solution exr:expc-rate-36
$m = 3 \cdot 1200/6 = 600$'dür, dolayısıyla boyut en az 600'dür. $(4, 8)$ için yine $m = 600$'dür. Şimdi $c$ çift sayıdır, dolayısıyla boyut en az 601'dir.
:::

::: solution exr:expc-no-unique
Yalnızca bir konumdan oluşan bir kümenin biricik bir komşusu vardır. Biricik komşusu olmayan bir $\{i, j\}$ ikilisinin sütunları eşit olurdu, oysa sütunlar birbirinden farklıdır. Demek ki büyüklük en az 3'tür. $\{1, 2, 3\}$ kümesinin biricik komşusu yoktur: denetim 1, 1 ve 3 konumlarını, denetim 2 ise 2 ve 3 konumlarını okur. $\{3, 5, 6\}$ gibi başkaları da vardır.

$\{3, 5, 7\}$ kümesinin denetim 1'e üç ayrıtı, 2 ve 3 denetimlerinin her birine iki ayrıtı vardır, dolayısıyla biricik komşusu yoktur. Ama 3 bir tek sayıdır, dolayısıyla kelime bir kod kelimesi değildir. İspat yalnızca bir yönü kullanır: bir kod kelimesi, biricik komşusu olmayan bir küme verir.
:::

::: solution exr:expc-flip-seven
7 konumundaki bir hatayla üç denetimin hiçbiri sağlanmaz, dolayısıyla bütün konumlar hazırdır. Kuyruk önce 1, sonra 2, sonra 4 konumunu çevirir ve her çevirme bir denetimi sağlanır duruma getirir. Algoritma 0'da değil, ağırlığı 4 olan $1101001$ kod kelimesinde biter. 3 konumundaki bir hatayla 1 ve 2 denetimleri sağlanmaz. Algoritma 1 ve 2'yi çevirir ve $1110000$'da biter. 5 ve 6'daki hatalar da aynı biçimde yanlış sonuç verir. Yalnızca 1, 2 ve 4'teki hatalar düzeltilir: o zaman bir denetim sağlanmaz ve onun konumları arasında yalnızca yanlış olanın sağlanan denetimi yoktur. Sendromla çözücü yedisini de düzeltir.
:::

::: solution exr:expc-irregular
Ayrıtların sayısı $\bar{c} n = \bar{d} m$'dir. Demek ki $m/n = \bar{c}/\bar{d}$'dir ve oran en az $1 - m/n$'dir. Örnekte $\bar{c} = 5/2$ ve $\bar{d} = 5$'tir, dolayısıyla sınır $1/2$'dir.
:::

::: solution exr:expc-one-or-two
$b_1$ ve $b_2$, $S$'ye bir ve iki ayrıtı olan denetimlerin sayıları olsun. $N(S)$'nin öteki denetimlerinin en az üç ayrıtı vardır. Demek ki
$$ c|S| \ge b_1 + 2b_2 + 3(|N(S)| - b_1 - b_2) , $$
yani $2b_1 + b_2 \ge 3|N(S)| - c|S| > (3\alpha - 1)c|S|$'dir. Sol taraf en çok $2(b_1 + b_2)$'dir. Bu, $\alpha \ge 1/3$ için bir şey söyler, @thm:expc-unique ise yalnızca $\alpha \ge 1/2$ için.
:::

::: solution exr:expc-inner-checks
$S$, sıfırdan farklı bir kelimenin sıfırdan farklı harflerinin kümesi olsun ve $|S| \le \gamma n$ olduğunu varsayalım. $N(S)$'nin her denetiminde harfler iç kodun sıfırdan farklı bir kelimesini oluşturur, dolayısıyla en az $d_0$ ayrıt $S$'ye gider. O zaman $c|S| \ge d_0|N(S)| > d_0 \alpha c|S| \ge c|S|$ olur ve bu bir çelişkidir. $d_0 = 2$ için, iç kod olarak ağırlığı çift sayı olan bütün kelimelerin kodunu alın. Bu, denetimlerinin derecesi $d$ olan ikili kodlar için @thm:expc-distance teoremidir.
:::

::: solution exr:expc-greedy
En çok $m$ çevirme olabilir ve her arama en çok $n$ adım sürer. Demek ki sınır $O(mn)$'dir ve bu, sabit $c$ için $O(n^2)$'dir.

İkinci program için $c + 1$ liste tutun. $b$ listesi, sağlanmayan $b$ denetimi olan konumları içerir ve her konum kendi listesindeki yerini bilir. Bir çevirme en çok $cd$ sayımı değiştirir ve her değişiklik, bir konumu sabit sayıda adımda başka bir listeye taşır. Sayımı en büyük olan bir konumu bulmak için sırayla $c, c - 1, \dots$ listelerine bakarız ve bu en çok $c + 1$ adım sürer. Demek ki bir çevirme $O(cd)$ işlem gerektirir.
:::

::: solution exr:expc-lean
```lean
import Mathlib.Combinatorics.SimpleGraph.LapMatrix
import Mathlib.Basic.Real.Basic

example {V : Type*} [Fintype V] [DecidableEq V] [Nonempty V]
    (G : SimpleGraph V) [DecidableRel G.Adj] {d : ℕ}
    (h : G.IsRegularOfDegree d) :
    (d : ℝ) ∈ spectrum ℝ (G.adjMatrix ℝ) :=
  h.mem_spectrum_adjMatrix ℝ

example {V : Type*} [Fintype V] (G : SimpleGraph V)
    [DecidableRel G.Adj] {d : ℕ}
    (h : G.IsRegularOfDegree d) :
    (G.adjMatrix ℝ).mulVec (fun _ => 1) = fun _ => (d : ℝ) := by
  funext v
  simp [h v]
```
Matrisin $v$ satırında, $v$'nin her komşusu için bir 1 vardır. Demek ki onun, bütün bileşenleri 1 olan vektörle çarpımı $v$'nin derecesidir. Köşesi olmayan bir çizgenin özvektörü yoktur, dolayısıyla birinci ifadenin `Nonempty V` varsayımına ihtiyacı vardır.
:::

::: solution exr:expc-compute
$c = 5$ için eğri @fig:expc-success ile gösterilir. Çevirmelerin sayısı üzerindeki sınır, @prop:expc-linear-time önermesinin bir parçasıdır, dolayısıyla onun bozulması programın bir hatası olurdu. Tablo, her eleman için bir çalıştırmada, 1000 kelimeden kaçının düzeltildiğini gösterir:

| hatalar | $c = 3$ | $c = 4$ | $c = 5$ | $c = 6$ | $c = 7$ |
| --- | --- | --- | --- | --- | --- |
| 10 | 771 | 900 | 994 | 988 | 999 |
| 20 | 408 | 592 | 965 | 964 | 988 |
| 30 | 78 | 168 | 566 | 602 | 309 |
| 40 | 1 | 9 | 13 | 26 | 0 |

Her $c$ için bir çizge vardır. Üreteç, Go paketi `math/rand/v2` içindeki PCG'dir ve her $c$ için 1 tohumuyla başlar. `examples/D5/expander` içindeki `TestDegrees` testi bu sayıları kontrol eder. $c = 5$ için çizge $G_{1000}$'dir, ama hata örüntüleri @fig:expc-success içindekilerden farklıdır. Başka bir üreteç başka sayılar verir.
:::

::: solution exr:expc-cycles
1. Döngünün $s$ konumu ve $s$ denetimi vardır. Konumlarındaki $cs$ ayrıtın $2s$ tanesini kullanır ve bunlar $s$ denetime gider. Öteki $(c - 2)s$ ayrıt, en çok $(c - 2)s$ denetime daha gider. Toplam $(c - 1)s$'dir.
2. $r = \lfloor \log_b n \rfloor + 1$ olsun ve her döngünün $2r$'den çok konumu olduğunu varsayalım. Bir konumdan başlayın ve hiçbir zaman son ayrıttan geri dönmeden $2r$ ayrıt yürüyün. Böyle $c(d - 1)b^{r-1} > b^r$ yürüyüş vardır ve her biri bir konumda biter. Aynı yerde biten iki yürüyüş ya da kendisiyle buluşan bir yürüyüş, en çok $4r$ ayrıtlı, dolayısıyla en çok $2r$ konumlu bir döngü verirdi. Demek ki bütün bitiş konumları birbirinden farklıdır ve $n > b^r > n$'dir. Bu bir çelişkidir.
3. Büyük $n$ için 2\. maddedeki sayı en çok $\gamma n$'dir. Döngünün konumları, $|N(S)| \le (c - 1)s = (1 - 1/c)cs \le \alpha cs$ olan, $s \le \gamma n$ büyüklüğünde bir $S$ kümesi oluşturur.
:::

::: solution exr:expc-larger-radius
@thm:expc-flipping teoreminin ispatını yineleyin. $0 < v \le k$ ise $u > (2\alpha - 1)cv \ge cv/2$'dir, dolayısıyla en az bir konum hazırdır. Başlangıçta $1 \le v_0 \le (2\alpha - 1)k \le k$ ve $u_0 \le cv_0 \le (2\alpha - 1)ck$'dir. Bir anda $v > k$ ise, daha önce, $u > (2\alpha - 1)ck \ge u_0$ ile, $v = k$ olmuştur. Bu bir çelişkidir.

1'e yakın $\alpha$ için yarıçap $\gamma n$'ye yakındır, oysa uzaklık için $\gamma n$ sınırının yarısı $\gamma n/2$'dir. Demek ki böyle $\alpha$ için uzaklık gerçekte yaklaşık $2\gamma n$ ya da daha büyüktür.
:::

::: solution exr:expc-independent
1. Bağımsız bir $S \ne \varnothing$ kümesi için $e(S, S) = 0$'dır. Demek ki $d|S|^2/N \le \lambda|S|$ ve $|S| \le \lambda N/d$'dir.
2. $a_1^2 = |S|^2/N$ ile $\sum_{k \ge 2} a_k^2 = |S| - |S|^2/N$'dir. Demek ki $0 = e(S, S) \ge d|S|^2/N - \lambda(|S| - |S|^2/N)$'dir. $|S|$ ile bölün: $(d + \lambda)|S|/N \le \lambda$.
3. $K_N$ için $d = N - 1$ ve $\lambda = 1$'dir, dolayısıyla sınır 1'dir. $C_4$ için özdeğerler $2, 0, 0, -2$'dir. Demek ki $\lambda = 2$'dir ve sınır $4 \cdot 2/4 = 2$, yani bir tarafın büyüklüğüdür.
:::

::: solution exr:expc-bipartite-edges
1. $x$ solda, $y$ sağda olmak üzere $(x, y)$, $\mu$ için bir özvektörse $(x, -y)$, $-\mu$ için bir özvektördür. Demek ki özdeğerler ikililer halinde gelir. $d$ için $\mathbf{q}_1 = (\mathbf{1}, \mathbf{1})/\sqrt{2N}$ ve $-d$ için $\mathbf{q}_{2N} = (\mathbf{1}, -\mathbf{1})/\sqrt{2N}$ alın. Öteki bütün özdeğerlerin mutlak değeri en çok $\lambda$'dır. @lem:expc-mixing lemmasının toplamında bu iki terimin her biri $\frac{d|S||T|}{2N}$'dir ve toplamları $d|S||T|/N$'dir. Öteki terimlerin toplamı, Cauchy-Schwarz eşitsizliği gereğince en çok $\lambda\sqrt{|S||T|}$'dir.
2. $F$, harfleri sıfırdan farklı olan ayrıtların kümesi, $S$ ve $T$ de onların sol ve sağ uçlarının kümeleri olsun. O zaman $|F| \ge \delta_0 d|S|$ ve $|F| \ge \delta_0 d|T|$'dir, dolayısıyla $|F| \ge \delta_0 d\sqrt{|S||T|}$'dir. Ayrıca $|F| \le e(S, T)$'dir. $z = \sqrt{|S||T|}$ ile 1\. madde $\delta_0 dz \le dz^2/N + \lambda z$ verir. Demek ki $z \ge N(\delta_0 - \lambda/d)$ ve $|F| \ge \delta_0 dz \ge n\delta_0(\delta_0 - \lambda/d)$'dir.
:::

::: solution exr:expc-peel
1. $t_j$, $j$ denetiminden $S$'ye giden ayrıtların sayısı olsun. O zaman $\ell = \sum_{j \in N(S)} (t_j - 1)$'dir. $i$'yi çıkarırsak kayıp, $i$'nin $t_j \ge 2$ olan denetimlerinin $f_i$ sayısı kadar azalır. Bütün $f_i$'lerin toplamı, $t_j \ge 2$ olan denetimler üzerinden $t_j$'lerin toplamıdır. Orada $t_j \le 2(t_j - 1)$ olduğu için bu toplam en çok $2\ell$'dir. Demek ki en az bir $i$ için $f_i \le 2\ell/r$'dir ve $f_i$ bir tam sayıdır.
2. $2/r \le 1$ olduğu için, $\ell$ sayısı 1 büyüdüğünde $\ell - \lfloor 2\ell/r \rfloor$ azalmaz. Demek ki büyüklüğü $r$ ve kaybı en az $\ell_r$ olan bir küme, büyüklüğü $r - 1$ ve kaybı en az $\ell_{r-1}$ olan bir küme içerir. Kaybı 0 olan bir konuma kadar inin. Algoritma aynı zinciri yukarı doğru kurar.
3. Kayıp en az $\ell_4 = 20 - 13 = 7$'dir. O zaman $\ell_3 = 7 - 3 = 4$, $\ell_2 = 4 - 2 = 2$ ve $\ell_1 = 2 - 2 = 0$'dır.
:::

::: hint exr:expc-paper
1. $A$'nın bir konumunun sağlanan en az $c/2$ denetimi vardır ve $N(V)$'de sağlanan bir denetimin $V$'ye en az iki ayrıtı vardır.
2. $B$'nin bir konumunun sağlanmayan $c/2$'den çok denetimi vardır ve bunların hepsi $N(V)$'dedir.
3. $v + b > k$ ise $B$'nin, $v + |B'| = k$ olan bir $B'$ parçasını alın ve $V \cup B'$'nün genişlemesini kullanın. Bu $v > (1/2 + 2\varepsilon)k$ verir. Sonra $V \cup B$'nin genişlemesini kullanın. Turdan sonra yanlış olan konumlar $A \cup B$'dir.
4. $t$ turdan sonra $(1 - 4\varepsilon)^t k$'den az konum yanlıştır ya da hiçbiri yanlış değildir. Demek ki $O(\log n)$ tur yeter.
:::

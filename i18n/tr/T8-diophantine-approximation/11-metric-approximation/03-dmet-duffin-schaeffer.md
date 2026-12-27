---
title: Ortalama örtüşmeler
source: content/T8-diophantine-approximation/11-metric-approximation/03-dmet-duffin-schaeffer.md
source_hash: "da413a0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ölçülerin toplamı ıraksıyorsa ve kümeler bağımsız olsaydı, hemen hemen her sayı bu kümelerin sonsuz çoklukta olanında bulunurdu. $A_q$ kümeleri bağımsız değildir. Ama ortalama olarak, bağımsız kümelerden çok daha fazla örtüşmemeleri yeterlidir.

::: lemma lem:dmet-quasi-independence (Ortalama olarak bağımsız kümeler) {lean="none: Mathlib has the second Borel-Cantelli lemma only for independent sets"}
$A_1, A_2, \dots$, $[0, 1)^N$ kümesinin $\sum_q\operatorname{leb}(A_q) = \infty$ koşulunu sağlayan ölçülebilir alt kümeleri olsun ve $E$, sonsuz çoklukta $A_q$ içinde bulunan noktaların kümesi olsun. Şunları tanımlayalım:
$$ S_Q = \sum_{q\leq Q}\operatorname{leb}(A_q), \qquad D_Q = \sum_{q\leq Q}\sum_{r\leq Q}\operatorname{leb}(A_q \cap A_r) . $$ {#eq:dmet-sums}
O zaman $\operatorname{leb}(E) \geq \limsup_{Q\to\infty}S_Q^2/D_Q$ olur.
:::

::: proof
$M < Q$ olsun ve $f(x)$, $M < q \leq Q$ ve $x \in A_q$ koşullarını sağlayan $q$'ların sayısı olsun. $U$, $f > 0$ olan küme olsun. $f = f \cdot 1_U$ için Cauchy ve Schwarz eşitsizliği $(\int f)^2 \leq \operatorname{leb}(U)\int f^2$ verir. Burada $\int f = S_Q - S_M$ ve $\int f^2 \leq D_Q$ olur. Demek ki $q > M$ olan $A_q$ kümelerinin birleşiminin ölçüsü, her $Q > M$ için en az $(S_Q - S_M)^2/D_Q$ olur. $Q \to \infty$ iken $S_Q - S_M$ ile $S_Q$ sayılarının oranı $1$'e yakınsar. Demek ki birleşimin ölçüsü, her $M$ için en az $\limsup S_Q^2/D_Q$ olur. $E$ kümesi, $M$ ile azalan bu birleşimlerin kesişimidir. Şimdi ölçünün sürekliliğini kullanın (N6, @thm:salg-continuity).
:::

Bütün $q \neq r$ için $\operatorname{leb}(A_q \cap A_r) = \operatorname{leb}(A_q)\operatorname{leb}(A_r)$ ise $D_Q \leq S_Q^2 + S_Q$ olur ve lemma $\operatorname{leb}(E) = 1$ verir. Bu, ikişerli bağımsız kümeler için Borel ve Cantelli'nin ikinci lemmasıdır.

## İki kümenin örtüşmesi

::: lemma lem:dmet-overlap ($q$ ve $r$ için örtüşme) {lean="none: Mathlib has no estimate of these overlaps"}
Bütün $\psi \geq 0$ ve bütün $q \neq r$ için $\operatorname{leb}(A_q \cap A_r) \leq 8\psi(q)\psi(r)$ olur.
:::

::: proof
$\delta$ ve $\Delta$, $\psi(q)/q$ ile $\psi(r)/r$ sayılarının sırasıyla küçüğü ve büyüğü olsun. $\Delta = 0$ ise gösterilecek bir şey yoktur. $A_q \cap A_r$ kümesi, $\frac aq$ çevresindeki bir aralık ile $\frac br$ çevresindeki bir aralığın kesişimleriyle örtülür. Her birinin uzunluğu en çok $2\delta$ olur ve $\frac aq$ ile $\frac br$ sayılarının çember üzerindeki uzaklığı $\delta + \Delta \leq 2\Delta$ sayısından küçük değilse kesişim boştur. Böyle ikilileri sayalım.

$qr$ modülüne göre $k = ar - bq$ sayısı, çember üzerindeki $\frac aq - \frac br = \frac k{qr}$ farkını betimler. Bu sayı $0$ değildir, çünkü eşit iki indirgenmiş kesrin paydaları aynıdır. Bu sayı $d = \gcd(q, r)$ sayısının bir katıdır. $\mathbb{Z}/q \times \mathbb{Z}/r$ grubundan $\mathbb{Z}/qr$ grubuna giden $(a, b) \mapsto ar - bq$ dönüşümü bir grup homomorfizmasıdır ve görüntüsü $d$'nin $qr/d$ tane katından oluşur. Demek ki her değer tam $d$ tane ikiliden gelir. $d$'nin $\lvert k\rvert < 2\Delta qr$ koşulunu sağlayan $k \neq 0$ katlarının sayısı en çok $2 \cdot 2\Delta qr/d$ olur. Demek ki en çok $4\Delta qr$ ikili vardır ve ölçü en çok $2\delta \cdot 4\Delta qr = 8\psi(q)\psi(r)$ olur.
:::

Bu sınırda, $\operatorname{leb}(A_q)\operatorname{leb}(A_r)$ çarpımındaki $\varphi(q)/q$ ve $\varphi(r)/r$ çarpanları yoktur. Lemmanın zayıf noktası budur ve Duffin ile Schaeffer'in teoremindeki varsayımın nedeni de budur.

::: example ex:dmet-overlap (12 ve 18 için örtüşme)
İndirgenmiş kesirlerin $\varphi(12)\varphi(18) = 4 \cdot 6 = 24$ ikilisi vardır ve $\frac a{12} - \frac b{18} = \frac{3a - 2b}{36}$ olur. $a$ ve $b$, $6$ ile aralarında asal olduğundan $3a - 2b$ de öyledir. $\frac1{36}, \frac5{36}, \frac7{36}, \frac{11}{36}, \frac{13}{36}, \frac{17}{36}$ uzaklıkları, her biri dört ikili için olmak üzere ortaya çıkar. $\psi(12) = \psi(18) = \frac12$ alalım. Yarıçaplar $\frac1{24}$ ve $\frac1{36}$, toplamları $\frac5{72}$ olur. Demek ki yalnızca $\frac1{36}$ uzaklığı hesaba katılır ve bu uzaklıktaki dört ikilinin her birinin kesişiminin uzunluğu $\frac5{72} - \frac2{72} = \frac1{24}$ olur. Bunların toplamı $\frac16$ eder (@fig:dmet-overlap). Bağımsız kümeler için bu $\frac13 \cdot \frac13 = \frac19$ olurdu. Aralıklardan yapılan bir hesap da $\frac16$ verir.

Her iki yerde $\psi = \frac14$ alınırsa örtüşme $4 \cdot \frac1{144} = \frac1{36}$ olur, bu da ölçülerin çarpımına tam olarak eşittir. $\psi = \frac18$ alınırsa örtüşme $0$ olur.
:::

::: figure fig:dmet-overlap {fig=t8-dmet-overlap width=0.95}
$\psi(12) = \psi(18) = \frac12$ için $A_{12}$ ve $A_{18}$ kümeleri ile kesişimleri. Kesişim, uzunluğu $\frac1{24}$ olan dört aralıktan oluşur.
:::

## Teorem

::: theorem thm:dmet-duffin-schaeffer (Duffin ve Schaeffer) {lean="none: Mathlib has no divergent half for reduced fractions"}
$\psi \geq 0$ ve $\sum_q\psi(q) = \infty$ olsun. Öyle bir $c > 0$ bulunduğunu varsayalım ki
$$ \sum_{q\leq Q}\psi(q)\frac{\varphi(q)}q \geq c\sum_{q\leq Q}\psi(q) $$ {#eq:dmet-average}
eşitsizliği sonsuz çoklukta $Q$ için sağlansın. O zaman $\operatorname{leb}(W(\psi)) = 1$ olur.
:::

Plan şudur: $\varphi(q)/q$ oranının küçük olduğu $q$'ları atarız ve $\psi$'yi $\frac12$'de keseriz. O zaman ölçüler kesin olarak bilinir. $D_Q$'yu $S_Q^2$ ile sınırlar ve pozitif ölçülü bir küme elde ederiz. Gerisini sıfır-bir yasası yapar.

::: proof
*$\psi \leq \frac12$ durumuna geçiş.* $G$, $\varphi(q)/q \geq \frac c2$ koşulunu sağlayan bütün $q$'ların kümesi olsun. @eq:dmet-average eşitsizliğini sağlayan her $Q$ için, $G$ dışındaki $q \leq Q$ sayıları sol tarafa en çok $\frac c2\sum_{q\leq Q}\psi(q)$ ekler. Demek ki $q \in G$ sayıları en az $\frac c2\sum_{q\leq Q}\psi(q)$ ekler. Bu sınırsızdır, dolayısıyla $\sum_{q\in G}\psi(q) = \infty$ olur. $q \in G$ için $\psi_1(q) = \min(\psi(q), \frac12)$ ve $q \notin G$ için $\psi_1(q) = 0$ olsun. O zaman $\sum_q\psi_1(q) = \infty$ olur: ya sonsuz kez $\psi_1(q) = \frac12$ olur ya da bir yerden sonra $G$ üzerinde $\psi_1 = \psi$ olur. $\psi_1 \leq \psi$ olduğundan $W(\psi_1) \subseteq W(\psi)$ olur. Bundan sonra $A_q$, $\psi_1$ için tanımlanan kümeler olsun.

*Toplamlar.* $T_Q = \sum_{q\leq Q}\psi_1(q)$ olsun. @eq:dmet-measure ve $G$'nin seçimi gereğince bütün $Q$ için $S_Q \geq cT_Q$ olur. $D_Q$ içinde $q = r$ olan terimlerin toplamı $S_Q \leq 2T_Q$ olur. @lem:dmet-overlap gereğince öbür terimlerin toplamı en çok $8T_Q^2$ olur. Demek ki şu geçerlidir:
$$ \frac{S_Q^2}{D_Q} \geq \frac{c^2T_Q^2}{8T_Q^2 + 2T_Q} \to \frac{c^2}8 > 0 . $$ {#eq:dmet-ds-quotient}
@lem:dmet-quasi-independence gereğince $\operatorname{leb}(W(\psi_1)) \geq c^2/8$ olur. Demek ki $\operatorname{leb}(W(\psi)) > 0$ olur ve @thm:dmet-gallagher gereğince bu ölçü $1$'dir.
:::

Bu, 1941 tarihli **Duffin-Schaeffer teoremi**dir (Duffin-Schaeffer theorem) [@duffinschaeffer1941]. İspat, @eq:dmet-average eşitsizliğinden daha azına gerek duyar: en az bir $c > 0$ için, $\psi(q)$'nun $\varphi(q)/q \geq c$ koşulunu sağlayan $q$'lar üzerindeki toplamının ıraksaması yeterlidir. Demek ki teorem, toplam ıraksıyorsa, asal sayılar dışında $0$ olan her $\psi$ için geçerlidir.

::: corollary cor:dmet-khinchin (Khinchin) {lean="none: Mathlib has only the convergent half"}
$\psi \geq 0$ artmayan olsun. O zaman $\sum_q\psi(q) = \infty$ ise $\operatorname{leb}(W(\psi)) = 1$ olur, $\sum_q\psi(q) < \infty$ ise $\operatorname{leb}(W(\psi)) = 0$ olur.
:::

::: proof
İkinci iddia @prop:dmet-convergence önermesinin bir parçasıdır. Toplam ıraksasın ve $B_k$, $2^k < q \leq 2^{k+1}$ koşulunu sağlayan $q$'ların bloku olsun. @eq:dmet-phi-block gereğince öyle bir $k_0$ vardır ki $k \geq k_0$ için şu geçerlidir:
$$ \sum_{q\in B_k}\psi(q)\frac{\varphi(q)}q \geq \psi(2^{k+1})\frac{4^k/2}{2^{k+1}} = \frac{2^{k+1}\psi(2^{k+1})}8 \geq \frac18\sum_{q\in B_{k+1}}\psi(q) . $$ {#eq:dmet-khinchin-blocks}
Bunu $k_0 \leq k < K$ için toplayalım. $\psi(q)\varphi(q)/q$ ifadesinin $q \leq 2^K$ üzerindeki toplamı, $\psi(q)$'nun $2^{k_0+1} < q \leq 2^{K+1}$ üzerindeki toplamının en az $\frac18$'i olur. Bu da büyük $K$ için en az $\frac1{16}\sum_{q\leq2^K}\psi(q)$ olur. Demek ki @eq:dmet-average, $c = \frac1{16}$ ve $Q = 2^K$ ile sağlanır.
:::

@sec:dmet-opening kısmındaki ilk bahsi $1$ olasılıkla kazanırsınız. Artmayan $q\psi(q)$ için N16 bunu sürekli kesirlerle ispatlar (@thm:gkm-khinchin-approx).

## Ortalama koşulu olmadan

Khinchin teoremi, $\psi$'nin artmamasını gerektirir. Duffin ve Schaeffer bunun nedenini indirgenmiş olmayan kesirlerde buldu.

::: example ex:dmet-counterexample (Hemen hemen hiç çözümü olmayan ıraksak bir toplam)
$N$ farklı asal sayıların bir çarpımı ve $\varepsilon > 0$ olsun. $N$'nin $q > 1$ bölenleri için $\psi(q) = \frac{\varepsilon q}N$ olsun. Herhangi bir $a$ tam sayısı için $\lvert\xi - \frac aq\rvert < \frac{\psi(q)}q = \frac\varepsilon N$ ise $\xi$'nin, paydası $N$ olan bir kesre uzaklığı $\frac\varepsilon N$ sayısından küçüktür. Demek ki bütün bu $\xi$'ler, ölçüsü en çok $2\varepsilon$ olan ortak bir kümede bulunur, ama şunlar geçerlidir:
$$ \sum_{q\mid N,\,q>1}\psi(q) = \varepsilon\Bigl(\prod_{p\mid N}\bigl(1 + \tfrac1p\bigr) - \frac1N\Bigr), \qquad \sum_{q\mid N,\,q>1}\psi(q)\frac{\varphi(q)}q = \varepsilon\Bigl(1 - \frac1N\Bigr) . $$ {#eq:dmet-block-sums}
$N = 2 \cdot 3 \cdot 5 \cdot 7 \cdot 11 \cdot 13 = 30\,030$ ve $\varepsilon = \frac14$ için birinci toplam $0.8055\ldots$, ikincisi $0.2499\ldots$ olur.

@eq:dmet-block-sums içindeki çarpım istediğimiz kadar büyük yapılabilir, çünkü $\sum\frac1p$ ıraksar (T1, @prop:cheb-reciprocals). Öyleyse ortak asal çarpanı olmayan $N_1, N_2, \dots$ sayılarını, $N_j$ için çarpım en az $2^j + 1$ olacak şekilde seçelim ve $\varepsilon_j = 2^{-j}$ alalım. $\psi$, bütün öbür $q$'larda $0$ olsun. Her blok $\sum\psi(q)$ toplamına en az $1$ ekler, bu yüzden toplam ıraksar. Blokların kümelerinin ölçüleri en çok $2 \cdot 2^{-j}$ olur. Borel ve Cantelli lemması gereğince, hemen hemen her $\xi$ için $\lVert q\xi\rVert < \psi(q)$ eşitsizliğinin, indirgenmiş kesirlerle de onlarsız da, yalnızca sonlu sayıda çözümü vardır. Ayrıca, olması gerektiği gibi, $\sum\psi(q)\varphi(q)/q \leq \sum2^{-j} < \infty$ olur.
:::

::: check chk:dmet-duffin-schaeffer
1. @lem:dmet-overlap içindeki sayma $q = r$ için neden geçerli olmaz?
2. Bütün $A_q$'lar ölçüsü $\frac12$ olan aynı küme ise @lem:dmet-quasi-independence ne verir?
3. $\psi$, $2$'nin kuvvetleri dışında $0$ ise @eq:dmet-average hangi $c$ için sağlanır?
:::

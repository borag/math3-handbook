---
title: Ortalamalar ve kareler
source: content/D7-extremal-combinatorics/10-flag-algebras/04-flga-averaging.md
source_hash: "378af959"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kökleri unutmak

@sec:flga-opening kısmında bir $x_v$ sayısının bütün $v$ köşeleri üzerinden ortalamasını aldık. Şimdi ortalamayı $k$ kökün bütün seçimleri üzerinden alıyoruz. Kökleri unutulmuş bir bayrak bir çizgedir, ama kökleri doğru yerlerde bulma olasılığını saklamalıyız.

::: definition def:flga-average (Bir bayrağın ortalaması)
$\sigma$, büyüklüğü $k$ olan bir tip ve $F = (M, \theta)$ bir $\sigma$-bayrağı olsun. $q_\sigma(F)$, rastgele bir birebir $\eta \colon [k] \to V(M)$ dönüşümünün $F$'ye izomorf bir $(M, \eta)$ $\sigma$-bayrağı vermesi olasılığı olsun. $F$'nin *ortalaması*, $\mathcal{A}^\emptyset$ cebirinin $[\![ F ]\!]_\sigma = q_\sigma(F) \, M$ elemanıdır. $f = \sum_F a_F F$ bileşimleri için $[\![ f ]\!]_\sigma = \sum_F a_F [\![ F ]\!]_\sigma$ yazarız.
:::

Tip açıksa $[\![ f ]\!]$ yazarız. @fig:flga-averaging bir örnek gösteriyor.

::: figure fig:flga-averaging {fig=d7-flga-averaging width=0.95}
$\alpha_4$ bayrağının ortalaması. Çizgesi iki ayrıtlı yoldur. Rastgele bir kök, bu yolun üç köşesinden biridir. Üç seçimden ikisi, yani yolun uçları, $\alpha_4$'e izomorf bir bayrak verir. Ortadaki köşe $\alpha_3$'ü verir. Bu yüzden çarpan $\frac23$'tür ve $[\![ \alpha_4 ]\!]$, yolun $\frac23$ katıdır.
:::

::: example ex:flga-average-table (Bir köklü altı bayrak)
$D_i$, üç köşeli ve $i$ ayrıtlı çizge olsun. Aynı sayım, @ex:flga-one-root içindeki altı bayrağın hepsi için şunu verir:

| $F$ | $\alpha_0$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | $\alpha_5$ |
|---|---|---|---|---|---|---|
| $[\![ F ]\!]$ | $D_0$ | $\frac23 D_1$ | $\frac13 D_1$ | $\frac13 D_2$ | $\frac23 D_2$ | $D_3$ |

Ayrıca $[\![ e ]\!]$, 1 çarpanıyla $K_2$ çizgesidir. $\mathcal{A}^\emptyset$ cebirinin bir elemanı olarak $K_2$ için $\rho$ yazarız, çünkü $\varphi(K_2)$ ayrıt yoğunluğudur.
:::

Bir $G$ çizgesi ve bütün dönüşümler eşit olasılıklı olmak üzere rastgele bir birebir $\Theta \colon [k] \to V(G)$ dönüşümü için $X_F$ şu rastgele sayı olsun:
$$ X_F = p(F; (G, \Theta)) \text{, eğer } (G, \Theta) \text{ bir } \sigma\text{-bayrağı ise, ve } X_F = 0 \text{ değilse} . $$ {#eq:flga-random-roots}

::: lemma lem:flga-average (Ortalama bir beklenen değerdir)
$F = (M, \theta)$, büyüklüğü $\ell$ olan bir $\sigma$-bayrağı olsun ve $G \in \mathcal{G}$ çizgesinin $n \ge \ell$ köşesi olsun. O zaman $\mathbb{E}\, X_F = q_\sigma(F)\, p(M; G)$ olur.
:::

::: proof
$\Theta$'dan sonra, diğer köşelerden $\ell - k$ elemanlı rastgele bir $S$ kümesi seçin ve $U = S \cup \Theta([k])$ olsun. Kökler $\sigma$'yı germiyorsa $(G[U], \Theta)$ bir $\sigma$-bayrağı değildir. Bu yüzden $\mathbb{E}\, X_F$, $(G[U], \Theta)$'nın $F$'ye izomorf bir bayrak olması olasılığıdır. Şimdi aynı seçime öbür sırayla bakın. $\ell$ köşeli bütün $U$ kümeleri eşit olasılıklıdır ve verilen bir $U$ için $[k]$'den $U$'ya bütün birebir dönüşümler eşit olasılıklıdır. $F$ bayrağı için $G[U] \cong M$ gerekir ve bunun olasılığı $p(M; G)$'dir. O zaman $\Theta$, $q_\sigma(F)$ olasılıkla iyi bir dönüşümdür.
:::

::: corollary cor:flga-average-defined (Ortalamalar bağıntılara uyar)
$f \mapsto [\![ f ]\!]_\sigma$ dönüşümü, $\mathcal{A}^\sigma$'dan $\mathcal{A}^\emptyset$'ye iyi tanımlı bir doğrusal dönüşümdür.
:::

::: proof
@eq:flga-relations ile verilen elemanın ortalamasının 0 olduğunu göstermeliyiz. $F = (M_0, \theta_0)$ olsun ve $G \in \mathcal{G}$ çizgesinin $m$ köşesi olsun. @lem:flga-chain gereğince köklerin her seçimi için $X_F = \sum_N p(F; N)\, X_N$ olur; burada $N \in \mathcal{F}^\sigma_m$'dir. (Kökler $\sigma$'yı germiyorsa her iki taraf 0'dır.) Beklenen değeri alırız ve @lem:flga-average sonucunu kullanırız. Çizgesi $M_N$ olan $m$ büyüklüğünde bir $N$ bayrağı için $p(M_N; G)$ yoğunluğu, $G \cong M_N$ ise 1, değilse 0'dır. Buna göre
$$ q_\sigma(F)\, p(M_0; G) = \sum_{N :\, M_N \cong G} p(F; N)\, q_\sigma(N) . $$
$G$ ile çarpın ve bütün $G \in \mathcal{F}^\emptyset_m$ üzerinden toplayın. Sol taraf $\mathcal{A}^\emptyset$ içinde $q_\sigma(F) M_0$ olur. Sağ taraf $\sum_N p(F; N) [\![ N ]\!]_\sigma$ olur.
:::

::: pitfall pit:flga-average-product (Ortalama çarpımsal değildir)
Genel olarak $[\![ fg ]\!] \ne [\![ f ]\!] \cdot [\![ g ]\!]$ olur: bir çarpımın ortalaması, ortalamaların çarpımı değildir. Ayrıca birim elemanın ortalaması her zaman 1 değildir. Bu ortalama, rastgele köklerin $\sigma$'yı doğru sırayla germesi olasılığıdır. Bir ayrıtlı tip için $\rho$'dur. Köşeleri $1, 2, 3$ ve ayrıtı $12$ olan tip için $\frac13 D_1$'dir, çünkü altı birebir dönüşümden ikisi iyidir.
:::

## Bir karenin ortalaması

$\mathbb{R}\mathcal{F}^\emptyset$ içindeki $h = \sum_M c_M M$ ve yeterince köşesi olan bir $G$ çizgesi için $p(h; G) = \sum_M c_M\, p(M; G)$ yazarız.

::: theorem thm:flga-cauchy-schwarz (Ortalamalar için Cauchy-Schwarz eşitsizliği)
$\sigma$, büyüklüğü $k$ olan bir tip olsun.

1. $f = \sum_F a_F F$, hepsi aynı $\ell$ büyüklüğünde olan $\sigma$-bayraklarının bir bileşimi olsun. $m \ge 2\ell - k$ olsun ve $G \in \mathcal{G}$ çizgesinin $n \ge m$ köşesi olsun; ayrıca $n > k$ olsun. $f^2$, @eq:flga-product içindeki gibi $m$ büyüklüğündeki bayraklarla yazılırsa şu geçerlidir:
$$ p([\![ f^2 ]\!]_\sigma; G) \ge - \frac{(\ell - k)^2}{n - k} \Bigl( \sum_F \lvert a_F \rvert \Bigr)^2 . $$ {#eq:flga-square-error}
2. $\varphi \colon \mathcal{A}^\emptyset \to \mathbb{R}$, $\mathcal{G}$ içindeki bir çizge dizisinin limiti olsun. O zaman bütün $f, g \in \mathcal{A}^\sigma$ için şunlar geçerlidir:
$$ \varphi([\![ f^2 ]\!]_\sigma) \ge 0 \qquad \text{ve} \qquad \varphi([\![ fg ]\!]_\sigma)^2 \le \varphi([\![ f^2 ]\!]_\sigma)\, \varphi([\![ g^2 ]\!]_\sigma) . $$ {#eq:flga-cauchy-schwarz}
:::

::: proof
Plan: $G$ içinde köklerin her seçimi için $X = \sum_F a_F X_F$ sayısının karesi en az 0'dır. Çarpım lemmasıyla $X^2$'yi $f^2$'nin yoğunluğuyla karşılaştırırız, sonra beklenen değeri alırız.

*Madde 1.* $\Theta$, $[k]$'den $V(G)$'ye rastgele bir birebir dönüşüm olsun. $(G, \Theta)$ bir $\sigma$-bayrağı ise şöyle tanımlayın:
$$ X = \sum_F a_F\, p(F; (G, \Theta)) , \qquad Y = \sum_{F, F'} a_F a_{F'}\, p(F, F'; (G, \Theta)) . $$
Değilse $X = Y = 0$ alın. @lem:flga-product gereğince $X^2$'nin her terimi, $Y$'nin karşılık gelen teriminden en çok $\lvert a_F a_{F'} \rvert \frac{(\ell - k)^2}{n - k}$ kadar farklıdır. Buna göre
$$ Y \ge X^2 - \frac{(\ell - k)^2}{n - k} \sum_{F, F'} \lvert a_F a_{F'} \rvert \ge - \frac{(\ell - k)^2}{n - k} \Bigl( \sum_F \lvert a_F \rvert \Bigr)^2 . $$

Geriye $\mathbb{E}\, Y = p([\![ f^2 ]\!]; G)$ olduğunu göstermek kalır. @eq:flga-chain-pairs gereğince $Y = \sum_{F, F'} a_F a_{F'} \sum_N p(F, F'; N) X_N$ olur; burada $N$, $\mathcal{F}^\sigma_m$ üzerinde değişir ve $X_N$, @eq:flga-random-roots içindeki sayıdır. Katsayılar, $f^2$'nin @eq:flga-product içindeki katsayılarıdır. @lem:flga-average gereğince $X_N$'nin beklenen değeri $p([\![ N ]\!]; G)$'dir ve iddia doğrusallıktan çıkar.

*Madde 2.* Zincir kuralı gereğince $f$ ve $g$'yi ortak bir $\ell$ büyüklüğündeki bayraklarla yazabiliriz. $G_1, G_2, \dots$, limiti $\varphi$ olan bir çizge dizisi olsun. Madde 1'i $G = G_i$ ve $i \to \infty$ ile uygulayınca birinci eşitsizlik çıkar, çünkü @eq:flga-square-error eşitsizliğinin sağ tarafı 0'a yakınsar.

Şimdi bunu bir $t$ gerçek sayısı için $f + tg$'ye uygulayın. Çarpım ve ortalama doğrusaldır, bu yüzden
$$ \varphi([\![ f^2 ]\!]) + 2t\, \varphi([\![ fg ]\!]) + t^2 \varphi([\![ g^2 ]\!]) \ge 0 \qquad \text{her sayı için: } t \in \mathbb{R} . $$
$\varphi([\![ g^2 ]\!]) > 0$ ise $t = -\varphi([\![ fg ]\!]) / \varphi([\![ g^2 ]\!])$ alın ve $\varphi([\![ g^2 ]\!])$ ile çarpın. $\varphi([\![ g^2 ]\!]) = 0$ ise sol taraf, $t$'nin hiçbir zaman negatif olmayan bir doğrusal fonksiyonudur, bu yüzden $\varphi([\![ fg ]\!]) = 0$ olur.
:::

$g = 1_\sigma$ ve $\sigma = 1$ ile $[\![ 1_\sigma ]\!] = 1$ olur. Böylece @eq:flga-cauchy-schwarz şu hâle gelir: $\varphi([\![ f ]\!])^2 \le \varphi([\![ f^2 ]\!])$. @sec:flga-opening kısmındaki gibi, ortalamanın karesi en çok karenin ortalaması kadardır.

## Mantel ve Goodman, her biri bir satırda

Bundan sonra $\mathcal{A}^\emptyset$'nin elemanları arasında $f \ge 0$ gibi bir eşitsizliği, sınıftaki bir çizge dizisinin limiti olan her $\varphi$ için $\varphi(f) \ge 0$ ise yazarız. $\sigma = 1$ alın ve $\bar e - e = 1_\sigma - 2e$ elemanının karesini alın. @eq:flga-edge-products ve @ex:flga-average-table gereğince

$$ [\![ (1_\sigma - 2e)^2 ]\!] = [\![ \alpha_0 + \alpha_2 - \alpha_1 - \alpha_4 + \alpha_3 + \alpha_5 ]\!] = D_0 - \tfrac13 D_1 - \tfrac13 D_2 + D_3 . $$ {#eq:flga-one-square}

::: example ex:flga-mantel (Mantel teoremi)
$\mathcal{G}$, üçgen içermeyen çizgelerin sınıfı olsun; yani $D_3$ yoktur. $1 = D_0 + D_1 + D_2$ ve $\rho = \frac13 D_1 + \frac23 D_2$ olur. $D_0$, $D_1$ ve $D_2$'nin katsayılarını şu eşitliğin iki tarafında karşılaştırın:
$$ \tfrac12 = \rho + \tfrac12 [\![ (1_\sigma - 2e)^2 ]\!] + \tfrac13 D_1 . $$ {#eq:flga-mantel}
Sağ tarafta bunlar $\frac12$, sonra $\frac13 - \frac16 + \frac13 = \frac12$ ve $\frac23 - \frac16 = \frac12$'dir. Demek ki özdeşlik doğrudur. Karenin ortalaması @thm:flga-cauchy-schwarz gereğince en az 0'dır ve $D_1 \ge 0$'dır. Bu yüzden $\rho \le \frac12$ olur. Bu, $n$ köşeli ve üçgen içermeyen bir çizgenin en çok $(\frac12 + o(1)) \binom n2$ ayrıtı olduğunu söyler.

Özdeşlik daha fazlasını söyler. Bir limitte $\rho = \frac12$ ise $D_1$ ve karenin ortalaması 0'dır. Bu yüzden $K_{n/2, n/2}$ içindeki gibi, hemen hemen bütün dereceler $\frac n2$'ye yakındır.
:::

::: theorem thm:flga-goodman (Goodman)
1. Bütün çizgelerin sınıfında $D_0 + D_3 \ge \frac14$ olur.
2. $n \ge 1$ olmak üzere $K_n$'nin ayrıtları iki renkle boyansın. O zaman tek renkli en az $\frac{1}{24} n (n - 1)(n - 5)$ üçgen vardır.
:::

::: proof
Madde 1 için @eq:flga-one-square eşitliğini ve $1 = D_0 + D_1 + D_2 + D_3$ eşitliğini kullanın. Katsayıları karşılaştırınca şunu buluruz:
$$ D_0 + D_3 - \tfrac14 = \tfrac34 [\![ (1_\sigma - 2e)^2 ]\!] . $$ {#eq:flga-goodman}
$D_0$ ve $D_3$ için her iki tarafta $\frac34$, $D_1$ ve $D_2$ için her iki tarafta $-\frac14$ vardır. @thm:flga-cauchy-schwarz gereğince sağ taraf en az 0'dır.

Madde 2 için $G$, birinci renkteki ayrıtların çizgesi olsun ve $d(v)$ onun dereceleri olsun. İki renkli bir üçgenin, iki rengin buluştuğu tam olarak iki köşesi vardır. $v$'de farklı renkli ayrıt ikililerinin sayısı $d(v)(n - 1 - d(v)) \le \frac14 (n - 1)^2$'dir. Bu yüzden tek renkli üçgenlerin sayısı şudur:
$$ \binom n3 - \frac12 \sum_v d(v) (n - 1 - d(v)) \ge \binom n3 - \frac{n (n-1)^2}{8} = \frac{n (n-1)(n-5)}{24} . $$ {#eq:flga-goodman-count}
:::

Bu sonuca **Goodman teoremi** (Goodman's theorem) denir [@goodman1959]. Her iki madde de bütün üçgenlerin en az yaklaşık dörtte birinin tek renkli olduğunu söyler. Bu, olabilecek en iyi sonuçtur: $K_{t,t}$ içinde üç köşe aynı parçada olmalıdır, bu yüzden $D_0 + D_3$ toplamı $2 \cdot \frac18 = \frac14$'e yakınsar. Küçük $n$ için madde 2'deki sayılar daha çok özen ister: @exr:flga-goodman-small alıştırmasına bakın.

::: check chk:flga-averaging
1. İki komşu köşeli tip ve üçüncü köşenin yalnızca 1 köküne komşu olduğu bayrak için $q_\sigma(F)$'yi bulun.
2. $\sigma = 1$ için $[\![ 1_\sigma - 2e ]\!] = 1 - 2\rho$ olduğunu ve $D_0 - \frac13 D_1 - \frac13 D_2 + D_3 \ge (1 - 2\rho)^2$ olduğunu gösterin.
3. Hangi $G$ çizgeleri için $\frac14$, $D_0 + D_3$'ün limitidir: $C_n$ döngüleri mi, $K_{t,2t}$ çizgeleri mi, yoksa $K_t \cup K_t$ çizgeleri mi?
:::

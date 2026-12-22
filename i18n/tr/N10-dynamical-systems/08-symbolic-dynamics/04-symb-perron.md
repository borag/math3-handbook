---
title: Büyüme ve Perron-Frobenius teoremi
source: content/N10-dynamical-systems/08-symbolic-dynamics/04-symb-perron.md
source_hash: "c24359b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$N$ sembollü tam kaydırmada $n$ uzunluğunda $N^n$ kelime vardır. Sonlu tipte bir alt kaydırmada daha az kelime vardır ve @sec:symb-sft içindeki sayımlar bunların kaç tane olduğunu gösterir: altın oran kaydırmasında $F_{n+2}$ kelime vardır ve bunlar $\varphi^n$ gibi büyür. Bu kısım, her indirgenemez matris için büyüme hızını Perron kökü olarak bulur (A2, @thm:man-perron-frobenius) ve kaydırmanın noktalarını karıştırıp karıştırmadığını matristen okur.

## Büyüme hızı

::: theorem thm:symb-growth (Kelimelerin büyümesi)
$A$, $0$ ve $1$'lerden oluşan indirgenemez bir matris olsun ve $\lambda$ onun Perron kökü, yani @thm:man-perron-frobenius içindeki $r$ özdeğeri olsun. $\Sigma_A$ içinde $n$ uzunluğunda izin verilen kelimelerin sayısı $W_n$ olmak üzere, öyle $0 < c \le C$ sabitleri vardır ki her $n \ge 1$ için
$$ c\, \lambda^n \le W_n \le C\, \lambda^n $$ {#eq:symb-growth}
olur. Özel olarak $\frac1n \log W_n \to \log \lambda$ olur. $A$ ilkel ise ayrıca $\operatorname{tr} A^n / \lambda^n \to 1$ olur.
:::

::: proof
@thm:man-perron-frobenius gereğince $Ax = \lambda x$ olacak şekilde bir $x > 0$ vektörü vardır. $m$ ve $M$ onun en küçük ve en büyük elemanı, $\mathbf 1$ de $1$'lerden oluşan vektör olsun. O zaman eleman eleman $m \mathbf 1 \le x \le M \mathbf 1$ olur. $A^{n-1}$ matrisinin elemanları negatif değildir, bu yüzden bu eşitsizlikleri korur ve $A^{n-1} x = \lambda^{n-1} x$ olur. Elemanları toplarsak şu bulunur:
$$ m\, W_n \le \mathbf 1^{\mathsf T} A^{n-1} x = \lambda^{n-1}\, \mathbf 1^{\mathsf T} x \le M\, W_n , $$
çünkü $W_n = \mathbf 1^{\mathsf T} A^{n-1} \mathbf 1$ olur. Böylece @eq:symb-growth, $c = \mathbf 1^{\mathsf T} x / (M \lambda)$ ve $C = \mathbf 1^{\mathsf T} x / (m \lambda)$ ile geçerlidir. Logaritma alıp $n$'ye bölmek limiti verir.

$A$ ilkel ise @thm:man-perron-frobenius gereğince $\lambda$ özdeğeri basittir ve diğer $\lambda_2, \ldots, \lambda_N$ özdeğerleri için $|\lambda_k| < \lambda$ olur. İz, özdeğerlerin katlılıklarıyla toplamıdır, yani $\operatorname{tr} A^n = \lambda^n + \sum_{k \ge 2} \lambda_k^n$ olur ve toplamın $\lambda^n$'ye oranı $0$'a yakınsar.
:::

$\log \lambda$ sayısı seçeneklerin ne kadar hızlı çoğaldığını ölçer: $n$ sembolden sonra yaklaşık $\lambda^n$ olası devam vardır. Bölüm 10 bu sayıya $\Sigma_A$ kaydırmasının topolojik entropisi der. Altın oran kaydırması için $\lambda = \varphi$ ve $W_n = F_{n+2}$ olur; bu da $\varphi^{n+2}/\sqrt5$'e yakındır. @eq:symb-matrix-b içindeki $B$ matrisi için $\lambda = 1.4656$ olur; bu, $t^3 - t^2 - 1$ polinomunun gerçek köküdür. @fig:symb-growth içindeki resim üç hızı karşılaştırır.

::: figure fig:symb-growth {fig=n10-symb-growth panels=1 width=0.8}
$n = 1, \ldots, 16$ için $n$ uzunluğunda izin verilen kelimelerin sayıları $W_n$, logaritmik ölçekte. İki sembollü tam kaydırma ($W_n = 2^n$), altın oran kaydırması ($W_n = F_{n+2}$, $W_{16} = 2584$) ve $B$ matrisinin kaydırması ($W_{16} = 872$) için gösterilmiştir. Kesikli doğruların eğimleri, Perron kökleri olan $\lambda = 2$, $\varphi = 1.6180$ ve $1.4656$ için $\log \lambda$ değerleridir. Sayımlar @alg:symb-count ile bulunmuştur ve $n \le 10$ için bütün kelimelerin taranmasıyla uyuşur.
:::

Büyüme hızı eşleniklik altında değişmez. $h$, $\Sigma_A$ kaydırmasından $\Sigma_{A'}$ kaydırmasına bir eşleniklik ise $h$, $\sigma^n(s) = s$ olan noktaları $\Sigma_{A'}$ içindeki benzer noktalara birebir örten biçimde götürür. Böylece her $n$ için $\operatorname{tr} A^n = \operatorname{tr} A'^n$ olur ve ilkel matrislerde Perron kökleri aynıdır. Dolayısıyla iki sembollü tam kaydırma, altın oran kaydırması ve $B$ kaydırması üç farklı sistemdir.

## Geçişli ve karıştırıcı kaydırmalar

Kaydırma $\Sigma_A$ içindeki noktaları ne kadar iyi karıştırır? Bir $X$ metrik uzayının sürekli bir $f$ dönüşümü için bunu iki özellik ölçer.

::: definition def:symb-transitive (Geçişli ve karıştırıcı dönüşümler)
$X$ içindeki boş olmayan herhangi iki $U$ ve $V$ açık kümesi için $f^n(U) \cap V \ne \emptyset$ olacak şekilde bir $n \ge 1$ varsa $f$ dönüşümüne **topolojik geçişli** (topologically transitive) denir. Boş olmayan herhangi iki $U$ ve $V$ açık kümesi için, her $n \ge n_0$ için $f^n(U) \cap V \ne \emptyset$ olacak şekilde bir $n_0$ varsa $f$ dönüşümüne **topolojik karıştırıcı** (topologically mixing) denir.
:::

Karıştırıcı bir dönüşüm geçişlidir. Yalıtılmış noktası olmayan bir uzayda yoğun yörüngesi olan bir dönüşüm geçişlidir. Böyle bir uzayda yoğun bir yörünge, boş olmayan her açık $V$ kümesini sonsuz kez ziyaret eder, çünkü $V$ kümesinden yörüngenin ilk $k$ noktasını çıkarınca küme hâlâ açık ve boş değildir. Yani $x$ noktasının yörüngesi $U$ kümesine $k$ anında giriyorsa, $V$ kümesine daha sonraki bir $m > k$ anında girer ve $f^{m-k}(U) \cap V$ kümesi $f^m(x)$ noktasını içerir. Böylece tam kaydırma @prop:symb-dense-orbit gereğince geçişlidir. Aynı zamanda karıştırıcıdır: $U \supseteq [u]$ ve $V \supseteq [v]$ ise $u\, w\, v\, 000\ldots$ dizisi $U$ içindedir ve her $w$ kelimesi için $\sigma^{|u| + |w|}$ ile $V$ içine gider, dolayısıyla her $n \ge |u|$ işe yarar.

::: theorem thm:symb-transitive (Geçişli ve karıştırıcı alt kaydırmalar)
$A$, her satırında ve her sütununda bir $1$ bulunan, $0$ ve $1$'lerden oluşan bir matris olsun.

1. Ancak ve ancak $A$ indirgenemezse $\Sigma_A$ kaydırması topolojik geçişlidir.
2. Ancak ve ancak $A$ ilkelse $\Sigma_A$ kaydırması topolojik karıştırıcıdır.
:::

::: proof
Matris koşulunun yeterli olduğunu ispatlarız; karşıt yönler @exr:symb-transitive-proof alıştırmasında ispatlanır. $U$ ve $V$, $\Sigma_A$ içinde boş olmayan açık kümeler olsun. @prop:symb-cylinders gereğince bunlar, izin verilen $u = u_0 \ldots u_{k-1}$ ve $v$ kelimeleriyle, ikisi de boş olmayan $[u] \cap \Sigma_A$ ve $[v] \cap \Sigma_A$ kümelerini içerir. $t \in [v] \cap \Sigma_A$ noktasını seçin.

$A$ indirgenemez olsun. $u_{k-1}$ köşesinden $v_0$ köşesine, uzunluğu bir $\ell \ge 1$ olan bir yol vardır, örneğin $u_{k-1}, p_1, \ldots, p_{\ell - 1}, v_0$. $s = u_0 \ldots u_{k-1} p_1 \ldots p_{\ell - 1} t$ dizisine izin verilir, $U$ içindedir ve $\sigma^{k - 1 + \ell}(s) = t \in V$ olur. Böylece kaydırma geçişlidir.

$A$ ilkel olsun ve $A^m > 0$ olsun. O zaman her $n \ge m$ için $A^n > 0$ olur: $(A^{n+1})_{ij} = \sum_q A_{iq} (A^n)_{qj}$ elemanı pozitiftir, çünkü $A$ matrisinin $i$-inci satırında bir $1$ vardır. Böylece $u_{k-1}$ köşesinden $v_0$ köşesine her $\ell \ge m$ uzunluğunda yollar vardır ve aynı kurgu her $n \ge k - 1 + m$ için $\sigma^n(U) \cap V \ne \emptyset$ sonucunu verir. Böylece kaydırma karıştırıcıdır.
:::

@fig:symb-graphs içindeki iki örnek de karıştırıcıdır. $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ matrisi indirgenemezdir ve ilkel değildir: $\Sigma_A$, kaydırmanın birbiriyle değiştirdiği $\overline{01}$ ve $\overline{10}$ noktalarından oluşur, dolayısıyla geçişlidir ama karıştırıcı değildir. Genel olarak, indirgenemez bir çizgenin bir $i$ köşesindeki kapalı yürüyüşlerin uzunluklarının en büyük ortak böleni $p$ olsun. Bu sayı her köşe için aynıdır. $i$ köşesinden $j$ köşesine $a$ uzunluğunda ve $j$ köşesinden $i$ köşesine $b$ uzunluğunda yürüyüşler olsun. $j$ köşesindeki $c$ uzunluğunda bir kapalı yürüyüş, $i$ köşesinde $a + b$ ve $a + b + c$ uzunluğunda kapalı yürüyüşler verir, bu yüzden $p$, $c$'yi böler. İlkel olmayan bir indirgenemez matris için $p \ge 2$ olur ve kaydırması bir $[i]$ silindirine yalnızca $p$'nin katlarında geri döner.

::: check chk:symb-perron
1. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin Perron kökünü ve kaydırmasının $n$ uzunluğundaki kelime sayısını bulun.
2. $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ için $\Sigma_A$ kaydırması geçişli midir? $\Sigma_A$ kümesini betimleyin.
3. Altın oran kaydırmasında $20$ uzunluğunda $W_{20} = F_{22} = 17\,711$ kelime vardır. @thm:symb-growth ile $W_{21}$ değerini tahmin edin.
:::

---
title: "Çarpımlar"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/04-mrat-products.md
source_hash: "234819c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki afin varyetenin çarpımı $\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$ içindedir. Projektif uzaylar için böyle bir formül yoktur: $\mathbb{P}^1 \times \mathbb{P}^1$, $\mathbb{P}^2$ değildir (@exr:mrat-quadric-plane). Demek ki $\mathbb{P}^n \times \mathbb{P}^m$'yi bir projektif uzaya yerleştirmek için başka bir yol gerekir.

## Segre gömmesi

Uzunluğu $n + 1$ olan bir $a \ne 0$ sütun vektörü ile uzunluğu $m + 1$ olan bir $b \ne 0$ satır vektörünün bir çarpımı vardır: rankı $1$ olan $(a_ib_j)$ matrisi. Bunun elemanları iki noktayı da kullanır ve hiçbir şey kaybolmaz.

::: proposition prop:mrat-segre (Segre gömmesi) {lean="none: Mathlib has no Segre map of projective spaces, and its image with the equations z_ij z_kl = z_il z_kj needs a computation that Mathlib does not give"}
$N = (n + 1)(m + 1) - 1$ olsun ve $0 \le i \le n$ ve $0 \le j \le m$ olmak üzere $z_{ij}$'ler $\mathbb{P}^N$'nin koordinatları olsun. Şu dönüşüm birebirdir:
$$ \sigma : \mathbb{P}^n \times \mathbb{P}^m \to \mathbb{P}^N , \qquad \sigma([a], [b]) = [a_ib_j]_{i, j} $$ {#eq:mrat-segre}
Görüntüsü, denklemleri $z_{ij}z_{kl} = z_{il}z_{kj}$ olan $\Sigma_{n, m}$ projektif varyetesidir.
:::

::: proof
$a$'nın $\lambda$ ve $b$'nin $\mu$ çarpanları matrisin $\lambda\mu$ çarpanını verdiğinden dönüşüm iyi tanımlıdır. Denklemler $(z_{ij})$ matrisinin bütün $2 \times 2$ minörlerinin $0$ olduğunu, yani rankının en çok $1$ olduğunu söyler. Rankı $1$ olan, sıfırdan farklı bir matris, bir $a$ sütunu ile bir $b$ satırının çarpımıdır. Burada $a$ sütun uzayını, $b$ satır uzayını gerer. Demek ki matris, bir çarpan farkıyla bilinse bile, $[a]$ ve $[b]$'yi belirler.
:::

$\sigma$ dönüşümüne **Segre gömmesi** (Segre embedding) denir. Onu $\mathbb{P}^n \times \mathbb{P}^m$'yi bir projektif varyete yapmak için kullanırız: kapalı kümeleri ve regüler fonksiyonları $\Sigma_{n, m}$'ninkilerdir. Sonraki önerme, bunun iki çarpanın koordinatlarında ne demek olduğunu söyler. $x_0, \dots, x_n, y_0, \dots, y_m$ değişkenli bir $F$ polinomuna, tek terimlilerinin her birinin $x_i$'lere göre derecesi $d$ ve $y_j$'lere göre derecesi $e$ ise, $(d, e)$ dereceli *bihomojen* polinom deyin. O zaman $F = 0$ denkleminin $\mathbb{P}^n \times \mathbb{P}^m$'nin noktalarında bir anlamı vardır.

::: proposition prop:mrat-product (Projektif uzayların çarpımları) {lean="none: Mathlib has no product of projective varieties with its Zariski topology and its bihomogeneous equations"}
1. $\mathbb{P}^n \times \mathbb{P}^m$'nin kapalı alt kümeleri, bihomojen polinomların ortak sıfır kümeleridir.
2. $U_i \times U_j$ açık kümesi $\mathbb{A}^n \times \mathbb{A}^m = \mathbb{A}^{n + m}$'ye izomorftur.
3. İki izdüşüm morfizmadır. Kuazi projektif bir $Z$ varyetesinden $\mathbb{P}^n \times \mathbb{P}^m$'ye giden bir $\varphi$ dönüşümü, ancak ve ancak $Z \to \mathbb{P}^n$ ve $Z \to \mathbb{P}^m$ bileşenlerinin ikisi de morfizma ise bir morfizmadır.
4. $Y \subseteq \mathbb{A}^m$ kapalı olsun. $\mathbb{P}^n \times Y$'nin kapalı alt kümeleri, $x_0, \dots, x_n$'ye göre homojen olan ve katsayıları $k[Y]$ içinde olan polinomların ortak sıfır kümeleridir.
:::

::: proof
1. Derecesi $d$ olan bir formda $z_{ij} = x_iy_j$ koyarsak $(d, d)$ dereceli bihomojen bir polinom elde ederiz. Bu dereceden her polinom böyle ortaya çıkar, çünkü tek terimlilerinin her biri $d$ tane $x_iy_j$ çarpanının çarpımıdır. $F$'nin derecesi $d < e$ olmak üzere $(d, e)$ ise $F$'nin sıfırları, $x_0^{e - d}F, \dots, x_n^{e - d}F$ polinomlarının ortak sıfırlarıyla aynıdır. Bunların derecesi $(e, e)$'dir. $d > e$ durumu benzerdir.
2. $i = j = 0$ alın. $\sigma(U_0 \times U_0)$ kümesi, $\Sigma_{n, m}$'nin $z_{00} \ne 0$ olan kısmıdır. $z_{00} = 1$ ile denklemler $z_{ij} = z_{i0}z_{0j}$ verir. Demek ki bu kısım, koordinatları $z_{10}, \dots, z_{n0}, z_{01}, \dots, z_{0m}$ olan $\mathbb{A}^{n + m}$ uzayı üzerindeki bir polinom dönüşümünün grafiğidir ve bu uzaya izomorftur. Değerler $z_{i0} = x_i/x_0$ ve $z_{0j} = y_j/y_0$'dır.
3. Bütün ifadeler yereldir, dolayısıyla $U_i \times U_j$ kümelerine ve ters görüntülerine bakmak yeter. Orada bir dönüşüm, ancak ve ancak koordinatları regüler ise bir morfizmadır (@prop:mrat-to-affine). Bir nokta ikilisinin koordinatları, iki noktanın koordinatlarının bir arada alınmışıdır.
4. $\mathbb{A}^m$'yi $\mathbb{P}^m$'nin $y_0 \ne 0$ parçası olarak görün. $\mathbb{P}^n \times Y$'nin kapalı bir alt kümesi, $\mathbb{P}^n \times Y$ ile $\mathbb{P}^n \times \mathbb{P}^m$'nin kapalı bir alt kümesinin kesişimidir, dolayısıyla $y_0 = 1$ ile 1. madde böyle polinomlar verir. Tersine, $F$, $x$'e göre $d$ dereceli homojen ve katsayıları $k[Y]$ içinde olsun. Katsayıları $y_1, \dots, y_m$'nin polinomlarına kaldırın. Bu, $F$'nin $\mathbb{P}^n \times Y$'nin noktalarındaki değerlerini değiştirmez. $e$, kaldırılmış katsayıların derecelerinden küçük olmasın. O zaman $y_0^e\,F(x, y_1/y_0, \dots, y_m/y_0)$, $(d, e)$ dereceli bihomojendir ve $y_0 \ne 0$ olan yerde sıfırları $F$'ninkilerle aynıdır. Demek ki 1. madde gereğince $F$'nin sıfırları $\mathbb{P}^n \times Y$'nin kapalı bir alt kümesini oluşturur. $Y$ kapalı olduğundan bu, $\mathbb{P}^n \times \mathbb{A}^m$ içinde de kapalıdır.
:::

Kuazi projektif $X \subseteq \mathbb{P}^n$ ve $Y \subseteq \mathbb{P}^m$ varyeteleri için $X \times Y$ kümesi, $\mathbb{P}^n \times \mathbb{P}^m$'nin açık bir alt kümesi ile kapalı bir alt kümesinin kesişimidir. Demek ki kuazi projektif bir varyetedir ve 3. madde onun için de geçerlidir. $X$ ve $Y$ projektif ise $X \times Y$ projektiftir. Afin $X$ ve $Y$ için, 2. madde gereğince, @def:avar-product tanımındaki çarpımı geri elde ederiz. Bölüm 1'deki gibi, topoloji çarpım topolojisi değildir.

::: example ex:mrat-quadric (xw = yz kuadriği)
$n = m = 1$ için $\Sigma_{1, 1}$ varyetesi, matrisin satırları $(x, y)$ ve $(z, w)$ olmak üzere, $\mathbb{P}^3$ içindeki $xw = yz$ kuadriğidir. $\sigma$ her çarpana göre doğrusal olduğundan $\{ p \} \times \mathbb{P}^1$ ve $\mathbb{P}^1 \times \{ q \}$ kümeleri doğrulara dönüşür. Demek ki iki doğru ailesi kuadriği örter (@fig:mrat-segre). Aynı ailenin iki doğrusu ayrıktır, farklı ailelerin iki doğrusu ise tek bir $\sigma(p, q)$ noktasında kesişir. $\operatorname{char} k \ne 2$ ise bu kuadriğin rankı $4$'tür ve $\mathbb{P}^3$ içinde rankı $4$ olan bütün kuadrikler projektif denktir (@thm:pvar-quadrics). Demek ki bunların her birinde böyle iki doğru ailesi vardır.

Aynı dönüşüm sonlu bir $\mathbb{F}_q$ cismi üzerinde de işler. Kuadriğin orada $(q + 1)^2$ noktası olduğunu gösterir. Matrisleri de sayabiliriz. Sıfırdan farklı $q^4 - 1$ matris vardır ve bunların $(q^2 - 1)(q^2 - q)$ tanesi tersinirdir. Ötekilerin rankı $1$'dir. Fark $(q^2 - 1)(q + 1)$'dir ve $q - 1$ skalere bölmek yine $(q + 1)^2$ verir.
:::

::: figure fig:mrat-segre {fig=g7-mrat-segre width=0.62}
Rankı $4$ olan bir kuadrik; gerçek $\mathbb{A}^3$ uzayında $x^2 + y^2 = z^2 + 1$ olarak çizilmiştir. Her noktadan, yüzeyin üzerinde bulunan ve her aileden biri olan iki doğru geçer.
:::

## Köşegen ve grafik

Topolojide bir uzay, ancak ve ancak köşegeni çarpım içinde kapalı ise Hausdorff uzayıdır. Zariski topolojisi hemen hemen hiçbir zaman Hausdorff değildir. Ama $X \times X$'in topolojisi çarpım topolojisinden daha incedir ve köşegen yine de kapalıdır.

::: proposition prop:mrat-graph (Köşegen ve grafik) {lean="none: Mathlib has no product of quasi-projective varieties with its Zariski topology, which is not the product topology, so the diagonal and the graph have no statement there"}
$X$ ve $Y$ kuazi projektif varyeteler ve $\varphi, \psi : X \to Y$ morfizmalar olsun.

1. $\Delta_Y = \{ (q, q) : q \in Y \}$ köşegeni $Y \times Y$ içinde kapalıdır.
2. $\Gamma_\varphi = \{ (p, \varphi(p)) : p \in X \}$ grafiği $X \times Y$ içinde kapalıdır ve $X$'e izomorftur.
3. $\varphi = \psi$ olan noktaların kümesi $X$ içinde kapalıdır. $X$'in yoğun bir alt kümesi üzerinde $\varphi = \psi$ ise $\varphi = \psi$ olur.
:::

İspat @exr:mrat-graph alıştırmasıdır. $\mathbb{P}^m \times \mathbb{P}^m$ içinde köşegen, $x_iy_j - x_jy_i$ polinomlarının sıfır kümesidir, çünkü $[a] = [b]$, satırları $a$ ve $b$ olan matrisin rankının $1$ olduğu anlamına gelir. 3. madde, bir rasyonel dönüşümün iyi tanımlı, tek bir tanım bölgesi olmasının nedeni olacaktır.

::: check chk:mrat-products
1. $\Sigma_{2, 1}$ hangi projektif uzayın içindedir ve $z_{ij}z_{kl} = z_{il}z_{kj}$ denklemlerinden kaçı birbirinden farklıdır ve aşikâr değildir?
2. $xw = yz$ kuadriği üzerinde $[1 : 1 : 1 : 1]$ noktasından geçen iki doğruyu bulun.
3. $\mathbb{P}^1 \times \mathbb{P}^1$'in, denklemi $x_0y_0^2 = x_1y_1^2$ olan alt kümesi kapalı mıdır? Bunun hangi noktalarında $y_1 = 0$'dır?
:::

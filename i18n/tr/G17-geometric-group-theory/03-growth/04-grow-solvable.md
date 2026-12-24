---
title: Çözülebilir gruplar
source: content/G17-geometric-group-theory/03-growth/04-grow-solvable.md
source_hash: "3bf4dc7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişmeli gruplar ve nilpotent gruplar çözülebilirdir (@prop:solv-nilpotent-solvable) ve polinom büyümeleri vardır. Lambacı grubu da çözülebilirdir ama üstel büyümesi vardır. Bu kısım, sonlu üreteçli çözülebilir bir grup için üçüncü bir olanağın bulunmadığını gösterir. Bu sonuca Gromov teoreminin son adımı için ihtiyacımız var.

::: lemma lem:grow-milnor (Milnor lemması)
$G$ üstel altı büyümeli, sonlu üreteçli bir grup ve $\pi \colon G \to \mathbb{Z}$, $\mathbb{Z}$ üzerine örten bir homomorfizma olsun. O zaman $\pi$'nin çekirdeği $K$ sonlu üreteçlidir.
:::

::: proof
$\pi(t) = 1$ olan bir $t \in G$ seçelim. $s_1, \dots, s_k$ elemanları $G$'yi üretiyorsa, $x_j = s_j t^{-\pi(s_j)}$ elemanları $K$'dedir ve $t, x_1, \dots, x_k$ elemanları $G$'yi üretir. $S$ kümesi olarak bu elemanları ve terslerini alalım. Bunlarla yazılan bir kelime, $t^i x_j^{\pm 1} t^{-i}$ çarpanlarının bir çarpımıdır ve bu çarpımın arkasında $t$'nin bir kuvveti bulunur. $K$'nin bir elemanı için bu kuvvet $1$'dir. Demek ki $K$, $i \in \mathbb{Z}$ ve $1 \leq j \leq k$ olmak üzere $t^i x_j t^{-i}$ elemanları tarafından üretilir.

$j$'yi sabit tutalım, $x = x_j$ ve $y_i = t^i x t^{-i}$ yazalım. $n \geq 0$ ve $\epsilon_0, \dots, \epsilon_n \in \{ 0, 1 \}$ için şu eşitlik vardır:
$$ x^{\epsilon_0} t \, x^{\epsilon_1} t \cdots x^{\epsilon_n} t = y_0^{\epsilon_0} y_1^{\epsilon_1} \cdots y_n^{\epsilon_n} \, t^{n+1} . $$ {#eq:grow-choices}
Uzunluk en çok $2n + 2$'dir. Her $n$ için $2^{n+1}$ çarpım birbirinden farklı olsaydı, $b(2n + 2) \geq 2^{n+1}$ olurdu ve büyüme hızı en az $\sqrt2$ olurdu. Demek ki bir $n$ için iki farklı $\epsilon$ ve $\delta$ seçimi aynı çarpımı verir. $m$, $\epsilon_m \neq \delta_m$ olan en büyük indis olsun. Sağ taraftaki eşit çarpanları sadeleştiririz ve $y_m \in \langle y_0, \dots, y_{m-1} \rangle$ elde ederiz. $t$ ile eşleme şunu verir:
$$ y_{m+1} \in \langle y_1, \dots, y_m \rangle \subseteq \langle y_0, \dots, y_{m-1} \rangle , $$
ve tümevarımla, $i \geq 0$ olan bütün $y_i$ elemanları $\langle y_0, \dots, y_{m-1} \rangle$ içindedir. Aynı akıl yürütme, $t$'nin yerine $t^{-1}$ konduğunda öyle bir $m'$ sayısı verir ki $i \leq 0$ olan bütün $y_i$ elemanları $\langle y_0, y_{-1}, \dots, y_{-m'+1} \rangle$ içindedir. Demek ki sonlu sayıda $y_i$ elemanı bütün $y_i$ elemanlarını üretir. Bu her $j$ için geçerlidir, bu yüzden $K$ sonlu üreteçlidir.
:::

Büyüme üzerindeki varsayım gereklidir. Lambacı grubu ve $\pi(A, p) = p$ için çekirdek, lambaların bütün sonlu kümelerinin grubudur. Sonlu sayıda küme yalnızca sonlu bir grup üretir, bu yüzden çekirdek sonlu üreteçli değildir. Lemma gereğince $L_2$'nin büyümesi üsteldir ve bu ispat uzunluk için bir formül gerektirmez.

## Polisiklik gruplar

::: definition def:grow-polycyclic (Polisiklik grup)
Bir $G$ grubunun, her $G_{i+1}$, $G_i$ içinde normal ve her $G_i/G_{i+1}$ bölümü devirli olacak şekilde bir $G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_l = 1$ alt gruplar zinciri varsa, bu gruba **polisiklik grup** (polycyclic group) denir. $l$'ye zincirin uzunluğu deriz.
:::

::: lemma lem:grow-polycyclic (Polisiklik gruplar için kurallar)
1. Polisiklik grupların alt grupları ve bölümleri polisikliktir. $N$, $G$ içinde normalse ve $N$ ile $G/N$ polisiklikse, $G$ polisikliktir.
2. Polisiklik bir grubun her alt grubu sonlu üreteçlidir.
3. Sonlu üreteçli nilpotent gruplar polisikliktir.
:::

::: proof
*1.* $G$'nin zinciri $(G_i)$ olsun. $H \leq G$ için $(H \cap G_i)/(H \cap G_{i+1})$ grubu $G_i/G_{i+1}$ içine gömülür, bu yüzden devirlidir. Bir $q \colon G \to Q$ bölümü için $q(G_i)/q(G_{i+1})$ grubu $G_i/G_{i+1}$ grubunun bir bölümüdür. Son iddia için, $G/N$'nin bir zincirinin ters görüntüsünü $N$'nin bir zincirinin önüne koyalım.

*2.* Madde 1 gereğince $G$ grubunun kendisine bakmak yeter. Her $i$ için, görüntüsü $G_i/G_{i+1}$ grubunu üreten bir $g_i \in G_i$ seçelim. O zaman $g_0, \dots, g_{l-1}$ elemanları $G$'yi üretir.

*3.* @thm:grow-nilpotent ispatındaki Adım 1 gereğince her $\gamma_i/\gamma_{i+1}$ sonlu üreteçli bir değişmeli gruptur. Bu yüzden devirli grupların sonlu bir çarpımıdır. Bu çarpımların ters görüntüleri zinciri verir.
:::

Çözülebilir bir grubun polisiklik olması gerekmez: lambacı grubu sonlu üreteçli ve çözülebilirdir, ama sonlu üreteçli olmayan bir alt grubu vardır.

## Matrisler

Polisiklik bir grup devirli gruplardan oluşur. Bunlardan biri öbürleri üzerinde eşleme ile etki eder ve bir $\mathbb{Z}^r$ grubu üzerinde bu etki bir tam sayı matrisidir. Büyümeyi bu matrisin özdeğerleri belirler.

::: lemma lem:grow-kronecker (Kronecker teoremi)
$M \in \mathrm{GL}(r, \mathbb{Z})$ matrisinin $\mathbb{C}$ içindeki bütün özdeğerlerinin modülü $1$ olsun. O zaman $M$'nin her özdeğeri bir birim köktür.
:::

::: proof
$k \geq 1$ için $M^k$'nin karakteristik polinomunun katsayıları tam sayıdır. Kökleri, $M$'nin $\lambda$ özdeğerleri için $\lambda^k$ sayılarıdır, bu yüzden modülleri $1$'dir. $X^{r-j}$'nin katsayısı, işaret farkıyla, $j$ kökün bütün çarpımlarının toplamıdır, bu yüzden modülü en çok $\binom{r}{j}$'dir. Böyle polinomlardan yalnızca sonlu sayıda vardır ve hepsinin birlikte yalnızca sonlu sayıda kökü vardır. Demek ki her $\lambda$ özdeğeri için $\lambda, \lambda^2, \lambda^3, \dots$ sayıları sonlu bir kümededir. O zaman bir $k < l$ için $\lambda^k = \lambda^l$ ve $\lambda^{l-k} = 1$ olur.
:::

::: theorem thm:grow-milnor-wolf (Çözülebilir grupların büyümesi)
Sonlu üreteçli çözülebilir bir grubun ya üstel büyümesi vardır ya da bu grup sanal nilpotenttir ve polinom büyümesi vardır.
:::

Bu teoreme **Milnor-Wolf teoremi** (Milnor-Wolf theorem) denir. Milnor, üstel büyümesi olmayan sonlu üreteçli çözülebilir bir grubun polisiklik olduğunu ispatladı [@milnor1968b], Wolf ise polisiklik grupları ele aldı [@wolf1968]. Bizim ispatımız da aynı iki parçadan oluşur. Birincisi @lem:grow-milnor sonucunu, ikincisi özdeğerleri kullanır.

::: proof
Sanal nilpotent grupların polinom büyümesi vardır (Kısım 3.3). Bu yüzden $G$ sonlu üreteçli ve çözülebilir olsun, büyümesi de üstel altı olsun. $G$'nin sanal nilpotent olduğunu gösterelim. @prop:grow-invariant içindeki madde 2 gereğince $G$'nin her sonlu üreteçli alt grubunun da büyümesi üstel altıdır.

*Adım 1: $G$ polisikliktir.* Önce $N$, $G$'nin $G/N$ değişmeli olacak şekilde bir normal alt grubu olsun. O zaman sonlu bir $F$ grubu ile $G/N \cong \mathbb{Z}^r \times F$ olur (@thm:fab-structure). $N$'nin sonlu üreteçli olduğunu iddia ediyoruz ve bunu $r$ üzerinde tümevarımla gösteriyoruz. $r = 0$ ise $N$'nin $G$ içindeki indeksi sonludur. $r \geq 1$ ise $G$'yi bir $\mathbb{Z}$ çarpanına izdüşürelim. @lem:grow-milnor gereğince $K$ çekirdeği sonlu üreteçlidir. Büyümesi üstel altıdır ve $K/N \cong \mathbb{Z}^{r-1} \times F$ olur. Demek ki tümevarım $K$ ve $N$'ye uygulanır.

Şimdi türetilmiş serinin (@def:solv-derived-series) uzunluğu üzerinde tümevarım kullanalım. $G$ değişmeliyse polisikliktir. Değilse $N = [G, G]$ iddia gereğince sonlu üreteçlidir, daha kısa bir türetilmiş seriyle çözülebilirdir ve büyümesi üstel altıdır. Demek ki $N$ polisikliktir ve @lem:grow-polycyclic gereğince $G$ de öyledir.

*Adım 2: nilpotent bir gruba ve bir elemana daha indirgeme.* Polisiklik $G$ grubunun bir zincirinin uzunluğu $l$ üzerinde tümevarım kullanalım. $l = 0$ için grup aşikârdır. $l \geq 1$ olsun. $G_1$ grubunun $l - 1$ uzunluğunda bir zinciri vardır, bu yüzden sonlu bir $m$ indeksli nilpotent bir $N_0$ alt grubu vardır. $G/G_1$ sonluysa $N_0$'ın $G$ içindeki indeksi sonludur ve ispat biter. Bu yüzden $G/G_1 \cong \mathbb{Z}$ olsun ve $t \in G$, görüntüsü bu grubu üreten bir eleman olsun.

$t$ ile eşlemenin $N_0$'ı koruması gerekmez. $N$, $G_1$ içindeki $m$ indeksli bütün alt grupların kesişimi olsun. @lem:wmet-finitely-many gereğince bunlardan sonlu sayıda vardır, bu yüzden $N$'nin $G_1$ içindeki indeksi sonludur. $G_1$'in her otomorfizması bu alt grupların yerlerini kendi aralarında değiştirir, bu yüzden $N$'yi korur. Ayrıca $N \subseteq N_0$ nilpotenttir. Demek ki $tNt^{-1} = N$ olur ve $N \langle t \rangle$ bir alt gruptur. Bu alt grubun $G = G_1 \langle t \rangle$ içindeki indeksi sonludur: $G_1$, $g_i N$ yan kümelerinin birleşimiyse $G$, $g_i N \langle t \rangle$ kümelerinin birleşimidir. $N \langle t \rangle$ grubunu ele almak yeter, bu yüzden bundan sonra $G = N \langle t \rangle$ olsun.

*Adım 3: matrisler.* $N = \gamma_1 \supseteq \gamma_2 \supseteq \dots \supseteq \gamma_{c+1} = 1$, $N$'nin alt merkezî serisi olsun. $\tau(g) = tgt^{-1}$ dönüşümü her $\gamma_i$'yi korur ve $A_i = \gamma_i/\gamma_{i+1}$ üzerinde etki eder. Bu grup değişmeli ve sonlu üreteçlidir. $F_i$, bu grubun sonlu mertebeli elemanlarından oluşan sonlu alt grubu olsun. O zaman $\tau$, $A_i/F_i \cong \mathbb{Z}^{r_i}$ üzerinde bir $M_i \in \mathrm{GL}(r_i, \mathbb{Z})$ matrisiyle etki eder.

*Adım 4: bütün özdeğerlerin modülü $1$'dir.* $M = M_i$ matrisinin modülü $1$ olmayan bir özdeğeri olduğunu varsayalım. Bütün özdeğerlerin çarpımı $\det M = \pm 1$'dir, bu yüzden $|\lambda| > 1$ olan bir $\lambda$ özdeğeri vardır. $|\lambda|^k \geq 2$ olacak şekilde bir $k$ seçelim ve $\mu = \lambda^k$ olsun. $M^k$'nin devriğinin $\mu$ özdeğeri vardır. Demek ki $\phi \neq 0$ olan ve bütün $v$'ler için $\phi(M^k v) = \mu \, \phi(v)$ eşitliğini sağlayan bir $\phi \colon \mathbb{C}^{r_i} \to \mathbb{C}$ doğrusal dönüşümü vardır. $\phi(v) \neq 0$ olan bir $v \in \mathbb{Z}^{r_i}$ ve $A_i/F_i$ içindeki görüntüsü $v$ olan bir $x \in \gamma_i$ seçelim. $u = t^k$ ile, @eq:grow-choices eşitliğindeki gibi şunu elde ederiz:
$$ u x^{\epsilon_1} u x^{\epsilon_2} \cdots u x^{\epsilon_n} = \Big( \prod_{j=1}^{n} u^j x^{\epsilon_j} u^{-j} \Big) u^n , \qquad \epsilon_j \in \{ 0, 1 \} . $$ {#eq:grow-strings}
Parantez içindeki çarpım $\gamma_i$'dedir ve $\phi$, bu çarpımın $A_i/F_i$ içindeki görüntüsünü $\phi(v) \sum_j \epsilon_j \mu^j$ sayısına götürür. İki $\epsilon$ ve $\delta$ seçiminin aynı elemanı verdiğini varsayalım ve $m$, $\epsilon_m \neq \delta_m$ olan en büyük indis olsun. O zaman şu elde edilir:
$$ |\mu|^m \leq \sum_{j=1}^{m-1} |\mu|^j = \frac{|\mu|^m - |\mu|}{|\mu| - 1} \leq |\mu|^m - |\mu| , $$
bu ise bir çelişkidir. Demek ki @eq:grow-strings içindeki $2^n$ eleman birbirinden farklıdır. Uzunlukları en çok $n(k|t| + |x|)$'tir, bu yüzden $G$'nin üstel büyümesi vardır. Bu, varsayımımıza aykırıdır.

*Adım 5: nilpotent bir alt grup.* @lem:grow-kronecker gereğince bütün $M_i$ matrislerinin bütün özdeğerleri birim köktür. Bunların her biri için $\lambda^k = 1$ olacak ve $\sigma = \tau^k$ her sonlu $F_i$ grubu üzerinde özdeşlik olacak şekilde bir $k \geq 1$ seçelim. O zaman $M_i^k$'nin yalnızca $1$ özdeğeri vardır. Cayley ile Hamilton'ın teoremi gereğince $(M_i^k - 1)^{r_i} = 0$ olur. Demek ki $(\sigma - 1)^{r_i} A_i \subseteq F_i$ ve $(\sigma - 1)^{r_i + 1} A_i = 0$ olur.

$H = N \langle t^k \rangle$ olsun. Bunun $G$ içindeki indeksi sonludur. $\gamma_{i,j}$, $(\sigma - 1)^j A_i$'nin $\gamma_i$ içindeki ters görüntüsü olsun. Şu zinciri elde ederiz:
$$ H \supseteq N = \gamma_{1,0} \supseteq \gamma_{1,1} \supseteq \dots \supseteq \gamma_{1,r_1+1} = \gamma_2 = \gamma_{2,0} \supseteq \gamma_{2,1} \supseteq \dots \supseteq 1 , $$
ve bunun bir merkezî seri (@def:solv-central-series) olduğunu gösterelim. $H/N$ değişmelidir. $y \in \gamma_{i,j}$ olsun. $g \in N$ için $[g, y] \in \gamma_{i+1} \subseteq \gamma_{i,j+1}$ olur. $[t^k, y] = \sigma(y) y^{-1}$ elemanının $A_i$ içindeki sınıfı, $(\sigma - 1)$'in $y$'nin sınıfına uygulanmasıyla elde edilir, bu yüzden $[t^k, y] \in \gamma_{i,j+1}$ olur. $\sigma(A_i) = A_i$ olduğundan $\sigma$ dönüşümü, $\gamma_{i,j+1}$'in $A_i$ içindeki görüntüsünü kendi üzerine örten olarak götürür. Bu olgular, $N$ ile $t^k$'nin $\gamma_{i,j+1}$'i normalleştirdiğini ve $y$'nin $\gamma_{i,j+1}$ modülünde merkezî olduğunu gösterir. Demek ki $[H, \gamma_{i,j}] \subseteq \gamma_{i,j+1}$ olur ve $H$ nilpotenttir.
:::

::: example ex:grow-cat (Üç matris)
$M \in \mathrm{GL}(2, \mathbb{Z})$ olsun ve $G_M = \mathbb{Z}^2 \rtimes \mathbb{Z}$, $t$'nin $tvt^{-1} = Mv$ ile etki ettiği grup olsun.

- $M = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ için özdeğerler $\frac{3 \pm \sqrt5}{2}$'dir ve büyük olanı $2.618$'dir. Demek ki Adım 4'te $k = 1$ yeter. $v = (1, 0)$ ile $tv^{\epsilon_1} \cdots tv^{\epsilon_n}$ dizgileri, uzunluğu en çok $2n$ olan $2^n$ farklı eleman verir ve büyüme hızı en az $\sqrt2$'dir (@fig:grow-solvable).
- $M = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ için yalnızca $1$ özdeğeri vardır. Grup $H(\mathbb{Z})$'dir: $x = t$ alın, $v$ için de $z^a y^b$ elemanlarını alın. Derecesi $4$'tür.
- $M = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ için özdeğerler $\pm i$'dir ve $M^4 = 1$ olur. $\mathbb{Z}^2 \langle t^4 \rangle \cong \mathbb{Z}^3$ alt grubunun indeksi $4$'tür, bu yüzden derece $3$'tür.
:::

::: figure fig:grow-solvable {fig=g17-grow-solvable width=1.0}
@ex:grow-cat içindeki ilk matris ve $v = (1, 0)$ için $\mathbb{Z}^2 \rtimes \mathbb{Z}$ içindeki $tv^{\epsilon_1} tv^{\epsilon_2} \cdots tv^{\epsilon_n}$ dizgileri. (a) $n = 3$ için seçimler ikili bir ağaç verir. Her yol, $j$ adımında $0$ ya da $M^jv$ ekler. (b) $n = 6$ için $2^6 = 64$ tane $\sum \epsilon_j M^j v$ toplamı, hepsi farklı. Bunlar büyük özdeğerin doğrusunun yakınındadır.
:::

::: check chk:grow-solvable
1. $G = H(\mathbb{Z})$, $\pi(p, q, r) = p$, $t = x$ ve $K$'nin $y$ üreteci için @lem:grow-milnor ispatında hangi $y_m$'yi alabilirsiniz?
2. $\lambda = \frac{3 + 4i}{5}$ neden, $\mathrm{GL}(r, \mathbb{Z})$ içindeki, bütün özdeğerlerinin modülü $1$ olan bir matrisin özdeğeri değildir?
3. $BS(1, 2)$'nin üstel büyümesi olduğunu @lem:grow-milnor ile gösterin.
:::

---
title: Kleiner teoremi
source: content/G17-geometric-group-theory/03-growth/06-grow-kleiner.md
source_hash: "bfdc344e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}^2$ üzerinde harmonik Lipschitz fonksiyonlarının boyutu $3$'tür. Bu kısım, polinom büyümeli her grupta bu boyutun sonlu olduğunu gösterir. Fikir, iki eşitsizlikle oynanan bir oyundur. Birincisi, gradyanı küçük olan bir fonksiyonun kendi ortalamasına yakın olduğunu söyler. İkincisi, harmonik bir fonksiyonun, kendisi büyük olmadan büyük bir gradyana sahip olamayacağını söyler. Sonlu bir $E \subseteq G$ kümesi üzerindeki bir toplam için $\sum_E f = \sum_{x \in E} f(x)$ yazarız.

::: lemma lem:grow-poincare (Poincaré eşitsizliği)
$R \geq 1$ bir tam sayı, $f \colon G \to \mathbb{R}$ olsun ve $m$, $f$'nin $B(R)$ üzerindeki ortalaması olsun. O zaman
$$ \sum_{B(R)} |f - m|^2 \leq 2R^2 \, \frac{b(2R)}{b(R)} \sum_{B(2R)} |\nabla f|^2 . $$ {#eq:grow-poincare}
:::

::: proof
Kareleri açarak şunu görürüz:
$$ \sum_{x \in B(R)} |f(x) - m|^2 = \frac{1}{2b(R)} \sum_{x, y \in B(R)} |f(y) - f(x)|^2 . $$
$y = xg$ yazalım. O zaman $g \in B(2R)$ olur. Böyle her $g$ için uzunluğu $k = |g| \leq 2R$ olan bir $s_1 \cdots s_k$ kelimesini sabit tutalım ve $g_i = s_1 \cdots s_i$ olsun. Cauchy ve Schwarz eşitsizliği gereğince
$$ |f(xg) - f(x)|^2 \leq k \sum_{i=1}^{k} |f(xg_{i-1}s_i) - f(xg_{i-1})|^2 \leq k \sum_{i=1}^{k} |\nabla f|^2(xg_{i-1}) . $$
$x$ ve $xg$'nin her ikisi de $B(R)$ içinde olsun. $xg_{i-1}$ noktasının $x$'e uzaklığı $i - 1$, $xg$'ye uzaklığı en çok $k - i + 1$'dir. Bu sayıların küçük olanı en çok $\frac{k}{2} \leq R$ olur, dolayısıyla $xg_{i-1} \in B(2R)$. Sabit $g$ ve $i$ için $x \mapsto xg_{i-1}$ dönüşümü birebirdir. Bu yüzden bütün bu $x$'ler üzerindeki toplam en çok $k^2 \sum_{B(2R)} |\nabla f|^2 \leq 4R^2 \sum_{B(2R)} |\nabla f|^2$ olur. $b(2R)$ tane $g$ elemanı vardır. $\frac{1}{2b(R)}$ ile çarpın.
:::

Büyüme polinom ise ve yarıçap iyiyse $b(2R)/b(R)$ çarpanı sınırlıdır. Rankı $2$ olan bir serbest grupta bu çarpan yaklaşık $3^R$'dir ve eşitsizlik pek bir şey söylemez.

::: lemma lem:grow-reverse-poincare (Harmonik fonksiyonlar için ters eşitsizlik)
$R \geq 1$ bir tam sayı ve $f \colon G \to \mathbb{R}$ harmonik olsun. O zaman
$$ \sum_{B(R)} |\nabla f|^2 \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$ {#eq:grow-reverse}
:::

::: proof
$|x| \leq R + 1$ için $\chi(x) = 1$, $|x| \geq 2R + 1$ için $\chi(x) = 0$ ve bunların arasında $\chi(x) = (2R + 1 - |x|)/R$ olsun. Bir ayrıt boyunca $\chi$ en çok $\frac1R$ kadar değişir. $x \in G$ ve $s \in S$ için $a = f(x)$, $a' = f(xs)$, $c = \chi(x)$ ve $c' = \chi(xs)$ yazalım. Çarpımları açarak şunu kontrol edin:
$$ (c'a' - ca)^2 = (a' - a)(c'^2a' - c^2a) + aa'(c' - c)^2 . $$ {#eq:grow-product-rule}
Bunu bütün $(x, s)$ ikilileri üzerinde toplarız. Bütün toplamlar sonludur. $h = \chi^2 f$ olsun. Sağdaki birinci terim şunu verir:
$$ \sum_{x, s} (f(xs) - f(x))(h(xs) - h(x)) = -2 \sum_x h(x) \sum_s (f(xs) - f(x)) = 0 . $$
Burada $(x, s)$ yerine $(xs, s^{-1})$ koyarsak $h(xs)$ içeren parça, $-h(x)$ içeren parçaya dönüşür. Son toplam da $f$ harmonik olduğu için $0$'dır. İkinci terimde ancak $x$ ve $xs$'nin her ikisi de $B(2R + 1)$ içindeyse $c' \neq c$ olabilir. $aa' \leq \frac12(a^2 + a'^2)$ ile bu terim en çok şu kadardır:
$$ \frac{1}{R^2} \sum_{\substack{x, s \\ x, xs \in B(2R + 1)}} \frac12 \big( f(x)^2 + f(xs)^2 \big) \leq \frac{|S|}{R^2} \sum_{B(2R + 1)} f^2 . $$
@eq:grow-product-rule eşitliğinin sol yanında yalnızca $x \in B(R)$ olanları tutarız. Orada $c = c' = 1$'dir, dolayısıyla $\sum_{B(R)} |\nabla f|^2$ elde ederiz.
:::

Her iki lemmayı $H(\mathbb{Z})$ içinde, $B(9)$ üzerindeki sekiz harmonik fonksiyonla denedik. Bunların beşinin küre üzerindeki değerleri rastgeleydi. Bu fonksiyonlar için @eq:grow-reverse eşitsizliğinin sol yanı hiçbir zaman sağ yanın $0.028$ katından fazla olmadı.

## Uzay sonlu boyutludur

::: theorem thm:grow-kleiner (Kleiner teoremi)
Bütün $n \geq 1$ için $b(n) \leq Cn^d$ olsun. O zaman $G$ üzerindeki harmonik Lipschitz fonksiyonları sonlu boyutlu bir vektör uzayı oluşturur. Boyut, en çok, yalnızca $d$ ve $|S|$'ye bağlı olan bir sayı kadardır.
:::

*Plan.* $W$, böyle fonksiyonlardan oluşan ve sonlu $D$ boyutuna sahip bir uzay olsun. $f \in W$ için $Q_R(f) = \sum_{B(R)} f^2$ olsun. $B(R)$'yi $N$ tane küçük yuvarla örtün (@fig:grow-covering). $f$'nin bunların her birindeki ortalaması $0$ ise iki lemma, $Q_R(f)$'yi $Q_{8R}(f)$'den çok daha küçük yapar. Bunlar yalnızca $N$ koşuldur. Bu yüzden $D$, $N$'den çok daha büyükse $W$'nin yönlerinin çoğunda $Q_{8R}$, $Q_R$'den çok daha büyüktür. Ama polinom büyüme, $Q_{8R}$'nin bütün $R$ ölçeklerinde bu kadar büyük olamayacağını söyler. Dolayısıyla $D$ en çok $2N$'dir.

::: figure fig:grow-covering {fig=g17-grow-covering width=1.0}
İspattaki örtmenin $\mathbb{Z}^2$ için, $R = 16$ ve $r = 2$ ile görünüşü. (a) Merkezleri $B(R)$ içinde olan ayrık $B(x_i, r)$ yuvarları. Aralarına böyle başka bir yuvar sığmaz. (b) $B(x_i, 2r)$ yuvarları $B(R)$'yi örter. Bir nokta bunların birkaçında birden bulunabilir ama bu sayı sınırlıdır.
:::

::: proof
*Adım 1: örtme.* $r \geq 1$ ve $R = lr$ olsun; burada $r$ ve $l \geq 4$ tam sayıdır. $B(R)$ içinde, $B(x_i, r)$ yuvarları ayrık olacak şekilde olabildiğince çok $x_1, \dots, x_N$ noktası seçin. Bu yuvarlar $B(R + r)$ içindedir, dolayısıyla $N \leq b(2R)/b(r)$. $x \in B(R)$ için $B(x, r)$ yuvarı bir $B(x_i, r)$ ile kesişir, dolayısıyla $x \in B(x_i, 2r)$. Demek ki $B(x_i, 2r)$ yuvarları $B(R)$'yi örter. $x$, $q$ farklı $i$ için $B(x_i, 4r)$ içindeyse $q$ tane ayrık $B(x_i, r)$ yuvarı $B(x, 5r)$ içindedir. Dolayısıyla $q \leq b(5r)/b(r)$.

$f$ harmonik ve her $B(x_i, 2r)$ üzerindeki ortalaması $0$ olsun; $K_1 \geq b(8r)/b(r)$ olsun. Grup izometrilerle etki eder, bu yüzden @lem:grow-poincare, $x_i$ merkezli yuvarlar için de geçerlidir. $2r$ yarıçapıyla şunu elde ederiz:
$$ Q_R(f) \leq \sum_{i=1}^{N} \sum_{B(x_i, 2r)} f^2 \leq \sum_{i=1}^{N} 8r^2 K_1 \sum_{B(x_i, 4r)} |\nabla f|^2 \leq 8r^2 K_1^2 \sum_{B(2R)} |\nabla f|^2 , $$
çünkü $B(x_i, 4r) \subseteq B(R + 4r) \subseteq B(2R)$ olur ve her nokta en çok $K_1$ kez sayılır. $2R$ yarıçapıyla @lem:grow-reverse-poincare gereğince ve $4R + 1 \leq 8R$ olduğundan
$$ Q_R(f) \leq 8r^2 K_1^2 \cdot \frac{|S|}{4R^2} \, Q_{8R}(f) = \frac{2 K_1^2 |S|}{l^2} \, Q_{8R}(f) . $$ {#eq:grow-small-form}

*Adım 2: sabitler.* $C$'yi büyütebilir ve $C \geq 1$ kabul edebiliriz. Şöyle olsun:
$$ K_1 = 2^{12(d+1)} , \qquad K_3 = 2^{12(d+3)} , \qquad l = 2^a , \qquad K_2 = 2^{4(a+1)(d+1)} , $$
burada $a \geq 2$, $2K_1^2|S| \, l^{-2} \leq K_3^{-2}$ koşulunu sağlayan en küçük tam sayıdır. Bütün bu sayılar yalnızca $d$ ve $|S|$'ye bağlıdır. Harmonik Lipschitz fonksiyonlarından oluşan, sonlu $D$ boyutlu her $W$ uzayı için $D \leq 2K_2$ olduğunu gösteririz. O zaman bütün uzayın boyutu en çok $2K_2$'dir.

*Adım 3: iyi ölçekler.* $W$ üzerindeki $Q_R$ kuadratik formları $R$ ile büyür. $\{ f \in W : Q_R(f) = 0 \}$ uzayları $R$ ile küçülür ve yalnızca $f = 0$ bunların hepsinde bulunur. Dolayısıyla öyle bir $j_0$ vardır ki $R \geq 2^{j_0}$ için $Q_R$, $W$ üzerinde pozitif tanımlıdır. $W$'nin bir tabanını sabit tutalım ve $R \geq 2^{j_0}$ için $h(R) > 0$, $Q_R$'nin matrisinin determinantı olsun. $j \geq j_0$ için şöyle olsun:
$$ u_j = \log_2 b(2^j) , \qquad v_j = \frac1D \log_2 h(2^j) . $$
Her iki dizi de azalmayandır. $u_j$ için $u_j \leq dj + \log_2 C$ olur. Tabanın fonksiyonları, bir $c$ ile $|f(x)| \leq c(1 + |x|)$ koşulunu sağlar. Bu yüzden $Q_R$'nin matrisinin elemanları en çok $c^2(1 + R)^2 b(R)$ olur ve $h(R) \leq D! \, \big( c^2 (1 + R)^2 b(R) \big)^D$. Dolayısıyla $j$'ye bağlı olmayan bir $c'$ ile $v_j \leq (d + 2)j + c'$ olur.

$w_j$, $w_j \leq ej + c''$ koşulunu sağlayan azalmayan bir dizi olsun. $p \geq 1$ ve $n$ tam sayıları için $w_{j+p} - w_j$ farklarının $j_0 \leq j < j_0 + n$ üzerindeki toplamı en çok $p(w_{j_0+n+p} - w_{j_0})$ olur, çünkü bu toplam $p$ tane teleskopik toplama ayrılır. Bu da en çok $pen$ artı bir sabittir. Bu yüzden büyük $n$ için, bu $j$'ler arasında $w_{j+p} - w_j > 4p(e + 1)$ olanların oranı $\frac14$ değerinden küçüktür. Bunu üç kez kullanırız.

- $u_{j+3} - u_j \leq 12(d + 1)$, dolayısıyla $r = 2^j$ için $b(8r) \leq K_1 b(r)$.
- $u_{j+a+1} - u_j \leq 4(a + 1)(d + 1)$, dolayısıyla $R = 2^a r$ için $N \leq b(2R)/b(r) \leq K_2$.
- $v_{j+a+3} - v_{j+a} \leq 12(d + 3)$, dolayısıyla $h(8R) \leq K_3^D \, h(R)$.

Bu üçünün her biri, $j$'lerin dörtte birinden azında başarısız olur (sonuncusu için $j_0$'ı $a$ kadar kaydırın). Dolayısıyla üçünü birden sağlayan bir $j \geq j_0$ vardır. Bu $j$'yi sabit tutalım.

*Adım 4: determinantların karşılaştırılması.* $W$'nin, $Q_{8R}$ için ortonormal ve $Q_R$ için ortogonal olan bir $e_1, \dots, e_D$ tabanını seçin ve $\lambda_i = Q_R(e_i)$ olsun. O zaman $0 < \lambda_i \leq 1$ ve
$$ \lambda_1 \lambda_2 \cdots \lambda_D = \frac{h(R)}{h(8R)} \geq K_3^{-D} . $$
$E$, $\lambda_i > K_3^{-2}$ olan $e_i$'lerin germesi olsun. $E$ içindeki $f \neq 0$ için $Q_R(f) > K_3^{-2} Q_{8R}(f)$ olur. $W_0$, $N$ tane $B(x_i, 2r)$ yuvarının her birindeki ortalaması $0$ olan $f \in W$ fonksiyonlarının uzayı olsun. @eq:grow-small-form eşitsizliği ve $a$'nın seçimi gereğince $W_0$ üzerinde $Q_R(f) \leq K_3^{-2} Q_{8R}(f)$ olur. Dolayısıyla $E \cap W_0 = 0$. $W_0$'ın koboyutu en çok $N$'dir, bu yüzden $\dim E \leq N$. $D > N$ ise $\lambda_i$'lerin en az $D - N$ tanesi en çok $K_3^{-2}$ olur. O zaman $K_3^{-D} \leq K_3^{-2(D - N)}$, dolayısıyla $D \geq 2(D - N)$ olur ve bu $D \leq 2N$ demektir. Her durumda $D \leq 2N \leq 2K_2$.
:::

Grubun büyümesinin işe karıştığı yerlere bakın. Büyüme, yuvarlar için iyi ölçekleri verir ve determinantı sınırlar. Harmonik fonksiyonlar yalnızca @eq:grow-reverse eşitsizliğiyle ve $|f(x)| \leq c(1 + |x|)$ sınırıyla işe karışır. Bu sınırın yerine $c(1 + |x|)^k$ konursa aynı ispat işler. Dolayısıyla verilen bir polinom büyümeye sahip harmonik fonksiyonların boyutu da sonludur.

Sınır, gerçek değerden çok uzaktır. $d = 2$ ve $|S| = 4$ ile $\mathbb{Z}^2$ için sınır $2^{1189}$, boyut ise $3$'tür. Bize yalnızca boyutun sonlu olması gerekir.

::: check chk:grow-kleiner
1. $G = \mathbb{Z}$, $S = \{ \pm 1 \}$, $f(x) = x$ ve $R = 1$ için @eq:grow-poincare eşitsizliğinin her iki yanını hesaplayın.
2. $\mathbb{Z}$ üzerinde, @eq:grow-reverse eşitsizliğinin geçerli olmadığı bir fonksiyon bulun. Bu neden bir çelişki değildir?
3. Bütün $n$ için $b(n) \leq Cn^d$ olduğunu biliyoruz. Bu, neden her $r$ için $b(8r)/b(r)$ oranına bir sınır vermez?
:::

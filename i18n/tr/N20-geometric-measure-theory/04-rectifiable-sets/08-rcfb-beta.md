---
title: Bir küme her ölçekte ne kadar düzdür?
source: content/N20-geometric-measure-theory/04-rectifiable-sets/08-rcfb-beta.md
source_hash: "985f6e62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Teğet düzlemler bir kümeyi $r \to 0$ limitinde betimler. Bu kısımda düzlüğü her ölçekte ölçeriz ve bütün ölçekler üzerinden toplarız. $\mathbb{R}^n$'nin $k \in \mathbb{Z}$ düzeyindeki *dyadik küpleri*, $i \in \mathbb{Z}$ olmak üzere $[i 2^{-k}, (i + 1) 2^{-k})$ aralıklarının çarpımlarıdır. Bir $Q$ dyadik küpü için $\ell(Q) = 2^{-k}$ onun kenarı olsun, $3Q$ da $Q$'nun ve onun aynı düzeydeki $3^n - 1$ komşusunun birleşimi olsun.

::: definition def:rcfb-beta (Beta sayıları)
$E \subset \mathbb{R}^n$ olsun ve $Q$ bir dyadik küp olsun. $E$'nin $Q$ içindeki **beta sayısı** (beta number) şudur:
$$ \beta_E(Q) = \frac{1}{\ell(Q)} \, \inf_{\Lambda} \, \sup_{y \in E \cap 3Q} \operatorname{dist}(y, \Lambda) , $$ {#eq:rcfb-beta}
burada $\Lambda$ bütün doğruları tarar ve $E \cap 3Q$ boş ise $\beta_E(Q) = 0$ olur.
:::

Buna göre $2 \beta_E(Q) \ell(Q)$, @fig:rcfb-beta ile gösterildiği gibi, $E \cap 3Q$ kümesini içeren en ince şeridin ya da tüpün genişliğidir. $E$ ve $Q$ birlikte büyütülürse bu sayı değişmez. $3$ çarpanının nedeni, bir kümenin bir küpün sınırında durabilmesidir.

::: figure fig:rcfb-beta {fig=n20-rcfb-beta width=0.9}
Bir eğri üzerinde farklı büyüklüklerde üç $Q$ dyadik karesi; her biri $3Q$ karesiyle ve eğrinin $3Q$ içindeki kısmını içeren en ince şeritle birlikte. En küçük karenin şeridi, karesine oranla daha incedir.
:::

::: theorem thm:rcfb-jones (Jones, Okikiolu)
Sınırlı bir $E \subset \mathbb{R}^n$ kümesi, ancak ve ancak şu koşul sağlanıyorsa sonlu uzunluklu bir kontinuumun alt kümesidir:
$$ \beta^2(E) = \sum_Q \beta_E(Q)^2 \, \ell(Q) < \infty , $$ {#eq:rcfb-jones}
burada $Q$ bütün dyadik küpleri tarar. Öyle bir $C = C(n)$ sabiti vardır ki her $\Gamma \supset E$ kontinuumu $\operatorname{diam} E + \beta^2(E) \le C \, \mathcal{H}^1(\Gamma)$ eşitsizliğini sağlar ve en az bir $\Gamma \supset E$ kontinuumu için $\mathcal{H}^1(\Gamma) \le C (\operatorname{diam} E + \beta^2(E))$ olur.
:::

Bu teoremi ispatsız veriyoruz ve sonraki hiçbir ispat onu kullanmaz. Peter Jones teoremi düzlemde ispatladı [@jones1990], Kate Okikiolu ise $\mathbb{R}^n$'de bir yarısını ispatladı [@okikiolu1992]. @thm:rcfb-continua gereğince sonlu uzunluklu kontinuumlar, $\gamma$ Lipschitz olmak üzere $\gamma([0, 1])$ kümeleridir. $\beta$'nın karesi Pisagor teoreminden gelir. Uzunluğu $\ell$ olan bir doğru parçasından $\beta \ell$ uzaklığı kadar ayrılan bir yol, doğru parçasından yaklaşık $\beta^2 \ell$ kadar uzundur.

Büyük küplerin hiçbir zaman önemi yoktur. $\ell(Q) \ge \operatorname{diam} E$ ise $\beta_E(Q) \le \operatorname{diam} E / \ell(Q)$ olur ve her düzeyde en çok $5^n$ küp için $E \cap 3Q \ne \emptyset$ sağlanır. Bu yüzden bu düzeyler birlikte sonlu bir toplam verir. Belirleyici olan küçük küplerdir.

::: example ex:rcfb-beta-circle (Birim çember)
$k \ge 0$ olmak üzere $\ell(Q) = 2^{-k}$ olsun ve $x$, çemberin $3Q$ içindeki bir noktası olsun. Çemberin bir $y$ noktasının $x$'teki teğete uzaklığı $\frac12 |y - x|^2$'dir. $3Q$ içinde $|y - x| \le 3\sqrt2 \cdot 2^{-k}$ olur. Dolayısıyla $\beta(Q) \le 9 \cdot 2^{-k}$. Çember, çapları en çok $2^{-k}$ olan $7 \cdot 2^k$ yayın birleşimidir ve her yay, bu düzeydeki en çok $25$ tane $Q$ karesi için $3Q$ ile kesişir. Böylece $k$ düzeyindeki kareler en çok şu kadar verir:
$$ 7 \cdot 2^k \cdot 25 \cdot (9 \cdot 2^{-k})^2 \cdot 2^{-k} = 14175 \cdot 4^{-k} . $$
$k$ üzerinden toplam, teoremin gerektirdiği gibi sonludur.
:::

::: example ex:rcfb-beta-koch (Koch eğrisi ve dört köşeli küme)
$K$, $[0, 1]$ üzerindeki Koch eğrisi olsun. Bu eğri, tabanı $1$ ve yüksekliği $\frac{\sqrt3}{6}$ olan bir üçgenin köşelerini içerir. $\frac{\sqrt3}{6}$'dan dar olan hiçbir şerit bu üçgeni içermez. $\ell = 2^{-k} \le 1$ olsun ve $j$'yi $3^{-j} \le \ell < 3^{1-j}$ olacak şekilde seçelim. $k$ düzeyindeki $Q$, $K$ ile kesişiyorsa $3Q$, $K$'nin çapı $3^{-j}$ olan bir kopyasını içerir. Dolayısıyla şunu elde ederiz:
$$ \beta_K(Q) \ge \frac{1}{\ell} \cdot \frac12 \cdot \frac{\sqrt3}{6} \cdot 3^{-j} > \frac{\sqrt3}{36} . $$
$K$ eğrisi $(0, 0)$ noktasını $(1, 0)$ noktasına birleştirir, bu yüzden $k$ düzeyindeki en az $2^k$ kare onunla kesişir. Her düzey en az $\frac{3}{36^2} = \frac{1}{432}$ verir ve @eq:rcfb-jones içindeki toplam ıraksar. Eğrinin, $K$'nin bir kopyasını içeren hiçbir sınırlı parçası sonlu uzunluklu bir kontinuum üzerinde bulunmaz.

$F$ kümesi için $F_k$ aşamasının, kenarı $4^{-k}$ olan $4^k$ karesini alalım. Aynı köşelere sahip $Q$ dyadik karesi için $3Q$ dört köşeyi içerir ve bu köşeler $F$'ye aittir. Dolayısıyla @fig:rcfb-corner ile ilgili açıklama gereğince $\beta_F(Q) \ge \frac12$ olur. Bu kareler, $4^{-k}$ ölçeklerinin her birinde en az $4^k \cdot \frac14 \cdot 4^{-k} = \frac14$ verir. Böylece $F$'nin uzunluğu sonlu olduğu hâlde toplam yine ıraksar.
:::

::: example ex:rcfb-beta-polygon (Bir çokgen)
$E$ bir çokgen, yani sonlu sayıda doğru parçasından oluşan ve kendini kesmeyen kapalı bir yol olsun. $3Q$ yalnızca bir kenarla kesişiyorsa $\beta_E(Q) = 0$ olur. $\alpha$, çokgenin açılarının $\sin$ değerlerinin en küçüğü olsun; burada geniş bir açı $1$ olarak sayılır. Küçük $\ell(Q)$ için $3Q$ karesi, ortak köşesi olmayan iki kenarla birden kesişemez. Ortak köşesi $v$ olan iki kenarla kesişiyorsa $3Q$, $v$ çevresindeki $\frac{6\sqrt2}{\alpha} \ell(Q)$ yarıçaplı diskin içinde kalır. Bu yüzden her düzeyde $\beta_E(Q) > 0$ olan karelerin sayısının, yalnızca $\alpha$'ya ve köşe sayısına bağlı bir sınırı vardır. Her $\beta_E(Q)$ en çok $\frac32 \sqrt2$'dir. Dolayısıyla kenarı $\ell$ olan düzey en çok $C\ell$ verir ve toplam sonludur. Bir açı küçülürse $C$ sabiti büyür.
:::

## İntegral biçimleri

@def:rcfb-beta ile tanımlanan beta sayıları $E$'nin her noktasını, sıfır ölçülü bir kümenin noktalarını da görür. Sıfır ölçülü kümeler farkıyla doğrultulabilirlik için ortalamalar alınır. $\mathbb{R}^n$ üzerindeki bir $\mu$ Radon ölçüsü için şöyle tanımlayalım:
$$ \beta_{\mu,2}(x, r) = \inf_\Lambda \Big( r^{-m} \int_{B(x, r)} \Big( \frac{\operatorname{dist}(y, \Lambda)}{r} \Big)^2 d\mu(y) \Big)^{1/2} , $$ {#eq:rcfb-beta-mean}
burada $\Lambda$, boyutu $m$ olan bütün afin düzlemleri tarar. Sonraki iki teorem de ispatsız verilmiştir.

::: theorem thm:rcfb-azzam-tolsa (Azzam, Tolsa)
$E \subset \mathbb{R}^n$, $\mathcal{H}^m$-ölçülebilir ve $\mathcal{H}^m(E) < \infty$ olsun; $\mu = \mathcal{H}^m \llcorner E$ olsun. Bu durumda $E$, ancak ve ancak şu koşul sağlanıyorsa $m$-doğrultulabilirdir:
$$ \int_0^1 \beta_{\mu,2}(x, r)^2 \, \frac{dr}{r} < \infty \qquad \text{şunlar için: } \mathcal{H}^m\text{-hemen her } x \in E . $$
:::

[@azzamtolsa2015] makalesi, integralin sonlu olmasının doğrultulabilirliği gerektirdiğini gösterir. Öbür yarı, birinci kesimdedir [@tolsa2015].

Guy David ile Stephen Semmes'in nicel teorisi, bütün noktalarda ve ölçeklerde aynı sabitleri ister. Bir $\mu$ Radon ölçüsü şu koşulu sağlıyorsa ona *$m$-düzenli* denir: Öyle bir $c \ge 1$ sabiti vardır ki bütün $x \in \operatorname{spt} \mu$ ve $0 < r < \operatorname{diam}(\operatorname{spt} \mu)$ için $c^{-1} r^m \le \mu(B(x, r)) \le c \, r^m$ olur. Aşağıdaki koşulu sağlayan $\lambda, M > 0$ sayıları varsa ona *düzgün doğrultulabilir* denir. Böyle her yuvar için, $\mathbb{R}^m$'nin $B(0, r)$ yuvarından $\mathbb{R}^n$'ye giden, Lipschitz sabiti $M$ olan ve $\mu(B(x, r) \cap f(B(0, r))) \ge \lambda r^m$ eşitsizliğini sağlayan bir $f$ dönüşümü vardır.

::: theorem thm:rcfb-david-semmes (David, Semmes)
$m$-düzenli bir $\mu$ ölçüsü, ancak ve ancak şu koşul sağlanıyorsa düzgün doğrultulabilirdir: Öyle bir $c$ sabiti vardır ki bütün $x \in \operatorname{spt} \mu$ ve bütün $0 < r < \operatorname{diam}(\operatorname{spt} \mu)$ için şu sağlanır:
$$ \int_{B(x, r)} \int_0^r \beta_{\mu,2}(y, t)^2 \, \frac{dt}{t} \, d\mu(y) \le c \, r^m . $$
:::

[@davidsemmes1993] kitabı, teoriyi başka birçok denk koşulla birlikte içerir.

::: check chk:rcfb-beta
1. Hangi $E$ kümeleri için her $Q$ dyadik küpünde $\beta_E(Q) = 0$ olur?
2. $E$ sonlu bir küme olsun. @eq:rcfb-jones içindeki toplam neden sonludur?
3. $E = \mathbb{Q} \cap [0, 1]$, düzlemdeki eksenin bir alt kümesi olarak, $(0, 1)$ noktasıyla birlikte alınsın. $\beta^2(E)$ sonlu mudur?
:::

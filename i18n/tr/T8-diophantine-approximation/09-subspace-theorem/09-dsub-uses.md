---
title: Kullanımlar
source: content/T8-diophantine-approximation/09-subspace-theorem/09-dsub-uses.md
source_hash: "e894f973"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:dsub-uses bu kısmın sonuçlarını ve teoremi kullanan bölümleri gösteriyor.

::: figure fig:dsub-uses {fig=t8-dsub-uses width=0.9}
Alt uzay teoremine dayanan sonuçlar. Düz çizgili kutular bu bölümün ispatladığı $n = 3$ durumuna, kesikli çizgili kutular ise ispatsız ifade edilen kısımlara dayanır.
:::

## Norm formları

$K = \mathbb{Q}(\alpha, \beta)$, derecesi $d$ olan bir sayı cismi olsun ve $1, \alpha, \beta$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. $\sigma_1, \dots, \sigma_d$, $K$'nin $\mathbb{C}$ içine gömmeleri olsun; $L(x) = x_1 + \alpha x_2 + \beta x_3$ ve $L^{(j)}(x) = x_1 + \sigma_j(\alpha)x_2 + \sigma_j(\beta)x_3$ olsun. *Norm formu* şudur:
$$ N(x) = L^{(1)}(x)\cdots L^{(d)}(x) = N_{K/\mathbb{Q}}(L(x)) , $$
bu, rasyonel katsayılı bir formdur. $m \in \mathbb{Q}$, $m \neq 0$ olmak üzere $x \in \mathbb{Z}^3$ için $N(x) = m$ denklemine **norm formu denklemi** (norm form equation) denir. $L$, $\mathbb{Q}^3$ üzerinde birebir olduğundan, $x \neq 0$ için $N(x) \neq 0$ olur.

::: corollary cor:dsub-norm-form (Üç değişkenli norm formu denklemleri) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
$d \geq 4$ olsun ve $L^{(j)}$ formlarından herhangi üçünün doğrusal bağımsız olduğunu varsayalım. O zaman $N(x) = m$ denkleminin çözümleri sonlu sayıda düzlemin içindedir. $d \geq 5$ ise çözümler sonlu sayıdadır. $d = 4$ ise çözümlerin sonlu sayıda olanı dışında hepsi, her birinin üzerinde $N$'nin bir sabit ile bir ikili kuadratik formun karesinin çarpımı olduğu sonlu sayıda düzlemin içindedir.
:::

::: proof
*Düzlemler.* Öyle bir $c > 0$ vardır ki formlardan herhangi üçü $\max(\lvert L^{(i)}(x)\rvert, \lvert L^{(j)}(x)\rvert, \lvert L^{(k)}(x)\rvert) \geq c\lvert x\rvert$ eşitsizliğini sağlar. $x$ bir çözüm olsun ve $L^{(i)}, L^{(j)}, L^{(k)}$, $x$'te en küçük değerleri alan üç form olsun. Diğer bütün değerler en az $c\lvert x\rvert$ olduğundan, büyük $\lvert x\rvert$ için şu geçerlidir:
$$ \lvert L^{(i)}(x)L^{(j)}(x)L^{(k)}(x)\rvert \leq \lvert m\rvert(c\lvert x\rvert)^{3-d} < \lvert x\rvert^{-1/2} $$
Sonlu sayıdaki üçlülerin her biri için @thm:dsub-three, @rem:dsub-complex ile birlikte, bu $x$'leri sonlu sayıda öz alt uzaya yerleştirir. Bunların her biri bir düzlemin içindedir.

*Doğrular.* İlkel bir $t$ ile verilen bir $\mathbb{Q}t$ doğrusu üzerinde $N(kt) = k^dN(t)$ olur, dolayısıyla en çok iki $k$ tam sayısı bir çözüm verir.

*Bir düzlem.* $T$ bir düzlem, $t_1, t_2$, $T \cap \mathbb{Z}^3$ kafesinin bir tabanı ve $\gamma = L(t_2)/L(t_1) \in K$ olsun. O zaman $L(at_1 + bt_2) = L(t_1)(a + b\gamma)$ ve $\gamma \notin \mathbb{Q}$ olur. $e = [K : \mathbb{Q}(\gamma)]$ ve $f = d/e$ olsun. $T$ üzerinde $L^{(j)}$ formu $\sigma_j(L(t_1))(a + b\sigma_j(\gamma))$ olur. Bu kısıtlamalardan ikisi, ancak ve ancak karşılık gelen $\sigma_j(\gamma)$ değerleri aynı ise orantılıdır ve her $\sigma_j(\gamma)$ değeri $e$ tane $j$ indisi için ortaya çıkar. Orantılı üç kısıtlama, bağımlı üç formdan gelirdi, çünkü $T$ üzerinde sıfır olan formlar $1$ boyutlu bir uzay oluşturur. Demek ki $e \leq 2$ olur ve şu geçerlidir:
$$ N(at_1 + bt_2) = N(L(t_1))\,g(a, b)^e , \qquad g(a, b) = N_{\mathbb{Q}(\gamma)/\mathbb{Q}}(a + b\gamma) , $$
burada $g$, derecesi $f$ olan bir ikili formdur ve ikişer ikişer orantılı olmayan $f$ formun çarpımıdır.

$f \geq 3$ ise ilk adımın yöntemi $T$ içinde işler. Bu $f$ formdan herhangi ikisinin maksimumu en az $c'\lvert(a, b)\rvert$ olur ve $g(a, b)$ en çok iki değer alır. Dolayısıyla en küçük form en çok $C\lvert(a, b)\rvert^{1-f}$ olur ve onun başka herhangi bir formla çarpımı, büyük $\lvert(a, b)\rvert$ için $\lvert(a, b)\rvert^{-1/2}$ değerinden küçüktür. @prop:dsub-two gereğince, @rem:dsub-complex ile birlikte, $T$ içindeki çözümler sonlu sayıda doğrunun üzerindedir, dolayısıyla sonlu sayıdadır.

$d \geq 5$ ise bütün durumlarda $f \geq 3$ olur: $d = 5$ olması $e = 1$ olmasını zorunlu kılar ve $d \geq 6$ olması $f \geq d/2 \geq 3$ verir. $d = 4$ ise $e = 1$ olan düzlemler sonlu sayıda çözüm içerir, diğerlerinde ise $f = 2$ ve $N = N(L(t_1))g^2$ olur.
:::

$L = x + y\sqrt2 + z\sqrt3$ için dört $x \pm \sqrt2\,y \pm \sqrt3\,z$ formu varsayımı sağlar: her üçlünün determinantı $\pm4\sqrt6$'dır. $z = 0$ üzerinde $\gamma = \sqrt2$, $e = 2$ ve $N = (x^2 - 2y^2)^2$ olur. Dolayısıyla $(3, 2, 0)$, $(17, 12, 0)$ noktalarında ve Pell denkleminin bütün çözümlerinde $N = 1$ olur. $y = 0$ ve $x = 0$ düzlemleri de $(2, 0, 1)$ ve $(0, 1, 1)$ noktalarıyla aynı şekilde davranır.

::: example ex:dsub-cube-root (Üçüncü derece)
$\theta = \sqrt[3]2$ ve $L = x + \theta y + \theta^2z$ olsun; o zaman $d = 3$ olur ve sonuç uygulanamaz. Norm formu $x^3 + 2y^3 + 4z^3 - 6xyz$ olur ve $(1, 1, 1)$ noktasında değeri $1$'dir. Dolayısıyla $\varepsilon = 1 + \theta + \theta^2$ bir tersinir elemandır ve kuvvetleri $N(x) = 1$ denkleminin $(5, 4, 3)$, $(19, 15, 12)$, $(73, 58, 46)$, $\dots$ çözümlerini verir. Bunlar hiçbir sonlu düzlem kümesinin içinde değildir. Gerçekten, $\varepsilon$'un diğer iki eşleniğinin mutlak değeri $\varepsilon^{-1/2} < 1$'dir. Dolayısıyla $a \in \mathbb{Z}^3$, $a \neq 0$ için $a \cdot x$ değeri, $\varepsilon^k$'nin noktasında $\varepsilon^k(\frac{a_1}3 + \frac{a_2\theta^2}6 + \frac{a_3\theta}6) + O(1)$ olur; buradaki parantez $0$ değildir ve bu değer yalnızca sonlu sayıda $k$ için $0$ olur.
:::

## Cebirsel sayıların basamakları

$b \geq 2$ ve $0 < \xi < 1$ olsun; $\xi$'nin $b$ tabanındaki basamakları $0.a_1a_2a_3\ldots$ olsun. $p(n)$, uzunluğu $n$ olan farklı $a_{k+1}\cdots a_{k+n}$ bloklarının sayısı olsun. Rasyonel bir sayı için $p(n)$ sınırlıdır. Her irrasyonel cebirsel $\xi$ için $p(n) = b^n$ olduğuna inanılır, ama 2026-12-25 tarihinde, bildiğimiz hakemli literatürde, bu böyle hiçbir sayı için ispatlanmış değildir.

::: theorem thm:dsub-adamczewski-bugeaud (Adamczewski ve Bugeaud) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
$\xi$ cebirsel ve irrasyonel ise $p(n)/n \to \infty$ olur.
:::

Buna **Adamczewski ve Bugeaud teoremi** (theorem of Adamczewski and Bugeaud) denir [@adamczewskibugeaud2007]. @thm:dsub-p-adic sonucunu kullanan adımı ispatlayacağız. Gerçek bir $w > 1$ ile verilen $UV^w$ kelimesi, $U$ ve ardından $V$'nin $\lfloor w\rfloor$ kopyası ile $V$'nin ilk $\lceil(w - \lfloor w\rfloor)\lvert V\rvert\rceil$ harfidir. Onların kombinatoryal lemması [@adamczewskibugeaud2007] şunu söyler. $\xi$ irrasyonel olsun ve sonsuz sayıda $n$ için $p(n) \leq \kappa n$ olsun. O zaman öyle $w > 1$ ve $C$ vardır ki $\xi$'nin basamakları, $\lvert V\rvert \to \infty$ ve $\lvert U\rvert \leq C\lvert V\rvert$ olacak şekilde, sonsuz sayıda kelime ikilisi için $UV^w$ ile başlar.

::: proposition prop:dsub-repetitions (Başlangıca yakın yinelenen bloklar) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
$\xi$ irrasyonel, $w > 1$ ve $C \geq 0$ olsun. $\xi$'nin basamakları, $\lvert V\rvert \to \infty$ ve $\lvert U\rvert \leq C\lvert V\rvert$ olacak şekilde, sonsuz sayıda ikili için $UV^w$ ile başlıyorsa $\xi$ aşkındır.
:::

::: proof
$r = \lvert U\rvert$ ve $s = \lvert V\rvert$ olsun. Basamakları $UVVV\ldots$ olan $\rho$ sayısı, bir $p$ tam sayısı ile $p/(b^{r+s} - b^r)$ biçimindedir ve $\xi$ ile $\rho$'nun en az ilk $r + ws$ basamağı ortaktır. Dolayısıyla şu geçerlidir:
$$ \bigl\lvert(b^{r+s} - b^r)\xi - p\bigr\rvert \leq b^{r+s}\,b^{-r-ws} = b^{-(w-1)s} . $$
$K = \mathbb{Q}$, $S = \{\infty\}\cup\{\ell : \ell \mid b\}$ ve $x = (b^{r+s}, b^r, p)$ alalım. $\infty$ yerinde $x_1$, $x_2$ ve $\xi x_1 - \xi x_2 - x_3$ formlarını, her $\ell \mid b$ asalında ise $x_1$, $x_2$, $x_3$ formlarını alalım. Her sistem bağımsızdır. $\lvert p\rvert_\ell \leq 1$ ve $\prod_{\ell\mid b}\lvert b\rvert_\ell = b^{-1}$ olduğundan, @eq:dsub-p-adic içindeki çarpım en çok şu kadardır:
$$ b^{r+s}\,b^r\,b^{-(w-1)s}\cdot b^{-(r+s)}b^{-r} = b^{-(w-1)s} . $$
Ayrıca $H(x) \leq \lvert x\rvert \leq b^{r+s} \leq b^{(C+1)s}$ olur, dolayısıyla çarpım, $\delta = (w-1)/(2(C+1))$ olmak üzere $H(x)^{-\delta}$ değerinden küçüktür. $\xi$ cebirsel olsaydı, @thm:dsub-p-adic bu noktaların sonsuz sayıda olanını bir $z_1x_1 + z_2x_2 + z_3x_3 = 0$ düzlemine yerleştirirdi. $b^{r+s}$ ile bölelim ve $s \to \infty$ alalım. $p/b^{r+s} \to \xi$ olduğundan $z_1 + z_3\xi = 0$ elde ederiz, dolayısıyla $z_1 = z_3 = 0$ ve ardından $z_2 = 0$ olur. Bu bir çelişkidir.
:::

Bu, kombinatoryal lemma ile birlikte @thm:dsub-adamczewski-bugeaud ifadesini ispatlar.

::: example ex:dsub-thue-morse (Thue-Morse sayısı)
$\mu$, kelimeler üzerinde $0 \mapsto 01$, $1 \mapsto 10$ dönüşümü ve $t = 0110100110010110\ldots$ Thue-Morse dizisi olsun; o zaman $\mu(t) = t$ olur. $2$ tabanında $\xi = 0.0110100110\ldots$ olsun, yani $\xi = 0.41245\ldots$. $t$, $0110$ ile başladığından ve $\mu^j(t) = t$ olduğundan, $t$ dizisi $\mu^j(0)\mu^j(1)\mu^j(1)$ ile başlar. Bu, $\lvert U\rvert = \lvert V\rvert = 2^j$ olan bir $UV^2$ kelimesidir. Aşağıda $\xi$'nin irrasyonel olduğunu gösteriyoruz, dolayısıyla $w = 2$, $C = 1$ ile @prop:dsub-repetitions, $\xi$'nin aşkın olduğunu gösterir.

Burada $t_{2n} = t_n$ ve $t_{2n+1} = 1 - t_n$ olur. $P$, bir yerden sonra geçerli olan en küçük periyot olsun. $P = 2Q$ ise büyük $n$ için $t_n = t_{2n+2Q} = t_{n+Q}$ olur ve bu, $P$'nin seçimiyle çelişir. $P = 2Q + 1$ ise $t_{2n+1+P} = t_{2n+1}$ ve $t_{2n+P} = t_{2n}$ eşitlikleri, büyük $n$ için $t_{n+Q+1} = 1 - t_n = t_{n+Q}$ verir. Dolayısıyla $t$ bir yerden sonra sabittir ve bu, $t_{2n+1} = 1 - t_{2n}$ ile çelişir.
:::

## İndirgeme bağıntılarının bölümleri

Corvaja ve Zannier [@corvajazannier2002], iki doğrusal indirgeme bağıntısının, sonsuz sayıda $n$ için sonlu üreteçli bir halkada değer alan bir $F(n)/G(n)$ bölümünü inceledi. Bir *doğrusal indirgeme bağıntısında* her terim, kendinden önceki sabit sayıda terimin sabit bir doğrusal bileşimidir. Kökler üzerindeki bir koşul altında, bu bölümün bir polinom çarpanı farkıyla bir doğrusal indirgeme bağıntısıyla aynı olduğunu ispatladılar. Özel bir durum şöyledir.

::: theorem thm:dsub-corvaja-zannier (Corvaja ve Zannier) {lean="none: rests on the p-adic subspace theorem, which is not in Mathlib"}
$a, b \geq 2$ tam sayılar olsun. Sonsuz sayıda $n \geq 1$ için $a^n - 1$, $b^n - 1$ sayısını bölüyorsa $b$, $a$'nın bir kuvvetidir.
:::

Onların ispatı @thm:dsub-p-adic sonucunu, $\infty$ yeri ve $ab$'yi bölen asallar ile, $(b^n - 1)\sum_{k\geq1}a^{-kn}$ açılımına uygular.

::: check chk:dsub-uses
1. @ex:dsub-cube-root içindeki norm formu için $N(5, 4, 3)$ değerini hesaplayın.
2. @cor:dsub-norm-form ispatında $d = 5$ olması neden $e = 1$ olmasını zorunlu kılar?
3. $2$ tabanındaki $\xi = 0.\overline{01}$ sayısını kesir olarak yazın ve @prop:dsub-repetitions önermesinin ona neden uygulanamadığını söyleyin.
:::

---
title: Seri, bir integral ve 1'deki değer
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/02-hygf-series.md
source_hash: "f4ebf642"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:hygf-gauss (Hipergeometrik fonksiyon) {lean="none: Mathlib has the function as ordinaryHypergeometric; the tie comes with the Lean file of the volume"}
$a, b, c \in \mathbb{C}$ olsun ve $c$, $\{0, -1, -2, \dots\}$ içinde olmasın. $|z| < 1$ için parametreleri $a$, $b$, $c$ olan **hipergeometrik fonksiyon** (hypergeometric function) şudur:
$$ F(a, b; c; z) = \sum_{n=0}^{\infty} \frac{(a)_n (b)_n}{(c)_n \, n!} \, z^n = 1 + \frac{ab}{c} \, z + \frac{a (a + 1) \, b (b + 1)}{c (c + 1) \cdot 2} \, z^2 + \cdots . $$ {#eq:hygf-gauss}
:::

$c$ üzerindeki koşul, hiçbir paydanın 0 olmadığını söyler. Birçok kitap, üstte iki ve altta bir parametre için, $F$ yerine ${}_2F_1$ yazar. $u_n$, $z^n$'nin katsayısı olsun. $\frac{u_{n+1}}{u_n} = \frac{(n + a)(n + b)}{(n + c)(n + 1)}$ oranı 1'e yakınsar. Demek ki yakınsaklık yarıçapı 1'dir; bunun bir istisnası vardır. $a$ ya da $b$, $0, -1, -2, \dots$ sayılarından biriyse, bir $n$'den sonra $u_n = 0$'dır ve $F$, $z$'nin bir polinomudur. Örneğin
$$ F(-2, b; c; z) = 1 - \frac{2b}{c} \, z + \frac{b (b + 1)}{c (c + 1)} \, z^2 . $$

$u_n$'nin büyüklüğü $(a)_n = \Gamma(a + n)/\Gamma(a)$ ve @cor:eums-ratio ile bulunur: ne $a$ ne de $b$, $\{0, -1, -2, \dots\}$ içindeyse
$$ u_n = \frac{\Gamma(c)}{\Gamma(a) \Gamma(b)} \cdot \frac{\Gamma(a + n) \, \Gamma(b + n)}{\Gamma(c + n) \, \Gamma(1 + n)} = \frac{\Gamma(c)}{\Gamma(a) \Gamma(b)} \, n^{a + b - c - 1} \Big( 1 + O \Big( \frac1n \Big) \Big) . $$ {#eq:hygf-coefficient-size}

@sec:hygf-opening kısmındaki fonksiyonlar şunlardır:
$$ \begin{aligned} \operatorname{Log}(1 + z) &= z \, F(1, 1; 2; -z) , & \arcsin z &= z \, F \big( \tfrac12, \tfrac12; \tfrac32; z^2 \big) , \\ (1 - z)^{-a} &= F(a, b; b; z) , & K(k) &= \tfrac\pi2 \, F \big( \tfrac12, \tfrac12; 1; k^2 \big) . \end{aligned} $$ {#eq:hygf-members}
Kuvvetler için $a = 1$ ve $a = -\frac12$ ile bu fonksiyonlar ve bir polinom, @fig:hygf-members içindeki altı eğridir.

::: example ex:hygf-arcsin (Arksinüsün bir değeri)
@eq:hygf-members içinde $z = \frac12$ ile $F(\frac12, \frac12; \frac32; \frac14) = 2 \arcsin \frac12 = \frac\pi3$ elde ederiz. Seri şudur:
$$ \frac\pi3 = 1 + \frac{1}{24} + \frac{3}{640} + \frac{5}{7168} + \cdots . $$
Bu dört terim $1.0470517$ verir, $\frac\pi3 = 1.0471976$'dır.
:::

## Euler integrali

::: theorem thm:hygf-euler-integral (Euler integrali) {lean="none: Mathlib has the Beta integral, but not this integral"}
$\operatorname{Re} c > \operatorname{Re} b > 0$ ve $a \in \mathbb{C}$ olsun. Şu fonksiyon
$$ E(z) = \frac{\Gamma(c)}{\Gamma(b) \, \Gamma(c - b)} \int_0^1 t^{b-1} (1 - t)^{c-b-1} (1 - zt)^{-a} \, dt $$ {#eq:hygf-euler-integral}
$\mathbb{C} \setminus [1, \infty)$ üzerinde holomorftur ve $|z| < 1$ için $E(z) = F(a, b; c; z)$'dir.
:::

::: proof
*İntegrand.* $1 - zt$'nin kuvveti esas değerdir. $1 - zt$'nin hiçbir zaman $(-\infty, 0]$ içinde olmamasına gereksinimimiz var. $r \ge 0$ ve $0 \le t \le 1$ ile $1 - zt = -r$ ise, $t > 0$ ve $z = \frac{1 + r}{t} \ge 1$'dir; bu $z$'ler ise dışarıda bırakılmıştır.

*İntegral holomorftur.* $K$, $\mathbb{C} \setminus [1, \infty)$'un kompakt bir alt kümesi olsun. $z \in K$ ve $0 \le t \le 1$ olan bütün $1 - zt$'lerin kümesi, yarıklı düzlemin kompakt bir alt kümesidir. Demek ki bir $C_K$ sabitiyle $|(1 - zt)^{-a}| \le C_K$'dir. İntegrandın mutlak değeri en çok $C_K \, t^{\operatorname{Re} b - 1} (1 - t)^{\operatorname{Re}(c - b) - 1}$'dir ve bu fonksiyon integrallenebilirdir. @lem:gmfn-parameter gereğince $E$ holomorftur.

*Seri.* $|z| < 1$ olsun. @prop:cps-binomial gereğince $(1 - zt)^{-a} = \sum_n \frac{(a)_n}{n!} z^n t^n$'dir ve seri $0 \le t \le 1$ için düzgün yakınsar. Onu integrallenebilir $t^{b-1} (1 - t)^{c-b-1}$ fonksiyonuyla çarpar ve her terimin integralini alırız. @prop:gz-beta-gamma gereğince
$$ \frac{\Gamma(c)}{\Gamma(b) \Gamma(c - b)} \int_0^1 t^{b + n - 1} (1 - t)^{c - b - 1} \, dt = \frac{\Gamma(c)}{\Gamma(b)} \cdot \frac{\Gamma(b + n)}{\Gamma(c + n)} = \frac{(b)_n}{(c)_n} . $$
Demek ki $z^n$'nin katsayısı $\frac{(a)_n (b)_n}{(c)_n \, n!}$'dir.
:::

İntegral, yakınsaklık diskinin çok dışında da anlamlıdır. Örneğin
$$ F(1, 1; 2; z) = \int_0^1 \frac{dt}{1 - zt} = -\frac{\operatorname{Log}(1 - z)}{z} , \qquad F(1, 1; 2; -9) = \frac{\ln 10}{9} . $$
$[1, \infty)$ yarı doğrusu burada gerçek bir engeldir. Bir $x > 1$ noktasının üstünde ve altında $\operatorname{Log}(1 - z)$ değerlerinin, aralarındaki fark $2 \pi i$ olan limitleri vardır.

## Devam

$\operatorname{Re} c > \operatorname{Re} b > 0$ varsayımı fonksiyona değil, integrale aittir. Komşu parametreler arasındaki iki bağıntı onu ortadan kaldırır.

::: theorem thm:hygf-continuation (Kesimli düzleme devam) {lean="none: Mathlib has the function only as the sum of its series"}
$c \notin \{0, -1, -2, \dots\}$ olmak üzere $a, b, c \in \mathbb{C}$ olsun.

1. $F(a, b; c; z)$ fonksiyonunun $|z| < 1$ diskinden $\mathbb{C} \setminus [1, \infty)$'a tam olarak bir holomorf devamı vardır. Devam için de $F(a, b; c; z)$ yazarız.
2. $z \in \mathbb{C} \setminus [1, \infty)$ sabit olsun ve parametreler, bir açık kümedeki $s$'nin $c(s) \notin \{0, -1, -2, \dots\}$ olan $a(s)$, $b(s)$, $c(s)$ holomorf fonksiyonları olsun. O zaman $F(a(s), b(s); c(s); z)$, $s$'nin holomorf bir fonksiyonudur. Özel olarak $F(a, b; c; z)$ her parametreye göre holomorftur.
:::

::: proof
Bölge bağlantılı olduğundan, özdeşlik teoremi (@thm:cif-identity) gereğince en çok bir devam vardır. Varlığı için Euler integralinden başlar ve parametrelerin kümesini iki adımda büyütürüz.

*İki bağıntı.* $|z| < 1$ için
$$ F(a, b; c; z) = F(a, b; c + 1; z) + \frac{ab}{c (c + 1)} \, z \, F(a + 1, b + 1; c + 2; z) , $$ {#eq:hygf-raise-c}
$$ F(a, b; c; z) = F(a, b + 1; c + 1; z) - \frac{a (c - b)}{c (c + 1)} \, z \, F(a + 1, b + 1; c + 2; z) . $$ {#eq:hygf-raise-b}
$z^n$'nin katsayılarını karşılaştırıyoruz. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun. @eq:hygf-raise-c bağıntısının son teriminin katsayısı $\frac{(a)_n (b)_n}{(n - 1)! \, (c)_{n+1}}$'dir. İlk ikisinin farkının katsayısı da aynıdır, çünkü
$$ \frac{1}{(c)_n} - \frac{1}{(c + 1)_n} = \frac{(c + n) - c}{(c)_{n+1}} = \frac{n}{(c)_{n+1}} . $$
@eq:hygf-raise-b için şunu kullanır
$$ \frac{(b)_n}{(c)_n} - \frac{(b + 1)_n}{(c + 1)_n} = \frac{(b + 1)_{n-1}}{(c + 1)_{n-1}} \Big( \frac bc - \frac{b + n}{c + n} \Big) = -\frac{(c - b) \, n}{c} \cdot \frac{(b + 1)_{n-1}}{(c + 1)_n} , $$
ve $\frac{(a)_n}{n!}$ ile çarparız.

*Başlangıç.* $\operatorname{Re} b > 0$ ve $\operatorname{Re}(c - b) > 0$ olsun. O zaman $E(z)$ devamdır. Sabit $z$ ve $s$'ye bağlı parametreler için, @eq:hygf-euler-integral içindeki integral @lem:gmfn-parameter gereğince $s$'ye göre holomorftur. Gama çarpanları da holomorftur, çünkü $1/\Gamma$ tamdır.

*Birinci adım: küçük $c$.* İki iddiayı da $\operatorname{Re} b > 0$ ve $\operatorname{Re}(c - b) > -n$ için, $n$ üzerinden tümevarımla gösteriyoruz. $n = 0$ durumu başlangıçtır. $n$'den $n + 1$'e geçişte @eq:hygf-raise-c bağıntısının sağındaki iki fonksiyona bakarız. $b$ ve $b + 1$ olan ikinci parametrelerinin gerçek kısımları pozitiftir ve iki fonksiyonda da $c - b$'nin yerinde $c - b + 1$ vardır. Ayrıca $c + 1$ ve $c + 2$, $\{0, -1, -2, \dots\}$ içinde değildir. Demek ki sağ tarafın bir devamı vardır ve bu devam $s$'ye göre holomorftur. Bağıntı bunu sol tarafa taşır.

*İkinci adım: küçük $b$.* Artık iddiaları $\operatorname{Re} b > 0$ ve bütün $c$'ler için biliyoruz. Onları $\operatorname{Re} b > -m$ ve bütün $c$'ler için, $m$ üzerinden tümevarımla gösteriyoruz. @eq:hygf-raise-b bağıntısının sağındaki iki fonksiyonda da $b$'nin yerinde $b + 1$ vardır. Demek ki geçiş aynı yolla işler.
:::

@fig:hygf-cut diski ve daha büyük bölgeyi gösteriyor. Özdeşlik teoremi gereğince iki bağıntı devamlar için de geçerlidir ve orada $F(a, b; c; z) = F(b, a; c; z)$ de geçerlidir. Madde 2, birçok kez kullandığımız bir yöntem verir. $F$'nin değerleri arasındaki bir özdeşliğin, bir açık kümedeki bütün parametreler için geçerli olduğunu varsayalım. O zaman iki tarafın da tanımlı olduğu bütün parametreler için geçerlidir. İspat için özdeşlik teoremini parametrelere birbiri ardına uygularız.

::: figure fig:hygf-cut {fig=n23-hygf-cut width=0.7}
Seri $|z| < 1$ diskinde yakınsar. Devam, $[1, \infty)$ kesimi (kalın çizgi) çıkarılmış düzlemde holomorftur. Diskin dışındaki $z$ için, $0 \le t \le 1$ olan $zt$ noktaları 0'dan $z$'ye bir doğru parçası oluşturur. Bu parça kesimle karşılaşmaz, dolayısıyla $1 - zt$ hiçbir zaman $(-\infty, 0]$ içinde değildir.
:::

## 1'deki değer

::: theorem thm:hygf-gauss (Gauss teoremi) {lean="none: Mathlib does not have this sum"}
$c \notin \{0, -1, -2, \dots\}$ ve $\operatorname{Re}(c - a - b) > 0$ olsun. O zaman @eq:hygf-gauss serisi $|z| \le 1$ için mutlak yakınsar, toplamı bu kapalı diskte süreklidir ve
$$ F(a, b; c; 1) = \frac{\Gamma(c) \, \Gamma(c - a - b)}{\Gamma(c - a) \, \Gamma(c - b)} . $$ {#eq:hygf-value-one}
:::

$c - a$ ya da $c - b$, $\Gamma$'nın bir kutbuysa sağ taraf 0'dır.

::: proof
$c$ için toplamı $c + 1$ için toplamla karşılaştırıyoruz. Sonra bu adımı tekrarlarız ve ortaya çıkan sonsuz çarpım bilinmektedir.

*Yakınsaklık.* $a$ ya da $b$, $\{0, -1, -2, \dots\}$ içindeyse toplam sonludur. Aksi hâlde @eq:hygf-coefficient-size gereğince $|u_n| \le C n^{-1 - \operatorname{Re}(c - a - b)}$'dir. Demek ki $\sum |u_n|$ yakınsar. @thm:weierstrass-m-test gereğince seri $|z| \le 1$ için düzgün yakınsar ve toplamı orada süreklidir. Bütün durumlarda $n u_n \to 0$'dır.

*Bir adım.* $a$ ve $b$'yi sabit tutar, $u_n(c)$ ve $S(c) = \sum_n u_n(c)$ yazarız. İki terimin oranı şunu verir:
$$ n u_n - (n + 1) u_{n+1} = u_n \, \frac{n (c + n) - (a + n)(b + n)}{c + n} = u_n \, \frac{(c - a - b) n - ab}{c + n} . $$
Sol tarafın bütün $n \ge 0$ üzerinden toplamı $0$'dır, çünkü $n u_n \to 0$'dır. Sağda şunu kullanırız:
$$ (c - a - b) \, n - ab = (c - a - b)(c + n) - (c - a)(c - b) , \qquad \frac{u_n(c)}{c + n} = \frac{u_n(c + 1)}{c} . $$
İkinci formül $(c)_n (c + n) = c \, (c + 1)_n$ demektir. Demek ki $0 = (c - a - b) \, S(c) - \frac{(c - a)(c - b)}{c} \, S(c + 1)$'dir ve bu şudur:
$$ S(c) = \frac{(c - a)(c - b)}{c \, (c - a - b)} \, S(c + 1) . $$ {#eq:hygf-gauss-step}

*Birçok adım.* @eq:hygf-gauss-step adımını $N$ kez tekrarlarız:
$$ S(c) = S(c + N) \prod_{n=0}^{N-1} \frac{(n + c - a)(n + c - b)}{(n + c)(n + c - a - b)} . $$
$(c - a) + (c - b)$ ve $c + (c - a - b)$ toplamları eşittir ve ne $c$ ne de $c - a - b$, $\{0, -1, -2, \dots\}$ içindedir. @thm:gmfn-rational-product gereğince çarpım, @eq:hygf-value-one eşitliğinin sağ tarafına yakınsar.

*$S(c + N)$'nin limiti 1'dir.* $\gamma = |a| + |b| + 1$ olsun ve $N$, $\operatorname{Re} c + N \ge \gamma$ olacak kadar büyük olsun. O zaman $|(c + N)_n| \ge (\gamma)_n$'dir ve dolayısıyla
$$ |u_n(c + N)| \le \frac{(|a|)_n (|b|)_n}{(\gamma)_n \, n!} . $$
Bu sınırların $n$ üzerinden toplamı birinci kısım gereğince yakınsar, çünkü $\gamma - |a| - |b| = 1 > 0$'dır. Her $n \ge 1$ için $N \to \infty$ iken $u_n(c + N) \to 0$'dır ve $u_0 = 1$'dir. Sınırlar $N$'ye bağlı değildir, dolayısıyla limiti her terimde alabiliriz ve $S(c + N) \to 1$'dir.
:::

Bu, Gauss'un yoludur [@gauss1813b, Madde 17-23]. $\operatorname{Re} c > \operatorname{Re} b > 0$ ise daha kısa bir yol vardır: $z = 1$'de Euler integrali bir Beta integralidir.

::: example ex:hygf-gauss-values (1'deki üç değer)
1. $F(\frac12, \frac12; \frac32; 1)$ için teorem $\frac{\Gamma(3/2) \, \Gamma(1/2)}{\Gamma(1)^2} = \frac\pi2$ verir. Bu, $\arcsin 1$'dir.
2. $F(1, 1; 3; 1)$ için $\frac{\Gamma(3) \, \Gamma(1)}{\Gamma(2)^2} = 2$ verir. Terimler $\frac{2}{(n + 1)(n + 2)} = \frac{2}{n + 1} - \frac{2}{n + 2}$'dir ve toplamları 2'dir.
3. $F(-\frac12, -\frac12; 1; 1)$ için $\frac{\Gamma(1) \, \Gamma(2)}{\Gamma(3/2)^2} = \frac4\pi$ verir. Bu sayıyla @exr:hygf-ellipse alıştırmasında karşılaşacağız.
:::

::: check chk:hygf-series
1. $F(2, 1; 4; 1)$'i hesaplayın.
2. $F(1, 2; c; z)$ serisi hangi $c$ için $z = -1$'de mutlak yakınsar?
3. Euler integrali $b = -\frac12$ için yakınsamaz. Hangi bağıntı, bir kez kullanıldığında, $F(a, -\frac12; 1; z)$'yi integralin yakınsadığı fonksiyonlarla yazar?
:::

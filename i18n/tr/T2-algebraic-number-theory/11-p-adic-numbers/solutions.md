---
title: "Çözümler"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/solutions.md
source_hash: "3a6cd1aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:padl-opening
1. $(4 + 7t)^2 - 2 \equiv 14 + 56t = 7(2 + 8t) \pmod{49}$'dur, dolayısıyla $t \equiv 5 \pmod 7$ ve $x = 39$ olur. Sonraki adımda $39^2 - 2 = 1519 = 49 \cdot 31$'dir ve $31 + 78t \equiv 0 \pmod 7$, $t = 4$ ve $x = 39 + 4 \cdot 49 = 235$ verir. Bunlar $49 - 10$ ve $343 - 108$'dir.
2. $5$ modülündeki kareler $0$, $1$ ve $4$'tür. Demek ki daha ilk denklik olan $x^2 \equiv 2 \pmod 5$'in hiçbir çözümü yoktur.
3. Kısmi toplamlar $\frac{3^n - 1}{2}$'dir. Bunların $-\frac12$'den farkı $\frac{3^n}{2}$'dir, dolayısıyla toplam $-\frac12$'dir.
:::

::: answer chk:padl-absolute-values
1. $\lvert x \rvert_2 = \frac12$, $\lvert x \rvert_3 = \frac19$, $\lvert x \rvert_5 = 25$, $\lvert x \rvert_\infty = \frac{18}{25}$'tir ve ötekilerin hepsi $1$'dir. Çarpım $\frac{1}{18} \cdot 25 \cdot \frac{18}{25} = 1$'dir.
2. Bir $\lvert x \rvert_\infty^s$ kuvveti için $\lvert 6 \rvert > 1$'dir. Demek ki mutlak değer, $6$'yı bölen bir $p$ asalıyla $\lvert x \rvert_p^s$'dir. Hem $s = 1$ ile $p = 2$ hem de $3^{-s} = \frac12$ ile $p = 3$ olanaklıdır, dolayısıyla yer belirli değildir.
3. Sonlu bir cismin sıfırdan farklı her $x$ elemanı için, bir $m \geq 1$ ile, $x^m = 1$'dir. Demek ki $\lvert x \rvert^m = 1$ ve $\lvert x \rvert = 1$ olur.
:::

::: answer chk:padl-field
1. $-\frac12 = \frac{1}{1 - 3} = 1 + 3 + 9 + \cdots$'dir, dolayısıyla bütün basamaklar $1$'dir. $1$ ekliyor ve basamakları $2, 1, 1, 1, \dots$ olan $\frac12$'yi elde ediyoruz.
2. $v_5\bigl(\frac{10}{3}\bigr) = 1$, $v_5\bigl(\frac{3}{10}\bigr) = -1$ ve $v_5\bigl(\frac79\bigr) = 0$'dır. Demek ki $\frac{10}{3}$, $\mathbb{Z}_5$'tedir ama birim değildir, $\frac{3}{10}$, $\mathbb{Z}_5$'te değildir ve $\frac79$ bir birimdir.
3. Yuvar $\{x : \lvert x - a \rvert_p \leq p^{-k}\}$'dir, dolayısıyla kapalıdır. Değerler $p$'nin kuvvetleri olduğundan aynı zamanda $\{x : \lvert x - a \rvert_p < p^{-k + 1}\}$'dir. Demek ki açıktır. $0 \leq j < p$ olan $p$ tane $a + jp^k + p^{k + 1}\mathbb{Z}_p$ yuvarının birleşimidir.
:::

::: answer chk:padl-hensel
1. Yalnızca $11$ için. @prop:padl-squares önermesini kullanıyoruz. $5$ sayısı $3$ modülünde de $7$ modülünde de kare değildir. $\mathbb{Q}_5$'te değerlemesi tek sayıdır. $11$ modülünde $4^2 = 16 \equiv 5$'tir.
2. $\lvert f(1) \rvert_2 = \frac{1}{16}$ ve $\lvert f'(1) \rvert_2 = \lvert 2 \rvert_2 = \frac12$'dir, dolayısıyla $t = \frac14$ olur. $1$'e uzaklığı $\frac12$'den küçük olan tam olarak bir kök vardır. Onun $1$'e uzaklığı $\frac{1}{16} : \frac12 = \frac18$'dir, dolayısıyla $16$ modülünde $9$'dur.
3. $u \equiv 1 + 9t \pmod{27}$ ve $a = 1 + 3t$ olsun. O zaman $a^3 = 1 + 9t + 27t^2 + 27t^3 \equiv u \pmod{27}$ olur. $f(x) = x^3 - u$ için $\lvert f(a) \rvert_3 \leq \frac{1}{27}$ ve $\lvert f'(a) \rvert_3^2 = \lvert 3a^2 \rvert_3^2 = \frac19$'dur. Demek ki @thm:padl-hensel bir kök verir. Bir $\pm(1 + 3t)$ biriminin küpü $9$ modülünde $\pm1$'dir, dolayısıyla $4$ bir küp değildir.
:::

::: answer chk:padl-series
1. T1'deki @thm:cheb-legendre-formula gereğince $v_p(n!)$ değerlemesi $\infty$'a ıraksar. Demek ki $\mathbb{Q}_p$'de $n! \to 0$'dır ve seri yakınsar. $\mathbb{R}$'de ıraksar, çünkü terimler en az $1$'dir.
2. Katsayıların mutlak değerleri $\frac13, 1, \frac13, \frac19, \dots$'dur. Demek ki $N = 1$'dir ve en çok bir sıfır vardır. Bir sıfır vardır: $f(x) = 0$ denklemi, $g(x) = -(3 + 3x^2 + 9x^3 + \cdots)$ ile $x = g(x)$'tir. $g$ fonksiyonu $\mathbb{Z}_3$'ü kendisine götürür ve $\lvert g(x) - g(y) \rvert_3 \leq \frac13\lvert x - y \rvert_3$'tür. Demek ki $0, g(0), g(g(0)), \dots$ dizisi bir Cauchy dizisidir ve limiti bir sıfırdır.
3. $x = z + z' = \pm(\alpha^{13} + \beta^{13})$'tür. $\alpha\beta = 2$ ile $\alpha^m + \beta^m = u_{m + 1} - 2u_{m - 1}$ elde ederiz, çünkü $(\alpha - \beta)(\alpha^m + \beta^m) = \alpha^{m + 1} - \beta^{m + 1} - \alpha\beta(\alpha^{m - 1} - \beta^{m - 1})$'dir. $m = 13$ için bu, $-91 - 2 \cdot 45 = -181$'dir. Demek ki $x = \pm181$'dir.
:::

::: answer chk:padl-local-global
1. $2$ asalı $6$'yı ve $10$'u böler. $z$ yerine $2z$ koyarak $3x^2 + 5y^2 - 30z^2 = 0$ elde ederiz. $3$ asalı $3$'ü ve $30$'u böler ve $y$ yerine $3y$ ile $x^2 + 15y^2 - 10z^2 = 0$ elde ederiz. $5$ asalı $15$'i ve $10$'u böler ve $x$ yerine $5x$ ile $5x^2 + 3y^2 - 2z^2 = 0$ elde ederiz. $5, 3, -2$ katsayıları karesiz ve ikişer ikişer aralarında asaldır. Bu denklemin $(1, 1, 2)$ çözümü vardır, dolayısıyla birincinin de sıfırdan farklı bir çözümü vardır.
2. $2$'de ve $3$'te. $p = 3$ için $-ab = -1$ sayısı $3$ modülünde bir kare değildir. $p = 2$ için $(x, y, z)$, $\mathbb{Z}_2$'de, içinde bir birim bulunan bir çözüm olsun. $z$ bir birimse $3z^2 \equiv 3 \pmod 4$'tür, ama iki karenin toplamı $4$ modülünde $0$, $1$ ya da $2$'dir. $z$ çiftse $x^2 + y^2 \equiv 0 \pmod 4$'tür, dolayısıyla $x$ ve $y$ çifttir, bu ise bir çelişkidir. $\mathbb{R}$'de ve öteki bütün asallar için sıfırdan farklı çözümler vardır.
:::

::: answer chk:padl-places
1. $\operatorname{N}(x) = 5$'tir. Demek ki $(x)$, normu $5$ olan bir $\mathfrak{p}$ asalıdır ve $\lvert x \rvert_{\mathfrak{p}} = \frac15$'tir. Biricik sonsuz yer karmaşıktır ve $\lvert 2 + i \rvert^2 = 5$ verir. Öteki bütün değerler $1$'dir ve çarpım $1$'dir.
2. $-1 \not\equiv 1 \pmod 8$ olduğundan $\mathbb{Q}_2$ üzerinde bir tane. $-1$, $3$ modülünde bir kare olmadığından $\mathbb{Q}_3$ üzerinde bir tane. $-1 \equiv 2^2 \pmod 5$ olduğundan $\mathbb{Q}_5$ üzerinde iki tane. Bunlar, $\mathbb{Q}(i)$'nin $2$, $3$ ve $5$'in üstündeki asallarının sayılarıdır.
3. $-2 \equiv 1 \pmod 3$ olduğundan $\mathbb{Q}_3$'te $a^2 = -2$ olan bir $a$ vardır. Demek ki $x^4 + 1 = (x^2 - 1)^2 - a^2x^2 = (x^2 + ax - 1)(x^2 - ax - 1)$ olur. İki çarpanın da diskriminantı, $\mathbb{Q}_3$'te bir kare olmayan $a^2 + 4 = 2$'dir. Demek ki derecesi $2$ olan iki çarpan vardır. @prop:padl-roots-of-unity gereğince $\mathbb{Q}_{17}$ cismi $x^{16} = 1$'in bütün köklerini içerir, dolayısıyla $x^4 + 1$'in derecesi $1$ olan dört çarpanı vardır.
:::

## Alıştırmalar

::: solution exr:padl-digits
$2 \cdot 1 \equiv 7 \pmod 5$ olduğundan ilk basamak $1$'dir ve $(\frac72 - 1)/5 = \frac12$ olur. Sonra $\frac12 \equiv 3$ ve $(\frac12 - 3)/5 = -\frac12$ olur. Sonra $-\frac12 \equiv 2$ ve $(-\frac12 - 2)/5 = -\frac12$ olur. Demek ki basamaklar $1, 3, 2, 2, 2, \dots$'dir. Kontrol: $1 + 3 \cdot 5 + 2 \cdot \frac{25}{1 - 5} = 16 - \frac{25}{2} = \frac72$.
:::

::: solution exr:padl-sizes
$50 = 2 \cdot 5^2$'dir, dolayısıyla $\lvert 50 \rvert_5 = \frac{1}{25}$ ve $\bigl\lvert \frac{3}{50} \bigr\rvert_5 = 25$ olur.
:::

::: solution exr:padl-squares-seven
$7$ modülünde sıfırdan farklı kareler $1, 2, 4$'tür. @prop:padl-squares gereğince $\mathbb{Q}_7$'de yalnızca $2$ bir karedir.
:::

::: solution exr:padl-geometric
Kısmi toplamlar $\frac{1 - 7^n}{1 - 7}$'dir ve $7^n \to 0$'dır. Demek ki toplam $-\frac16$'dır. @thm:padl-expansion gereğince bütün basamakları $1$'dir.
:::

::: solution exr:padl-seventeen
$17 \equiv 1 \pmod 8$ olduğundan $x_0^2 = 17$ olan bir $x_0 \in \mathbb{Z}_2$ birimi vardır. $x$, $x^2 \equiv 17 \pmod{2^k}$ olan bir tam sayı olsun. O zaman $x$ tek sayıdır ve $2^k$, $(x - x_0)(x + x_0)$'ı böler. İki çarpan da çifttir ve $2x_0$ farkları $4$'e bölünmez. Demek ki tam olarak bir çarpan $4$'e bölünür, ötekinin değerlemesi $1$'dir ve birincisi $2^{k - 1}$'e bölünür. Bu, $x \equiv \pm x_0 \pmod{2^{k - 1}}$ demektir. Tersine, bu $x$'ler çözümdür. $2^{k - 1}$ modülündeki iki sınıf farklıdır, çünkü $k \geq 3$ ile $2^{k - 1}$, $2x_0$'ı bölmez. Bunların her biri $2^k$ modülünde iki sınıftan oluşur. Demek ki dört çözüm vardır.
:::

::: solution exr:padl-factorials
$n \cdot n! = (n + 1)! - n!$'dir. Demek ki $n = m$'ye kadar olan kısmi toplam $(m + 1)! - 1$'dir. $\mathbb{Q}_p$'de $m! \to 0$ olduğundan limit $-1$'dir.
:::

::: solution exr:padl-product
$x = \pm\prod_p p^{k_p}$ çarpanlara ayrılış olsun; burada yalnızca sonlu sayıda $k_p$, $0$'dan farklıdır. O zaman $\lvert x \rvert_p = p^{-k_p}$'dir, bu ise $k_p = 0$ ise $1$'dir ve $\lvert x \rvert_\infty = \prod_p p^{k_p}$'dir. Hepsinin çarpımı $1$'dir.
:::

::: solution exr:padl-squares
Bir $w$ birimiyle $y = p^mw$ olmak üzere $x = y^2$ olsun. O zaman $k = 2m$ çifttir ve $u = w^2$'dir. Tek sayı olan $p$ için $u$, $p$ modülünde bir karedir. $p = 2$ için $w = 1 + 2t$ yazıyoruz ve $t(t + 1)$ çift olduğundan $w^2 = 1 + 4t(t + 1) \equiv 1 \pmod 8$ olur.

Tersine, $k = 2m$ olsun. $u$'nun bir kare olduğunu göstermek yeterlidir, çünkü o zaman $x = (p^m)^2u$ da bir karedir. $f(x) = x^2 - u$ olsun. Tek sayı olan $p$ için $a^2 \equiv u \pmod p$ olsun. O zaman $f'(a) = 2a$ bir birimdir ve @thm:padl-hensel bir kök verir. $p = 2$ ve $u \equiv 1 \pmod 8$ için $a = 1$ alıyoruz. O zaman $\lvert f(1) \rvert_2 \leq \frac18 < \frac14 = \lvert f'(1) \rvert_2^2$'dir ve yine bir kök vardır.

Sınıfların sayısı: $x$'in kareler modülündeki sınıfını, $2$ modülünde $k$ ve $u$'nun sınıfı verir. Tek sayı olan $p$ için birimlerin $2$ sınıfı vardır, çünkü $p$ modülünde sıfırdan farklı kalanların yarısı karedir. $p = 2$ için iki birimin oranı ancak ve ancak bunlar $8$ modülünde aynıysa $8$ modülünde $1$'dir, dolayısıyla $4$ sınıf vardır: $1, 3, 5, 7$'nin sınıfları. Bu, $4$ ve $8$ sınıf verir.
:::

::: solution exr:padl-circle
$x^2 + y^2 = 3$ olsun ve $m \geq 0$'ı, $x' = 3^mx$ ve $y' = 3^my$, $\mathbb{Z}_3$'te olacak ve $m$ olabildiğince küçük olacak biçimde seçin. O zaman $x'^2 + y'^2 = 3^{2m + 1}$, $3$'e bölünür. $3$ modülündeki kareler $0$ ve $1$'dir, dolayısıyla $x'$ ve $y'$'nün ikisi de $3$'e bölünür. $m \geq 1$ ise $m$ en küçük değildi. $m = 0$ ise $9$, $x^2 + y^2 = 3$'ü böler, bu ise bir çelişkidir.
:::

::: solution exr:padl-not-isomorphic
Çin kalan teoremi gereğince, $p$'ye bölünmeyen ve $pr \equiv 1 \pmod q$, $q = 2$ ise $pr \equiv 1 \pmod 8$ koşulunu sağlayan bir $r$ tam sayısı vardır. $n = pr$ olsun. @prop:padl-squares gereğince $n$, $\mathbb{Q}_q$'da bir karedir. $\mathbb{Q}_p$'de bir kare değildir, çünkü $v_p(n) = 1$'dir. Cisimlerin bir izomorfizması $1$'i $1$'e, dolayısıyla $n$'yi $n$'ye ve kareleri karelere gönderir. Demek ki hiçbir izomorfizma yoktur.
:::

::: solution exr:padl-periodic
$x$'in basamakları $k$ basamağından başlayarak $m$ periyoduyla periyodik olsun. $s$, ilk $k$ basamağı olan tam sayı ve $t$, basamakları tek bir periyodun basamakları olan tam sayı olsun. O zaman
$$ x = s + p^kt(1 + p^m + p^{2m} + \cdots) = s + \frac{p^kt}{1 - p^m} , $$
bir rasyonel sayıdır.

Tersine, $a$, $b > 0$ tam sayıları ve $p \nmid b$ ile $x = \frac ab$ olsun. $x_0 = x$ ve $x_{i + 1} = (x_i - a_i)/p$ olsun; burada $a_i$, $a_i \equiv x_i \pmod p$ olan basamaktır. O zaman $a_0, a_1, \dots$, $x$'in basamaklarıdır. Tümevarımla $bx_i$ bir tam sayıdır: $bx_i - ba_i$, $\mathbb{Z}_p$'de $p$'ye bölünen bir tam sayıdır, dolayısıyla $\mathbb{Z}$'de $p$'ye bölünür. Alışılmış mutlak değerle $M = \max(\lvert a \rvert, b)$ olsun. $\lvert bx_i \rvert \leq M$ ise $\lvert bx_{i + 1} \rvert \leq (M + (p - 1)b)/p \leq M$ olur. Demek ki $bx_i$ tam sayıları yalnızca sonlu sayıda değer alır ve $x_i = x_j$ olan $i < j$ vardır. Her $x_i$ bir sonrakini ve $a_i$ basamağını belirler. Demek ki basamaklar $i$ basamağından başlayarak periyodiktir.
:::

::: solution exr:padl-equivalent
Madde 3'ün geçerli olduğunu varsayın ve $x \in F$ olsun. $\lvert x \rvert_1 > 1$ ise $\lvert 1/x \rvert_1 < 1$'dir, dolayısıyla $\lvert x \rvert_2 > 1$ olur. Birinci mutlak değer aşikâr olmadığından $\lvert y \rvert_1 > 1$ olan bir $y$ vardır ve o zaman $\lvert y \rvert_2 > 1$ olur.

$x \neq 0$ ve $t$, $\lvert x \rvert_1 = \lvert y \rvert_1^t$ olan gerçek sayı olsun. $m$ ve $n > 0$ tam sayılarıyla $\frac mn > t$ olsun. O zaman $\lvert x^ny^{-m} \rvert_1 < 1$'dir. Demek ki $\lvert x^ny^{-m} \rvert_2 < 1$ ve $\lvert x \rvert_2 < \lvert y \rvert_2^{m/n}$ olur. $\frac mn < t$ için aynı biçimde $\lvert x \rvert_2 > \lvert y \rvert_2^{m/n}$ elde ederiz. Demek ki aynı $t$ ile $\lvert x \rvert_2 = \lvert y \rvert_2^t$ olur. $s = \log\lvert y \rvert_1/\log\lvert y \rvert_2 > 0$ olsun. O zaman $\lvert x \rvert_1 = \lvert y \rvert_1^t = \lvert y \rvert_2^{st} = \lvert x \rvert_2^s$ olur. $s$ sayısı $x$'e bağlı değildir.
:::

::: solution exr:padl-quadratic-extensions
Karakteristiği $0$ olan bir cismin bir kuadratik genişlemesi, $d \in \mathbb{Q}_p^\times$ bir kare olmamak üzere $\mathbb{Q}_p(\sqrt d)$'dir. $d'$ bir kare olmamak üzere, $\mathbb{Q}_p(\sqrt d)$'nin $d'$'nün bir karekökünü içerdiğini varsayın. O zaman $u, w \in \mathbb{Q}_p$ ile $d' = (u + w\sqrt d)^2$'dir, dolayısıyla $2uw = 0$ olur. $d'$ bir kare olmadığından $w \neq 0$ ve $u = 0$'dır ve $d' = dw^2$ olur. Tersine, $d' = dw^2$ ise iki cisim aynıdır. Demek ki kuadratik genişlemeler, $\mathbb{Q}_p^\times$'in kareler modülündeki, $1$'in sınıfı dışındaki sınıflarına karşılık gelir. @prop:padl-squares gereğince tek sayı olan $p$ için $4 - 1 = 3$, $p = 2$ için $8 - 1 = 7$ tane vardır.
:::

::: solution exr:padl-density
*Tam sayılar.* $p \in S$ için $x_p \in \mathbb{Z}_p$ ve $k \geq 1$ olsun. @prop:padl-ring gereğince $c_p \equiv x_p \pmod{p^k}$ olan $c_p$ tam sayıları vardır. Çin kalan teoremi gereğince öyle bir $c$ tam sayısı vardır ki bütün $p \in S$ için $c \equiv c_p \pmod{p^k}$ olur. Demek ki bütün $p \in S$ için $\lvert c - x_p \rvert_p \leq p^{-k}$ olur.

*Rasyonel sayılar.* $x_\infty \in \mathbb{R}$, $p \in S$ için $x_p \in \mathbb{Q}_p$ ve $\varepsilon > 0$ olsun. $m$, bütün $p \in S$ için $Dx_p \in \mathbb{Z}_p$ olacak kadar büyük olmak üzere, $D = \prod_{p \in S}p^m$ olsun. İlk parça gereğince, $Dx_p$'ye, bütün $p \in S$ için $\lvert \frac cD - x_p \rvert_p < \varepsilon$ olacak kadar yakın bir $c$ tam sayısı vardır. Bütün $p \in S$ için $p^{-k} < \varepsilon$ ile $N = \prod_{p \in S}p^k$ ve $\ell$, $S$'de olmayan bir asal olsun. Bütün $i \geq 0$ ve $j$ tam sayıları için, $p \in S$ olduğunda, $Nj/\ell^i$ sayısı $\lvert Nj/\ell^i \rvert_p < \varepsilon$ koşulunu sağlar. Sabit tutulan bir $i$ için bu sayıların gerçek doğru üzerindeki aralığı $N/\ell^i$'dir ve bu, büyük $i$ için $\varepsilon$'dan küçüktür. Demek ki $y = \frac cD + \frac{Nj}{\ell^i}$, $\lvert y - x_\infty \rvert_\infty < \varepsilon$ koşulunu sağlayacak biçimde bir $j$ vardır. Güçlü üçgen eşitsizliği gereğince bütün $p \in S$ için $\lvert y - x_p \rvert_p < \varepsilon$ olur.
:::

::: solution exr:padl-exponential
$x = 0$ için seri yakınsar. $x \neq 0$ ve $v = v_p(x)$ olsun. $s_p(n)$, $n$'nin $p$ tabanındaki basamaklarının toplamı olsun. T1'deki @thm:cheb-legendre-formula gereğince şu geçerlidir:
$$ v_p\Bigl(\frac{x^n}{n!}\Bigr) = nv - \frac{n - s_p(n)}{p - 1} = n\Bigl(v - \frac{1}{p - 1}\Bigr) + \frac{s_p(n)}{p - 1} . $$
$v > \frac{1}{p - 1}$ ise bu, $\infty$'a ıraksar. Demek ki terimler $0$'a yakınsar ve @lem:padl-terms gereğince seri yakınsar. $v \leq \frac{1}{p - 1}$ ise, $s_p(p^k) = 1$ olduğundan, $n = p^k$ için değer en çok $\frac{1}{p - 1}$'dir. Demek ki terimler $0$'a yakınsamaz ve seri ıraksar. $v > \frac{1}{p - 1}$ koşulu $\lvert x \rvert_p < p^{-1/(p - 1)}$'dir. Tek sayı olan $p$ için bu, $x \in p\mathbb{Z}_p$ demektir, $p = 2$ için ise $x \in 4\mathbb{Z}_2$ demektir.
:::

::: solution exr:padl-skolem
$z_m$, elemanları $u_m, \dots, u_{m + d - 1}$ olan sütun olsun. İndirgeme bağıntısı, ilk $d - 1$ satırı elemanları kaydıran ve son satırı $(c_d, \dots, c_1)$ olan bir $A$ tam sayı matrisiyle $z_{m + 1} = Az_m$ verir. Determinantı $\pm c_d \neq 0$'dır. $w = (1, 0, \dots, 0)$ ile $u_m = wA^mz_0$ olur.

$p$, $c_d$'yi bölmeyen, tek sayı olan bir asal olsun. O zaman $p$ modülünde $A$, sonlu $\mathrm{GL}_d(\mathbb{F}_p)$ grubunun bir elemanıdır. Demek ki $B$ bir tam sayı matrisi olmak üzere $A^M = I + pB$ olan bir $M \geq 1$ vardır. $0 \leq r < M$ olsun. $s \geq 0$ için şu geçerlidir:
$$ u_{r + Ms} = wA^r(I + pB)^sz_0 = \sum_{k \geq 0}\binom sk p^kb_k , \qquad b_k = wA^rB^kz_0 \in \mathbb{Z} . $$
$k$-inci terim $s$'nin bir polinomudur ve katsayıları, $k!$'e bölünmüş ve $p^k$ ile çarpılmış tam sayılardır. $p \geq 3$ olduğundan $k \geq 1$ için bunların değerlemesi en az $k - \frac{k - 1}{p - 1} \geq \frac k2$'dir. Demek ki @lem:padl-terms gereğince, @thm:padl-nagell teoreminin ispatındaki gibi, toplamı $s$'nin kuvvetlerine göre sıralayabiliriz. Sonuç, katsayıları $\mathbb{Z}_p$'de olan ve $0$'a yakınsayan bir $f_r(s)$ kuvvet serisidir ve bütün $s \geq 0$ tam sayıları için $f_r(s) = u_{r + Ms}$'dir.

$f_r$'nin bütün katsayıları $0$ ise $\{r, r + M, r + 2M, \dots\}$ içindeki bütün $m$'ler için $u_m = 0$'dır. Aksi hâlde @thm:padl-strassmann, $f_r$'nin sonlu sayıda sıfırı olduğunu söyler, dolayısıyla sonlu sayıda $m \equiv r \pmod M$ için $u_m = 0$'dır. $r$'nin $M$ değeri vardır ve bu, iddiayı ispatlar.
:::

::: solution exr:padl-compute
@alg:padl-newton algoritmasının `Root` fonksiyonu $f(x) = x^2 - 2$, $a = 3$, $p = 7$ ve $n = 100$ ile kökü $7^{100}$ modülünde verir. En düşük basamaktan başlayarak basamaklar şunlardır:

| Basamaklar | | |
| --- | --- | --- |
| 0-19 | $3126121246$ | $6211021146$ |
| 20-39 | $1326635563$ | $4501630462$ |
| 40-59 | $4464244261$ | $3413142660$ |
| 60-79 | $3551120661$ | $1244423663$ |
| 80-99 | $6144221305$ | $6636114520$ |

$0, 1, \dots, 6$ basamakları $7$, $20$, $16$, $12$, $17$, $7$ ve $21$ kez ortaya çıkar. Paketin testi sonucun karesini alır ve onu $7^{100}$ modülünde $2$ ile karşılaştırır.
:::

::: solution exr:padl-lean
$x$, $y$ ya da $x + y$, $0$ ise iddia geçerlidir. Aksi hâlde $\lvert x \rvert_p = p^{-v_p(x)}$'tir ve $p$'nin kuvvetleri üsse göre monotondur.

```lean
import Mathlib.NumberTheory.Padics.PadicVal.Basic
import Mathlib.NumberTheory.Padics.PadicNorm

example (p : ℕ) [Fact p.Prime] (x y : ℚ) :
    padicNorm p (x + y) ≤ max (padicNorm p x) (padicNorm p y) := by
  rcases eq_or_ne x 0 with rfl | hx
  · simp
  rcases eq_or_ne y 0 with rfl | hy
  · simp
  rcases eq_or_ne (x + y) 0 with h | h
  · rw [h, padicNorm.zero]
    exact le_max_of_le_left (padicNorm.nonneg x)
  have hp : (1 : ℚ) ≤ p := by exact_mod_cast (Fact.out : p.Prime).one_lt.le
  have hv := padicValRat.min_le_padicValRat_add (p := p) h
  rw [padicNorm.eq_zpow_of_ne_zero h, padicNorm.eq_zpow_of_ne_zero hx,
    padicNorm.eq_zpow_of_ne_zero hy, le_max_iff]
  rcases min_le_iff.mp hv with h1 | h1
  · exact Or.inl (zpow_le_zpow_right₀ hp (neg_le_neg h1))
  · exact Or.inr (zpow_le_zpow_right₀ hp (neg_le_neg h1))
```
:::

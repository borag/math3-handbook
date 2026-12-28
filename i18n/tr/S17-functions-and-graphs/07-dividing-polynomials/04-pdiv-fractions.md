---
title: Bir polinom ile bir basit kesir
source: content/S17-functions-and-graphs/07-dividing-polynomials/04-pdiv-fractions.md
source_hash: "7a68589f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{17}{5}$ kesri 1'den büyüktür. $17 = 5 \cdot 3 + 2$ olduğu için, onu bir doğal sayı ile 1'den küçük bir kesrin toplamı olarak yazabiliriz:
$$ \frac{17}{5} = \frac{5 \cdot 3 + 2}{5} = 3 + \frac{2}{5}. $$
$\frac{x^2 + 1}{x - 1}$ gibi bir cebirsel kesir de aynı biçimde yazılabilir. $x^2 + 1$ polinomunun $x - 1$ polinomuna bölünmesi $x^2 + 1 = (x - 1)(x + 1) + 2$ verir. Böylece $x \ne 1$ için
$$ \frac{x^2 + 1}{x - 1} = x + 1 + \frac{2}{x - 1}. $$
@fig:pdiv-mixed iki bölmeyi yan yana gösteriyor.

::: figure fig:pdiv-mixed {fig=s17-pdiv-mixed width=1}
(a) 17 birim kare: 5'erli üç satır ve iki kare daha, yani $17 = 5 \cdot 3 + 2$. (b) $x^2 + 1$ için aynı resim, $x = 4$ ile çizilmiştir: kenarları $x - 1$ ve $x + 1$ olan, alanı $x^2 - 1$ olan bir dikdörtgen ve iki birim kare daha.
:::

## Basit cebirsel kesirler

$p$ ve $d$ polinom, $d \ne 0$ olmak üzere $\frac{p}{d}$ biçimindeki ifadeye cebirsel kesir (rasyonel ifade) denir. Bu ifade, $d(x) \ne 0$ olan her $x$ sayısı için tanımlıdır. Sayılarda bir kesir, payı paydasından küçükse basittir. Polinomlarda dereceleri karşılaştırırız.

::: definition def:pdiv-proper (Basit cebirsel kesir)
$r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçük olan bir $\frac{r}{d}$ cebirsel kesrine **basit cebirsel kesir** denir.
:::

Böylece $\frac{2}{x - 1}$, $\frac{x}{x^2 + 1}$ ve $\frac{5x - 1}{x^2 + x + 1}$ basit cebirsel kesirlerdir. $\frac{x^2 + 1}{x - 1}$ kesri basit değildir, çünkü $2 > 1$. $\frac{2x + 3}{x + 1}$ kesri de basit değildir: pay ile paydanın derecesi aynıdır, 1'dir.

::: proposition prop:pdiv-fraction (Bir polinom ile bir basit kesir)
$p$ ve $d$, $d \ne 0$ olan polinomlar olsun. $q$ ve $r$, $p$'nin $d$'ye bölümünden elde edilen bölüm ve kalan olsun. O zaman $d(x) \ne 0$ olan her $x$ sayısı için
$$ \frac{p(x)}{d(x)} = q(x) + \frac{r(x)}{d(x)}, $$
olur ve $\frac{r}{d}$ bir basit cebirsel kesirdir.
:::

::: proof
@thm:pdiv-division gereği $p = d\,q + r$ olur, yani her $x$ sayısı için $p(x) = d(x)\,q(x) + r(x)$. $d(x) \ne 0$ ise iki tarafı $d(x)$'e böleriz ve $\frac{p(x)}{d(x)} = q(x) + \frac{r(x)}{d(x)}$ buluruz. $\frac{r}{d}$ kesri basittir, çünkü $r = 0$ ya da $r$'nin derecesi $d$'nin derecesinden küçüktür.
:::

::: example ex:pdiv-fraction-examples
(a) $2x + 3 = 2(x + 1) + 1$, bu yüzden $x \ne -1$ için $\dfrac{2x + 3}{x + 1} = 2 + \dfrac{1}{x + 1}$.

(b) @ex:pdiv-long-examples[(b)] içinde $2x^3 - 3x^2 + 4 = \left(x^2 + 1\right)(2x - 3) + 7 - 2x$ bulmuştuk. Buna göre
$$ \frac{2x^3 - 3x^2 + 4}{x^2 + 1} = 2x - 3 + \frac{7 - 2x}{x^2 + 1}. $$

(c) $4x^2 - 1 = (2x + 1)(2x - 1)$ olduğundan kalan 0'dır ve $x \ne -\frac{1}{2}$ için $\dfrac{4x^2 - 1}{2x + 1} = 2x - 1$. $x = -\frac{1}{2}$ için sol taraf tanımsızdır ama sağ tarafın değeri $-2$'dir.
:::

## Tam sayı değerleri

“Bir polinom ile bir basit kesir” biçimi, tam sayılarla ilgili soruları cevaplar. Hangi $n$ tam sayıları için $\frac{n^2 + 1}{n - 1}$ bir tam sayıdır?

::: example ex:pdiv-integer-values
$n \ne 1$ için
$$ \frac{n^2 + 1}{n - 1} = n + 1 + \frac{2}{n - 1}. $$
$n$ bir tam sayı ise $n + 1$ de bir tam sayıdır. Bu yüzden $\frac{n^2 + 1}{n - 1}$, ancak ve ancak $\frac{2}{n - 1}$ bir tam sayı ise, yani $n - 1$ sayısı 2'yi bölüyorsa bir tam sayıdır. 2'nin bölenleri $1, -1, 2, -2$'dir. Dolayısıyla $n - 1 \in \{1, -1, 2, -2\}$ ve $n \in \{2, 0, 3, -1\}$.
:::

## $x$'in büyük değerleri

Büyük $x$ için, $\frac{x^2 + 1}{x - 1}$ kesrinin basit kısmı $\frac{2}{x - 1}$ küçüktür: $x = 101$ için $0.02$, $x = 1001$ için $0.002$ olur. Bu yüzden büyük $x$ için kesrin değeri $x + 1$'e yakındır ve grafiği $y = x + 1$ doğrusuna yaklaşır (@fig:pdiv-fraction-graphs). Sonraki önerme, bunun her basit cebirsel kesir için olduğunu söyler. İspatını ikinci okumaya bırakabilirsiniz.

::: figure fig:pdiv-fraction-graphs {fig=s17-pdiv-fraction-graphs width=1}
(a) $y = \frac{2x + 3}{x + 1}$ grafiği ve kesikli $y = 2$ doğrusu. (b) $y = \frac{x^2 + 1}{x - 1}$ grafiği ve kesikli $y = x + 1$ doğrusu. Bir eğri ile kesikli doğrusu arasındaki fark basit kısımdır, yani $\frac{1}{x + 1}$ ya da $\frac{2}{x - 1}$. Noktalı doğrular, kesirlerin tanımsız olduğu $-1$ ve $1$ sayılarını gösterir.
:::

::: proposition prop:pdiv-proper-small (Bir basit kesir küçülür)
$\frac{r}{d}$ bir basit cebirsel kesir olsun. O zaman öyle pozitif $C$ ve $M$ sayıları vardır ki $|x| \ge M$ olan her $x$ sayısı için $d(x) \ne 0$ olur ve şu eşitsizlik sağlanır:
$$ \left|\frac{r(x)}{d(x)}\right| \le \frac{C}{|x|} $$
:::

::: proof
Önce, $|x| \ge M$ için $d(x) \ne 0$ olacak bir $M$ sayısı buluruz. $r = 0$ ise kesir bu $x$ değerlerinde 0'dır ve her $C$ işe yarar. Sonra $r \ne 0$ durumunu ele alırız. Her $u$ ve $v$ sayısı için $|u + v| \le |u| + |v|$ olduğunu kullanırız: $u$ ve $v$ aynı işaretliyse ya da biri 0 ise iki taraf eşittir, ters işaretliyse $u + v$ toplamının mutlak değeri daha küçüktür.

$d$'nin derecesi $n$, baş katsayısı $b$ olsun. Yani $d(x) = bx^n + e(x)$ olur ve $e$ ya 0'dır ya da derecesi en çok $n - 1$'dir. $B$, $e$'nin $c$ katsayılarının $|c|$ büyüklüklerinin toplamı olsun. $|x| \ge 1$ için $e$'nin her $cx^i$ teriminde $i \le n - 1$ olduğundan $\left|cx^i\right| = |c|\,|x|^i \le |c|\,|x|^{n-1}$. Toplayınca $|e(x)| \le B\,|x|^{n-1}$ bulunur.

$bx^n = d(x) - e(x)$ olduğu için $|b|\,|x|^n \le |d(x)| + |e(x)|$ ve böylece
$$ |d(x)| \ge |b|\,|x|^n - B\,|x|^{n-1} = |x|^{n-1}\left(|b|\,|x| - B\right). $$
Şimdi $M$, 1 ile $\frac{2B}{|b|}$ sayılarından büyük olanı olsun ve $|x| \ge M$ olsun. O zaman $B \le \frac{1}{2}|b|\,|x|$ olur, yani $|b|\,|x| - B \ge \frac{1}{2}|b|\,|x|$ ve
$$ |d(x)| \ge \tfrac{1}{2}|b|\,|x|^n > 0. $$
Özellikle $d(x) \ne 0$ olur.

Şimdi $r \ne 0$ olsun. $\frac{r}{d}$ basit olduğu için $r$'nin derecesi en çok $n - 1$'dir. $R$, $r$'nin katsayılarının büyüklüklerinin toplamı olsun. $e$ için yaptığımız gibi, $|x| \ge 1$ için $|r(x)| \le R\,|x|^{n-1}$ buluruz. Bu yüzden $|x| \ge M$ için
$$ \left|\frac{r(x)}{d(x)}\right| \le \frac{R\,|x|^{n-1}}{\frac{1}{2}|b|\,|x|^n} = \frac{2R}{|b|} \cdot \frac{1}{|x|}. $$
Böylece $C = \frac{2R}{|b|}$ ve $M$ sayıları işe yarar.
:::

@prop:pdiv-fraction ile @prop:pdiv-proper-small önermelerini bir araya getirin. Büyük $|x|$ için $\frac{p(x)}{d(x)}$ ile $q(x)$ bölümü arasındaki fark en çok $\frac{C}{|x|}$'tir ve $|x|$ büyüdükçe bu istediğimiz kadar küçülür. $q$'nun derecesi 1 ise $\frac{p}{d}$ grafiği, @fig:pdiv-fraction-graphs[(b)] içindeki gibi eğik bir doğruya yaklaşır. Bölüm 11 böyle bir doğruya eğik asimptot der ve onu yazılı bölmeyle bulur.

::: pitfall pit:pdiv-cancel
Bir cebirsel kesirde terimleri sadeleştirmeyin. $\frac{x^2 + 4}{x + 2}$ kesri $x + 2$ değildir ve $\frac{x^2}{x} + \frac{4}{2}$ de değildir. Yalnızca payın tamamının ve paydanın tamamının ortak çarpanı sadeleştirilebilir. Yazılı bölme $x^2 + 4 = (x + 2)(x - 2) + 8$ verir, yani $\frac{x^2 + 4}{x + 2} = x - 2 + \frac{8}{x + 2}$.
:::

::: check chk:pdiv-fractions
1. Şunlardan hangileri basit cebirsel kesirdir: $\frac{3}{x + 1}$, $\frac{x + 1}{x + 3}$, $\frac{x^2}{x^3 - 1}$, $\frac{5}{1}$?
2. $\frac{3x + 7}{x + 2}$ kesrini bir polinom ile bir basit kesrin toplamı olarak yazın.
3. $\frac{x^3 + x}{x^2 + 1}$ kesrini bir polinom ile bir basit kesrin toplamı olarak yazın.
4. Hangi $n$ tam sayıları için $\frac{2n + 3}{n + 1}$ bir tam sayıdır?
:::

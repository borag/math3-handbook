---
title: Yüksek mertebeden türevler
source: content/N1-calculus/07-derivative/06-der-higher.md
source_hash: "bc3ea908"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Türevlenebilir bir fonksiyonun $f'$ türevi yeni bir fonksiyondur ve bu fonksiyonun kendi türevi de olabilir. Düşen taş için $s(t) = 5t^2$ fonksiyonu $s'(t) = 10t$ hızını verir. Hızın türevi de ivmedir: saniyede saniyede $10$ metre.

::: definition def:higher-derivative (Yüksek mertebeden türevler)
$f$, $I$ açık aralığında türevlenebilir olsun. $f'$, $a \in I$ noktasında türevlenebilirse, oradaki türevine **ikinci türev** (second derivative) denir ve $f''(a) = (f')'(a)$ yazılır. Aynı biçimde $n$. mertebeden türev $f^{(n)} = \big(f^{(n - 1)}\big)'$ ile tanımlanır; burada $f^{(0)} = f$, $f^{(1)} = f'$ ve $f^{(2)} = f''$ alınır. $f^{(n)}$, $I$ içindeki her noktada varsa $f$, $I$ üzerinde $n$ kez türevlenebilirdir. Bunlar $f$ fonksiyonunun **yüksek mertebeden türev**leridir.
:::

::: lean def:higher-derivative
:::

Leibniz, $f''$ için $\frac{d^2 f}{dx^2}$ ve $f^{(n)}$ için $\frac{d^n f}{dx^n}$ yazdı. $f^{(n)}$ içindeki parantez, türevin mertebesini kuvvetten ayırır: $f^{(2)}(x) = f''(x)$, oysa $f^2(x)$ çoğu zaman $f(x)^2$ anlamına gelir.

::: example ex:der-higher (Yüksek mertebeden türevler)
1. $p(x) = x^3 - 2x$ için: $p' = 3x^2 - 2$, $p'' = 6x$, $p''' = 6$ ve $n \ge 4$ için $p^{(n)} = 0$. Genel olarak, $m$ dereceli bir polinomun $p^{(m)}$ türevi sabittir ve baş katsayının $m!$ katına eşittir; $n > m$ için $p^{(n)} = 0$ olur.
2. $(0, \infty)$ üzerinde $f(x) = 1/x$ için: $f' = -x^{-2}$, $f'' = 2x^{-3}$, $f''' = -6x^{-4}$ ve tümevarımla
$$ f^{(n)}(x) = \frac{(-1)^n \, n!}{x^{n + 1}} . $$
Tümevarım adımı şudur: $\big((-1)^n n! \, x^{-n - 1}\big)' = (-1)^n n! \, (-n - 1) x^{-n - 2} = (-1)^{n + 1} (n + 1)! \, x^{-n - 2}$. Burada $m \ge 1$ için $(x^{-m})' = -m x^{-m - 1}$ eşitliğini kullandık. Bu eşitliği bölüm kuralı verir: $(1/x^m)' = -m x^{m - 1}/x^{2m}$.
3. $k \ge 1$ bir tam sayı ve $n \le k$ olmak üzere $f(x) = x^k$ için: $f^{(n)}(x) = k(k - 1)\cdots(k - n + 1) \, x^{k - n}$. $x = 0$ noktasında $n < k$ için bu değer 0'dır ve $f^{(k)}(0) = k!$ olur.
:::

Bir fonksiyon bir aralıkta türevlenebilir olduğu hâlde türevi sürekli olmayabilir. @exr:der-x2-sin bunu $x^2 \sin(1/x)$ için gösterir. Yani $f'$ türevinin varlığı ile sürekliliği iki ayrı koşuldur ve sonraki tanım ikisini birlikte sayar.

::: definition def:class-ck ($C^k$ sınıfları)
$I$ açık bir aralık ve $k \ge 0$ bir tam sayı olsun. $I$ üzerinde tanımlı bir $f$ fonksiyonu, $I$ üzerinde $k$ kez türevlenebilirse ve $f^{(k)}$, $I$ üzerinde sürekliyse $C^k$ sınıfındandır. $C^0$ sınıfı sürekli fonksiyonlardan oluşur. $C^1$ sınıfından bir fonksiyon **sürekli türevlenebilir**dir (continuously differentiable). Her $k$ için $C^k$ sınıfından olan bir fonksiyon $C^\infty$ sınıfındandır, yani **pürüzsüz**dür (smooth).
:::

::: lean def:class-ck
:::

$f$, $C^{k+1}$ sınıfındansa $f^{(k)}$ türevlenebilirdir, dolayısıyla @thm:differentiable-continuous gereğince süreklidir. Böylece $f$, $C^k$ sınıfındandır. Aynı teoremle $j < k$ olan her $f^{(j)}$ süreklidir. Sınıflar böylece bir merdiven oluşturur:
$$ C^\infty \subseteq \dots \subseteq C^2 \subseteq C^1 \subseteq C^0 . $$
Her türev yine bir polinom olduğu için polinomlar $\mathbb{R}$ üzerinde pürüzsüzdür. Rasyonel fonksiyonlar, paydanın 0 olmadığı yerlerde, bölüm kuralı ve tümevarımla pürüzsüzdür. Bölüm 16, $\exp$, $\sin$ ve $\cos$ fonksiyonlarının $\mathbb{R}$ üzerinde pürüzsüz olduğunu gösterir.

Merdivenin her basamağı gerçek bir basamaktır: her $k$ için $C^k$ sınıfından olan ama $C^{k+1}$ sınıfından olmayan bir fonksiyon vardır. $x^k |x|$ fonksiyonları böyle örnekler verir.

::: example ex:der-ck-ladder (Her basamakta bir türev daha)
1. $f(x) = x|x|$ fonksiyonu $x \ge 0$ için $x^2$, $x < 0$ için $-x^2$ olur. Yani $x > 0$ için $f'(x) = 2x$ ve $x < 0$ için $f'(x) = -2x$. 0 noktasında fark bölümü $h|h|/h = |h|$ olur ve bu 0'a yakınsar; yani $f'(0) = 0$. Hepsi birlikte, $\mathbb{R}$ üzerinde $f'(x) = 2|x|$ olur. Bu sürekli olduğundan $f$, $C^1$ sınıfındandır. Ama $2|x|$ fonksiyonunun 0 noktasında türevi yoktur; bu yüzden $f$ iki kez türevlenebilir değildir ve $C^2$ sınıfından değildir.
2. $f(x) = x^2 |x| = |x|^3$. Aynı biçimde $\mathbb{R}$ üzerinde $f'(x) = 3x|x|$ olur; 0 noktasında fark bölümü $h|h|$ olur ve limiti 0'dır. Birinci duruma göre $f'' = 6|x|$ olur. Bu sürekli olmakla birlikte 0 noktasında türevi yoktur. Yani $f$, $C^2$ sınıfındandır ama $C^3$ sınıfından değildir.
3. Tümevarımla, $\mathbb{R}$ üzerinde $x^k |x|$ fonksiyonu $C^k$ sınıfındandır ama $C^{k+1}$ sınıfından değildir.
:::

@fig:der-ck-ladder ikinci durumu çiziyor. $|x|$ fonksiyonunun köşesi $|x|^3$ içinde de vardır, ama iki türev aşağıdadır. Her türev, köşe ortaya çıkana kadar grafiği bir adım daha pürüzlü yapar.

::: figure fig:der-ck-ladder {fig=n1-ck-ladder width=1}
$|x|^3$ fonksiyonu ve türevleri. (a) 0 noktasında pürüzsüz görünen $|x|^3$. (b) Türevi $3x|x|$, 0 noktasında hâlâ bir teğeti var. (c) İkinci türevi $6|x|$, 0 noktasında bir köşesi var. Yani $|x|^3$, $C^2$ sınıfındandır ama 0 noktasında üçüncü türevi yoktur.
:::

Çarpım kuralı yüksek mertebeden türevlere genişler. $f$ ve $g$ iki kez türevlenebilirse şu eşitlik sağlanır:
$$ (fg)'' = (f'g + fg')' = f''g + 2f'g' + fg'' . $$
$1, 2, 1$ katsayıları $(x + y)^2$ açılımının katsayılarıdır. @exr:der-leibniz, $(fg)^{(n)}$ için Leibniz kuralını binom katsayılarıyla ispatlar.

::: pitfall pit:der-ck-check-point
Parçalı bir fonksiyonun $C^k$ sınıfından olup olmadığına karar vermek için, parçaların birleştiği noktayı her mertebede fark bölümüyle kontrol edin. $x \le 0$ için $f(x) = x^2$ ve $x > 0$ için $f(x) = x^3$ olsun. İki parçanın türevleri $2x$ ve $3x^2$'dir; ikisi de 0 noktasında 0'dır ve 0 noktasındaki fark bölümü iki taraftan da 0'a yakınsar. Yani $f'$ vardır ve süreklidir, dolayısıyla $f$, $C^1$ sınıfındandır. İkinci türevler $2$ ve $6x$ olup 0 noktasındaki limitleri 2 ve 0'dır; $f''(0)$ yoktur: $f'(h)/h$ fark bölümü $h < 0$ için $2$, $h > 0$ için $3h$ olur.
:::

::: check chk:der-higher
1. $(-\infty, 1)$ üzerinde $f(x) = 1/(1 - x)$ için $f^{(n)}(x)$ ifadesini hesaplayın.
2. $x \ge 0$ için $f(x) = x^3$ ve $x < 0$ için $f(x) = 0$ olan fonksiyon $C^2$ sınıfından mıdır? $C^3$ sınıfından mıdır?
3. Üç kez türevlenebilir $f$ ve $g$ için $(fg)''' = f'''g + 3f''g' + 3f'g'' + fg'''$ olduğunu gösterin.
:::

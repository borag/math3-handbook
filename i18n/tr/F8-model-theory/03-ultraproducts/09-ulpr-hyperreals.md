---
title: Sonsuz küçük sayılar
source: content/F8-model-theory/03-ultraproducts/09-ulpr-hyperreals.md
source_hash: "d520e166"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F2, ultraçarpımlar üzerine kısmını bütün $1/n$ sayılarının altında olan pozitif bir sayıyla bitirir. Bu kısım böyle sayıları analiz için kullanır.

## Genişletilmiş cisim

$\mathfrak{R}$, $\mathbb{R}$ üzerindeki her bağıntı ve her $\mathbb{R}^k \to \mathbb{R}$ fonksiyonu için bir sembolü olan gerçek sayılar cismi olsun. $U$, $\mathbb{N}$ üzerinde esas olmayan bir ultrafiltre ve ${}^*\mathbb{R}$, $\mathfrak{R}^{\mathbb{N}} / U$ ultrakuvvetinin evreni olsun. ${}^*\mathbb{R}$'nin elemanlarına **standart olmayan gerçek sayılar** (nonstandard real numbers) denir. $\mathbb{R}$'yi köşegen dönüşümüyle bir alt küme sayarız, dolayısıyla $\mathfrak{R} \preccurlyeq \mathfrak{R}^{\mathbb{N}} / U$ olur. Özel olarak ${}^*\mathbb{R}$, $\mathbb{R}$'yi içeren sıralı bir cisimdir.

$A \subseteq \mathbb{R}$ için ${}^*A$, $A$'nın sembolünün ultrakuvvetteki anlamı olsun. Kısım 3.2 gereğince bu, $U$'ya göre hemen hemen bütün $i$ için $a(i) \in A$ olan $[a]$ sınıflarının kümesidir. Bir $f \colon A \to \mathbb{R}$ fonksiyonu, @prop:ulpr-definable-sets gereğince, ${}^*f([a]) = [i \mapsto f(a(i))]$ olan bir ${}^*f \colon {}^*A \to {}^*\mathbb{R}$ fonksiyonu verir. $\mathbb{R}$, $A$ ve $f$ hakkındaki bir cümle, ancak ve ancak ${}^*\mathbb{R}$, ${}^*A$ ve ${}^*f$ için doğruysa doğrudur. Buna *aktarım* denir.

Bir $x \in {}^*\mathbb{R}$ elemanına, $\lvert x \rvert < r$ olan bir $r$ gerçek sayısı varsa *sonlu* denir. Her $r > 0$ gerçek sayısı için $\lvert x \rvert < r$ ise *sonsuz küçük* denir. $x - y$ sonsuz küçükse $x \approx y$ yazar ve $x$ ile $y$'ye *sonsuz yakın* deriz. $x \approx y$ ve $y \approx z$ ise $x \approx z$ olur, çünkü her $r > 0$ gerçek sayısı için $\lvert x - z \rvert < r/2 + r/2$'dir. $\varepsilon = [(1, \tfrac{1}{2}, \tfrac{1}{3}, \dots)]$ elemanı pozitif ve sonsuz küçüktür, $1/\varepsilon = [(1, 2, 3, \dots)]$ ise sonlu değildir.

::: proposition prop:ulpr-standard-part (Standart kısım)
1. Her sonlu $x \in {}^*\mathbb{R}$ için $x \approx r$ olan tam olarak bir $r$ gerçek sayısı vardır. Bu sayıya $x$'in **standart kısım**ı (standard part) denir ve $\operatorname{st}(x)$ ile yazılır.
2. $x$ ve $y$ sonlu olsun. O zaman $x + y$ ve $xy$ sonludur, $\operatorname{st}(x + y) = \operatorname{st}(x) + \operatorname{st}(y)$ ve $\operatorname{st}(xy) = \operatorname{st}(x) \operatorname{st}(y)$ olur. $x \leq y$ ise $\operatorname{st}(x) \leq \operatorname{st}(y)$ olur.
:::

::: proof
1. $S = \{s \in \mathbb{R} : s \leq x\}$ olsun. $x$ sonlu olduğundan $S$ boş değildir ve $\mathbb{R}$ içinde bir üst sınırı vardır. $r = \sup S$ olsun (@def:reals-complete-field) ve $t > 0$ bir gerçek sayı olsun. O zaman $r + t \notin S$, dolayısıyla $x < r + t$ olur. $s > r - t$ olan bir $s \in S$ vardır, dolayısıyla $x \geq s > r - t$ olur. Demek ki her $t > 0$ gerçek sayısı için $\lvert x - r \rvert < t$'dir. $r$ ve $r'$ gerçek sayıları için $x \approx r$ ve $x \approx r'$ ise her $t > 0$ gerçek sayısı için $\lvert r - r' \rvert < t$ olur, dolayısıyla $r = r'$.
2. $r$, $s$ gerçek sayılar, $\delta$, $\delta'$ sonsuz küçük olmak üzere $x = r + \delta$ ve $y = s + \delta'$ olsun. O zaman $(x + y) - (r + s) = \delta + \delta'$ olur ve bu sonsuz küçüktür. Sonra $xy - rs = r \delta' + s \delta + \delta \delta'$ olur. $0 < t < 1$ olan her $t$ gerçek sayısı için $\lvert \delta \rvert < t$ ve $\lvert \delta' \rvert < t$'dir, dolayısıyla mutlak değer $(\lvert r \rvert + \lvert s \rvert + 1) t$'den küçüktür. $t$ keyfî olduğundan $xy \approx rs$ olur. Bir gerçek sayıya sonsuz yakın olan bir sayı sonludur. Son olarak $r > s$ olduğunu varsayalım ve $t = (r - s)/2$ olsun. O zaman $x > r - t = s + t > y$ olur. Demek ki $x \leq y$ ise $r \leq s$'dir.
:::

$1/\varepsilon$ sayısı, @fig:ulpr-hyperreal içinde görüldüğü gibi, bir büyütme olarak kullanılabilir.

::: figure fig:ulpr-hyperreal {fig=f8-ulpr-hyperreal width=0.95}
$r$ gerçek noktasında bir mikroskopla ${}^*\mathbb{R}$ doğrusu. $r$'ye sonsuz yakın sayıların hepsinin standart kısmı $r$'dir. Büyütme $1/\varepsilon$'dur ve $r - \varepsilon$, $r$, $r + \varepsilon$ ve $r + 2\varepsilon$ noktaları mercekte birbirinden ayrı durur. Resim, sonlu olmayan sayıları ve bu merceğin bile $r$'den ayırmadığı $r + \varepsilon^2$ noktasını göstermez.
:::

## Süreklilik

::: theorem thm:ulpr-continuity (Sonsuz yakın noktalarla süreklilik)
$A \subseteq \mathbb{R}$ boş olmasın ve $f \colon A \to \mathbb{R}$ olsun.

1. $f$, ancak ve ancak $x \approx a$ olan her $x \in {}^*A$ için ${}^*f(x) \approx f(a)$ ise $a \in A$ noktasında süreklidir.
2. $f$, ancak ve ancak $x \approx y$ olan bütün $x, y \in {}^*A$ için ${}^*f(x) \approx {}^*f(y)$ ise $A$ üzerinde düzgün süreklidir.
:::

::: proof
2\. maddeyi ispatlıyoruz. $f$ düzgün sürekli olsun, ${}^*A$ içinde $x \approx y$ olsun ve $e > 0$ bir gerçek sayı olsun. “$u, v \in A$ ve $\lvert u - v \rvert < \delta$ ise $\lvert f(u) - f(v) \rvert < e$” cümlesinin doğru olduğu bir $\delta > 0$ gerçek sayısı vardır. Aktarım gereğince cümle ${}^*A$ ve ${}^*f$ için doğrudur. $\lvert x - y \rvert < \delta$ olduğundan $\lvert {}^*f(x) - {}^*f(y) \rvert < e$ elde ederiz. Bu her $e$ için geçerlidir, dolayısıyla ${}^*f(x) \approx {}^*f(y)$.

Tersine, $f$'nin düzgün sürekli olmadığını varsayalım. O zaman bir $e > 0$ gerçek sayısı ve her $i \in \mathbb{N}$ için $\lvert x(i) - y(i) \rvert < 1/(i + 1)$ ve $\lvert f(x(i)) - f(y(i)) \rvert \geq e$ olan $x(i), y(i) \in A$ noktaları vardır. Łoś teoremi gereğince $\lvert [x] - [y] \rvert < \varepsilon$, dolayısıyla $[x] \approx [y]$, ve $\lvert {}^*f([x]) - {}^*f([y]) \rvert \geq e$ olur. Demek ki ${}^*f([x]) \not\approx {}^*f([y])$.

1\. maddenin ispatı, $v$, $y$ ve $y(i)$ yerine $a$ gerçek sayısıyla, aynıdır.
:::

1\. maddede noktalardan biri $A$ içindeki bir gerçek sayıdır. 2. maddede iki nokta da ${}^*A$'yı dolaşır ve $A$'nın herhangi bir noktasına yakın olmaları gerekmez.

::: example ex:ulpr-one-over-x ($(0, 1)$ üzerinde $1/x$ fonksiyonu)
$A = (0, 1)$ üzerinde $f(x) = 1/x$ olsun. $a \in A$ gerçek sayı ve $x \approx a$ ise $\operatorname{st}(x) = a \neq 0$ olur ve $f(x) - f(a) = (a - x)/(ax)$ sonsuz küçüktür. Dolayısıyla $f$ her noktada süreklidir. Şimdi ${}^*A$ içinde $x = \varepsilon$ ve $y = \varepsilon + \varepsilon^2$ alın. Bunlar sonsuz yakındır ve
$$ \frac{1}{\varepsilon} - \frac{1}{\varepsilon + \varepsilon^2} = \frac{\varepsilon^2}{\varepsilon^2 (1 + \varepsilon)} = \frac{1}{1 + \varepsilon} , $$
farkının standart kısmı $1$'dir. Demek ki $f$ düzgün sürekli değildir. $\varepsilon = 0.1$ olan terimde noktalar $0.1$ ve $0.11$'dir; $10$ ve $9.09\dots$ değerleri arasındaki fark $1/1.1$'dir. İki nokta da $A$ içinde olmayan $0$'a yakındır.
:::

${}^*A$'nın her noktası $A$'nın bir noktasına yakınsa bu olamaz. Böylece N1'in alt dizilerle ispatladığı Heine ve Cantor teoremini elde ederiz (@thm:heine-cantor).

::: corollary cor:ulpr-heine-cantor (Heine ve Cantor)
Sürekli bir $f \colon [a, b] \to \mathbb{R}$ fonksiyonu düzgün süreklidir.
:::

::: proof
${}^*[a, b]$ içinde $x \approx y$ olsun. Aktarım gereğince $a \leq x \leq b$ olur, dolayısıyla $x$ sonludur. $r = \operatorname{st}(x) = \operatorname{st}(y)$ olsun. O zaman @prop:ulpr-standard-part gereğince $a \leq r \leq b$ olur. $f$, $r$'de sürekli olduğundan ${}^*f(x) \approx f(r) \approx {}^*f(y)$ elde ederiz.
:::

::: check chk:ulpr-hyperreals
1. $(3 + \varepsilon)^2$'nin ve $\dfrac{2 + \varepsilon}{1 - \varepsilon}$'nin standart kısmını bulun.
2. En küçük pozitif sonsuz küçük sayı var mıdır? En büyüğü var mıdır?
3. N1'in $\mathbb{R}$ hakkındaki hangi cümlesi ${}^*\mathbb{R}$ içinde yanlıştır: pozitif sayıların karekökleri olduğu mu, yoksa boş olmayan sınırlı kümelerin en küçük üst sınırları olduğu mu? Aktarım neden ikisini de vermez?
:::

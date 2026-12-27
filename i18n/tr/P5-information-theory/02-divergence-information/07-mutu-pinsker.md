---
title: Pinsker eşitsizliği
source: content/P5-information-theory/02-divergence-information/07-mutu-pinsker.md
source_hash: "d55290fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0.03$ bitlik bir ıraksama kulağa küçük gelir. Ama görebildiğimiz olaylar hakkında ne söyler? Bir olayın $p$ altındaki ve $q$ altındaki olasılıkları birbirinden ne kadar farklı olabilir?

P1 bunu [[total-variation-distance|toplam varyasyon]] $d_{TV}(p, q)$ ile ölçer. Bu, $\lvert p(A) - q(A) \rvert$ ifadesinin bütün $A \subseteq \mathcal{X}$ kümeleri üzerindeki en büyük değeridir. @prop:markov-tv-formula gereğince bu değer, bütün $\lvert p(x) - q(x) \rvert$ sayılarının toplamının yarısıdır ve $A = \{x : p(x) > q(x)\}$ kümesi bu değere ulaşır.

::: theorem thm:mutu-pinsker (Pinsker eşitsizliği) {lean="none: not in Mathlib"}
$\mathcal{X}$ üzerindeki bütün $p$ ve $q$ dağılımları için şu geçerlidir:
$$ D(p \,\Vert\, q) \ge \frac2{\ln 2} \, d_{TV}(p, q)^2 . $$ {#eq:mutu-pinsker}
$\mathcal{X}$ en az iki harf içeriyorsa, $\frac2{\ln 2} = 2.885$ sabiti, bunun bütün $p$ ve $q$ için geçerli olduğu en büyük sabittir.
:::

::: proof
*İki nokta yeterlidir.* $A = \{x : p(x) > q(x)\}$, $a = p(A)$ ve $b = q(A)$ olsun. O zaman $d_{TV}(p, q) = a - b$ olur. @thm:mutu-divergence-processing gereğince $D(p \,\Vert\, q) \ge d(a \,\Vert\, b)$ olur. Demek ki bize gereken şudur:
$$ d(a \,\Vert\, b) \ge \frac2{\ln 2} (a - b)^2 \quad \text{bütün sayılar için: } a, b \in [0, 1] . $$ {#eq:mutu-pinsker-two}

*İki uç.* $b = 0$ ya da $b = 1$ ise, $a \ne b$ için $d(a \,\Vert\, b) = \infty$ olur, $a = b$ için de her iki taraf $0$'dır.

*$0 < b < 1$ durumu.* $a$'yı sabit tutalım ve $g(b) = d(a \,\Vert\, b) - \frac2{\ln 2} (a - b)^2$ diyelim. $d(a \,\Vert\, b)$ ifadesinin $b$'ye göre türevi $\frac1{\ln 2} \big( {-\frac ab} + \frac{1 - a}{1 - b} \big) = \frac{b - a}{\ln 2 \cdot b(1 - b)}$ olur. Buna göre şunu buluruz:
$$ g'(b) = \frac{b - a}{\ln 2} \Big( \frac1{b(1 - b)} - 4 \Big) . $$ {#eq:mutu-pinsker-derivative}
$b(1 - b) \le \frac14$ olduğundan parantez negatif değildir. Demek ki @prop:derivative-sign-monotone gereğince $g$, $b < a$ için azalır ve $b > a$ için artar. $0 < a < 1$ ise en küçük değer $g(a) = 0$'dır. $a = 0$ ise $g$, $(0, 1)$ üzerinde artar. Orada $g(b) = -\log(1 - b) - \frac2{\ln 2} b^2$ ifadesi $b \to 0$ iken $0$'a yakınsar, dolayısıyla $g \ge 0$ olur. $a = 1$ durumu, madenî paraların iki yüzünü birbiriyle değiştirirsek elde edilir.

*Sabit.* $\mathcal{X}$ kümesinin iki harfini alalım ve diğerlerine her iki dağılım altında $0$ olasılığını verelim. $a = \frac12 + \varepsilon$ ve $b = \frac12$ madenî paraları için toplam varyasyon $\varepsilon$'dur. $a \mapsto d(a \,\Vert\, \frac12)$ fonksiyonunun $\frac12$ noktasındaki değeri $0$, türevi $0$'dır ve oradaki ikinci türevi $\frac4{\ln 2}$ olur. Demek ki @thm:taylor-lagrange gereğince $d(\frac12 + \varepsilon \,\Vert\, \frac12)/\varepsilon^2 \to \frac2{\ln 2}$ olur ($\varepsilon \to 0$ iken). Daha büyük bir sabit mümkün değildir.
:::

Nat cinsinden eşitsizlik $D \ge 2 \, d_{TV}^2$ olur. @fig:mutu-pinsker, $b = \frac12$ durumunu gösterir.

::: figure fig:mutu-pinsker {fig=p5-mutu-pinsker width=1.0 panels=2}
Solda: $d(a \,\Vert\, \frac12)$ ıraksaması ve $\frac2{\ln 2} (a - \frac12)^2$ parabolü. Sağda: ikisinin oranı. Bu oran $a = \frac12$ limitinde $1$'dir ve her iki uçta $2 \ln 2 = 1.386$ değerine kadar büyür.
:::

::: example ex:mutu-pinsker-numbers (Eşitliğe yakın ve eşitlikten uzak)
$0.6$ ve $0.5$ madenî paraları için ıraksama $0.02905$, sınır ise $2.885 \cdot 0.1^2 = 0.02885$ olur. Sınır neredeyse kesindir. $0.9$ ve $0.5$ için değerler $0.531$ ve $0.462$ olur. Öbür yönde, aynı $0.462$ sınırına karşılık $d(0.5 \,\Vert\, 0.9) = 0.737$ olur.
:::

## İki madenî parayı ayırt etmek için kaç atış gerekir?

Pinsker eşitsizliği ve zincir kuralı, mümkün olan her test için bir alt sınır verir. Bu, ıraksamanın yaygın bir kullanımıdır: ıraksama örneklemler üzerinde toplanır, toplam varyasyon ise toplanmaz.

::: example ex:mutu-coins-count (0.5 ve 0.6 madenî paraları)
Bir madenî parayı $n$ kez atıyoruz. Paranın olasılığı $0.5$ ($p$ dağılımı) ya da $0.6$'dır ($q$ dağılımı). Bir test, kelimelerden oluşan bir $A$ kümesidir ve $A$ içindeki bir kelime için “$p$” deriz. İki hata $p^n(A^c)$ ve $q^n(A)$ olur. Toplamları şudur:
$$ p^n(A^c) + q^n(A) = 1 - \big( p^n(A) - q^n(A) \big) \ge 1 - d_{TV}(p^n, q^n) . $$ {#eq:mutu-error-sum}
Toplamın en çok $0.1$ olmasını istiyoruz. O zaman $d_{TV}(p^n, q^n) \ge 0.9$ olur. @thm:mutu-pinsker ve @prop:mutu-divergence-chain gereğince şunu buluruz:
$$ n \, D(q \,\Vert\, p) = D(q^n \,\Vert\, p^n) \ge \frac2{\ln 2} \cdot 0.9^2 = 2.337 . $$
Burada $D(q \,\Vert\, p) = 0.02905$ olduğundan $n \ge 81$ olur. Ne kadar akıllıca olursa olsun, $80$ atışlı hiçbir test yeterince iyi değildir.

Kesin sayı programdan gelir: hataların en iyi toplamı ilk kez $n = 267$ iken $0.1$'e iner. Sınırın büyüklük mertebesi doğrudur, ama sınır olması gerekenin yaklaşık üçte biri kadardır.
:::

Aynı adım iki değişkenin bağımlılığını da sınırlar. $I(X; Y) \le \varepsilon$ ise, ortak dağılım ile bağımsız değişkenlerin dağılımı arasındaki fark, ikililerden oluşan her küme üzerinde en çok $\sqrt{\varepsilon \ln 2/2}$ olur. $\varepsilon = 0.01$ için bu $0.059$'dur.

## Öbür yönde bir eşitsizlik yoktur

Toplam varyasyonun küçük olması ıraksamayı küçük yapmaz. $p$, olasılığı $\varepsilon$ olan madenî para, $q$ da olasılığı $0$ olan madenî para olsun. O zaman $d_{TV}(p, q) = \varepsilon$, ama $D(p \,\Vert\, q) = \infty$ olur.

$q$'nun hiç sıfırı yoksa ıraksama sonludur, ama yine de büyük olabilir. $\varepsilon \in (0, \frac12)$ ve $q(1) = 2^{-1/\varepsilon^2}$ için şu geçerlidir:
$$ d(\varepsilon \,\Vert\, q(1)) \ge \varepsilon \log \frac1{q(1)} - h(\varepsilon) \ge \frac1\varepsilon - 1 , $$
oysa toplam varyasyon $\varepsilon$'dan küçüktür. Öbür yönde bir sınır için $q$'nun bir alt sınırı gerekir. @exr:mutu-chi-square böyle bir sınırı ispatlar: bütün $x$ için $q(x) \ge q_0 > 0$ ise, $D(p \,\Vert\, q) \le \frac2{q_0 \ln 2} d_{TV}(p, q)^2$ olur.

::: check chk:mutu-pinsker
1. İki dağılımın ıraksaması $D(p \,\Vert\, q) = 0.001$. Bir olayın $q$ altındaki olasılığı $0.3$. Pinsker eşitsizliğine göre, bu olayın $p$ altındaki olasılığı hangi değerleri alabilir?
2. Hangi $a$ değerleri için @eq:mutu-pinsker-two eşitsizliğinin $b = \frac12$ alındığında sağ tarafı sol tarafına eşittir?
3. @ex:mutu-coins-count içindeki $n$ için alt sınır neden $D(q \,\Vert\, p)$ ifadesini kullanır da $D(p \,\Vert\, q)$ ifadesini kullanmaz?
:::

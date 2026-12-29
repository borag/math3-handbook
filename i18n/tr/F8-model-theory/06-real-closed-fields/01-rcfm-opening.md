---
title: "Kökleri işaretlerle saymak"
source: content/F8-model-theory/06-real-closed-fields/01-rcfm-opening.md
source_hash: "3c4d4f31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım gerçek sayılar üzerinde iki hesap yapar. Birincisi, bir denklem çözmeden kökleri sayar. İkincisi, dördüncü dereceden bir polinom hakkındaki bir ifadeden “her $x$ için” niceleyicisini kaldırır. Bölümün geri kalanı ikisinin de genel olarak işlediğini gösterir.

## Bir polinomlar zinciri

$p(x) = x^3 - 3x + 1$ olsun. Bir polinomlar listesi yaparız. Birincisi $p$, ikincisi $p' = 3x^2 - 3$ türevidir. Sonraki her üye, sondan bir önceki üye sonuncuya bölündüğünde kalanın ters işaretlisidir. Kalanlı bölme şunu verir:
$$ x^3 - 3x + 1 = \tfrac{1}{3} x \, (3x^2 - 3) + (-2x + 1) , \qquad 3x^2 - 3 = \left(\tfrac{3}{2} x + \tfrac{3}{4}\right) (2x - 1) - \tfrac{9}{4} . $$
Demek ki liste şudur:
$$ p_0 = x^3 - 3x + 1 , \quad p_1 = 3x^2 - 3 , \quad p_2 = 2x - 1 , \quad p_3 = \tfrac{9}{4} . $$
Liste burada durur, çünkü bir sonraki kalan $0$'dır. Buna $p$'nin *Sturm zinciri* deriz.

Bir $a$ sayısı için $V(a)$, $p_0(a), p_1(a), p_2(a), p_3(a)$ listesindeki işaret değişimlerinin sayısı olsun. Önce değeri $0$ olan üyeleri çıkarır, sonra işareti farklı olan komşuları sayarız.

::: example ex:rcfm-chain (Zincirin dört değeri)
Tablo dört noktadaki değerleri verir.

| $a$ | $p_0(a)$ | $p_1(a)$ | $p_2(a)$ | $p_3(a)$ | $V(a)$ |
| --- | --- | --- | --- | --- | --- |
| $-2$ | $-1$ | $9$ | $-5$ | $9/4$ | $3$ |
| $0$ | $1$ | $-3$ | $-1$ | $9/4$ | $2$ |
| $1$ | $-1$ | $0$ | $1$ | $9/4$ | $1$ |
| $2$ | $3$ | $9$ | $3$ | $9/4$ | $0$ |

$a = 1$'de $0$ değeri çıkarılır ve $-, +, +$ işaretlerinde bir değişim vardır. Kısım 6.4'teki Sturm teoremi şunu söyler: $a < b$ ise ve $p(a)$, $p(b)$ sıfır değilse $V(a) - V(b)$, $p$'nin $(a, b)$ aralığındaki farklı köklerinin sayısıdır. Dört nokta kök değildir. Demek ki $p$'nin $(-2, 0)$, $(0, 1)$ ve $(1, 2)$ aralıklarının her birinde tam olarak bir kökü vardır ve $(-2, 2)$'de başka kökü yoktur.
:::

Büyük $\lvert x \rvert$ için her $p_i(x)$'in işareti, baş teriminin işaretidir. Büyük pozitif $x$ için işaretler $+, +, +, +$'dır, dolayısıyla $V = 0$ olur. Büyük negatif $x$ için $-, +, -, +$'dır, dolayısıyla $V = 3$ olur. Böylece $p$'nin toplam üç gerçek kökü vardır ve her biri için bir aralık bulduk. Birincisini kontrol edebiliriz: $p(-2) = -1 < 0 < 1 = p(0)$.

Yöntem, kalanlı bölmeyi ve birkaç sayının işaretini gerektirir. Resim gerektirmez ve hiçbir zaman bir kökün yaklaşık değerini almaz. Analizin tek bir olgusunu kullanır: bir polinomun iki komşu kökü arasında işareti değişmez. Kısım 6.3 bu olguyu bir aksiyom yapar.

## Hiçbir zaman negatif olmayan dördüncü dereceden bir polinom

Hangi $a$ ve $b$ gerçek sayıları için bütün gerçek $x$'lerde $x^4 + ax + b \geq 0$ olur? Soru, iki serbest değişkenli $\forall x \, (x^4 + ax + b \geq 0)$ formülüdür.

::: example ex:rcfm-quartic (Dördüncü dereceden bir polinom için koşul)
Gerçek $a$ ve $b$ için aşağıdakiler denktir.

1. Bütün gerçek $x$'ler için $x^4 + ax + b \geq 0$.
2. $b \geq 0$ ve $256 b^3 \geq 27 a^4$.

$\mathbb{R}$ üzerinde analiz kullanırız. $q(x) = x^4 + ax + b$ olsun. O zaman $q'(x) = 4x^3 + a$ kesin artandır ve tam olarak bir $x_0$ kökü vardır; bu, $4 x_0^3 = -a$ olan gerçek sayıdır. Demek ki $q$, $(-\infty, x_0]$ üzerinde azalır, $[x_0, \infty)$ üzerinde artar ve en küçük değeri şudur:
$$ q(x_0) = x_0 (x_0^3 + a) + b = \tfrac{3}{4} a x_0 + b . $$
$x_0$ ile $a$ sayılarının işaretleri zıttır, dolayısıyla $\tfrac{3}{4} a x_0 = -\tfrac{3}{4} \lvert a \rvert \lvert x_0 \rvert$ olur. Böylece 1, ancak ve ancak $b \geq \tfrac{3}{4} \lvert a \rvert \lvert x_0 \rvert$ ise geçerlidir. Bu eşitsizlik geçerliyken iki tarafı da $\geq 0$'dır ve küp almak $\geq 0$ olan sayıların sırasını korur. $\lvert x_0 \rvert^3 = \lvert a \rvert / 4$ ile sağ tarafın küpü $\tfrac{27}{64} \lvert a \rvert^3 \cdot \tfrac{\lvert a \rvert}{4} = \tfrac{27}{256} a^4$'tür. Demek ki 1, ancak ve ancak $b \geq 0$ ve $b^3 \geq \tfrac{27}{256} a^4$ ise geçerlidir.
:::

$256 b^3 - 27 a^4$ sayısı $x^4 + ax + b$'nin diskriminantıdır. Bölgenin sınırında polinomun katlı bir kökü vardır. Örneğin $x^4 - 4x + 3 = (x - 1)^2 (x^2 + 2x + 3)$'tür ve gerçekten de $256 \cdot 3^3 = 27 \cdot 4^4$'tür. @fig:rcfm-quartic bölgeyi gösterir.

::: figure fig:rcfm-quartic {fig=f8-rcfm-quartic width=0.62}
$-4 \leq a \leq 4$ olan ve bütün gerçek $x$'ler için $x^4 + ax + b \geq 0$ koşulunu sağlayan $(a, b)$ noktaları. Sınır, $b \geq 0$ olmak üzere $256 b^3 = 27 a^4$ eğrisidir. İşaretli $(-4, 3)$ noktasında polinomun çift katlı kökü $1$'dir. Bölge, resmin dışında yukarıya ve iki yana doğru sürer.
:::

$\forall x \, (x^4 + ax + b \geq 0)$ formülünün bir niceleyicisi vardır. 2. maddedeki koşulun niceleyicisi yoktur. Onu, sıralı cisimler dilinin parçası olmayan türevlerle ve küpköklerle bulduk. Kısım 6.6'daki Tarski teoremi, böyle bir koşulun her formül için var olduğunu söyler ve ispatı yalnızca cebir kullanır. O zaman aynı koşul her gerçek kapalı cisimde işe yarar ve bir programla bulunabilir.

::: check chk:rcfm-opening

1. $x^2 - 2$'nin Sturm zincirini hesaplayın ve onunla $(0, 2)$'deki kökleri sayın.
2. Bütün gerçek $x$'ler için $x^4 - 3x + 1 \geq 0$ mıdır? @ex:rcfm-quartic örneğini kullanın, sonra polinomun negatif olduğu bir nokta bulun.
3. @ex:rcfm-chain örneğindeki zincir için $V(1/2)$'yi hesaplayın. $(0, 1/2)$ ve $(1/2, 1)$ aralıklarından hangisi ortadaki kökü içerir?
:::

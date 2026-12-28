---
title: Gauss toplamları
source: content/T1-elementary-number-theory/04-reciprocity/04-rcp-gauss-sums.md
source_hash: "21fb616c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yasanın ikinci ispatı yeni bir nesneye ihtiyaç duyar. $p$ tek sayı olan bir asal olsun ve $\zeta = e^{2\pi i/p} = \cos(2\pi/p) + i \sin(2\pi/p)$ olsun. O zaman $\zeta^p = 1$ olur, yani $\zeta^a$ yalnızca $a$'nın $p$ modülündeki sınıfına bağlıdır ve $1, \zeta, \dots, \zeta^{p-1}$ sayıları birim çember üzerindeki $p$ kenarlı düzgün bir çokgenin köşeleridir. $p \nmid m$ olan bir $m$ tam sayısı için geometrik serinin toplamı şunu verir:
$$
\sum_{a=0}^{p-1} \zeta^{am} = \frac{\zeta^{pm} - 1}{\zeta^m - 1} = 0.
$$

::: definition def:rcp-gauss-sum
$p$ tek sayı olan bir asal olsun. $p$ modülündeki **Gauss toplamı** (Gauss sum) şu karmaşık sayıdır:
$$
g = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^a.
$$
Bu sayı, katsayıları $\pm 1$ olan $G(x) = \sum_{a=1}^{p-1} \left(\frac{a}{p}\right) x^a$ polinomunun $g = G(\zeta)$ değeridir.
:::

::: lean def:rcp-gauss-sum
:::

Yani $g$, kalan olan $a$ değerleri için $\zeta^a$ köşelerini toplar, kalan olmayanlar için bu köşeleri çıkarır.

::: example ex:rcp-gauss-five
$p = 5$ için kalanlar 1 ve 4'tür, bu yüzden $g = \zeta - \zeta^2 - \zeta^3 + \zeta^4$ olur. $\zeta^4 = \overline{\zeta}$ ve $\zeta^3 = \overline{\zeta^2}$ olduğundan bu toplam $2 \cos 72^\circ - 2 \cos 144^\circ$ eder. $\cos 72^\circ = (\sqrt 5 - 1)/4$ ve $\cos 144^\circ = -(\sqrt 5 + 1)/4$ olduğundan şu bulunur:
$$
g = \frac{\sqrt 5 - 1}{2} + \frac{\sqrt 5 + 1}{2} = \sqrt 5.
$$
@fig:rcp-gauss-sum-five içindeki resim, dört terimi vektör olarak çizer.
:::

::: figure fig:rcp-gauss-sum-five {fig=t1-rcp-gauss-sum-five width=0.5}
$p = 5$ için Gauss toplamı. $\zeta$ ve $\zeta^4$ terimleri (mavi) düzgün beşgenin köşeleridir. $-\zeta^2$ ve $-\zeta^3$ terimleri (turuncu) $180^\circ$ döndürülmüş köşelerdir. Dört vektör uç uca eklendiğinde gerçek eksen üzerinde $\sqrt 5 \approx 2.236$ noktasında biter.
:::

$p = 13$ için 1, 3, 4, 9, 10, 12 kalanları $a$, $13 - a$ ikilileri hâlinde gelir, çünkü $-1$ bir kalandır. Bu yüzden şu bulunur:
$$
g = 2\bigl(\cos\tfrac{2\pi}{13} + \cos\tfrac{6\pi}{13} + \cos\tfrac{8\pi}{13}\bigr) - 2\bigl(\cos\tfrac{4\pi}{13} + \cos\tfrac{10\pi}{13} + \cos\tfrac{12\pi}{13}\bigr) \approx 3.6056,
$$
öte yandan $\sqrt{13} \approx 3.6056$'dır. @fig:rcp-gauss-sum içindeki resim, on iki terimi gösterir. İki örnekte de $g^2 = p$ olur. $p = 3$ için $g = \zeta - \zeta^2 = i\sqrt 3$ ve $g^2 = -3$'tür. Genel kural bu kısmın ana sonucudur.

::: figure fig:rcp-gauss-sum {fig=t1-rcp-gauss-sum width=0.6}
13 modülündeki Gauss toplamının $\left(\frac{a}{13}\right) \zeta^a$ biçimindeki on iki terimi, uç uca eklenmiş hâlde. $a$ ve $13 - a$ için terimler birbirinin ayna görüntüsüdür, bu yüzden yol, orta noktasından geçen düşey doğruya göre simetriktir. Yol $\sqrt{13}$ noktasında biter.
:::

## Yerine koymalar

$x^p - 1$ modülündeki polinom denklikleri, $\zeta^p = 1$ kuralını takip etmeyi sağlar. Tam sayı katsayılı $A$ ve $B$ polinomları için, tam sayı katsayılı bir $U$ polinomuyla $A - B = (x^p - 1) U$ oluyorsa, $A$ ve $B$ polinomları $x^p - 1$ modülünde denktir. $m \geq p$ için $x^p - 1$ polinomu $x^m - x^{m-p}$ polinomunu böldüğünden, her $x^m$ kuvveti $x^r$ ile denktir. Burada $r$, $m$'nin $p$ ile bölünmesinden kalandır. Böyle bir denklikte $x = \zeta$ yazmak bir eşitlik verir, çünkü $\zeta^p - 1 = 0$'dır.

::: proposition prop:rcp-shift (Çarpanlı Gauss toplamları)
$p \nmid b$ olsun. O zaman $G(x^b) \equiv \left(\frac{b}{p}\right) G(x)$ denkliği $x^p - 1$ modülünde geçerlidir. Dolayısıyla şu eşitlik sağlanır:
$$
\sum_{a=1}^{p-1} \left(\frac{a}{p}\right) \zeta^{ab} = \left(\frac{b}{p}\right) g.
$$
:::

::: proof
$G(x^b) = \sum_a \left(\frac{a}{p}\right) x^{ab}$ olur ve $c \equiv ab \pmod p$, $0 < c < p$ olmak üzere $x^{ab} \equiv x^{c}$'dir. $a$, $1, \dots, p - 1$ değerlerini aldıkça $c$ de aynı değerleri alır, çünkü $b$ tersinirdir. @prop:qres-multiplicative gereğince $\left(\frac{c}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$ olur, yani $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)\left(\frac{c}{p}\right)$'dir. Dolayısıyla $G(x^b) \equiv \left(\frac{b}{p}\right) \sum_c \left(\frac{c}{p}\right) x^c$ olur. İkinci iddia için $x = \zeta$ koyun.
:::

## Bir Gauss toplamının karesi

$\Phi_p(x) = 1 + x + x^2 + \dots + x^{p-1}$ olsun. O zaman $(x - 1) \Phi_p(x) = x^p - 1$ olur ve yukarıdaki toplamda $m = 1$ alınca $\Phi_p(\zeta) = 0$ bulunur.

::: theorem thm:rcp-gauss-sum-square (Bir Gauss toplamının karesi)
$p$ tek sayı olan bir asal olsun. O zaman şunlar sağlanır:
$$
G(x)^2 \equiv \left(\frac{-1}{p}\right) \bigl(p - \Phi_p(x)\bigr) \pmod{x^p - 1}, \qquad g^2 = \left(\frac{-1}{p}\right) p.
$$
:::

::: proof
$\varepsilon = \left(\frac{-1}{p}\right)$ yazalım. $G(x)^2 = \sum_{a, b} \left(\frac{ab}{p}\right) x^{a+b}$ ifadesini açın ve üsleri $p$ modülünde indirgeyin. $0 \leq m < p$ için $x^m$'nin katsayısı $c_m = \sum_{a} \left(\frac{a(m - a)}{p}\right)$ olur. Bu, $p$ modülündeki tüm $a$ değerleri üzerinden alınan bir toplamdır, çünkü $a \equiv 0$ ya da $a \equiv m$ olan terimler 0'dır.

$m = 0$ için: $p - 1$ tane tersinir $a$'nın her biri için $\left(\frac{-a^2}{p}\right) = \varepsilon$ olur, bu yüzden $c_0 = \varepsilon (p - 1)$'dir.

$m \not\equiv 0$ için: $a = mt$ koyun. $a$, $p$ modülündeki sınıfları dolaştıkça $t$ de bu sınıfları dolaşır ve $a(m - a) = m^2 t(1 - t)$ olur. Böylece şu eşitlik elde edilir:
$$
c_m = \sum_t \left(\frac{t(1 - t)}{p}\right) = \varepsilon \sum_t \left(\frac{t^2 - t}{p}\right) = \varepsilon \sum_t \left(\frac{4t^2 - 4t}{p}\right) = \varepsilon \sum_t \left(\frac{(2t - 1)^2 - 1}{p}\right).
$$
$t$ sınıfları dolaştıkça $2t - 1$ de dolaşır, bu yüzden @prop:qres-quadratic-sum içinde $a = -1$ almak $c_m = -\varepsilon$ sonucunu verir. Dolayısıyla şu denklik elde edilir:
$$
G(x)^2 \equiv \varepsilon (p - 1) - \varepsilon (x + x^2 + \dots + x^{p-1}) = \varepsilon \bigl(p - \Phi_p(x)\bigr).
$$
$x = \zeta$ koyun ve $\Phi_p(\zeta) = 0$ eşitliğini kullanın. $g^2 = \varepsilon p$ bulunur.
:::

Yani $p \equiv 1 \pmod 4$ için $g = \pm\sqrt p$, $p \equiv 3 \pmod 4$ için $g = \pm i \sqrt p$ olur. Gauss bunu 1801'de biliyordu ama işareti bulması dört yıl daha sürdü. 1805'te işaretin her zaman $+$ olduğunu ispatladı ve ispatı 1811'de yayımladı. Yukarıdaki $p = 3, 5, 13$ örnekleri bununla uyuşur. $\sqrt{\pm p}$ karekökü artık birim köklerin toplamı olarak yazılır ve bir sonraki kısım yasanın ispatını bu olgudan çıkarır.

::: check chk:rcp-gauss-sums
1. 7 modülündeki Gauss toplamını $\zeta$'nın kuvvetlerinin toplamı olarak yazın ve $g^2$'nin ne olduğunu söyleyin.
2. $p = 5$ ve $b = 2$ için @prop:rcp-shift önermesini kontrol edin: $\sum_a \left(\frac{a}{5}\right) \zeta^{2a}$ toplamını açıp yazın.
3. İspattaki $c_m$ katsayısını $p = 5$ ve $m = 1$ için terimleri listeleyerek bulun.
:::

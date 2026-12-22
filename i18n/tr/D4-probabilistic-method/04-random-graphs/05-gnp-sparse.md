---
title: "Seyrek rastgele çizgeler"
source: content/D4-probabilistic-method/04-random-graphs/05-gnp-sparse.md
source_hash: "0cb31d1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $c > 0$ bir sabit olmak üzere $p = c/n$ olsun; o zaman bir derece, @thm:poisson-limit gereğince dağılımda, beklenen değeri $c$ olan Poisson dağılımına yakınsar. Bu kısım $c < 1$ durumunu ve bütün $c$'ler için kısa döngüleri ele alır.

## Küçük bileşenler ve az döngü

$k$ köşeli bir $S$ kümesi, $k^{k - 2}$ ağaçtan birini taşıdığında ve $S$'den en az bir köşe içeren başka hiçbir ikili ayrıt olmadığında ağaç olan bir bileşendir. Dolayısıyla sabit $k$ için, $k$ köşeli ağaç bileşenlerin beklenen sayısı
$$ \binom{n}{k} k^{k - 2} p^{k - 1} (1 - p)^{k(n - k) + \binom{k}{2} - k + 1} \sim n \, \frac{k^{k - 2} c^{k - 1} e^{-ck}}{k!} , $$ {#eq:gnp-tree-components}
olur ve bunun $k/n$ katı, @fig:gnp-sparse içindeki noktaları verir.

::: figure fig:gnp-sparse {fig=d4-gnp-sparse width=1}
$G(1000, 0.5/1000)$'in bir örneği (tohum 2026). (a) En büyük sekiz bileşen; hepsi ağaçtır. (b) $k$ köşeli bileşenlerde bulunan köşelerin oranı (sütunlar) ve $k^{k - 1} c^{k - 1} e^{-ck} / k!$ limiti (noktalar).
:::

::: theorem thm:gnp-subcritical (Kritik altı faz) {lean="none: exploration of components and branching estimates; the proof is long"}
$0 < c < 1$, $p = c/n$ ve $\alpha = c - 1 - \ln c$ olsun. O zaman $\alpha > 0$'dır ve her $K > 1/\alpha$ sabiti için yüksek olasılıkla

1. $G(n, p)$'nin her bileşeninin en çok bir döngüsü vardır ve
2. $G(n, p)$'nin her bileşeninin en çok $K \ln n$ köşesi vardır.
:::

İspat önce iki döngülü bileşenleri dışlar, sonra en çok bir döngülü hiçbir bileşenin büyük olmadığını gösterir. 1'e yakın $c$ için ikinci adım, kümenin içindeki ikililerin ayrıt olmamasını gerektirir; birinci adım bunu olanaklı kılar.

Bir teta çizgesi, iç köşeleri ayrık üç yolla birleştirilen iki köşedir. Sekiz biçimli bir çizge, yalnız bir ortak köşesi olan iki döngüdür. Bir halter çizgesi, ayrık iki döngü ve onları birleştiren bir yoldur.

::: lemma lem:gnp-two-cycles (Aynı bileşende iki döngü) {lean="none: a structural lemma on connected graphs with long case analysis"}
$F$, $e_F \ge v_F + 1$ olan bağlantılı bir çizge olsun. O zaman $F$ bir teta çizgesi, sekiz biçimli bir çizge ya da bir halter çizgesi içerir. Bunların $k$ köşeli olan her birinin $k + 1$ ayrıtı vardır ve köşeleri, $v_1 v_2, \dots, v_{k - 1} v_k$ ayrıt olacak ve öteki iki ayrıt bazı $a, b$ için $v_1 v_a$ ve $v_k v_b$ olacak biçimde $v_1, \dots, v_k$ olarak listelenebilir.
:::

::: proof
$F$'nin bir $T$ kapsayan ağacı, $F$'nin $f_1, f_2$ ayrıtlarını içermez. $C_i$, $T + f_i$'nin döngüsü olsun; $f_2$, $C_2$ üzerindedir ama $C_1$ üzerinde değildir. $C_1$ ile $C_2$ ayrıksa aralarındaki en kısa bir yol bir halter çizgesi verir. Yalnız bir ortak köşeleri varsa sekiz biçimli bir çizge oluştururlar. Öteki durumda $C_2$'yi $f_2$'den her iki yönde, $C_1$ ile karşılaşana kadar izleyin; bu yol ve $C_1$ bir teta çizgesi oluşturur.

Uzunlukları $a$ ve $b$ olan döngülerden oluşan sekiz biçimli bir çizgenin $a + b - 1$ köşesi ve $a + b$ ayrıtı vardır. Bir halter ya da teta çizgesi, sırasıyla iki döngüye ya da bir döngüye, $l$ ayrıtlı ve $l - 1$ yeni köşeli bir yol ekler. Demek ki her biçimin ayrıt sayısı köşe sayısından bir fazladır. Ortak köşesi $x$ olan sekiz biçimli bir çizgede liste için birinci döngüde $x$'in yanından başlayın, döngüyü $x$'e kadar dolaşın, sonra ikinci döngüyü dolaşın. Kalan ayrıtlar $v_1 x$ ve $v_k x$'tir. Bir halter çizgesi için birinci döngüde yolun $x$ ucunun yanından başlayın, $x$'e kadar dolaşın, yol boyunca gidin ve ikinci döngüyü dolaşın. Bir teta çizgesinin uçları $x, y$, yolları $P_1, P_2, P_3$ olsun; burada yalnızca $P_3$ tek bir ayrıttan oluşabilir. $P_3$'ün içini $y$'den başlayarak, sonra $x$'i, $P_1$'in içini, $y$'yi ve $P_2$'nin içini listeleyin. Kalan ayrıtlar $v_1 y$ ve $v_k x$'tir.
:::

::: proof
@thm:gnp-subcritical teoreminin ispatı. $g(c) = c - 1 - \ln c$ için $g(1) = 0$ ve $(0, 1)$ üzerinde $g' < 0$'dır, dolayısıyla $\alpha > 0$'dır.

Adım 1. @lem:gnp-two-cycles gereğince iki döngülü bir bileşen, $k$ köşeli ve $k + 1$ ayrıtlı bir biçim içerir ve bu biçim $k$ köşeden oluşan bir liste ve $a, b \in [k]$ ile verilir. Dolayısıyla olasılık en çok şudur:
$$ \sum_{k \ge 3} n^k k^2 \Big( \frac{c}{n} \Big)^{k + 1} = \frac{c}{n} \sum_{k \ge 3} k^2 c^k = O\Big( \frac{1}{n} \Big) , $$
çünkü $c < 1$'dir.

Adım 2. $E_k$, $k$ köşeli ve en çok bir döngülü bileşenlerin beklenen sayısı olsun. $k$ köşe üzerinde bir döngülü en çok $k^{k - 2} \binom{k}{2} \le k^k / 2$ bağlantılı çizge vardır ve $j \le k$ ayrıtlı bir bileşen, ondan en az bir köşe içeren öteki ikililerin ayrıt olmamasını gerektirir. Buradan
$$ E_k \le \binom{n}{k} \Big( k^{k - 2} p^{k - 1} + \frac{k^k p^k}{2} \Big) (1 - p)^{kn - k^2/2 - 3k/2} . $$
Şimdi $\binom{n}{k} \le n^k e^{-k(k - 1)/(2n)} (e/k)^k$'dir ve son çarpan en çok $e^{-ck} e^{c k^2 / (2n) + 3ck/(2n)}$'dir. $k^2/(2n)$'li terimlerin toplamı $-(1 - c) k^2/(2n) \le 0$, ötekilerin toplamı en çok 2'dir. Ortadaki çarpan en çok $k^k c^k n^{-k} (n/c + n)$'dir. Hepsi birlikte
$$ E_k \le e^2 \Big( \frac{1}{c} + 1 \Big) n \, \big( c e^{1 - c} \big)^k = A \, n \, e^{-\alpha k} , \qquad A = e^2 \Big( \frac{1}{c} + 1 \Big) , $$
verir, çünkü $c e^{1 - c} = e^{\ln c + 1 - c} = e^{-\alpha}$'dır. $k \ge K \ln n$ üzerinden toplayın:
$$ \sum_{k \ge K \ln n} E_k \le \frac{A \, n \, e^{-\alpha K \ln n}}{1 - e^{-\alpha}} = \frac{A}{1 - e^{-\alpha}} \, n^{1 - \alpha K} \to 0 , $$
çünkü $\alpha K > 1$'dir. Bu, adım 1 ile birlikte 2. maddeyi ispatlar.
:::

$1/\alpha$ sabiti doğru sabittir: en büyük bileşenin yüksek olasılıkla $(1 + o(1)) \ln n / \alpha$ köşesi vardır [@erdosrenyi1960]. $n = 1000$ için $\ln \ln n / \alpha$ mertebesindeki bir düzeltme hâlâ büyüktür, bu yüzden @fig:gnp-sparse içindeki en büyük bileşenin $\ln n / \alpha = 35.8$ değil, 11 köşesi vardır.

::: pitfall pit:gnp-not-forest (Bütün küçük bileşenlerin ağaç olduğu doğru değildir)
@thm:gnp-subcritical, $G(n, c/n)$'nin bir orman olduğunu söylemez. Döngülerin beklenen sayısı $\sum_{k \ge 3} c^k/(2k) > 0$'a, çizgenin bir orman olması olasılığı ise 1'den küçük bir limite yakınsar.
:::

## Kısa döngüler

::: proposition prop:gnp-cycles-poisson (Kısa döngüler Poisson dağılımlıdır) {lean="none: rests on the method of moments"}
$c > 0$, $p = c/n$ olsun ve $Y_k$, sabit bir $k \ge 3$ için, $G(n, p)$ içindeki $k$ uzunluğundaki döngülerin sayısı olsun. O zaman $Y_k$ dağılımda, beklenen değeri $\lambda_k = c^k / (2k)$ olan Poisson dağılımına yakınsar. Özel olarak $\mathbb{P}(G(n, c/n) \text{ üçgen içermez}) \to e^{-c^3/6}$ olur.
:::

::: proof
$r \ge 1$'i sabitleyin. $Y_k^{\underline{r}}$, çizgede bulunan farklı $k$-döngülerden oluşan sıralı $r$-lileri sayar. Birleşimi $F$ olan bir $r$-li $p^{e_F}$ olasılıkla bulunur.

Ayrık döngülerden oluşan $r$-liler için $e_F = kr$'dir ve bunların sayısı $n^{\underline{kr}}/(2k)^r$ ile $(n^{\underline{k}}/(2k))^r$ arasındadır, dolayısıyla katkıları, @prop:altr-short-cycles önermesindeki gibi, $\lambda_k^r + o(1)$'dir.

Öteki her $r$-lide iki döngünün ortak bir köşesi vardır ve bunların $F$ içindeki bileşeninin ayrıt sayısı köşe sayısından fazladır; öteki her bileşenin ise en az köşesi kadar ayrıtı vardır. Dolayısıyla $e_F \ge v_F + 1$'dir. Köşelerin $n^v$ seçimi ve bu köşeler üzerindeki $r$-lilerin sabit $D_v$ sayısı ile, bunların katkısı en çok şudur:
$$ \sum_{v \le kr} D_v \, n^v \Big( \frac{c}{n} \Big)^{v + 1} = O\Big( \frac{1}{n} \Big) . $$
Demek ki @prop:gnp-factorial-moments uygulanır.
:::

Demek ki “bir üçgen içerir” özelliğinin $1/n$ kaba eşiği vardır. Aynı ispat, $Y_3, \dots, Y_L$'nin birlikte, dağılımda bağımsız Poisson değişkenlerine yakınsadığını gösterir; $c < 1$ için de çizgenin bir orman olması olasılığı $\sqrt{1 - c}\, e^{c/2 + c^2/4}$'e yakınsar [@erdosrenyi1960].

::: check chk:gnp-sparse
1. $c = 1/2$ ve $c = 0.9$ için $\alpha = c - 1 - \ln c$'yi hesaplayın. @thm:gnp-subcritical gereğince $G(10^6, c/10^6)$'nın bileşenleri ne kadar büyük olabilir?
2. $G(n, c/n)$ içindeki 2 köşeli ağaç bileşenlerin beklenen sayısının limitteki ifadesini @eq:gnp-tree-components ile bulun ve bunu yalıtılmış ayrıtların beklenen sayısı $\binom{n}{2} p (1 - p)^{2n - 4}$ ile karşılaştırarak kontrol edin.
3. $G(n, 2/n)$'nin 4 uzunluğunda döngüsü olmamasının limit olasılığı kaçtır?
:::

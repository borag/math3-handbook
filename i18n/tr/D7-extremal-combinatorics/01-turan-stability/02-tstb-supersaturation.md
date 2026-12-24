---
title: Bir ayrıt fazla
source: content/D7-extremal-combinatorics/01-turan-stability/02-tstb-supersaturation.md
source_hash: "3abe6506"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maksimumun altına bakmadan önce üstüne bakıyoruz. @thm:tur-mantel gereğince $\lfloor n^2/4 \rfloor + 1$ ayrıtlı bir çizgede bir üçgen vardır. Çizgede bir üçgen mi vardır, yoksa birçok üçgen mi? $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ çizgesinin büyük parçasına bir $xy$ ayrıtı ekleyin. O zaman $xy$, öbür parçanın $\lfloor n/2 \rfloor$ köşesinin her biriyle bir üçgen oluşturur ve başka üçgen yoktur. @fig:tstb-rademacher bunu $n = 10$ için gösteriyor.

::: figure fig:tstb-rademacher {fig=d7-tstb-rademacher width=0.62}
Alt parçasına bir $xy$ ayrıtı daha eklenmiş $T_2(10) = K_{5,5}$ Turán çizgesi, toplam 26 ayrıt. Bu ayrıt ve iki ucu, üstteki 5 köşenin her biriyle bir üçgen oluşturur. Bu üçgenlerin yukarı giden on kenarı koyu çizilmiştir.
:::

Rademacher, hiçbir çizgenin bundan daha iyisini yapamadığını ispatladı.

::: theorem thm:tstb-rademacher (Rademacher teoremi)
$n \ge 1$ olsun. $n$ köşeli ve $\lfloor n^2/4 \rfloor + 1$ ayrıtlı her çizgede en az $\lfloor n/2 \rfloor$ üçgen vardır.
:::

::: proof
Plan: $n$ üzerinde tümevarım kullanır ve derecesi en küçük olan bir $v$ köşesini sileriz. Ayrıt sayısı, $v$'nin derecesi en çok $\lfloor n/2 \rfloor$ olacak şekildedir. Tek $n$ için küçük çizgede zaten yeterince üçgen vardır. Çift $n$ için bir üçgen daha eksiktir ve onu $v$'de buluruz ya da çizge @fig:tstb-rademacher içindeki biçimdedir.

$n \le 2$ için bu kadar çok ayrıtlı bir çizge yoktur. $n = 3$ için çizge bir üçgendir. $n \ge 4$ olsun, $G$'nin $m = \lfloor n^2/4 \rfloor + 1$ ayrıtı olsun ve teoremin $n - 1$ için doğru olduğunu varsayalım. $n - 1$ köşeli ve $\lfloor (n-1)^2/4 \rfloor + 1$ sayısından fazla ayrıtlı bir çizgede de en az $\lfloor (n - 1)/2 \rfloor$ üçgen olduğuna dikkat edin, çünkü önce ayrıt silebiliriz. $v$, derecesi $d(v)$ en küçük olan bir köşe olsun.

*Durum 1: $n = 2k + 1$.* Burada $k \ge 2$ ve $m = k^2 + k + 1$ olur. Derecelerin ortalaması şudur:
$$ \frac{2m}{n} = \frac{2k^2 + 2k + 2}{2k + 1} = k + \frac{k + 2}{2k + 1} < k + 1 , $$
bu yüzden $d(v) \le k$ olur. $G - v$ çizgesinin $2k$ köşesi ve en az $k^2 + 1$ ayrıtı vardır, bu yüzden en az $k = \lfloor n/2 \rfloor$ üçgeni vardır.

*Durum 2: $n = 2k$.* Burada $k \ge 2$ ve $m = k^2 + 1$ olur. Derecelerin ortalaması $k + \frac{1}{k} < k + 1$ olduğundan $d(v) \le k$ olur. $G - v$ çizgesinin $2k - 1$ köşesi vardır ve $\lfloor (2k-1)^2/4 \rfloor = k^2 - k$ olur.

$d(v) \le k - 1$ ise $G - v$ çizgesinin en az $k^2 - k + 2$ ayrıtı vardır. Bu çizgede bir üçgen vardır ve bu üçgenin bir ayrıtını sileriz. Geriye en az $k^2 - k + 1$ ayrıt kalır, bu yüzden en az $k - 1$ üçgen kalır. Yok edilen üçgenle birlikte en az $k$ üçgen vardır.

$d(v) = k$ ise $G - v$ çizgesinin $k^2 - k + 1$ ayrıtı ve en az $k - 1$ üçgeni vardır. $v$'nin iki komşusu birbirine komşuysa $v$ bir üçgende bulunur ve $k$ üçgenimiz olur. Aksi hâlde $N(v)$, $k$ köşeli bir bağımsız kümedir. Her $u \in N(v)$ için $d(u) \ge d(v) = k$ olur ve $u$'nun bütün komşuları, diğer $k$ köşenin oluşturduğu $W$ kümesindedir. Demek ki $u$, $W$'nin bütün köşelerine komşudur. Bu, $N(v)$ ile $W$ arasında $k^2$ ayrıt verir. $G$'nin son ayrıtı $W$'nin içinde olmak zorundadır ve $N(v)$'nin $k$ köşesinin her biriyle bir üçgen oluşturur.
:::

Demek ki maksimuma bir ayrıt eklendiğinde üçgen sayısı 0'dan $\lfloor n/2 \rfloor$ sayısına sıçrar.

## Moon ve Moser eşitsizliği

Bir $G$ çizgesi için $k_s(G)$, $s$ köşeli tam alt çizgelerin sayısı olsun. $G$ sabitse $k_s$ yazarız. Buna göre $k_1 = n$, $k_2 = m$ olur ve $k_3$ üçgenlerin sayısıdır. $k_s$, $k_{s-1}$ ile karşılaştırıldığında büyükse $k_{s+1}$ de $k_s$ ile karşılaştırıldığında büyüktür. Bunun nedeni, @fig:tstb-moon-moser içindeki gibi, bir köşede farklı olan tam alt çizge ikililerinin iki yoldan sayılmasıdır.

::: figure fig:tstb-moon-moser {fig=d7-tstb-moon-moser width=0.95}
$s = 3$ için iki yoldan sayma. $A = \{a_1, a_2, a_3\}$ üçgeni ve onun dışındaki bir $w$ köşesi. (a) $w$, $A$'nın bütün köşelerine komşuysa $A$'nın üç kenarının her biriyle bir üçgen oluşturur. (b) $w$ yalnızca $a_2$ ve $a_3$ köşelerine komşuysa bir kenarla, yani ortak $\{a_2, a_3\}$ yüzüyle bir üçgen oluşturur. (c) İki ayrıt eksikse böyle bir üçgen yoktur.
:::

::: theorem thm:tstb-moon-moser (Moon ve Moser eşitsizliği)
$s \ge 2$ olsun ve $G$, $n$ köşeli ve $k_s(G) > 0$ olan bir çizge olsun. O zaman şu eşitsizlik geçerlidir:
$$ \frac{k_{s+1}(G)}{k_s(G)} \ge \frac{1}{s^2 - 1} \left( \frac{s^2 k_s(G)}{k_{s-1}(G)} - n \right) . $$ {#eq:tstb-moon-moser}
:::

::: proof
Plan: $s$ köşeli ve tam olarak $s - 1$ ortak köşesi olan tam alt çizgelerin $(A, B)$ sıralı ikililerini iki yoldan sayarız. Alt sınır için ortak kısım üzerinden, üst sınır için $A$ ve yeni köşe üzerinden ilerleriz.

$k_s > 0$ olduğundan $k_{s-1} > 0$ da olur. $s - 1$ köşeli bir $C$ tam alt çizgesi için $a(C)$, $C$'yi içeren $s$ köşeli tam alt çizgelerin sayısı olsun. $A$ ile $B$'nin ortak kısmı olan $C$, $a(C)(a(C) - 1)$ sıralı ikili belirler, bu yüzden ikililerin sayısı şudur:
$$ P = \sum_C a(C)^2 - \sum_C a(C) . $$
Her $A$, $C$ kümelerinden $s$ tanesini içerir, bu yüzden $\sum_C a(C) = s k_s$ olur. Cauchy ve Schwarz eşitsizliği (@thm:cauchy-schwarz) gereğince $\sum_C a(C)^2 \ge (s k_s)^2 / k_{s-1}$ olur. Bu şunu verir:
$$ P \ge \frac{s^2 k_s^2}{k_{s-1}} - s k_s . $$

Üst sınır için $A$'yı sabit tutalım. Bir $B$ eşinin $A$ dışında tek bir $w$ köşesi vardır ve $w$, $A$'nın belki biri dışında bütün köşelerine komşudur. $w$, $A$'nın bütün köşelerine komşuysa $s$ eş verir. Biri dışında bütün köşelerine komşuysa bir eş verir. $c(A)$, $A$'nın bütün köşelerine komşu olan köşelerin sayısı olsun. Diğer $n - s - c(A)$ köşenin her biri en çok bir eş verir, bu yüzden $A$'nın eşlerinin sayısı en çok şudur:
$$ s\, c(A) + n - s - c(A) = (s - 1)\, c(A) + n - s $$
$s + 1$ köşeli her tam alt çizge $s + 1$ tane $A$ kümesi içerir, bu yüzden $\sum_A c(A) = (s + 1) k_{s+1}$ olur. Şunu elde ederiz:
$$ P \le (s - 1)(s + 1) k_{s+1} + (n - s) k_s . $$
$P$ için iki sınır birlikte $(s^2 - 1) k_{s+1} \ge s^2 k_s^2 / k_{s-1} - n k_s$ eşitsizliğini verir. Bunu $(s^2 - 1) k_s$ ile böleriz.
:::

::: example ex:tstb-26-edges (10 köşe ve 26 ayrıt)
$G$'nin $n = 10$ köşesi ve $m = 26 = \lfloor 100/4 \rfloor + 1$ ayrıtı olsun. @thm:tstb-rademacher gereğince en az 5 üçgeni vardır. Şimdi @eq:tstb-moon-moser eşitsizliğini $s = 2$, $k_1 = 10$ ve $k_2 = 26$ ile kullanın:
$$ k_3 \ge \frac{26}{3} \left( \frac{4 \cdot 26}{10} - 10 \right) = \frac{26 \cdot 0.4}{3} = 3.46\ldots $$
Üçgen sayısı bir doğal sayıdır, bu yüzden Moon ve Moser eşitsizliği en az 4 verir. Burada daha zayıftır. Çok sayıda ayrıt için ise güçlüdür: $K_{10}$ çizgesinde $m = 45$ olur ve sınır $\frac{45}{3}(18 - 10) = 120 = \binom{10}{3}$ olur.
:::

## Turán sayısının üstünde birçok tam alt çizge

Eşitsizliği $s = 2$ değerinden başlayıp yukarı doğru tekrar tekrar kullanabiliriz. Ayrıt sayısını, $x \ge 1$ bir gerçek sayı olmak üzere, $m = (1 - \frac{1}{x}) \frac{n^2}{2}$ biçiminde ifade edersek sonucu yazmak kolaydır. $n$'yi bölen bir $x$ doğal sayısı için bu, $T_x(n)$ çizgesinin ayrıt sayısıdır.

::: corollary cor:tstb-many-cliques (Ayrıt sayısından tam alt çizgeler)
$r \ge 1$ olsun ve $G$, $n \ge 1$ köşeli ve $m = \left( 1 - \frac{1}{x} \right) \frac{n^2}{2}$ ayrıtlı bir çizge olsun; burada $x \ge r$ bir gerçek sayıdır. O zaman şu eşitsizlik geçerlidir:
$$ k_{r+1}(G) \ge \left( \frac{n}{x} \right)^{r+1} \frac{x(x-1) \cdots (x - r)}{(r+1)!} . $$
:::

::: proof
Plan: Moon ve Moser eşitsizliği, $k_s/k_{s-1}$ için bir alt sınırı $k_{s+1}/k_s$ için bir alt sınıra dönüştürür ve bu sınırları çarparız.

$x = r$ ise sağ taraf 0'dır. $x > r$ olsun. $s$ üzerinde tümevarımla, $2 \le s \le r + 1$ için şunu gösteririz:
$$ k_{s-1} > 0 \quad \text{ve} \quad \frac{k_s}{k_{s-1}} \ge \frac{(x - s + 1)\, n}{s x} . $$ {#eq:tstb-ratio}
$s = 2$ için sol taraf $m/n = \frac{(x - 1) n}{2x}$ olur, yani eşitlik vardır. @eq:tstb-ratio eşitsizliğinin bir $s \le r$ için geçerli olduğunu varsayalım. O zaman $x > r \ge s$ olur, bu yüzden sağ taraf pozitiftir ve $k_s > 0$ olur. @eq:tstb-moon-moser gereğince şunu buluruz:
$$ \frac{k_{s+1}}{k_s} \ge \frac{n}{s^2 - 1} \left( \frac{s(x - s + 1)}{x} - 1 \right) = \frac{n}{s^2 - 1} \cdot \frac{(s - 1)(x - s)}{x} = \frac{(x - s)\, n}{(s + 1) x} . $$
Bu, $s + 1$ için @eq:tstb-ratio eşitsizliğidir. $s = 2, \dots, r + 1$ için oranların ve $k_1 = n = \frac{n}{x} \cdot x$ sayısının çarpımı istenen sınırdır.
:::

$r \ge 1$ ve $\varepsilon > 0$ sayılarını sabit tutalım ve $G$'nin en az $(1 - \frac{1}{r} + \varepsilon) \frac{n^2}{2}$ ayrıtı olsun. O zaman $1/x \le 1/r - \varepsilon$ olur, bu yüzden $x$, $r$'yi en az, yalnızca $r$ ve $\varepsilon$ sayılarına bağlı bir miktar kadar aşar. Yukarıdaki sonuç gereğince $G$'nin $r + 1$ köşeli en az $c\, n^{r+1}$ tam alt çizgesi vardır; burada $c > 0$ yalnızca $r$ ve $\varepsilon$ sayılarına bağlı bir sayıdır. Bu, mümkün olan en büyük mertebedir, çünkü $n$ köşenin $r + 1$ köşeli yalnızca $\binom{n}{r+1}$ alt kümesi vardır. Bu etkiye **kliklerin aşırı doygunluğu** (supersaturation of cliques) denir: Turán sayısının üstünde yalnızca bir $K_{r+1}$ değil, mümkün olan bütün $K_{r+1}$ çizgelerinin pozitif bir payı vardır. Bölüm 2 aynısını yasaklanan her çizge için ispatlar.

::: pitfall pit:tstb-one-more (Bir ayrıt ve pozitif bir pay)
$c\, n^{r+1}$ kopyalı aşırı doygunluk, sınırdan bir ayrıt değil, $\varepsilon n^2/2$ ayrıt fazlasını gerektirir. Bir ayrıt fazlası $\lfloor n/2 \rfloor$ üçgen verir, $c\, n^3$ üçgen vermez. @fig:tstb-rademacher içindeki çizge, bir ayrıt fazlasıyla daha iyi bir sınırın geçerli olmadığını gösterir.
:::

::: check chk:tstb-supersaturation
1. Bir çizgenin 8 köşesi ve 18 ayrıtı var. @thm:tstb-rademacher ve @eq:tstb-moon-moser bu çizgenin üçgenleri hakkında ne söyler?
2. $T_3(6)$ Turán çizgesi ve $s = 2$ için @eq:tstb-moon-moser eşitsizliğinde eşitlik olduğunu gösterin.
3. @cor:tstb-many-cliques, $0.3\, n^2$ ayrıtlı bir çizgenin üçgenleri için hangi sınırı verir?
:::

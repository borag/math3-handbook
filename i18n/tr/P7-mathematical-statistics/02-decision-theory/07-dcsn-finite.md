---
title: Sonlu bir parametre kümesi
source: content/P7-mathematical-statistics/02-decision-theory/07-dcsn-finite.md
source_hash: "f0303b7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Theta = \{\theta_1, \ldots, \theta_k\}$ olsun. O zaman bir önsel, toplamı $1$ olan $\pi_i \ge 0$ sayılarından oluşan bir $\pi = (\pi_1, \ldots, \pi_k)$ vektörüdür ve bir kuralın $k$ tane riski vardır.

## Risk kümesi

Bir $\delta$ kuralının *risk vektörü* $(R(\theta_1, \delta), \ldots, R(\theta_k, \delta))$'dır. $S$ **risk kümesi** (risk set), rastgeleleştirilmiş olsun ya da olmasın, $k$ riski de sonlu olan bütün kuralların risk vektörlerinin kümesidir. Böyle en az bir kural olduğunu varsayıyor ve ona $\delta_0$ diyoruz.

$S \subseteq [0, \infty)^k$ kümesi dışbükeydir. $\delta$ ve $\delta'$ kurallarının risk vektörleri $s$ ve $s'$ olsun ve $0 \le t \le 1$ olsun. $t \, \delta(x, \cdot) + (1 - t) \, \delta'(x, \cdot)$ çekirdeği, $\delta$'yı $t$ olasılığıyla, $\delta'$'yü $1 - t$ olasılığıyla seçen kuraldır. Risk vektörü $t s + (1 - t) s'$'dür.

Risk vektörü $s$ olan bir kuralın Bayes riski $\langle \pi, s \rangle = \sum_i \pi_i s_i$'dir. Bir $\theta_i$ noktasında riski sonsuz olan kuralların $S$ içinde bir noktası yoktur. Bunun önemi yoktur.

::: lemma lem:dcsn-risk-set (Risk kümesinden Bayes riskleri) {lean="none: a statement about the risk set, which Mathlib does not have"}
$\Theta$ üzerindeki her $\pi$ önseli için $r(\pi) = \inf_{s \in S} \, \langle \pi, s \rangle$'dir.
:::

::: proof
Sol taraf daha çok kural üzerinden bir infimumdur, dolayısıyla en çok sağ taraf kadardır. $\delta$, $r(\pi, \delta) < \infty$ koşulunu sağlayan bir kural olsun. $N \ge 1$ için $T_N$, $\max_i L(\theta_i, a) \le N$ olan bütün $a \in A$'ların kümesi olsun. $\delta_N$, $\delta(x, \cdot)$'den bir $a$ çeksin; $a \in T_N$ ise onu kullansın, değilse $\delta_0(x, \cdot)$'den yeni bir eylem çeksin. O zaman şu geçerlidir:
$$ \begin{aligned} R(\theta_i, \delta_N) &= \int \int_{T_N} L(\theta_i, a) \, \delta(x, da) \, P_{\theta_i}(dx) \\ &\quad + \int \delta(x, A \setminus T_N) \int L(\theta_i, a) \, \delta_0(x, da) \, P_{\theta_i}(dx) . \end{aligned} $$
Bu, en çok $N + R(\theta_i, \delta_0) < \infty$'dur, dolayısıyla $\delta_N$'nin $S$ içinde bir risk vektörü vardır. $N \to \infty$ alın. Bütün kayıplar sonludur, dolayısıyla $A \setminus T_N$ kümeleri azalarak boş kümeye iner. Birinci terim en çok $R(\theta_i, \delta)$'dır, ikincisi ise baskın yakınsaklık gereğince $0$'a yakınsar. $\pi_i > 0$ olan $i$'ler üzerinden toplayın: $r(\pi, \delta_N)$'nin üst limiti en çok $r(\pi, \delta)$'dır.
:::

## Minimaks teoremi

$V = \inf_\delta \max_i R(\theta_i, \delta)$, en büyük risklerin en küçüğü olsun. @eq:dcsn-prior-bound gereğince her önsel için $r(\pi) \le V$'dir.

::: theorem thm:dcsn-minimax-finite (Sonlu bir parametre kümesi için minimaks teoremi) {lean="none: Mathlib has only the inequality ProbabilityTheory.iSup_bayesRisk_le_minimaxRisk"}
$\Theta$ sonlu olsun ve riskleri sonlu olan bir kural bulunsun.

1. $r(\pi^*) = V$ olan bir $\pi^*$ önseli vardır. Demek ki $V = \max_\pi r(\pi)$'dir ve $\pi^*$ en elverişsizdir.
2. $S$ kapalıysa minimaks bir kural vardır. Her minimaks kural, $\pi^*$ için bir Bayes kuralıdır.
:::

::: proof
*Madde 1.* $Q = \{y \in \mathbb{R}^k : y_i < V \text{ şu değerlerin hepsi için: } i\}$ olsun. Bu küme açıktır, dışbükeydir ve boş değildir. $S$ ile kesişmez, çünkü hiçbir kuralın en büyük riski $V$'nin altında değildir. @thm:hahn-separation-open gereğince şunu sağlayan bir $w \ne 0$ vektörü ve bir $c$ sayısı vardır:
$$ \langle w, y \rangle < c \le \langle w, s \rangle \qquad \text{şunların hepsi için: } y \in Q , \ s \in S . $$ {#eq:dcsn-separate}
$y \in Q$'nun bir koordinatı, ötekiler sabit kalırken $-\infty$'a gidebilir. Demek ki hiçbir $w_i$ negatif değildir. $\sum_i w_i > 0$ ile bölün. O zaman $w$ bir $\pi^*$ önselidir. @eq:dcsn-separate içinde $y \to (V, \ldots, V)$ alın. Bu, bütün $s \in S$ için $V \le c \le \langle \pi^*, s \rangle$ verir ve @lem:dcsn-risk-set gereğince $r(\pi^*) \ge V$ olur.

*Madde 2.* $S$ içinde $\max_i s^{(m)}_i \to V$ olacak şekilde $s^{(1)}, s^{(2)}, \ldots$ seçin. Bu noktalar $[0, \infty)^k$'nin sınırlı bir parçasındadır. @thm:bolzano-weierstrass-rn gereğince bir alt dizi yakınsar ve $s$ limiti, $\max_i s_i = V$ ile $S$'dedir. Risk vektörü $s$ olan bir kural minimakstır. $\delta$ herhangi bir minimaks kural ise $r(\pi^*, \delta) \le \max_i R(\theta_i, \delta) = V = r(\pi^*)$ olur, dolayısıyla $\delta$, $\pi^*$ için bir Bayes kuralıdır.
:::

$\mathcal{X}$ ve $A$ sonluysa rastgeleleştirilmiş bir kural, olasılıklardan oluşan sonlu bir tablodur. Tablolar kompakt dışbükey bir küme oluşturur ve risk vektörü tablonun doğrusal bir fonksiyonudur. Demek ki $S$ kompakttır ve rastgeleleştirilmemiş kuralların sonlu sayıdaki risk vektörünün dışbükey örtüsüdür. Genel olarak $S$'nin kapalı olması gerekmez ve o zaman minimaks bir kural bulunmayabilir (@exr:dcsn-not-closed).

::: example ex:dcsn-coin (İki madenî para, üç atış)
Bir madenî paranın tura olasılığı $\frac13$ ya da $\frac23$'tür. Parayı üç kez atıyor, $X$ tura sayısını buluyor ve ikisinden birini söylüyoruz. Yanlış bir cevabın maliyeti $1$'dir. $m = 0, 1, 2, 3, 4$ için “$X \ge m$ ise $\frac23$ de” kurallarının risk vektörleri $(1, 0)$, $(\frac{19}{27}, \frac{1}{27})$, $(\frac{7}{27}, \frac{7}{27})$, $(\frac{1}{27}, \frac{19}{27})$ ve $(0, 1)$'dir. Bunlar, @fig:dcsn-risk-set (a) içinde $S$'nin sol alt tarafındaki köşelerdir. $m = 2$ kuralının riskleri eşittir ve bu kural $(\frac12, \frac12)$ önseli için Bayes kuralıdır. @thm:dcsn-minimax gereğince minimakstır ve değer $V = \frac{7}{27}$'dir.

Şimdi iki olasılık $\frac12$ ve $\frac34$ olsun. $m = 2$ kuralının riskleri $(\frac12, \frac{10}{64})$, $m = 3$ kuralınınkiler $(\frac18, \frac{37}{64})$'tür. İki nokta arasındaki doğru parçası köşegeni keser (@fig:dcsn-risk-set (b)). Minimaks kural $\frac{22}{51}$ olasılıkla $m = 3$'ü, aksi hâlde $m = 2$'yi kullanır. İki risk de $\frac{23}{68} = 0.338$'dir. Doğru parçasından geçen doğru, en elverişsiz önsel olan $\pi^* = (\frac{9}{17}, \frac{8}{17})$'ye diktir.
:::

::: figure fig:dcsn-risk-set {fig=p7-dcsn-risk-set width=1.0 panels=2}
İki madenî para ve üç atış için $S$ risk kümesi (boyalı). Değerin altındaki kare $S$'ye değer ve bir doğru iki kümeyi ayırır. (a) Olasılıklar $\frac13$ ve $\frac23$: kümeler $(\frac{7}{27}, \frac{7}{27})$ köşesinde birbirine değer. (b) Olasılıklar $\frac12$ ve $\frac34$: kümeler bir kenarın içindeki $(\frac{23}{68}, \frac{23}{68})$ noktasında birbirine değer, dolayısıyla minimaks kural rastgeleleştirilmiştir.
:::

## Kabul edilebilir her kural bir Bayes kuralıdır

Kuralların bir $\mathcal{C}$ kümesinin dışındaki her kural için $\mathcal{C}$ içinde daha iyi bir kural varsa $\mathcal{C}$'ye **tam sınıf** (complete class) denir. Daha küçük hiçbir parçası tam olmayan bir tam sınıf *minimaldir*. Her tam sınıf bütün kabul edilebilir kuralları içerir, çünkü hiçbir kural kabul edilebilir bir kuraldan daha iyi değildir.

::: theorem thm:dcsn-complete-class (Sonlu bir parametre kümesi için tam sınıf teoremi) {lean="none: Mathlib has no admissible rules and no risk set"}
$\Theta$ sonlu olsun.

1. Riskleri sonlu olan her kabul edilebilir kural, bir önsel için Bayes kuralıdır.
2. Bütün kuralların risklerinin sonlu ve $S$'nin kapalı olduğunu varsayın. O zaman kabul edilebilir kurallar bir tam sınıf oluşturur ve bu sınıf minimaldir. Demek ki Bayes kuralları da bir tam sınıf oluşturur.
:::

::: proof
*Madde 1.* $\delta$, risk vektörü $s \in S$ olan kabul edilebilir bir kural olsun ve $Q = \{y : y_i < s_i \text{ şu değerlerin hepsi için: } i\}$ olsun. $Q \cap S$'nin bir noktası daha iyi bir kurala ait olurdu. Demek ki iki küme ayrıktır. Son ispattaki gibi, bütün $s' \in S$ için $\langle \pi, s \rangle \le \langle \pi, s' \rangle$ olan bir $\pi$ önseli vardır. @lem:dcsn-risk-set gereğince $\delta$, $\pi$ için bir Bayes kuralıdır.

*Madde 2.* $\delta$, risk vektörü $s$ olan kabul edilemez bir kural olsun. $K = \{s' \in S : s'_i \le s_i \text{ şu değerlerin hepsi için: } i\}$ kümesi kapalıdır, sınırlıdır ve boş değildir. Demek ki koordinatların toplamı $K$ üzerinde, bir $s^*$ noktasında, en küçük değerini alır (@thm:bolzano-weierstrass-rn). $\delta^*$ kuralının risk vektörü $s^*$ olsun. $\delta^*$'dan daha iyi bir kuralın risk vektörü $K$ içinde olur ve toplamı daha küçük olurdu; bu olanaksızdır. Demek ki $\delta^*$ kabul edilebilirdir. O zaman, $\delta$ kabul edilebilir olmadığından $s^* \ne s$'dir ve $\delta^*$, $\delta$'dan daha iyidir. Bu, kabul edilebilir kuralların bir tam sınıf oluşturduğunu ispatlar. Her tam sınıf onları içerir, dolayısıyla bu sınıf minimaldir. Son ifade 1. maddeden çıkar.
:::

1\. maddenin karşıtı, sıfırları olan önseller için yanlıştır.

::: example ex:dcsn-zero-prior (Kabul edilebilir olmayan bir Bayes kuralı)
Üç nokta üzerinde, $0$ ya da $1$ kaybıyla, $P_1 = (\frac12, \frac12, 0)$ ve $P_2 = (0, \frac12, \frac12)$ olsun. $(1, 0)$ önseli için, her zaman $1$ diyen kural bir Bayes kuralıdır. Risk vektörü $(0, 1)$'dir. Yalnızca üçüncü noktada $2$ diyen kuralın risk vektörü $(0, \frac12)$'dir, dolayısıyla bu kural daha iyidir. Bütün $\pi_i$'ler pozitifse Bayes riski sonlu olan bir Bayes kuralı kabul edilebilirdir, çünkü daha iyi bir kuralın Bayes riski daha küçüktür.
:::

Sonsuz bir $\Theta$ için ifade, normal verilerin ortalamasında olduğu gibi, Bayes kurallarının limitlerini gerektirir.

::: check chk:dcsn-finite
1. @ex:dcsn-coin (a) içinde $m = 2$ ve $m = 3$ kurallarının ikisinin de Bayes kuralı olduğu bir önsel bulun.
2. @fig:dcsn-risk-set (a) içinde $S$'nin sağ üst tarafındaki köşeler hangi kurallara aittir? $(1, 1)$, $S$'nin bir noktası mıdır?
3. İki $P_1 \ne P_2$ dağılımının destekleri ayrıktır. $0$ ya da $1$ kaybı için $S$, $V$ ve en elverişsiz önseller nelerdir?
:::

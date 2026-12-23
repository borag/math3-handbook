---
title: "Kuleler"
source: content/N16-ergodic-theory/02-recurrence/04-prc-towers.md
source_hash: "32963cbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:prc-kac içindeki sütunların yüksekliği aynı $n$ olsaydı, uzay $n$ eşit kattan oluşan bir yığın olurdu ve $T$ her seferinde bir kat yukarı çıkardı. Rokhlin lemması bunu küçük bir küme farkıyla verir.

$\mu$'nün bir atomu, $\mu(E) > 0$ olan ve bütün alt kümelerinin ölçüsü $0$ ya da $\mu(E)$ olan bir $E$ kümesidir. $\mu$'nün atomu yoksa ölçüsü pozitif ve küçük olan kümeler vardır: $\mu(E) > 0$ olan bir $E$ kümesinin $0 < \mu(E') < \mu(E)$ olan bir $E'$ alt kümesi vardır. $E'$ ve $E \setminus E'$'den birinin ölçüsü en çok $E$'ninkinin yarısıdır ve onunla devam ederiz.

::: theorem thm:prc-rokhlin (Rokhlin lemması)
$(X, \mathcal{B}, \mu, T)$, atomu olmayan ergodik bir sistem olsun. $n \ge 1$ ve $\varepsilon > 0$ olsun. O zaman öyle bir $B$ kümesi vardır ki $B, T^{-1}B, \dots, T^{-(n-1)}B$ ikişer ikişer ayrıktır ve birleşimlerinin ölçüsü $1 - \varepsilon$'dan büyüktür. $T$ tersinirse $B' = T^{-(n-1)}B$'nin $B', TB', \dots, T^{n-1}B'$ görüntüleri ikişer ikişer ayrıktır ve birleşimleri aynıdır.
:::

Bu kümeler, yüksekliği $n$ olan bir **Rokhlin kulesi**nin (Rokhlin tower) katlarıdır. Tersinir bir $T$ için tabanı $B'$'dür. Uzayın geri kalanı hata kümesidir.

*Düşünce.* Küçük bir $A$ kümesi alın. Hemen hemen her nokta bir anda $A$'ya girer. Geriye kalan süresi $n$'nin pozitif bir katı olan noktaları $B$'ye koyarız.

::: proof
$\mu$'nün atomu olmadığından $0 < \mu(A) < \frac{\varepsilon}{n}$ olan bir $A$ kümesi vardır. $E_j$, @eq:prc-entry-sets içindeki gibi, $A$'ya ilk kez $j \ge 0$ anında giren noktaların kümesi olsun. Şunu tanımlayın:
$$ B = \bigcup_{k \ge 1} E_{kn} . $$

*Kümeler ayrıktır.* $0 \le i < i' < n$ olmak üzere $x \in T^{-i}B \cap T^{-i'}B$ olduğunu varsayın. O zaman $y = T^i x$, $k \ge 1$ olan bir $E_{kn}$'dedir. $s = i' - i$ olsun, dolayısıyla $0 < s < n \le kn$'dir. O zaman $T^s y$'nin yörüngesi $A$'ya ilk kez $kn - s$ anında girer. Bu, $n$'nin bir katı değildir, dolayısıyla $T^s y = T^{i'} x$, $B$'de değildir.

*Hemen hemen her şeyi örterler.* Sistem ergodiktir ve $\mu(A) > 0$'dır, dolayısıyla hemen hemen her $x$ bir $E_j$'dedir (@thm:mps-ergodic-forms). $j \ge n$ ise $k \ge 1$ ve $0 \le i < n$ olmak üzere $j = kn + i$ yazın. O zaman $T^i x \in E_{kn} \subseteq B$'dir, dolayısıyla $x \in T^{-i}B$'dir. Geriye kalan noktalar için $j < n$'dir. $E_j \subseteq T^{-j}A$ olduğundan bunların ölçüsü en çok $n \mu(A) < \varepsilon$'dur.

$T$ tersinirse $T^i B' = T^{-(n - 1 - i)}B$'dir, dolayısıyla $B'$'nün görüntüleri ters sırada aynı kümelerdir.
:::

$A$ ne kadar küçük olursa olsun, $A$'ya girişi ergodiklik verir. Birim dönüşümün yüksekliği $2$ olan hiçbir kulesi yoktur. Atomları olan, üç noktanın devirli permütasyonu için yüksekliği $2$ olan bir kule bunların yalnızca ikisini örter. Ters dönüşüm yoksa $T^j B'$, $T^{-(n-1-j)}B$ katının yalnızca bir alt kümesidir ve belki de ölçülebilir değildir.

Tersinir bir $T$ için @fig:prc-kac içindeki sütunları alttan başlayarak $n$ katlık bloklara da kesebiliriz. Her sütunda geriye en çok $n - 1$ kat kalır. @fig:prc-rokhlin bunu altın dönme, $A = [0, 0.1)$ ve $n = 6$ için gösterir. Hata kümesi büyüktür, çünkü $A$ küçük değildir.

::: figure fig:prc-rokhlin {fig=n16-prc-rokhlin width=0.95}
Altın dönme için yüksekliği $6$ olan bir kule. (a) $A = [0, 0.1)$ üzerindeki, altı katlık bloklara kesilmiş sütunlar. Gri katlar geriye kalanlardır. (b) Yan yana bloklar: ölçüsü $0.1361$ olan altı kat ve ölçüsü $0.1836$ olan $E$ hata kümesi.
:::

Bölüm 8 kuleleri entropi için, Bölüm 9 ise iki sistemi izomorf yapmak için kullanır. @exr:prc-aperiodic, Rokhlin lemmasını, ergodik olsun ya da olmasın, hemen hemen hiçbir noktası periyodik olmayan her standart sistem için ispatlar.

::: check chk:prc-towers
1. Çember üzerinde $\frac14$ kadar dönme için, yüksekliği $2$ olan ve hata kümesi boş olan bir Rokhlin kulesi verin. Teorem neden uygulanamaz?
2. $B$'nin tanımında $k = 0$ neden dışarıda bırakılır?
:::

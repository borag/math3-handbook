---
title: "Dönüşüm ergodiktir"
source: content/N16-ergodic-theory/06-continued-fraction-digits/04-gkm-ergodic.md
source_hash: "fe8f7615"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İkiye katlama dönüşümü, $T^n$ her ikili aralığı bütün uzayın üzerine eşit biçimde uzattığı için ergodiktir. $G^n$'nin kolları düz değildir. Ama yalnızca biraz eğridirler ve bu eğriliğin miktarı $n$ ile büyümez.

::: definition def:gkm-distortion (Sınırlı bozulma)
$T$ bir aralığın bir dönüşümü ve $C \ge 1$ olsun. Her $n \ge 1$ için ve $T^n$'nin, üzerinde bir kol olduğu her $J$ aralığı için, $J$'nin içindeki bütün $x, x'$ noktalarında $\lvert (T^n)'(x) \rvert \le C \, \lvert (T^n)'(x') \rvert$ ise $T$'nin iterasyonlarında $C$ sabitiyle **sınırlı bozulma** (bounded distortion) vardır denir.
:::

::: lemma lem:gkm-distortion (Gauss dönüşümünün bozulması)
$I = I(a_1, \dots, a_n)$, mertebesi $n \ge 1$ olan bir aralık ve $r = \frac{q_{n-1}}{q_n} \in [0, 1]$ olsun.

1. $I$ üzerinde $G^n$'nin türevinin mutlak değerleri $q_n^2$ ile $4 q_n^2$ arasındadır. Demek ki $G$'nin iterasyonlarında $4$ sabitiyle sınırlı bozulma vardır.
2. $I$'nın, düzgün dağılımla rastgele bir noktasını alın. O zaman $G^n x$'in yoğunluğu şudur:
$$ h(t) = \frac{1 + r}{(1 + rt)^2} \qquad (0 < t < 1) , $$ {#eq:gkm-density}
ve $\frac12 \le h \le 2$'dir.
3. Her $E \subseteq [0, 1)$ Borel kümesi için
$$ \tfrac12 \, m(E) \, m(I) \le m(I \cap G^{-n}E) \le 2 \, m(E) \, m(I) . $$ {#eq:gkm-quasi}
:::

::: proof
1. $x = \psi_w(t)$ noktasında $G^n$'nin türevi $\psi_w'(t)^{-1}$'dir, dolayısıyla @eq:gkm-derivative gereğince mutlak değeri, $0 < t < 1$ olmak üzere, $(q_n + q_{n-1}t)^2$'dir.
2. @eq:gkm-length gereğince $t$'deki yoğunluk $\frac{\lvert \psi_w'(t) \rvert}{m(I)} = \frac{q_n (q_n + q_{n-1})}{(q_n + q_{n-1} t)^2}$'dir. Payı ve paydayı $q_n^2$'ye bölün. $h$ fonksiyonu $t$'ye göre artmaz, dolayısıyla $h \le h(0) = 1 + r \le 2$ ve $h \ge h(1) = \frac{1}{1 + r} \ge \frac12$ olur.
3. Ortadaki terim $m(I) \int_E h \, dm$'dir.
:::

3'teki sınırlar, bütün mertebelerden bütün aralıklar için aynıdır (@fig:gkm-distortion). Demek ki $n$ numaralı yerden sonraki basamaklar, önceki basamaklara yalnızca zayıf biçimde bağlıdır. Bunu bağımsızlık yerine kullanırız.

::: figure fig:gkm-distortion {fig=n16-gkm-distortion width=0.75}
Mertebesi $n$ olan bir aralıktaki rastgele bir $x$ için $G^n x$'in $h$ yoğunluğu: $(1)$, $(1, 1)$, $(3)$ ve $(7, 15, 1)$ kelimeleri için. Bütün yoğunluklar kesikli $\frac12$ ve $2$ çizgileri arasındadır.
:::

::: theorem thm:gkm-ergodic (Gauss dönüşümünün ergodikliği)
$([0, 1), \mu, G)$ sistemi ergodiktir.
:::

::: proof
$B$, $G^{-1}B = B$ ve $\mu(B) > 0$ olan bir Borel kümesi olsun. O zaman @eq:gkm-compare gereğince $m(B) > 0$'dır. Mertebesi $n$ olan bir $I$ aralığı için $B = G^{-n}B$'dir ve @eq:gkm-quasi, $m(I \cap B) \ge \frac12 \, m(B) \, m(I)$ verir. @eq:gkm-open gereğince böyle eşitsizlikleri toplayabilir ve her açık $U \subseteq (0, 1)$ kümesi için $m(U \cap B) \ge \frac12 m(B) m(U)$ elde ederiz.

$C = (0, 1) \setminus B$ ve $\varepsilon > 0$ olsun. @thm:omeas-regularity gereğince $C \subseteq U \subseteq (0, 1)$ ve $m(U \setminus C) < \varepsilon$ olan açık bir $U$ kümesi vardır. $U \cap B \subseteq U \setminus C$ olduğundan $\frac12 m(B) m(C) \le \frac12 m(B) m(U) \le m(U \cap B) < \varepsilon$ elde ederiz. Bu her $\varepsilon$ için geçerlidir, dolayısıyla $m(C) = 0$'dır. @eq:gkm-compare gereğince $\mu(C) = 0$ ve $\mu(B) = 1$ olur.
:::

Kısım 6.6, sistemin üstelik karıştırıcı olduğunu ispatlar (@cor:gkm-mixing).

::: corollary cor:gkm-unique (Yalnız bir değişmez yoğunluk)
$\nu$, $[0, 1)$ üzerinde, her $E$ Borel kümesi için $\nu(G^{-1}E) = \nu(E)$ olan bir olasılık ölçüsü olsun ve $\nu$'nün $m$'ye göre bir yoğunluğu olduğunu varsayalım. O zaman $\nu = \mu$'dür.
:::

::: proof
$E$ bir Borel kümesi olsun. @cor:bkh-time-space gereğince $\frac1N \sum_{n < N} 1_E(G^n x)$ ortalamaları, $m(Z) = 0$ olan bir $Z$ kümesinin dışında $\mu(E)$'ye yakınsar. $\nu$'nün bir yoğunluğu olduğundan $\nu(Z) = 0$'dır. Her ortalamanın $\nu$'ye göre integrali $\nu(E)$'dir ve ortalamalar en çok $1$'dir. Demek ki baskın yakınsaklık (@thm:mct-dominated) gereğince $\nu(E) = \mu(E)$ olur.
:::

Yoğunluğu olmayan başka değişmez olasılık ölçüleri vardır, örneğin $[0; 1, 1, 1, \dots]$'deki nokta kütlesi.

::: check chk:gkm-ergodic
1. $w = (1)$ için $h$'yi bulun ve $\int_0^1 h \, dt = 1$ olduğunu kontrol edin.
2. $\{ x \in I(5, 5, 5) : a_4(x) = 1 \}$'in uzunluğu için, kesin sayıyı bulmadan, @eq:gkm-quasi ile bir alt sınır verin.
:::

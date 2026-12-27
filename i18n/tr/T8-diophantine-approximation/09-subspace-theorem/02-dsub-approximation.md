---
title: Tek paydalı rasyonel sayılarla yaklaşım
source: content/T8-diophantine-approximation/09-subspace-theorem/02-dsub-approximation.md
source_hash: "a378e14f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alt uzay teoremi, @sec:dgeo-systems kısmındaki iki soruyu cebirsel sayılar için yanıtlar. Dirichlet teoremi (@thm:dgeo-dirichlet) her noktaya belli bir nitelikte yaklaşımlar verir. Cebirsel noktalar için bundan çok daha iyisi yoktur. Bu kısım boyunca $\alpha = (\alpha_1, \dots, \alpha_n)$ koordinatları gerçek cebirsel sayılar olan bir noktadır ve $\lVert t\rVert$, $t$'nin en yakın tam sayıya uzaklığıdır.

## Tek payda

::: corollary cor:dsub-simultaneous (Eşzamanlı yaklaşım) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
$1, \alpha_1, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız ve $\delta > 0$ olsun. O zaman yalnızca sonlu sayıda $q \geq 1$ tam sayısı şunu sağlar:
$$ q^{1+\delta}\,\lVert q\alpha_1\rVert\cdots\lVert q\alpha_n\rVert < 1 . $$ {#eq:dsub-simultaneous}
:::

::: proof
$p_i$, $q\alpha_i$ sayısına en yakın tam sayı ve $x = (q, p_1, \dots, p_n) \in \mathbb{Z}^{n+1}$ olsun. Şu $n + 1$ formu alalım: $L_0(x) = x_0$ ve $L_i(x) = \alpha_ix_0 - x_i$, burada $1 \leq i \leq n$. Bunların matrisi, köşegen elemanları $1, -1, \dots, -1$ olan bir üçgen matristir, dolayısıyla formlar bağımsızdır. $A = 1 + \max_i\lvert\alpha_i\rvert$ ile $\lvert p_i\rvert \leq q\lvert\alpha_i\rvert + \frac12$ olur, dolayısıyla $\lvert x\rvert \leq Aq$ olur ve şu geçerlidir:
$$ \lvert L_0(x)\cdots L_n(x)\rvert = q\,\lVert q\alpha_1\rVert\cdots\lVert q\alpha_n\rVert < q^{-\delta} \leq A^\delta\lvert x\rvert^{-\delta} . $$
$\lvert x\rvert > A^2$ için sağ taraf $\lvert x\rvert^{-\delta/2}$'den küçüktür. $\frac\delta2$ ile uygulanan @thm:dsub-subspace gereğince bütün bu $x$ noktaları sonlu sayıda öz alt uzayın içindedir.

$a_0x_0 + a_1x_1 + \dots + a_nx_n = 0$ bunlardan biri olsun; burada $a_i$ sayıları hepsi birden $0$ olmayan tam sayılardır. O zaman $a_0q + \sum a_ip_i = 0$ olur, dolayısıyla şu geçerlidir:
$$ q\,(a_0 + a_1\alpha_1 + \dots + a_n\alpha_n) = \sum_{i=1}^na_i(q\alpha_i - p_i) . $$
Soldaki çarpan $0$ değildir, çünkü $1, \alpha_1, \dots, \alpha_n$ bağımsızdır. Sağ taraf mutlak değerce en çok $\frac12\sum\lvert a_i\rvert$ olur. Dolayısıyla $q$ her alt uzayda sınırlıdır ve her $q$ bir $x$ noktası verir.
:::

Bu sonuç, $n + 1$ değişkenli @thm:dsub-subspace üzerine kuruludur. Dolayısıyla $n \leq 2$ için ispatlanmıştır: $n = 1$ için Roth teoremidir, $n = 2$ için ise @thm:dsub-three üzerine kuruludur. $n \geq 3$ için, ispatsız ifade edilen kısma dayanır. Schmidt bunu 1970'te, genel teoremden iki yıl önce ispatladı [@schmidt1970].

Sonuç, @def:dgeo-exponents içindeki gösterimle $\lambda(\alpha) = \frac1n$ olduğunu söyler: bütün $\lVert q\alpha_i\rVert$ sayıları $q^{-1/n-\delta}$'dan küçükse $q\prod\lVert q\alpha_i\rVert < q^{-n\delta}$ olur ve bu, $\delta$ yerine $n\delta$ konmuş @eq:dsub-simultaneous eşitsizliğidir. Dirichlet teoremi $\delta = 0$ değerine izin verilmediğini gösterir: @cor:dgeo-infinitely-many gereğince sonsuz sayıda $q$ için bütün $i$'lerde $\lVert q\alpha_i\rVert < q^{-1/n}$ ve dolayısıyla $q\prod\lVert q\alpha_i\rVert < 1$ olur.

::: example ex:dsub-two-roots ($\sqrt2$ ve $\sqrt3$ sayıları)
$\alpha = (\sqrt2, \sqrt3)$ ve $\delta = \frac12$ olsun. Bir program, $q^{3/2}\lVert q\sqrt2\rVert\lVert q\sqrt3\rVert < 1$ koşulunu sağlayan $20$ tane $q \leq 2\cdot10^6$ tam sayısı bulur:
$$ 1, 2, 3, 4, 5, 7, 11, 12, 15, 19, 29, 41, 56, 70, 82, 239, 362, 780, 985, 10864 . $$
Sonuç, listenin sonlu olduğunu söyler ama en büyük $q$ için bir sınır vermez. 2026-12-25 tarihinde $10864$ sayısının sonuncu olup olmadığını bilmiyoruz.
:::

## Tek doğrusal form

İkinci soru, $q \cdot \alpha = q_1\alpha_1 + \dots + q_n\alpha_n$ formunun $q$ tam sayı noktalarındaki küçük değerlerini sorar.

::: corollary cor:dsub-linear-form (Bir doğrusal formun küçük değerleri) {lean="none: rests on the subspace theorem, which is not in Mathlib"}
$1, \alpha_1, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız ve $\delta > 0$ olsun. O zaman yalnızca sonlu sayıda $q \in \mathbb{Z}^n$, $q \neq 0$, şunu sağlar:
$$ \lvert q\rvert^{n+\delta}\,\lVert q \cdot \alpha\rVert < 1 . $$ {#eq:dsub-linear-form}
:::

::: proof
$n$ üzerinde tümevarım kullanırız; $n = 1$ için bu, Roth teoremidir. $p$, $q \cdot \alpha$ sayısına en yakın tam sayı ve $x = (p, q_1, \dots, q_n)$ olsun. $x_1, \dots, x_n$ ve $\alpha_1x_1 + \dots + \alpha_nx_n - x_0$ formları bağımsızdır, $A = 1 + n\max\lvert\alpha_i\rvert$ olmak üzere $\lvert x\rvert \leq A\lvert q\rvert$ olur ve formların çarpımı en çok $\lvert q\rvert^n\lVert q \cdot \alpha\rVert < A^\delta\lvert x\rvert^{-\delta}$ olur. @cor:dsub-simultaneous için verilen ispattaki gibi, bu $x$ noktaları sonlu sayıda $a_0x_0 + \dots + a_nx_n = 0$ öz alt uzayının içindedir.

Bunlardan birinde, $a_0 = 0$ ise $a_n \neq 0$ olacak şekilde yeniden numaralandıralım. $q' = (q_1, \dots, q_{n-1})$ olsun. $a_0 = 0$ ise $\beta_i = a_n\alpha_i - a_i\alpha_n$ koyalım; o zaman $a_n(q \cdot \alpha) = q' \cdot \beta$ olur. $a_0 \neq 0$ ise $\gamma_i = a_0\alpha_i + a_i$ ve $\beta_i = \gamma_i/\gamma_n$ koyalım; o zaman $q \cdot \gamma = a_0(q \cdot \alpha - p)$ olur, dolayısıyla $q_n$, $-q' \cdot \beta$ sayısına en yakın tam sayıdır. Her iki durumda da $1, \beta_1, \dots, \beta_{n-1}$ bağımsızdır, çünkü bunlar arasındaki bir bağıntı $1, \alpha_1, \dots, \alpha_n$ arasında bir bağıntıdır. Ayrıca büyük $\lvert q\rvert$ için $q' \neq 0$ olur, $q'$ noktası $q$'yu belirler ve bir $C$ sabitiyle $\lVert q' \cdot \beta\rVert < C\lvert q'\rvert^{-n-\delta}$ olur. Dolayısıyla $\lvert q'\rvert^{n-1+\delta}\lVert q' \cdot \beta\rVert < 1$ eşitsizliği $\lvert q'\rvert > C$ için geçerlidir ve tümevarım gereğince sonlu sayıda $q'$ ortaya çıkar.
:::

@cor:dsub-simultaneous gibi bu da $n \leq 2$ için ispatlanmıştır. $\omega(\alpha) = n$ olduğunu söyler. $\alpha = (\sqrt2, \sqrt3)$ için, sonlu sayıda $q$ dışında bütün $q$'lar için $\lVert q_1\sqrt2 + q_2\sqrt3\rVert > \lvert q\rvert^{-2-\delta}$ olduğunu verir. Khinchin aktarımı (@thm:dgeo-khinchin-transference) gereğince $\omega(\alpha) = n$ ancak ve ancak $\lambda(\alpha) = \frac1n$ ise geçerlidir. @exr:dsub-two-forms iki sonucu $n = 2$ için karşılaştırır.

::: check chk:dsub-approximation
1. @cor:dsub-simultaneous için verilen ispatta, her $q$ neden yalnızca bir $x$ noktası verir?
2. @cor:dsub-linear-form içindeki hangi varsayım $\alpha = (\sqrt2, \sqrt8)$ için sağlanmaz ve ne ters gider?
3. $n = 1$ için iki sonuç ne söyler?
:::

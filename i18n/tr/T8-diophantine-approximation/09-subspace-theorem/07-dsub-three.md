---
title: Üç değişken için ispat
source: content/T8-diophantine-approximation/09-subspace-theorem/07-dsub-three.md
source_hash: "9b741b01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önce, ilk $n - 1$ minimumun $S(Q)$ hiperdüzleminin yalnızca sonlu sayıda değer aldığını gösteririz. Sonra iki araç daha, yalnızca $\lambda_1(Q)$'nun küçük olduğu durumları ele alır.

## Sondan bir önceki minimum

::: theorem thm:dsub-penultimate (Sondan bir önceki minimum üzerine Schmidt teoremi) {lean="none: rests on Roth's lemma, which is not in Mathlib"}
$n \geq 2$ olsun, $L_1, \dots, L_n$ gerçek cebirsel katsayılı bağımsız formlar, $c \in \mathbb{R}^n$ vektörü $\sum c_i = 0$ koşulunu sağlasın ve $\delta > 0$ olsun. Öyle bir $Q_0$ ve öyle sonlu sayıda hiperdüzlem vardır ki $\lambda_{n-1}(Q) \leq Q^{-\delta}$ koşulunu sağlayan her $Q \geq Q_0$ için $\lambda_{n-1}(Q) < \lambda_n(Q)$ olur ve $S(Q)$ bu hiperdüzlemlerden biridir.
:::

$\lambda_{n-1} < \lambda_n$ ise $S(Q)$, $v_j$'lerin seçimine bağlı değildir: @prop:dgeo-minima-attained gereğince $S(Q)$, $\lvert x\rvert_{\Pi_c(Q)} < \lambda_n(Q)$ koşulunu sağlayan bütün $x$ tam noktalarının germesidir.

::: proof
@sec:dsub-parametric kısmının sonundaki yeniden ölçekleme gereğince $\lvert c_i\rvert \leq 1$ ve $\delta \leq 1$ varsayabiliriz. $\lambda_1 \cdots \lambda_{n-1} \leq Q^{-(n-1)\delta}$ olduğundan @eq:dsub-product, büyük $Q$ için $\lambda_n(Q) \geq (\lvert D\rvert/n!)\,Q^{(n-1)\delta} > 1 > \lambda_{n-1}(Q)$ verir.

$V(I) \neq 0$ ise @prop:dsub-dichotomy önermesinin 1. maddesi, bütün büyük $Q$'lar için aynı olan bir hiperdüzlem verir. $V(I) = 0$ olsun ve $\lambda_{n-1}(Q) \leq Q^{-\delta}$ koşulunu sağlayan bütün $Q$'ların $\mathcal{Q}$ kümesinin sınırsız olduğunu varsayalım. Bir çelişki elde ederiz; dolayısıyla $\mathcal{Q}$ sınırlıdır ve teorem, bu kümenin üstündeki bir $Q_0$ ile geçerlidir. $C$ ve $C'$, @prop:dsub-polynomial ve @lem:dsub-vanishing içindeki sabitler olsun; bunlar yalnızca formlara ve $\delta$'ya bağlıdır. $H_h = \lvert N(Q_h)\rvert$ yazalım. @prop:dsub-dichotomy gereğince büyük $Q \in \mathcal{Q}$ için $Q^{\gamma/2} \leq \lvert N(Q)\rvert \leq Q^n$ olur; burada $\gamma = (n - 1)\delta/(2d)$'dir.

Sayılar şu sırayla seçilir. Her seçim yalnızca öncekilere bağlıdır.

1. $\varepsilon = \delta/(4n)$ ve $\rho = 2n^2/\gamma$.
2. Bir $m \geq nd\rho/(2\varepsilon^2)$ tam sayısı.
3. $\theta = \delta m/(8\rho)$ ve $\omega = \min(10^{-2^{m-1}}, (\theta/20)^{2^{m-1}})$. O zaman $10\,\omega^{2^{1-m}} \leq \theta/2$ olur.
4. Şu koşulları sağlayacak kadar büyük bir $Q_1 \in \mathcal{Q}$: $Q_1 > C'$, $H_1^{\omega/(n-1)} \geq \max(64, C^2)$ ve $Q^{\gamma/2} \leq \lvert N(Q)\rvert \leq Q^n$, bu sonuncusu $Q \in \mathcal{Q}$ ve $Q \geq Q_1$ olan bütün $Q$'lar için.
5. $h = 1, \dots, m - 1$ için, $Q_{h+1} \geq Q_h$ ve $H_{h+1} \geq H_h^{2(n-1)/\omega}$ koşullarını sağlayan bir $Q_{h+1} \in \mathcal{Q}$ sayısı. Böyle bir sayı vardır, çünkü $H(S(Q)) \geq Q^\gamma$ değeri $\mathcal{Q}$ üzerinde sınırsızdır.
6. $\omega r_1\log H_1 \geq 2\log H_m$ koşulunu sağlayan bir $r_1$ tam sayısı ve $r_h = \lceil(n - 1)r_1\log H_1/\log H_h\rceil$, burada $h \geq 2$.
7. Bu $m$, $r$, $\varepsilon$, $\rho$ ve $Q_1, \dots, Q_m$ için @prop:dsub-polynomial ile verilen $P$ polinomu.

Varsayımları numaralı adımlarla kontrol ederiz.

*Adım 1: dereceler.* Listenin 6. adımı gereğince $\log H_h \leq \log H_m \leq \frac\omega2r_1\log H_1$ olur. Dolayısıyla $r_h\log H_h$, $(n - 1)r_1\log H_1$ ile $nr_1\log H_1$ arasındadır. Ayrıca $r_h \geq (n - 1)r_1\log H_1/\log H_m \geq 2/\omega$ olur. Listenin 5. adımıyla şunu buluruz:
$$ r_{h+1} \leq \frac{(n-1)r_1\log H_1}{\log H_{h+1}} + 1 \leq \frac\omega{2(n-1)}\cdot\frac{(n-1)r_1\log H_1}{\log H_h} + 1 \leq \frac\omega2r_h + 1 \leq \omega r_h . $$
$h \geq 2$ için ortadaki kesir en çok $r_h$'dir, $h = 1$ için ise $(n - 1)r_1$'dir. Son adım $r_h \geq 2/\omega$ eşitsizliğini kullanır ve $r_1 \geq 2/\omega$, listenin 6. adımı gereğince geçerlidir. Bu, @thm:dsub-roth-lemma teoreminin 2. varsayımıdır ve $\sum r_h \leq 2r_1$ olur.

*Adım 2: $\rho$ oranı.* $\frac\gamma2\log Q_h \leq \log H_h \leq n\log Q_h$ olduğundan, Adım 1 (ve $h = 1$ için tanım), bütün $h$'ler için $E_h = r_h\log Q_h$ sayısının $r_1\log H_1/n$ ile $(2n/\gamma)r_1\log H_1$ arasında olduğunu verir. Dolayısıyla @sec:dsub-index kısmında varsayıldığı gibi $\beta_h \leq 2n^2/\gamma = \rho$ olur ve listenin 2. adımı gereğince @prop:dsub-polynomial uygulanabilir.

*Adım 3: sıfır olma.* Bütün $Q_h$'ler $\mathcal{Q}$ içindedir, $Q_h \geq Q_1 > C'$ ve $\varepsilon = \delta/(4n)$'dir. Dolayısıyla @lem:dsub-vanishing gereğince $P$'nin $S(Q_1) \times \dots \times S(Q_m)$ boyunca indeksi en az $\theta$'dır.

*Adım 4: Roth lemması.* @thm:dsub-roth-lemma teoreminin 1. varsayımı listenin 3. adımı gereğince, 2. varsayımı ise Adım 1 gereğince sağlanır. 3. varsayım, listenin 6. adımı ve 4. adımı gereğince sağlanır. 4. varsayım sağlanır, çünkü $H(P) \leq C^{\sum r_h} \leq C^{2r_1} \leq H_1^{\omega r_1/(n-1)}$ olur. Dolayısıyla indeks en çok $10\,\omega^{2^{1-m}} \leq \theta/2$'dir.

Adım 3 ile Adım 4 birbiriyle çelişir.
:::

Teorem her $n$ için geçerlidir. $n \geq 3$ için @thm:dsub-parametric teoremini vermez, çünkü bir çözüm yalnızca $\lambda_1(Q)$'yu küçük yapar.

## Davenport lemması

Sonraki lemma, cismi bir yönde küçülterek küçük bir birinci minimumu büyütür. @fig:dsub-davenport bunu iki form için gösterir.

::: figure fig:dsub-davenport {fig=t8-dsub-davenport width=0.95}
$\{(q, q\sqrt2 - p)\}$ kafesi, $u_1 = L_1$, $u_2 = L_2$ koordinatlarında, $\lvert u_1\rvert \leq A_1$, $\lvert u_2\rvert \leq A_2$ kutusuyla (solda) ve $A_2$ sayısı $R = 3$'e bölünmüş olarak (sağda). $v_1$'in normu $R$ çarpanıyla, ikinci minimum ise sınırlı bir çarpanla büyür.
:::

::: lemma lem:dsub-davenport (Davenport lemması) {lean="none: Mathlib has no successive minima of a lattice"}
$K$, $k = 1, \dots, n$ için $\lvert L_k(x)\rvert \leq A_k$ ile verilen cisim, $\lambda_1, \dots, \lambda_n$ bu cismin $\mathbb{Z}^n$ için minimumları olsun ve $v_1$, $\lambda_1$ değerine ulaşsın. $\lvert L_k(v_1)\rvert = \lambda_1A_k$ olacak şekilde bir $k$ seçin. $R \geq 1$ sayısı $R\lambda_1 \leq \lambda_2$ koşulunu sağlasın ve $K'$, $A_k$ yerine $A_k/R$ konarak elde edilen, minimumları $\nu_j$ olan cisim olsun. O zaman şunlar geçerlidir:
$$ \nu_1 = R\lambda_1 , \qquad \lambda_j \leq \nu_j \leq \frac{C_n\,n!}{2^n}\,\lambda_j \quad (j = 2, \dots, n) . $$
$n = 3$ için sabit $\frac34C_3 = 59.54\ldots$ olur.
:::

::: proof
$K'$ cisminin normu $\lvert x\rvert_{K'} = \max(R\lvert L_k(x)\rvert/A_k, \max_{l\neq k}\lvert L_l(x)\rvert/A_l)$'dir. Dolayısıyla $\lvert x\rvert_K \leq \lvert x\rvert_{K'} \leq R\lvert x\rvert_K$ ve bütün $j$'ler için $\lambda_j \leq \nu_j$ olur.

*Birinci minimum.* $\lvert v_1\rvert_{K'} = \max(R\lambda_1, \text{terimler} \leq \lambda_1) = R\lambda_1$ olur. $v_1$ vektörü ilkeldir, çünkü bir $t \geq 2$ tam sayısı için $v_1/t$ daha kısa olurdu. Dolayısıyla $v_1$'in doğrusu üzerindeki bir $x \neq 0$ tam noktası, $\lvert t\rvert \geq 1$ olmak üzere $tv_1$'dir ve $\lvert x\rvert_{K'} \geq R\lambda_1$ olur. Bu doğrunun dışındaki bir $x$ noktası için @prop:dgeo-minima-attained gereğince $\lvert x\rvert_{K'} \geq \lvert x\rvert_K \geq \lambda_2 \geq R\lambda_1$ olur. Dolayısıyla $\nu_1 = R\lambda_1$'dir.

*Öteki minimumlar.* $\operatorname{vol}K' = \operatorname{vol}K/R$ olur. $K'$ için @cor:dgeo-second-general ve $K$ için @thm:dgeo-second-theorem teoreminin 1. maddesi şunu verir:
$$ \nu_1\cdots\nu_n \leq \frac{C_nR}{\operatorname{vol}K} \leq \frac{C_n\,n!}{2^n}\,R\,\lambda_1\cdots\lambda_n . $$
$\nu_1 = R\lambda_1$ ile bölün. $j \geq 2$ olan her $\nu_j/\lambda_j$ çarpanı en az $1$'dir, bu yüzden her biri en çok $\prod_{j\geq2}\nu_j/\lambda_j \leq C_nn!/2^n$ çarpımı kadardır.
:::

Bir program, lemmayı $n = 3$ için $1000$ rastgele kafes üzerinde, her birinde $R$'nin $1$ ile $\lambda_2/\lambda_1$ arasındaki üç değeriyle test etti. En büyük $\nu_j/\lambda_j$ oranı $1.68\ldots$ oldu ve $\nu_1 = R\lambda_1$ her seferinde sağlandı.

## Üç değişken

::: theorem thm:dsub-three (Üç değişken için parametrik teorem) {lean="none: rests on Roth's lemma, which is not in Mathlib"}
@thm:dsub-parametric, $n = 3$ için geçerlidir. Dolayısıyla @thm:dsub-subspace, $n = 3$ için geçerlidir.
:::

::: proof
İkinci cümle, @prop:dsub-reduction gereğince birinciden çıkar. $\lvert c_i\rvert \leq 1$ ve $\delta \leq 1$ olsun; $x \neq 0$, $\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta}$ koşulunu sağlayan bir tam nokta olsun, böylece $\lambda_1(Q) \leq Q^{-\delta}$ olur. $\lambda_2(Q)$ için üç durum vardır. Her durum @thm:dsub-penultimate teoremini sonlu sayıda sistemden biri için kullanır ve $Q_0$, bunların sınırlarının en büyüğüdür.

*Durum 1: $\lambda_2 \leq Q^{-\delta/2}$.* @thm:dsub-penultimate, $\frac\delta2$ ile uygulanınca $S(Q)$'nun sonlu bir kümede olduğunu verir. $\lvert x\rvert_{\Pi_c(Q)} \leq Q^{-\delta} < \lambda_3(Q)$ olduğundan $x$ noktası $S(Q)$ içindedir.

*Durum 2: $Q^{-\delta/2} < \lambda_2 \leq Q^{\delta/12}$.* Burada yalnızca $\lambda_1$ küçüktür ve Davenport lemması $\lambda_2$'yi de küçük yapar. $R = Q^{\delta/2}$ alalım; böylece $R\lambda_1 \leq Q^{-\delta/2} < \lambda_2$ olur. $k$, @lem:dsub-davenport içindeki gibi ve $c'' = c + \frac\delta6(1, 1, 1) - \frac\delta2e_k$ olsun. O zaman $\sum c''_i = 0$ ve $\Pi_{c''}(Q) = Q^{\delta/6}K'$ olur. Bunun minimumları $\nu''_j = Q^{-\delta/6}\nu_j$'dir, dolayısıyla büyük $Q$ için $\nu''_1 \leq Q^{-2\delta/3}$ ve $\nu''_2 \leq 59.6\,Q^{-\delta/12} \leq Q^{-\delta/24}$ olur. Dolayısıyla @thm:dsub-penultimate, $c''$ ve $\frac\delta{24}$ için uygulanınca $\Pi_{c''}(Q)$'nun $S''(Q)$ düzleminin sonlu bir kümede olduğunu verir. Her $k$ için bir tane olmak üzere üç $c''$ vektörü vardır. Son olarak $\lvert x\rvert_{\Pi_{c''}(Q)} \leq Q^{-2\delta/3}$ olur ve bu, @eq:dsub-product gereğince $\nu''_3$'ten küçüktür. Dolayısıyla $x \in S''(Q)$ olur.

*Durum 3: $\lambda_2 > Q^{\delta/12}$.* Duallik burada ve yalnızca burada kullanılır. @eq:dsub-dual-minima eşitsizliği $i = 2$ ile alınınca, $L^*_i$ dual formlarının $-c$ üsleriyle verilen $\Pi^\dagger$ cisminin ikinci minimumu, büyük $Q$ için $\mu_2 \leq c(3)/\lambda_2 \leq Q^{-\delta/24}$ koşulunu sağlar. $L^*_i$ formlarının katsayıları gerçek cebirsel sayılardır; bunlar $M^{-\mathsf T}$ matrisinin elemanlarıdır. Dolayısıyla @thm:dsub-penultimate, bu formlar ve $\frac\delta{24}$ için uygulanınca $w_1, w_2$'nin $T(Q)$ düzleminin sonlu bir kümede olduğunu verir; burada $w_j$'ler $\mu_1$ ve $\mu_2$ değerlerine ulaşır. Şimdi şunu elde ederiz:
$$ \lvert w_j \cdot x\rvert = \Bigl\lvert\sum_iL^*_i(w_j)L_i(x)\Bigr\rvert \leq \sum_i\mu_jQ^{-c_i}\,Q^{c_i-\delta} \leq 3\mu_jQ^{-\delta} < 1 , $$
bu yüzden $w_j \cdot x = 0$ eşitliği $j = 1, 2$ için geçerlidir. Dolayısıyla $x$, $T(Q)^\perp$ doğrusu üzerindedir. Dual cismin bir düzlemi ilk cisim için bir doğru verir ve sonlu sayıda düzlem sonlu sayıda doğru verir.

*Küçük $Q$.* $Q < Q_0$ için $\lvert L_i(x)\rvert \leq Q_0$ olur, dolayısıyla $x$ sınırlı bir kümededir ve bu noktalar sonlu sayıdadır.
:::

::: check chk:dsub-three
1. Durum 2'de $\sum c''_i = 0$ ve $\Pi_{c''}(Q) = Q^{\delta/6}K'$ olduğunu kontrol edin.
2. Durum 3 neden bir düzlem değil de bir doğru verir?
3. Listenin 5. adımında $Q_{h+1}$ neden en az $Q_h$ olmalıdır?
:::

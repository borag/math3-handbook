---
title: Yeniden başlatma ve iç özdeğerler
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/07-arn-restart.md
source_hash: "31a028b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Arnoldi süreci $k$ vektör saklar ve ortogonalleştirme için $2 n k^{2}$ flop harcar. Tam yeniden ortogonalleştirme ise Lanczos'a aynı depolamayı ve iki geçişle iki katı flop maliyetini getirir. $n = 10^{6}$ için depolama $k$'yi birkaç yüzle sınırlar. İstenen Ritz değerleri o zamana kadar yakınsamamışsa yeniden başlatmamız gerekir. Bu kısım, tabanın bulduklarını kaybetmeden nasıl yeniden başlatılacağını ve spektrumun içindeki özdeğerlere nasıl ulaşılacağını gösterir.

## Polinom filtresiyle yeniden başlatma

İstenen $k$ özdeğer varken, tek bir Ritz vektörüyle değil, $k$ vektörlük bir tabanla yeniden başlatmak daha iyidir. @thm:arn-minimal gereğince, başlangıç vektörü Krylov uzayının neyi bulabileceğine karar verir. İyi bir yeni başlangıç vektörü $\psi(A) v_1$'dir. Burada $\psi$ polinomu, spektrumun istenmeyen kısmında küçük, istenen kısmında büyüktür. O zaman başlangıç vektörünün istenmeyen özvektörler doğrultusundaki bileşenleri küçülür.

İstenmeyen kısmın nerede olduğunu Ritz değerlerinin kendisi söyler. Sorensen [@sorensen1992], Bölüm 7'deki QR algoritmasının adımları olan @thm:nla-qr-step içindeki kaydırmalı QR adımlarının, $A$ ile hiçbir yeni çarpım yapmadan, böyle bir filtreyi bütün bir Arnoldi ayrışımına uyguladığını gördü.

::: definition def:arn-implicit-restart (Kapalı yeniden başlatma) {lean="none: a definition of an algorithm by a sequence of shifted QR steps, and Mathlib has no QR factorization of a matrix"}
$A V_m = V_m H_m + f_m e_m^{\mathsf T}$, $m = k + p$ uzunluğunda bir Arnoldi ayrışımı olsun. Burada $V_m^{\mathsf T} V_m = I$, $V_m^{\mathsf T} f_m = 0$ ve $H_m$ indirgenmemiş üst Hessenberg matrisidir. $\mu_1, \dots, \mu_p$ kaydırmalarını seçin. $j = 1, \dots, p$ için $H - \mu_j I = Q_j R_j$ ayrışımını yapın ve $H$ yerine $Q_j^{\mathsf T} H Q_j$ koyun. Başlangıçta $H = H_m$ alın. $Q = Q_1 \cdots Q_p$ ve $H^{+} = Q^{\mathsf T} H_m Q$ olsun. Şunları tutan işleme **kapalı yeniden başlatma** (implicit restart) denir:
$$ V_k^{+} = V_m Q \begin{bmatrix} I_k \\ 0 \end{bmatrix} , \qquad H_k^{+} = \text{şu matrisin baştaki } k \times k \text{ bloğu: } H^{+} , \qquad f_k^{+} = h^{+}_{k + 1, k} V_m Q e_{k + 1} + q_{mk} f_m , $$
Burada $q_{mk}$, $Q$'nun $(m, k)$ elemanıdır. Sonra bu $k$ uzunluğundaki ayrışımdan $p$ Arnoldi adımı daha çalıştırılır.
:::

Kesin kaydırmalar, $p$ istenmeyen Ritz değeridir, yani $H_m$'nin spektrumun istenen kısmından en uzak özdeğerleridir. Olağan seçim bunlardır.

::: theorem thm:arn-implicit-restart (Kapalı yeniden başlatma) {lean="none: the statement is about the algorithm of def:arn-implicit-restart, which is also not stated, and it needs the QR factorization, which Mathlib does not have"}
@def:arn-implicit-restart içindeki durumda $\psi(t) = (t - \mu_1) \cdots (t - \mu_p)$ olsun. $H_m$ indirgenmemiş olduğundan $v_1, \dots, A^{m - 1} v_1$ bağımsızdır ve $\psi(A) v_1 \ne 0$'dır. O zaman

1. $A V_k^{+} = V_k^{+} H_k^{+} + f_k^{+} e_k^{\mathsf T}$, ayrıca $(V_k^{+})^{\mathsf T} V_k^{+} = I$ ve $(V_k^{+})^{\mathsf T} f_k^{+} = 0$ olur, yani bu $k$ uzunluğunda bir Arnoldi ayrışımıdır;
2. $V_k^{+}$'nın ilk sütunu $v_1^{+} = \pm \psi(A) v_1 / \lVert \psi(A) v_1 \rVert$'dir.

Yani yeniden başlatılan ayrışım, $\psi(A) v_1$'den başlayan Arnoldi sürecinin $k$ adımının vereceği ayrışımdır.
:::

::: proof
Her $Q_j$, bir üst Hessenberg matrisin QR ayrışımının ortogonal çarpanıdır. Bu yüzden @thm:nla-qr-step gereğince $i$ ve $i + 1$ koordinatlarındaki düzlem dönmelerinin çarpımıdır. Böylece $Q_j$ üst Hessenberg'dir ve $Q_j^{\mathsf T} H Q_j$ üst Hessenberg kalır. $p$ tane üst Hessenberg matrisin çarpımında $i > l + p$ için $(i, l)$ elemanları sıfırdır. Dolayısıyla $Q$'nun son satırı $e_m^{\mathsf T} Q = (0, \dots, 0, q_{mk}, \dots, q_{mm})$ olup başta $k - 1$ sıfır vardır.

Ayrışımı sağdan $Q$ ile çarpın. $A V_m Q = V_m Q H^{+} + f_m e_m^{\mathsf T} Q$ olur. İlk $k$ sütununu alın. $H^{+}$ üst Hessenberg olduğundan $V_m Q H^{+}$'nın $l \le k$ sütunu $V_k^{+} H_k^{+} e_l$'dir. $l = k$ olduğunda buna $h^{+}_{k + 1, k} V_m Q e_{k + 1}$ eklenir. $e_m^{\mathsf T} Q$ içindeki sıfırlar nedeniyle $f_m e_m^{\mathsf T} Q$'nun ilk $k$ sütunu, $q_{mk} f_m$ olan $k$. sütun dışında sıfırdır. Bunlar birlikte 1. maddeyi verir. $V_m Q$'nun sütunları ortonormaldir ve $f_m$ hepsine ortogonaldir. Böylece $V_k^{+}$'nın sütunları ortonormaldir ve $f_k^{+}$ onlara ortogonaldir.

Teoremin 2. maddesi için $W_0 = V_m$, $W_j = W_{j - 1} Q_j$ ve $b_j = (Q_1 \cdots Q_j)^{\mathsf T} e_m$ yazın. O zaman $A W_j = W_j H^{(j)} + f_m b_j^{\mathsf T}$ olur. Burada $H^{(j)}$, $j$ adımdan sonraki matristir. Bant genişliği argümanına göre $j < m - 1$ için $b_j$'nin ilk elemanı sıfırdır ve aşağıda $j \le p - 1 < m - 1$'dir. O zaman şu olur:
$$ (A - \mu_{j + 1} I) W_j = W_j Q_{j + 1} R_{j + 1} + f_m b_j^{\mathsf T} = W_{j + 1} R_{j + 1} + f_m b_j^{\mathsf T} . $$
İlk sütun $(A - \mu_{j + 1} I) w_1^{(j)} = \rho_{j + 1} w_1^{(j + 1)}$ verir. Burada $\rho_{j + 1}$, $R_{j + 1}$'in $(1, 1)$ elemanı, $w_1^{(j)}$ ise $W_j$'nin ilk sütunudur. Tümevarımla $\psi(A) v_1 = \rho_1 \cdots \rho_p \, v_1^{+}$ bulunur. $\psi(A) v_1 \ne 0$ olduğundan $\rho_1 \cdots \rho_p$ çarpımı sıfır değildir ve $v_1^{+}$ bir birim vektördür. Bu, 2. maddedir.
:::

Kesin kaydırmalarla @exr:arn-restart-exact-shift alıştırması, $H_k^{+}$'nın özdeğerlerinin $H_m$'nin istenen $k$ Ritz değeri olduğunu gösterir.

Simetrik $A$ için $H_m$ matrisi üç köşegenli $T_m$'dir ve kaydırmalı QR adımları onu üç köşegenli tutar. Bu, @alg:arn-irlm içindeki kapalı yeniden başlatılan Lanczos yöntemidir. `IRLM` Go fonksiyonu tam yeniden ortogonalleştirme kullanır. Bu, küçük $m = k + p$ için az maliyetlidir. Durdurma testi, @prop:arn-residual gereğince, istenen her Ritz çifti için $\lVert f_m \rVert \lvert s_{mi} \rvert \le \mathrm{tol} \cdot \lvert \theta_i \rvert$ koşuludur.

::: algorithm alg:arn-irlm (Kapalı yeniden başlatılan Lanczos yöntemi)
1. tam yeniden ortogonalleştirmeyle $m = k + p$ Lanczos adımı çalıştırın: $A V_m = V_m T_m + f e_m^{\mathsf T}$
2. tekrarlayın:
3. | $T_m$'nin özçiftlerini $(\theta_i, s_i)$ bulun; en büyük $k$ tanesi için $\lVert f \rVert \lvert s_{mi} \rvert \le \mathrm{tol} \cdot \lvert \theta_i \rvert$ ise durun
4. | $Q \leftarrow I$; $j = 1, \dots, p$ için, $\mu_j$ $j$. en küçük Ritz değeri olmak üzere:
5. | | $T_m - \mu_j I = Q_j R_j$ ayrışımını yapın; $T_m \leftarrow Q_j^{\mathsf T} T_m Q_j$; $Q \leftarrow Q Q_j$
6. | $f \leftarrow t_{k + 1, k} V_m Q e_{k + 1} + q_{mk} f$; $V_k \leftarrow$ $V_m Q$'nun ilk $k$ sütunu
7. | $V_k$, $T_k$ ve $f$'yi $p$ Lanczos adımıyla $m$ uzunluğuna genişletin
:::

@fig:arn-restart yöntemi, $k = 5$ ve $p = 10$ ile $A = \operatorname{diag}(1, \dots, 100)$ üzerinde çalıştırır. Maliyet $15 + 16 \cdot 10 = 175$ adet $A$ ile çarpım ve 16 vektörlük depolamadır.

::: figure fig:arn-restart {fig=c3-arn-restart width=0.9}
$A = \operatorname{diag}(1, \dots, 100)$ matrisinin en büyük beş özdeğeri için, birlerden oluşan vektörden başlayan, $m = 15$ ve $p = 10$ ile kapalı yeniden başlatılan Lanczos yöntemi. (a) İlk yeniden başlatmanın $\lvert \psi(t) / \psi(100) \rvert$ filtre polinomu, logaritmik ölçekte. Nokta olarak işaretli kökleri, $T_{15}$'in en küçük on Ritz değeridir. Program, polinomun $[1, 80]$ üzerinde en çok $0.013$ olduğunu kontrol eder. (b) Her yeniden başlatmadan sonra istenen beş Ritz değerinin hataları. Yöntem 16 yeniden başlatmadan sonra, beş hata da $10^{-12}$'nin altında olarak, $A$ ile 175 çarpım maliyetiyle durur.
:::

Kapalı yeniden başlatmalar, birkaç sistemin `eigs` fonksiyonlarının arkasındaki kütüphane olan ARPACK'ın [@lehoucq1998] temelidir. Stewart'ın Krylov-Schur yöntemi [@stewart2002] aynı filtrelemeyi QR adımları yerine $H_m$'nin bir Schur biçimiyle yapar. Yakınsamış Ritz vektörlerini tabanda sabit tutmayı kolaylaştırır.

## Kaydır-ters çevir ile iç özdeğerler

Krylov yöntemleri, @thm:arn-kaniel-paige gereğince, önce spektrumun uçlarındaki özdeğerleri bulur. Spektrumun içindeki bir $\sigma$ noktasının yakınındaki özdeğerleri bulmak için süreci $(A - \sigma I)^{-1}$ üzerinde çalıştırırız. Bu matrisin özdeğerleri $1 / (\lambda_i - \sigma)$'dir ve modülü en büyük olanlar $\sigma$'ya en yakın $\lambda_i$'lere aittir. Bu, tek bir vektör yerine bir Krylov uzayıyla yapılan ters yinelemedir (@prop:evc-inverse-rate). $A - \sigma I$ matrisini, bir seyrek ayrışım ve @sec:spm-nested-dissection içindeki bir sıralamayla bir kez ayrıştırırız. Her adım, çarpanlarla bir sistem çözer. $\sigma$ spektrumun içinde olduğunda $A - \sigma I$ belirsiz olduğundan ayrışım pivotlama ister ve Cholesky uygulanamaz.

::: check chk:arn-restart
1. $m = 15$ ve $p = 10$ ile bir kapalı yeniden başlatma, 15 uzunluğundaki bir ayrışımdan başlar. 15 uzunluğuna dönmek için $A$ ile kaç çarpım gerekir?
2. Simetrik pozitif tanımlı bir $A$ için spektrumun içindeki $\sigma$ ile kaydır-ters çevir yöntemi neden pivotlamalı bir ayrışım ister?
3. Kapalı yeniden başlatmanın QR kısmı neden $A$ ile çarpım gerektirmez?
:::

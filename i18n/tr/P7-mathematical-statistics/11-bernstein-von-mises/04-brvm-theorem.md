---
title: Teorem
source: content/P7-mathematical-statistics/11-bernstein-von-mises/04-brvm-theorem.md
source_hash: "78148a79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\theta_0$ yakınında olabilirliğin logaritması neredeyse bir paraboldür (@thm:cgla-lan) ve önsel bu ölçekte neredeyse sabittir. Bu yüzden sonsal yoğunluk neredeyse normaldir (@fig:brvm-one-likelihood).

::: figure fig:brvm-one-likelihood {fig=p7-brvm-one-likelihood width=0.98 panels=2}
$20$ atışta $6$ tura gösteren bir para ve $\operatorname{Beta}(20, 5)$ önseli. (a) Olabilirliğin en büyük değerine bölümünün logaritması (düz) ve tepesi ile eğriliği aynı olan parabol (kesikli). (b) Her biri kendi en büyük değerine bölünmüş olabilirlik (düz) ve önsel yoğunluk (noktalı).
:::

@eq:cgla-delta içindeki gibi $I = I(\theta_0)$ ve $\Delta_n = n^{-1/2} \sum_{i \le n} s_{\theta_0}(X_i)$ yazarız. $\theta$'nın dağılımı $\Pi_n$ ise $\tilde\Pi_n$, $h = \sqrt n \, (\theta - \theta_0)$'ın dağılımı olsun.

::: theorem thm:brvm-main (Bernstein-von Mises) {lean="none: not in Mathlib"}
Model, $\Theta$'nın $\theta_0$ iç noktasında, bilgisi tersinir bir $I$ olmak üzere, karesel ortalamada türevlenebilir olsun ve $\theta_0$, @eq:brvm-separated içindeki gibi ayrılmış olsun. $\theta_0$ çevresindeki bir yuvarda önselin, $\theta_0$'da sürekli olan ve $\pi(\theta_0) > 0$ koşulunu sağlayan bir $\pi(\theta)$ yoğunluğu olsun. O zaman $P_{\theta_0}$ altında şunlar geçerlidir:

1. olasılıkta $d_{TV} ( \tilde\Pi_n , N(I^{-1} \Delta_n, I^{-1}) ) \to 0$;
2. $\sqrt n \, (T_n - \theta_0) = I^{-1} \Delta_n + o_P(1)$ ise ve pozitif tanımlı $\hat I_n$ matrisleri olasılıkta $I$'ya yakınsıyorsa şu geçerlidir:
$$ d_{TV} ( \Pi_n , N( T_n, (n \hat I_n)^{-1} ) ) \to 0 \quad \text{olasılıkta} . $$ {#eq:brvm-main}
:::

Bu, **Bernstein-von Mises teoremi**dir (Bernstein-von Mises theorem). Rastgele $\Pi_n$ dağılımı, $T_n$ merkezi veriyle birlikte yer değiştiren bir normal dağılıma yakındır. $\theta_0$'dan uzakta önsel herhangi bir dağılım olabilir.

*İspatın planı.* $B_R = \{ h : \lvert h \rvert \le R \}$ olsun.

1. Sabit bir $B_R$ yuvarında $h$'nin sonsal yoğunluğu, yerel asimptotik normallik ve bitişiklik gereğince, normal bir yoğunluğa yakındır.
2. $R$ yarıçapı yavaşça sonsuza büyüyebilir.
3. Testler gereğince $B_{M_n}$'nin dışındaki sonsal kütle her $M_n \to \infty$ için $0$'a gider.
4. Bir dağılım ile onun, kütlesi neredeyse tam olan bir kümeye kısıtlaması birbirine yakındır.

::: proof
Alt indisi olmayan bütün olasılıklar ve ortalamalar $P_{\theta_0}$ altındadır. $\varrho \in (0, 1]$'i, $\lvert \theta - \theta_0 \rvert \le \varrho$ yuvarı $\Theta$'nın içinde kalacak ve bu yuvarda yoğunluk var olup en çok $2 \pi(\theta_0)$ olacak biçimde seçin. Şunları alalım:
$$ \begin{gathered} Z_n(h) = \frac{L_n(\theta_0 + h/\sqrt n)}{L_n(\theta_0)} , \qquad w_n(h) = \frac{\pi(\theta_0 + h/\sqrt n)}{\pi(\theta_0)} \, Z_n(h) , \\ v_n(h) = \exp ( h^{\mathsf T} \Delta_n - \tfrac12 h^{\mathsf T} I h ) . \end{gathered} $$
$R \le \varrho \sqrt n$ olmak üzere $B_R$ üzerinde $\tilde\Pi_n$ dağılımının $w_n$ ile orantılı bir yoğunluğu vardır. $N(I^{-1} \Delta_n, I^{-1})$'in yoğunluğu $v_n$ ile orantılıdır.

*İki fonksiyon.* $w, v \ge 0$'ın bir küme üzerindeki integralleri $W, V \in (0, \infty)$ olsun. O zaman şu sağlanır:
$$ \frac12 \int \Big\lvert \frac wW - \frac vV \Big\rvert \, dh \le \frac1V \int \lvert w - v \rvert \, dh . $$ {#eq:brvm-weights}
Soldaki integralin içi en çok $w \lvert \frac1W - \frac1V \rvert + \frac1V \lvert w - v \rvert$'dir. Birinci parçanın integrali $\frac1V \lvert V - W \rvert \le \frac1V \int \lvert w - v \rvert$'dir.

*Adım 1.* $R \ge 1$'i sabitleyin. Şunu gösteriyoruz:
$$ D_n(R) = \int_{B_R} \lvert w_n - v_n \rvert \, dh \to 0 \quad \text{olasılıkta} . $$ {#eq:brvm-ball}
$h \in B_R$'yi sabitleyin. @eq:cgla-lan gereğince olasılıkta $Z_n(h) - v_n(h) \to 0$ olur, çünkü $v_n(h)$ olasılıkta sınırlıdır. $K, \eta > 0$ ve $A = \{ \lvert \Delta_n \rvert \le K \}$ olsun ve $F$, $\lvert Z_n(h) - v_n(h) \rvert > \eta$ olayı olsun. $A$ üzerinde $v_n(h) \le e^{RK}$'dir. Dolayısıyla şu elde edilir:
$$ E [ \mathbf{1}_A \lvert Z_n(h) - v_n(h) \rvert ] \le \eta + E [ \mathbf{1}_F Z_n(h) ] + e^{RK} P(F) . $$
Ortadaki terim en çok $P^n_{\theta_0 + h/\sqrt n}(F)$'dir. $P(F) \to 0$ olduğundan bu terim bitişiklik (@cor:cgla-linear) gereğince $0$'a gider. Demek ki sol taraf $0$'a gider. $E Z_n(h) \le 1$ olduğundan sol taraf en çok $1 + e^{RK}$'dir. Tonelli teoremi ve baskın yakınsaklık (@thm:mct-dominated) gereğince $E [ \mathbf{1}_A \int_{B_R} \lvert Z_n - v_n \rvert \, dh ] \to 0$ olur. $A$'nın olasılığı, büyük $K$ ve bütün $n$ için $1$'e yakındır, çünkü $\Delta_n$ dağılımda yakınsar. Demek ki olasılıkta $\int_{B_R} \lvert Z_n - v_n \rvert \, dh \to 0$ olur. $\pi(\theta_0 + h/\sqrt n)/\pi(\theta_0)$ çarpanı $B_R$ üzerinde düzgün olarak $1$'e gider ve $\int_{B_R} v_n \, dh$ olasılıkta sınırlıdır. Bu, @eq:brvm-ball limitini verir.

*Alttan bir sınır.* $b_n = \frac12 \int_{B_1} v_n \, dh$ olsun. $B_1$ üzerinde $v_n \ge \exp(-\lvert \Delta_n \rvert - \frac12 \lvert I \rvert)$ olduğundan $1/b_n$ değişkeni olasılıkta sınırlıdır. $R = 1$ için @eq:brvm-ball gereğince, $1$'e giden bir olasılıkla $\int_{B_1} w_n \, dh \ge b_n$ olur.

*Adım 2.* $d_n(R)$, $B_R$'ye kısıtlanıp normalleştirildikten sonra iki dağılımın uzaklığı olsun. $\int_{B_R} w_n \, dh = 0$ ise $d_n(R) = 1$ olsun. O zaman $D_n(R) \ge 2 b_n$'dir. @eq:brvm-weights gereğince her sabit $R \ge 1$ için olasılıkta $d_n(R) \le D_n(R)/(2 b_n) \to 0$ olur. Demek ki bütün $n \ge n_j$ için $P(d_n(j) > \frac1j) < \frac1j$ olan $n_1 < n_2 < \cdots$ vardır. $n_j \le n < n_{j + 1}$ için $M_n = j$ olsun. O zaman $M_n \to \infty$ ve olasılıkta $d_n(M_n) \to 0$ olur. $n_j$'leri $M_n \le \varrho \sqrt n$ olacak kadar büyük alabiliriz.

*Adım 3.* $M_n \to \infty$ herhangi bir dizi olsun. Şunu gösteriyoruz:
$$ \Pi_n \{ \lvert \theta - \theta_0 \rvert \ge M_n/\sqrt n \} \to 0 \quad \text{olasılıkta} . $$ {#eq:brvm-rate}
$U_n$ bu küme, $\phi_n$ @lem:brvm-tests lemmasının testleri ve $r = \lvert \theta - \theta_0 \rvert$ olsun. @eq:brvm-swap içindeki gibi şu elde edilir:
$$ \begin{aligned} & E \Big[ (1 - \phi_n) \int_{U_n} \frac{L_n(\theta)}{L_n(\theta_0)} \, \pi(d\theta) \Big] \le \int_{U_n} E_\theta (1 - \phi_n) \, \pi(d\theta) \\ & \quad \le 2 \pi(\theta_0) \int_{r \ge M_n/\sqrt n} e^{-cn r^2} \, d\theta + e^{-cn \varrho^2} \\ & \quad = n^{-k/2} \Big( 2 \pi(\theta_0) \int_{\lvert h \rvert \ge M_n} e^{-c \lvert h \rvert^2} \, dh + n^{k/2} e^{-cn \varrho^2} \Big) . \end{aligned} $$
İntegrali $r = \varrho \le 1$'de böleriz. Son parantez $0$'a gider. Sonsal dağılımın paydasının $L_n(\theta_0)$'a bölümü, $1$'e giden bir olasılıkla, en az şudur:
$$ \int_{r \le 1/\sqrt n} \frac{L_n(\theta)}{L_n(\theta_0)} \, \pi(\theta) \, d\theta = n^{-k/2} \, \pi(\theta_0) \int_{B_1} w_n \, dh \ge n^{-k/2} \, \pi(\theta_0) \, b_n $$
Demek ki olasılıkta $\Pi_n(U_n) \le \phi_n + o_P(1)/b_n \to 0$ olur.

*Adım 4.* Bir $Q$ dağılımı ve $Q(C) > 0$ olan bir $C$ kümesi için $Q(\cdot \mid C)$ koşullu dağılımı yalnızca $C$'nin tümleyeni üzerinde $Q$'dan küçüktür. Bu yüzden şu sağlanır:
$$ d_{TV} ( Q, Q(\cdot \mid C) ) = Q(C^c) . $$ {#eq:brvm-condition}
Adım 2'deki diziyle $C = B_{M_n}$ alın. Dışarıdaki kütle, $\tilde\Pi_n$ için adım 3 gereğince, normal dağılım için ise $\Delta_n$ olasılıkta sınırlı olduğundan $0$'a gider. $d_n(M_n) \to 0$ ve üçgen eşitsizliğiyle Madde 1 ispatlanmış olur.

*Madde 2.* @eq:brvm-main içindeki uzaklık ortak bir öteleme ve ölçeklemeyle değişmez. Bu yüzden en çok, Madde 1'deki uzaklık ile $N(I^{-1} \Delta_n, I^{-1})$ ve $N(\sqrt n (T_n - \theta_0), \hat I_n^{-1})$'in uzaklığının toplamıdır. $I^{-1} \Delta_n$'yi çıkarırız. Scheffé lemması (@prop:pexp-scheffe) gereğince $N(0, I^{-1})$ ve $N(t, J^{-1})$'in uzaklığı, $(t, J)$'nin $(0, I)$'da sürekli bir fonksiyonudur ve orada $0$'dır.
:::

::: example ex:brvm-coin (Yine para)
$0 < \theta_0 < 1$ olsun. Para, $I = \frac{1}{\theta_0 (1 - \theta_0)}$ ile karesel ortalamada türevlenebilirdir (@prop:cgla-dqm-sufficient) ve testler @ex:brvm-schwartz-coin içindedir. Demek ki teorem Ayşe için de Carl için de geçerlidir. $T_n = \bar X$ ve $\hat I_n = \frac{1}{\bar X (1 - \bar X)}$ ile ($\bar X \in \{0, 1\}$ ise $\hat I_n = 1$ alarak) normal dağılım Bob'unkidir. Bu, @sec:conj-large-samples kısmındaki ifadeyi bir para için ispatlar.
:::

Teoremde bir hız yoktur ve Carl'ın Ayşe'den çok daha fazla veriye ihtiyacı vardır (@fig:brvm-distance).

::: figure fig:brvm-distance {fig=p7-brvm-distance width=0.8}
$\%30$ tura gösteren bir paranın sonsal dağılımı ile $N(0.3, 0.21/n)$ arasındaki toplam varyasyon uzaklığı, logaritmik eksenlerde: düzgün önsel için (düz) ve $\operatorname{Beta}(20, 5)$ önseli için (kesikli). Noktalı doğru $0.233/\sqrt n$'dir.
:::

::: check chk:brvm-theorem
1. Önsel yoğunluk $\theta_0$'da $0$ ise hangi adım geçerli olmaz? $(-1, 1)$ üzerinde $\frac32 \theta^2$ yoğunluğu ve $\theta_0 = 0$ için ne olur?
2. Önselin $0.9$ noktasında $\frac12$ kütlesi vardır, geri kalanı düzgündür ve $\theta_0 = 0.3$'tür. Teorem geçerli midir?
:::

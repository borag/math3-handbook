---
title: Hiperdüzlemler için Roth lemması
source: content/T8-diophantine-approximation/09-subspace-theorem/06-dsub-roth-lemma.md
source_hash: "3c17d608"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 8, paydaları büyük olan rasyonel sayılardan oluşan bir noktadaki indeksi sınırlar (@thm:drot-roth-lemma). Burada noktanın yerini, yükseklikleri büyük olan hiperdüzlemlerin bir çarpımı alır. Her blokta iki koordinatı tutarız ve hiperdüzlem bir kesre dönüşür.

## İki koordinat

$S$, $\mathbb{Q}^n$ içinde ilkel normali $N$ olan rasyonel bir hiperdüzlem olsun ve $H = \lvert N\rvert$, $\lvert N_k\rvert$ sayılarının en büyüğü olsun. $\lvert N_a\rvert = H$ olacak şekilde bir $a$ seçin. $b \neq a$ için $g_b = \gcd(N_a, N_b)$ olsun.

::: lemma lem:dsub-two-coordinates (İyi bir koordinat çifti) {lean="none: Mathlib has no heights of subspaces"}
Öyle bir $b \neq a$ vardır ki $\lvert N_a\rvert/g_b \geq H^{1/(n-1)}$ olur.
:::

::: proof
$\prod_{b\neq a}g_b \leq \lvert N_a\rvert^{n-2}$ olduğunu gösteririz; o zaman en küçük $g_b$ en çok $\lvert N_a\rvert^{(n-2)/(n-1)}$ olur. $\ell$ bir asal, $\ell^e$ de $\ell$'nin $N_a$ içindeki kuvveti olsun. $N$ ilkel olduğundan, en az bir $N_b$ sayısı $\ell$ ile bölünmez ve o zaman $\ell \nmid g_b$ olur. Diğer $n - 2$ tane $g_b$ sayısının her birinde en çok $\ell^e$ çarpanı vardır. Demek ki her $\ell$ için, $\ell$'nin çarpımdaki kuvveti en çok $\ell^{(n-2)e}$ olur.
:::

O zaman en sade biçimde $-N_b/N_a = p/q$ olur ve $q = \lvert N_a\rvert/g_b \geq H^{1/(n-1)}$ sağlanır. $n = 2$ için çarpımın yalnızca bir çarpanı vardır, $g_b = 1$ ve $q = H$ olur.

::: example ex:dsub-two-coordinates (Her çift iyi değildir)
$N = (6, 10, 15)$ olsun; o hâlde $H = 15$, $a = 3$ ve $H^{1/2} = 3.87\ldots$ olur. Burada $g_1 = 3$ ve $g_2 = 5$'tir ve çarpımları olan $15$ en çok $15^{n-2} = 15$'tir. $(3, 1)$ çifti $-\frac6{15} = -\frac25$ kesrini $q = 5$ ile verir ve bu çift iyidir. $(3, 2)$ çifti $-\frac{10}{15} = -\frac23$ kesrini $q = 3 < 3.87$ ile verir.
:::

@fig:dsub-two-coordinates bu düzlemin iki izini gösterir.

::: figure fig:dsub-two-coordinates {fig=t8-dsub-two-coordinates width=0.9}
$6x_1 + 10x_2 + 15x_3 = 0$ düzlemi, $x_2 = 0$ koordinat düzlemini $(5, 0, -2)$ noktasından geçen bir doğruda (solda), $x_1 = 0$ düzlemini ise $(0, 3, -2)$ noktasından geçen bir doğruda (sağda) keser. Birinci doğru, paydası $5 \geq \sqrt{15}$ olan $-\frac25$ kesrini verir.
:::

## Lemma

::: theorem thm:dsub-roth-lemma (Hiperdüzlemler için Roth lemması) {lean="none: Mathlib has no generalized Wronskians"}
$n \geq 2$, $m \geq 1$, $\omega$ gerçek ve $r_1, \dots, r_m$ pozitif tam sayılar olsun. $S_1, \dots, S_m$, $\mathbb{Q}^n$ içinde ilkel normalleri $N_h$ olan rasyonel hiperdüzlemler ve $H_h = \lvert N_h\rvert$ olsun. $P \neq 0$ tam sayı katsayılı ve $r$ dereceli çoklu homojen olsun. Şunları varsayalım:

1. $0 < \omega \leq 10^{-2^{m-1}}$;
2. $r_{h+1} \leq \omega r_h$, burada $1 \leq h < m$;
3. $H_h^{r_h} \geq H_1^{(n-1)r_1}$, burada $2 \leq h \leq m$, ve $H_1^{\omega/(n-1)} \geq 64$;
4. $H(P) \leq H_1^{\omega r_1/(n-1)}$.

O zaman $P$'nin $S_1 \times \dots \times S_m$ boyunca indeksi en çok $10\,\omega^{2^{1-m}}$ olur.
:::

Varsayımlar, @thm:drot-roth-lemma içindeki varsayımların $d_h = r_h$ ile ve $q_h$ yerine $H_h$ konarak alınmış hâlidir; 3 ve 4'te ayrıca $n - 1$ çarpanı vardır. Bu çarpan, @lem:dsub-two-coordinates içindeki kaybı karşılar.

::: proof
$\theta_0$, $P$'nin $S = S_1 \times \dots \times S_m$ boyunca indeksi olsun. Her $h$ için @lem:dsub-two-coordinates ile $a = a_h$ ve $b = b_h$ seçin ve en sade biçimde $p_h/q_h = -N_{hb}/N_{ha}$ olsun. $X_D$, her bloğun diğer $n - 2$ koordinatı olsun.

*Adım 1: hiperdüzlemlerin koordinatları.* $h$ bloğunda $y_h = N_h \cdot X_h$, $X_{hb}$ ve $X_D$ koordinatlarını kullanın; $N_{ha} \neq 0$ olduğundan bu mümkündür. O zaman $S_h$, $y_h = 0$ ile verilir. @eq:dsub-expansion içinde $w_h = e_a$ alın. Bu, $y_h$'ye $t_hN_{ha}$ ekler ve başka hiçbir koordinatı değiştirmez. Demek ki $\theta_0$, $y^j$'nin $P$ içindeki katsayısı ($X_{hb}$ ve $X_D$ değişkenlerinde bir polinom) $0$ olmayan bir $j$'nin en küçük ağırlığıdır.

*Adım 2: bir koordinat çifti.* $P = \sum_\mu X_D^\mu P_\mu$ yazın; burada $P_\mu$'ler $X_{ha}$ ve $X_{hb}$ değişkenlerinde polinomlardır. Katsayıları tam sayıdır, $H(P_\mu) \leq H(P)$ olur ve $P_\mu$'nün $h$ bloğunun çiftindeki derecesi en çok $r_h$'dir. $P_\mu \neq 0$ olan bir $\mu$'yü öyle seçin ki her bileşende $\nu \leq \mu$ olan her $\nu \neq \mu$ için $P_\nu = 0$ olsun. Yeni koordinatlarda $X_{ha} = (y_h - N_{hb}X_{hb} - \dots)/N_{ha}$ olur; burada noktalar $X_D$'li terimlerin yerini tutar. Demek ki $X_D^\nu P_\nu$ yalnızca $\nu' \geq \nu$ olan $X_D^{\nu'}$ kuvvetlerine katkı yapar. $\mu$'nün seçimi gereğince $X_D^\mu$'nün katsayısı, $R = P_\mu$'nün $X_{ha} = (y_h - N_{hb}X_{hb})/N_{ha}$ için aldığı değerdir. $y^j$'nin $R$ içindeki katsayısı, $y^j$'nin $P$ içindeki katsayısında $X_D^\mu$'nün katsayısıdır. Demek ki $\theta_0$'ın altındaki ağırlıklar için $0$'dır.

*Adım 3: bir kesir.* $G(x_1, \dots, x_m) = P_\mu$ olsun; burada $X_{ha} = x_h$ ve $X_{hb} = 1$ alınır. $P_\mu$ her çiftte homojen olduğundan $G \neq 0$ olur. $G$'nin katsayıları tam sayıdır, $x_h$'deki derecesi en çok $r_h$'dir ve $H(G) \leq H(P)$ olur. $X_{hb} = 1$ ile $y_h = N_{ha}(x_h - p_h/q_h)$ elde ederiz. Demek ki $G$'nin $(p_1/q_1, \dots, p_m/q_m)$ noktasında $j$ için Taylor katsayısı, $\prod_hN_{ha}^{j_h}$ ile $y^j$'nin $R$ içindeki katsayısının $X_{hb} = 1$ için değerinin çarpımıdır. Bu katsayı $\theta_0$'ın altındaki ağırlıklar için $0$'dır ve $1/r_h$ ağırlıklarıyla $\operatorname{ind}G \geq \theta_0$ olur.

*Adım 4: varsayımlar.* @thm:drot-roth-lemma içindeki 1 ve 2 varsayımları, $d_h = r_h$ ile, buradaki 1 ve 2'dir. $H_h^{1/(n-1)} \leq q_h \leq H_h$ olduğundan, varsayım 3 şunları verir: $q_h^{r_h} \geq H_h^{r_h/(n-1)} \geq H_1^{r_1} \geq q_1^{r_1}$ ve $q_1^\omega \geq H_1^{\omega/(n-1)} \geq 64$. Varsayım 4 ise $H(G) \leq H_1^{\omega r_1/(n-1)} \leq q_1^{\omega r_1}$ verir. Demek ki $\theta_0 \leq \operatorname{ind}G \leq 10\,\omega^{2^{1-m}}$ olur.
:::

@sec:dsub-three kısmında $S_h$'ler, @prop:dsub-dichotomy içindeki $S(Q_h)$ düzlemleridir ve $H_h$ en az $Q_h^\gamma/\sqrt n$ olur.

::: check chk:dsub-roth-lemma
1. $N = (4, 6, 9)$ için $a$'yı, $g_b$ sayılarını ve iyi bir $b$ bulun.
2. İspat, Adım 2'de neden $X_D = 0$, yani $\mu = 0$ alamaz?
3. @thm:dsub-roth-lemma içindeki hangi varsayım $P = (N_1 \cdot X_1)^{r_1}$ ve $m = 1$ için sağlanmaz ve bu $P$'nin indeksi nedir?
:::

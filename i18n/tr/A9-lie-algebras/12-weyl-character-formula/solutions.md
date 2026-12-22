---
title: "Çözümler"
source: content/A9-lie-algebras/12-weyl-character-formula/solutions.md
source_hash: "dedd2536"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wchf-opening
1. $\dim L(4, 0) = \tfrac12 \cdot 5 \cdot 1 \cdot 6 = 15$ ve $\dim L(1, 4) = \tfrac12 \cdot 2 \cdot 5 \cdot 7 = 35$.
2. Her kökün katlılığı $1$'dir, dolayısıyla $0$'ın katlılığı $8 - 6 = 2$'dir.
3. $(x - x^{-1})(x^3 + x + x^{-1} + x^{-3}) = x^4 - x^{-4}$, çünkü öteki bütün terimler birbirini götürür.
:::

::: answer chk:wchf-characters
1. $(x^2 + 1 + x^{-2})^2 = x^4 + 2x^2 + 3 + 2x^{-2} + x^{-4}$. $\operatorname{ch} V(4) = x^4 + x^2 + 1 + x^{-2} + x^{-4}$'ü çıkarın. Geri kalan $x^2 + 2 + x^{-2}$, $\operatorname{ch} V(2) + \operatorname{ch} V(0)$'dır. Demek ki $V(2) \otimes V(2) \cong V(4) \oplus V(2) \oplus V(0)$'dır.
2. Değildir. Bir karakteri $W$ sabit bırakır; oysa $s_1\omega_1 = \omega_1 - \alpha_1 \neq \omega_1$'dir.
3. Evet. İki modülün karakteri aynıdır, dolayısıyla @prop:wchf-character-determines gereğince izomorfturlar.
:::

::: answer chk:wchf-denominator
1. Pozitif kökler, $1 \leq i \leq j \leq 3$ olan $\alpha_i + \dots + \alpha_j$ toplamlarıdır. $\alpha_1$ kökü bunların üçünde, $\alpha_2$ dördünde ve $\alpha_3$ üçünde geçer. Demek ki $\rho = \tfrac12(3\alpha_1 + 4\alpha_2 + 3\alpha_3)$'tür.
2. $\langle\omega_1, \alpha_2\rangle = 0$ olduğundan $A_{\omega_1} = 0$'dır. $s_2$ yansıması $\omega_1$'i sabit bırakır, dolayısıyla terimler ikişer ikişer birbirini götürür.
3. İki taraf da $0$ olur. Solda her çarpan $1 - 1$'dir. Sağda $\varepsilon(w) = 1$ olan $w$ elemanlarının sayısı, $\varepsilon(w) = -1$ olanlarınki kadardır.
:::

::: answer chk:wchf-infinitesimal
1. Yalnızca $\lambda = -\lambda - 2$'nin çözümü olan $\lambda = -1$ için.
2. Harish-Chandra teoremine göre bunlar $w\rho - \rho$ ağırlıklarıdır. $\rho$'nun $W$'deki sabitleyeni $\{1\}$'dir, dolayısıyla altı tanedirler. Bunlar @ex:hwm-six örneğindeki altı ağırlıktır.
:::

::: answer chk:wchf-freudenthal
1. Adjoint modül $L(\theta)$'dır. Demek ki Killing formundan gelen form için $(\theta, \theta + 2\rho) = 1$'dir.
2. $(\alpha, \alpha) = 2$ alın ve $\mu$'nün $h$-özdeğeri, $1 \leq j \leq m$ olmak üzere $m - 2j$ olsun. Özdeğeri $a$ olan ağırlığın normu $\tfrac12a^2$'dir. Demek ki çarpan $\tfrac12\bigl((m + 1)^2 - (m - 2j + 1)^2\bigr) = 2j(m + 1 - j)$'dir. Daha yüksek bütün katlılıklar $1$ ise sağ taraf $2\sum_{k=1}^{j} (m - 2j + 2k) = 2j(m + 1 - j)$'dir. Demek ki $\mu$'deki katlılık $1$'dir.
3. $\alpha_1$, $\alpha_2$ ve $\alpha_1 + \alpha_2$. Köklerin iki katları ağırlık değildir.
:::

::: answer chk:wchf-character-formula
1. $e^\mu \mapsto 1$ olan $\mathbb{Z}[\Lambda] \to \mathbb{Z}$ homomorfizması $D$'yi $0$'a götürür. Tersi olan bir eleman $0$'a gidemez.
2. Pay ve payda eşit olduğundan $\operatorname{ch} L(0) = 1$ olduğunu söyler.
3. Bunlar, $\lvert\mu + \rho\rvert = \lvert\rho\rvert$ olan $-Q^+$'daki $\mu$'lerdir. $\mu + \rho$ vektörleri $Q$'dadır ve uzunlukları $\rho = \alpha_1 + \alpha_2$'ninkidir, dolayısıyla altı köktürler. Demek ki $S$; $0$, $-\alpha_1$, $-\alpha_2$, $-2\alpha_1 - \alpha_2$, $-\alpha_1 - 2\alpha_2$ ve $-2\alpha_1 - 2\alpha_2$'den oluşur.
:::

::: answer chk:wchf-dimension
1. @eq:wchf-g2-dimension formülünde $A = 4$ ve $B = 1$, $\tfrac1{120} \cdot 4 \cdot 1 \cdot 5 \cdot 6 \cdot 7 \cdot 11 = 77$ verir.
2. Teorem $\dim V(m) = m + 1$ verir. $(\alpha, \alpha) = 2$ ile @eq:wchf-principal, $\sum_{i=0}^{m} e^{t(m - 2i)/2} = (e^{t(m + 1)/2} - e^{-t(m + 1)/2})/(e^{t/2} - e^{-t/2})$'dir.
3. $N = \lvert\Phi^+\rvert$ olmak üzere $\dim L(k\rho) = (k + 1)^N$'dir, çünkü her çarpan $(k + 1)(\rho, \alpha)/(\rho, \alpha)$'dır.
:::

::: answer chk:wchf-kostant
1. $\lambda$ ve $\mu$'nün özdeğerleri $m$ ve $a$ olsun. $m - a$ tek sayı ise iki terim de $0$'dır. Değilse $m_\lambda(\mu) = p(\tfrac{m - a}2\alpha) - p(\tfrac{-m - a - 2}2\alpha)$'dır; $p(k\alpha)$, $k \geq 0$ için $1$ ve $k < 0$ için $0$'dır. $a > m$ için bu $0 - 0$'dır. $-m \leq a \leq m$ için $1 - 0$'dır. $a \leq -m - 2$ için $1 - 1$'dir.
2. $w = 1$ için terim $p(k\rho) = k + 1$'dir. $w \neq 1$ için $w\rho$ kökü $\alpha_1$, $\alpha_2$'den biri ya da bir negatif köktür. O zaman $(k + 1)w\rho - \rho$'nun negatif bir katsayısı vardır. Demek ki $m_\lambda(0) = k + 1$'dir.
:::

::: answer chk:wchf-tensor
1. Burada $\mu + \rho = (3, 1)$'dir. Üç ağırlık $(4, 1)$, $(2, 2)$ ve $(3, 0)$'ı verir. Sonuncusu bir aynanın üzerindedir. Demek ki $L(2, 0) \otimes L(1, 0) \cong L(3, 0) \oplus L(1, 1)$ ve $18 = 10 + 8$'dir.
2. Bir kez. Tensör çarpımının bütün ağırlıkları $\leq \lambda + \mu$'dür ve $\lambda + \mu$'nün katlılığı $1$'dir.
:::

::: answer chk:wchf-link-a8
1. Ağırlıklar, $i \leq j$ olan $e_ie_j$ çarpımlarınınkilerdir. Demek ki değer $t_1^2 + t_2^2 + t_3^2 + t_1t_2 + t_1t_3 + t_2t_3 = 3 - 1 - 1 + 1 = 2$'dir.
2. $x = e^{iu}$ ile @eq:wchf-sl2-character, $u$, $\pi$'nin bir katı olmadığında, $\sin((m + 1)u)/\sin u$ verir.
:::

## Alıştırmalar

::: solution exr:wchf-dims-sl3
1. $(0, 0)$'da $1$. $(1, 0)$ ve $(0, 1)$'de $3$. $(2, 0)$, $(1, 1)$, $(0, 2)$'de $6$, $8$, $6$. $(3, 0)$, $(2, 1)$, $(1, 2)$, $(0, 3)$'te $10$, $15$, $15$, $10$.
2. $a + 1$ ve $b + 1$'in ikisi de tek sayı ise toplamları $a + b + 2$ çift sayıdır. Demek ki üç çarpandan biri çift sayıdır.
:::

::: solution exr:wchf-product-sl2
1. $(x^2 + 1 + x^{-2})(x + x^{-1}) = x^3 + 2x + 2x^{-1} + x^{-3}$.
2. Bu, $(x^3 + x + x^{-1} + x^{-3}) + (x + x^{-1})$'dir. Demek ki @prop:wchf-character-determines gereğince $V(2) \otimes V(1) \cong V(3) \oplus V(1)$'dir.
:::

::: solution exr:wchf-rho-g2
Pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$, $2\alpha_1 + \alpha_2$, $3\alpha_1 + \alpha_2$ ve $3\alpha_1 + 2\alpha_2$'dir. $\alpha_1$'in katsayılarının toplamı $1 + 0 + 1 + 2 + 3 + 3 = 10$, $\alpha_2$'ninkilerin toplamı $0 + 1 + 1 + 1 + 1 + 2 = 6$'dır. Demek ki $\rho = 5\alpha_1 + 3\alpha_2$'dir. O zaman $\langle\rho, \alpha_1\rangle = 5 \cdot 2 + 3 \cdot (-3) = 1$ ve $\langle\rho, \alpha_2\rangle = 5 \cdot (-1) + 3 \cdot 2 = 1$'dir.
:::

::: solution exr:wchf-tensor-other-side
$(1, 1) + \rho = (2, 2)$'dir. $(1, 0)$, $(-1, 1)$ ve $(0, -1)$ ağırlıkları $(3, 2)$, $(1, 3)$ ve $(2, 1)$'i verir. Üçü de kesin baskındır. $\rho$ çıkarıldığında $(2, 1)$, $(0, 2)$ ve $(1, 0)$ olurlar. Demek ki $L(1, 1) \otimes L(1, 0) \cong L(2, 1) \oplus L(0, 2) \oplus L(1, 0)$'dır. Örnekte sekiz terim vardı; üçü aynaların üzerindeydi, birinin işareti $-$ idi. Daha küçük modülün ağırlıklarını almak daha kolaydır.
:::

::: solution exr:wchf-rho-pairs
1. @lem:wgrp-simple-permutes gereğince $s_i$, $\alpha_i$ dışındaki pozitif köklerin $P$ kümesini permüte eder. $\beta \in P$ için $\langle s_i\beta, \alpha_i\rangle = \langle\beta, s_i\alpha_i\rangle = -\langle\beta, \alpha_i\rangle$'dir, çünkü $s_i$ formu korur. Demek ki $P$ üzerinden toplam kendi negatifine eşittir ve $0$'dır.
2. Geriye kalan pozitif kök, $\langle\alpha_i, \alpha_i\rangle = 2$ olan $\alpha_i$'dir. Demek ki $\langle2\rho, \alpha_i\rangle = 2$'dir. $\alpha_i$'ler $E$'yi gerdiğinden $v \mapsto (\langle v, \alpha_i\rangle)_i$ dönüşümü $E$ üzerinde birebirdir. Hem $\rho$'nun hem de $\omega_1 + \dots + \omega_\ell$'nin görüntüsü $(1, \dots, 1)$'dir, dolayısıyla eşittirler.
:::

::: solution exr:wchf-casimir-lowest
1. $w_0$ elemanı $\Phi^+$'yı $-\Phi^+$'ya götürür (@prop:wgrp-longest). Demek ki $\alpha \in \Phi^+$ için $w_0\lambda - \alpha = w_0(\lambda - w_0\alpha)$'dır ve $-w_0\alpha$ bir pozitif köktür. $\lambda - w_0\alpha$ vektörü $\leq \lambda$ değildir, dolayısıyla bir ağırlık değildir; $w_0\lambda - \alpha$ da değildir. Demek ki $y_\alpha u = 0$'dır. @eq:wchf-casimir içinde $x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$'dır ve bu, $u$ üzerinde $-(w_0\lambda, \alpha)$ olarak etki eder. Demek ki değer $(w_0\lambda, w_0\lambda) - (w_0\lambda, 2\rho)$'dur. $w_0\rho = -\rho$ olduğundan ve $w_0$ formu koruduğundan bu $(\lambda, \lambda) + (w_0\lambda, 2w_0\rho) = (\lambda, \lambda + 2\rho)$'dur.
2. $i \neq j$ için $E_{ij}$ ve $E_{ji}$ matrisleri $\operatorname{tr}(xy)$ formu için dualdir. $\sum_{i \neq j} E_{ij}E_{ji}e_1$ toplamının, $i = 1$ ve $j = 2, 3$ olan terimleri vardır, dolayısıyla toplam $2e_1$'dir. $H$'den gelen parça $(\varepsilon_1, \varepsilon_1)$'i verir. $H$'nin $t = E_{11} - \tfrac13I$ elemanı $h \in H$ için $\operatorname{tr}(th) = \varepsilon_1(h)$'yi sağlar, dolayısıyla bu $\operatorname{tr}(t^2) = \tfrac49 + \tfrac19 + \tfrac19 = \tfrac23$'tür. Değer $\tfrac83$'tür. @eq:wchf-casimir-sl3, $(1, 0)$'da $\tfrac23 + 2 = \tfrac83$ verir.
:::

::: solution exr:wchf-zero-weight
$(\alpha, \alpha) = 2$ alın. Burada $\lambda = \rho = \alpha_1 + \alpha_2$'dir. $\mu = 0$'daki çarpan $\lvert2\rho\rvert^2 - \lvert\rho\rvert^2 = 8 - 2 = 6$'dır. $\leq \rho$ olan sıfırdan farklı baskın ağırlık yalnızca $\rho$'dur, dolayısıyla sıfırdan farklı bütün ağırlıklar $\rho$'nun yörüngesindedir. Bunlar, katlılığı $1$ olan altı köktür ve $k \geq 2$ olan $k\alpha$ bir ağırlık değildir. Sağ taraf $2 \cdot 3 \cdot (\alpha, \alpha) = 12$'dir. Demek ki $6m(0) = 12$ ve $m(0) = 2$'dir.
:::

::: solution exr:wchf-a2-denominator
Çarpım $(a - a^{-1})(b - b^{-1})(ab - a^{-1}b^{-1})$'dir. İlk iki çarpan $ab - ab^{-1} - a^{-1}b + a^{-1}b^{-1}$ verir. $ab$ ile ve $-a^{-1}b^{-1}$ ile çarpın:
$$ (a^2b^2 - a^2 - b^2 + 1) + (-1 + b^{-2} + a^{-2} - a^{-2}b^{-2}) . $$
$1$ ve $-1$ terimleri birbirini götürür. $a^2 = e^{\alpha_1}$, $b^2 = e^{\alpha_2}$ ve $\rho = \alpha_1 + \alpha_2$ ile bu şudur:
$$ e^\rho - e^{\alpha_1} - e^{\alpha_2} + e^{-\alpha_1} + e^{-\alpha_2} - e^{-\rho} . $$
Şimdi, ikisi de $-$ işaretiyle, $s_1\rho = \rho - \alpha_1 = \alpha_2$ ve $s_2\rho = \alpha_1$'dir. Sonra, $+$ işaretiyle, $s_1s_2\rho = s_1\alpha_1 = -\alpha_1$ ve $s_2s_1\rho = -\alpha_2$'dir. Son eleman $s_1s_2s_1$, $\rho$'yu, $-$ işaretiyle, $s_1(-\alpha_2) = -\alpha_1 - \alpha_2 = -\rho$'ya götürür. Demek ki toplam $A_\rho$'dur.
:::

::: solution exr:wchf-g2-dims
$(\alpha_1, \alpha_1) = 2$ ve $(\alpha_2, \alpha_2) = 6$ ile $d_1 = 1$ ve $d_2 = 3$'tür. $A = a + 1$ ve $B = b + 1$ için @eq:wchf-pairing sütunları verir.

| $\lambda$ | $A$ | $3B$ | $A + 3B$ | $2A + 3B$ | $3A + 3B$ | $3A + 6B$ | çarpım |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $3$ | $4$ | $5$ | $6$ | $9$ | $3240$ |
| $(1, 0)$ | $2$ | $3$ | $5$ | $7$ | $9$ | $12$ | $22680$ |
| $(0, 1)$ | $1$ | $6$ | $7$ | $8$ | $9$ | $15$ | $45360$ |
| $(2, 0)$ | $3$ | $3$ | $6$ | $9$ | $12$ | $15$ | $87480$ |
| $(1, 1)$ | $2$ | $6$ | $8$ | $10$ | $12$ | $18$ | $207360$ |

$7$, $14$, $27$ ve $64$'ü elde etmek için $3240$'a bölün.
:::

::: solution exr:wchf-linked
1. $s_i(\tau + \rho) = \tau + \rho - \langle\tau + \rho, \alpha_i\rangle\alpha_i$'dir.
2. $\langle\rho, \alpha_i\rangle = 1$ olduğundan $k = \langle\tau, \alpha_i\rangle + 1$ bir tam sayıdır. $k = 0$ ise $\tau' = \tau$'dur. $k \geq 1$ olsun. O zaman $\langle\tau, \alpha_i\rangle = k - 1 \geq 0$'dır ve @lem:hwm-simple-step gereğince $M(\tau)$'nun, ağırlığı $\tau - k\alpha_i = \tau'$ olan bir en yüksek ağırlık vektörü vardır. Bir $z \in Z(\mathfrak{g})$ elemanı bu vektör üzerinde $\chi_{\tau'}(z)$, $M(\tau)$'nun tümü üzerinde $\chi_\tau(z)$ olarak etki eder. Demek ki sayılar eşittir. $k < 0$ ise $\langle\tau' + \rho, \alpha_i\rangle = -k \geq 1$ ve $s_i(\tau' + \rho) - \rho = \tau$'dur. Demek ki önceki durum, $\tau$ ile $\tau'$'nün yerleri değiştirilerek uygulanır.
3. $s_i$ elemanları $W$'yi üretir. İddiayı $\tau \in \Lambda$ ve her $w$ için elde etmek üzere 2. maddeyi birkaç kez uygulayın. Şimdi $z \in Z(\mathfrak{g})$'yi sabit tutun. PBW teoremi gereğince $z$, $h^b$, $H$'nin $h_{\alpha_1}, \dots, h_{\alpha_\ell}$ tabanında bir tek terimli olmak üzere, $y^ah^bx^c$ çarpımlarının bir bileşimidir. $v_\tau$ üzerinde $c \neq 0$ olan çarpımlar $0$ verir. $c = 0$ ve $a \neq 0$ olanlar daha alçak ağırlıklı vektörler verir. $a = c = 0$ olanlar $\prod_i \tau(h_{\alpha_i})^{b_i}v_\tau$ verir. Demek ki $\chi_\tau(z)$, $\tau(h_{\alpha_i})$ sayılarının bir polinomudur. Sabit tutulan $w$ için $\tau \mapsto \chi_\tau(z) - \chi_{w(\tau + \rho) - \rho}(z)$ fonksiyonu da bir polinomdur. Bütün $\tau(h_{\alpha_i})$'ler tam sayı olduğunda $0$'dır. $\mathbb{Z}^\ell$ üzerinde $0$ olan bir polinom, değişken sayısı üzerinde tümevarımla, $0$'dır. Demek ki iddia her $\tau \in H^*$ için geçerlidir.
:::

::: solution exr:wchf-strings
1. @eq:sltw-action içindeki tabanda $i < m$ için $fv_i = (i + 1)v_{i+1}$, $fv_m = 0$ ve $ev_{i+1} = (m - i)v_i$'dir. Demek ki $efv_i = (i + 1)(m - i)v_i$'dir, $i = m$ için de. $h$'nin $v_0, \dots, v_i$ üzerindeki özdeğerleri $m, m - 2, \dots, m - 2i$'dir. Ortalamaları $m - i$'dir, dolayısıyla toplamları $(i + 1)(m - i)$'dir.
2. $X = \bigoplus_k V_{\mu + k\alpha}$ toplamı $e$, $h$, $f$ altında değişmez ve $n = \langle\mu, \alpha\rangle$ olmak üzere $h$'nin $V_{\mu + k\alpha}$ üzerindeki özdeğeri $n + 2k$'dir. Bu özdeğerler farklı $k$'ler için farklıdır. Demek ki $X$'in indirgenemez toplam terimlerine bir ayrışımında $X$'in her ağırlık uzayı, toplam terimlerinin ağırlık uzaylarının toplamıdır. $Y \cong V(m)$ bir toplam terimi olsun. $Y$'nin şu eşitliğin iki tarafına da aynı sayıyı verdiğini gösteriyoruz:
$$ \operatorname{tr}_{V_\mu}(ef) = \sum_{k \geq 0} \langle\mu + k\alpha, \alpha\rangle\, m(\mu + k\alpha) . $$
$n$, $h$'nin $Y$ üzerindeki bir özdeğeri ise bu 1. maddedir. Değilse $Y$ sol tarafa $0$ verir. $Y$ üzerindeki bütün özdeğerlerin paritesi $n$'ninkidir, dolayısıyla $m < \lvert n\rvert$'dir. $n > m$ ise $Y$ üzerindeki hiçbir özdeğer $\geq n$ değildir ve $Y$ sağ tarafa $0$ verir. $n < -m$ ise $Y$ üzerindeki bütün özdeğerler $> n$'dir. Toplamları $m + (m - 2) + \dots + (-m) = 0$'dır, dolayısıyla $Y$ yine $0$ verir.
3. $x_\alpha = e$ seçin. O zaman $[e, f] = h_\alpha = 2t_\alpha/(\alpha, \alpha)$ ve $[x_\alpha, y_\alpha] = t_\alpha$ olduğundan $y_\alpha = \tfrac12(\alpha, \alpha)f$'dir. 2. maddenin eşitliğini $\tfrac12(\alpha, \alpha)$ ile çarpın. Şunu elde ederiz:
$$ \operatorname{tr}_{V_\mu}(x_\alpha y_\alpha) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
Ayrıca $x_\alpha y_\alpha + y_\alpha x_\alpha = 2x_\alpha y_\alpha - t_\alpha$'dır. Demek ki @eq:wchf-casimir gereğince Casimir elemanının $V_\mu$ üzerindeki izi şudur:
$$ (\mu, \mu)m(\mu) + \sum_{\alpha \in \Phi^+} \Bigl(2\sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) - (\mu, \alpha)m(\mu)\Bigr) . $$
$k = 0$ olan terimler ve son terimler birlikte $\sum_\alpha (\mu, \alpha)m(\mu) = (\mu, 2\rho)m(\mu)$ verir. @prop:wchf-casimir-value gereğince iz $(\lambda, \lambda + 2\rho)m(\mu)$'dür. $(\mu, \mu + 2\rho)m(\mu)$'yü çıkarın ve $\nu = \lambda$ ve $\nu = \mu$ için $(\nu, \nu + 2\rho) = \lvert\nu + \rho\rvert^2 - \lvert\rho\rvert^2$ eşitliğini kullanın. Bu, formüldür.
:::

::: solution exr:wchf-laplacian
1. $f = e^\mu$ ve $g = e^\nu$ için bu, $(\mu + \nu, \mu + \nu) = (\mu, \mu) + 2(\mu, \nu) + (\nu, \nu)$'dür. İki taraf da $f$ ve $g$'ye göre çift doğrusaldır.
2. $e^{-\alpha}G_\alpha$'da $e^\mu$'nün katsayısı $g_\alpha(\mu + \alpha)$'dır. $x_\alpha : V_\mu \to V_{\mu + \alpha}$ ve geriye giden $y_\alpha$ dönüşümleri $\operatorname{tr}_{V_\mu}(y_\alpha x_\alpha) = g_\alpha(\mu + \alpha)$ verir. $[x_\alpha, y_\alpha] = t_\alpha$ parantezi $V_\mu$ üzerinde $(\mu, \alpha)$'dır. Demek ki $g_\alpha(\mu) - g_\alpha(\mu + \alpha) = (\mu, \alpha)m_\lambda(\mu)$'dür; bu, birinci eşitliktir. Casimir elemanının $V_\mu$ üzerindeki izi $(\lambda, \lambda + 2\rho)m_\lambda(\mu)$'dür ve @eq:wchf-casimir gereğince $(\mu, \mu)m_\lambda(\mu) + \sum_\alpha (g_\alpha(\mu) + g_\alpha(\mu + \alpha))$'dır. Bu, ikinci eşitliktir.
3. $D_\alpha$, $e^{\beta/2} - e^{-\beta/2}$ çarpanlarının $\beta \neq \alpha$ olan pozitif kökler üzerinden çarpımı olsun. Sabit tutulan $g$ için $f \mapsto B(f, g)$ dönüşümü çarpım kuralını sağlar. Ayrıca $B(e^{\pm\alpha/2}, \chi) = \pm\tfrac12e^{\pm\alpha/2}\nabla_\alpha(\chi)$'dir. Demek ki
$$ 2B(D, \chi) = \sum_{\alpha \in \Phi^+} D_\alpha\,(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
Öte yandan $D = D_\alpha e^{\alpha/2}(1 - e^{-\alpha})$'dır, dolayısıyla 2. maddeye göre
$$ D(1 + e^{-\alpha})G_\alpha = D_\alpha e^{\alpha/2}(1 + e^{-\alpha})\nabla_\alpha(\chi) = D_\alpha(e^{\alpha/2} + e^{-\alpha/2})\nabla_\alpha(\chi) . $$
Demek ki $D\sum_\alpha (1 + e^{-\alpha})G_\alpha = 2B(D, \chi)$'dir ve 2. madde $2B(D, \chi) = (\lambda, \lambda + 2\rho)D\chi - D\mathcal{L}(\chi)$ verir. Payda özdeşliği gereğince $D$'nin bütün terimleri $\pm e^{w\rho}$'dur, dolayısıyla $\mathcal{L}(D) = \lvert\rho\rvert^2D$'dir. 1. maddeye göre
$$ \mathcal{L}(D\chi) = \lvert\rho\rvert^2D\chi + 2B(D, \chi) + D\mathcal{L}(\chi) = \bigl(\lvert\rho\rvert^2 + (\lambda, \lambda + 2\rho)\bigr)D\chi = \lvert\lambda + \rho\rvert^2D\chi . $$
4. 3\. maddeye göre $D\chi$'deki katsayısı sıfırdan farklı olan her $\nu$, $\lvert\nu\rvert = \lvert\lambda + \rho\rvert$'yu sağlar. $D$'nin ağırlıkları $\leq \rho$, $\chi$'ninkiler $\leq \lambda$'dır, dolayısıyla $\nu \leq \lambda + \rho$'dur. $\lambda + \rho$'daki katsayı $1$'dir. $D\chi$ çarpımı alternedir, dolayısıyla @lem:wchf-alternating gereğince, bu türden kesin baskın $\nu$'ler için $A_\nu$'lerin bir bileşimidir. Böyle bir $\nu$ için, $k_i \geq 0$ olmak üzere $\lambda + \rho - \nu = \sum k_i\alpha_i$ yazın. O zaman $0 = \lvert\lambda + \rho\rvert^2 - \lvert\nu\rvert^2 = \sum k_i(\lambda + \rho + \nu, \alpha_i)$'dir. Bütün $(\lambda + \rho + \nu, \alpha_i)$ sayıları pozitiftir, dolayısıyla bütün $k_i$'ler $0$'dır. Demek ki $\nu = \lambda + \rho$ ve $D\chi = A_{\lambda + \rho}$'dur. $D = A_\rho$ olduğundan bu, karakter formülüdür.
:::

::: solution exr:wchf-q-dimension
1. $\alpha^\vee = 2\alpha/(\alpha, \alpha)$ eş kökleri $E$'de, yansımaları aynı olan, dolayısıyla $W$ grubu aynı olan bir kök sistemi oluşturur. $\gamma$, $\Phi^+ = \{\alpha : (\gamma, \alpha) > 0\}$ olan düzenli bir vektör ise $\alpha \in \Phi^+$ olan $\alpha^\vee$'ler $\Phi^\vee$'nin pozitif köklerinin bir kümesidir. $\rho^\vee$ bunların toplamının yarısı olsun. Bir $\alpha_i^\vee$, iki pozitif eş kökün toplamı değildir: bu eş köklerin pozitif katları $\beta$, $\beta'$ pozitif kökleridir ve $\alpha_i$, $\beta$ ile $\beta'$'nün pozitif katsayılı bir bileşimi olurdu. O zaman ikisi de $\alpha_i$'nin katı olurdu; bu bir çelişkidir. Demek ki $\alpha_i^\vee$'ler $\Phi^\vee$'nin basit kökleridir. $\ell$ tane olduklarından taban onlardır. $\Phi^\vee$ için @prop:wchf-rho ve @eq:rsys-dual-pairing gereğince şunu elde ederiz:
$$ (\alpha_i, \rho^\vee) = 2(\rho^\vee, \alpha_i^\vee)/(\alpha_i^\vee, \alpha_i^\vee) = 1 . $$
Demek ki derinliği $j$ olan bir $\mu$ ağırlığı $(\lambda - \mu, \rho^\vee) = j$'yi sağlar.

   $\Phi^\vee$ için payda özdeşliği $\sum_w \varepsilon(w)e^{w\rho^\vee} = \prod_{\alpha \in \Phi^+} (e^{\alpha^\vee/2} - e^{-\alpha^\vee/2})$'dir. $\nu \in \Lambda$ için $e^\sigma$'nın yerine $q^{-(\sigma, \nu)}$ koyun. Bu, çarpımları korur. $(\alpha^\vee, \nu) = \langle\nu, \alpha\rangle$ olduğundan şunu elde ederiz:
$$ \sum_{w \in W} \varepsilon(w)q^{-(w\nu, \rho^\vee)} = \prod_{\alpha \in \Phi^+} \bigl(q^{-\langle\nu, \alpha\rangle/2} - q^{\langle\nu, \alpha\rangle/2}\bigr) = q^{-(\nu, \rho^\vee)}\prod_{\alpha \in \Phi^+} \bigl(1 - q^{\langle\nu, \alpha\rangle}\bigr) , $$
burada solda $w$'nin yerine $w^{-1}$ koyduk, sağda $\sum_{\alpha} \tfrac12\langle\nu, \alpha\rangle = (\nu, \rho^\vee)$ eşitliğini kullandık. Sol taraf, $A_\nu$'nün $e^\mu \mapsto q^{-(\mu, \rho^\vee)}$ altındaki değeridir. Bu dönüşümü $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$'ya uygulayın. $q > 0$, $q \neq 1$ için $A_\rho$'nun değeri $0$ değildir, çünkü bütün $\langle\rho, \alpha\rangle$'lar pozitiftir. Demek ki
$$ \sum_\mu m_\lambda(\mu)q^{-(\mu, \rho^\vee)} = q^{-(\lambda, \rho^\vee)}\prod_{\alpha \in \Phi^+} \frac{1 - q^{\langle\lambda + \rho, \alpha\rangle}}{1 - q^{\langle\rho, \alpha\rangle}} . $$
$q^{(\lambda, \rho^\vee)}$ ile çarpın.
2. $q \to 1$ için sol taraf $\sum d_j = \dim L(\lambda)$'ya yakınsar. $(1 - q^r)/(1 - q)$ oranı her gerçek $r$ için $r$'ye yakınsar. Demek ki sağ taraf $\prod \langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$'ya yakınsar.
3. $\langle\lambda + \rho, \alpha\rangle$ sayıları $3, 3, 6$, $\langle\rho, \alpha\rangle$'lar ise $1, 1, 2$'dir. Demek ki toplam şudur:
$$ (1 + q + q^2)^2(1 + q^2 + q^4) = 1 + 2q + 4q^2 + 4q^3 + 5q^4 + 4q^5 + 4q^6 + 2q^7 + q^8 . $$
$d_0, \dots, d_8$ sayıları, toplamları $27$ olmak üzere, $1, 2, 4, 4, 5, 4, 4, 2, 1$'dir.
:::

::: solution exr:wchf-kostant-recursion
1. $A_\rho \cdot \operatorname{ch} L(\lambda) = A_{\lambda + \rho}$'da $e^{\mu + \rho}$'nun katsayılarını karşılaştırın. Solda bu $\sum_w \varepsilon(w)m_\lambda(\mu + \rho - w\rho)$'dur. Sağda $u(\lambda + \rho)$ noktaları birbirinden farklıdır, çünkü $\lambda + \rho$ kesin baskındır. Demek ki katsayı $\varepsilon(u)$ ya da $0$'dır.
2. $\lambda = 0$ ile @lem:wchf-verma-character ve @eq:wchf-partition gereğince $\mathcal{E}$'de $D \cdot \sum_\gamma p(\gamma)e^{-\gamma} = e^\rho$'dur. Burada $D = \sum_w \varepsilon(w)e^{w\rho}$'dur. Solda $e^{\rho - \gamma}$'nın katsayısı, $w\rho - \gamma' = \rho - \gamma$, yani $\gamma' = \gamma - (\rho - w\rho)$ olan ikililer üzerinden $\varepsilon(w)p(\gamma')$'nün toplamıdır.
3. $K(\mu) = \sum_u \varepsilon(u)p(u(\lambda + \rho) - (\mu + \rho))$ olsun. O zaman
$$ \sum_{w \in W} \varepsilon(w)K(\mu + \rho - w\rho) = \sum_{u \in W} \varepsilon(u)\sum_{w \in W} \varepsilon(w)\,p\bigl(u(\lambda + \rho) - (\mu + \rho) - (\rho - w\rho)\bigr) . $$
$u(\lambda + \rho) - (\mu + \rho)$ vektörü $Q$'da ise, 2. maddeye göre içteki toplam $u(\lambda + \rho) = \mu + \rho$ için $1$, değilse $0$'dır. $Q$'da değilse, $\rho - w\rho \in Q$ olduğundan, içteki toplamın bütün terimleri $0$'dır. Demek ki $K$, 1. maddedeki özelliği taşır.

   $\delta = m_\lambda - K$ olsun. O zaman $\sum_w \varepsilon(w)\delta(\mu + \rho - w\rho) = 0$'dır, dolayısıyla
$$ \delta(\mu) = -\sum_{w \neq 1} \varepsilon(w)\,\delta(\mu + (\rho - w\rho)) . $$
$\rho$ kesin baskın olduğundan, $w \neq 1$ olan her $\rho - w\rho$, $Q^+$'nın sıfırdan farklı bir elemanıdır. $\mu \leq \lambda$ yanlışsa $\delta(\mu) = 0$'dır. $m_\lambda$ için bu @thm:hwm-structure teoreminden çıkar. $K$ için $u(\lambda + \rho) \leq \lambda + \rho$'dan çıkar. $\mu = \lambda - \sum k_i\alpha_i$ için $\sum k_i \geq 0$ üzerinde tümevarım kullanın. Sağdaki bütün terimlerin toplamı daha küçüktür ya da bu terimler $\leq \lambda$ değildir, dolayısıyla $0$'dırlar. Demek ki $\delta = 0$'dır.
:::

::: solution exr:wchf-kostant-source
1. $\nu = \lambda + \rho$ olmak üzere @eq:wchf-kostant gereğince, $w \neq 1$ için $w\nu - \nu + \gamma$ vektörünün $Q^+$'da olmadığını göstermeliyiz. $w\nu$ vektörü baskın değildir, çünkü her yörüngede yalnız bir baskın vektör vardır ve $\nu$'nün sabitleyeni $\{1\}$'dir. Demek ki $\langle w\nu, \alpha_i\rangle < 0$ olan bir $i$ vardır. $\beta = -w^{-1}\alpha_i$ koyun. O zaman $n = \langle\nu, \beta\rangle = -\langle w\nu, \alpha_i\rangle > 0$'dır ve $\nu$ baskın olduğundan $\beta$ bir pozitif köktür. $\beta$'nın eş kökü, basit eş köklerin, en az biri $0$'dan farklı olan $\geq 0$ tam sayı katsayılarıyla bir toplamıdır. Demek ki $n \geq \min_j \langle\nu, \alpha_j\rangle \geq k_i + 1$'dir. Şimdi
$$ \nu - w\nu = (\nu - s_iw\nu) + (s_iw\nu - w\nu) = (\nu - s_iw\nu) + n\alpha_i . $$
$\nu$ baskın olduğundan birinci parantez $Q^+$'dadır. Demek ki $\gamma - (\nu - w\nu)$'de $\alpha_i$'nin katsayısı en çok $k_i - n < 0$'dır. Geriye, $p(\gamma)$ terimiyle, yalnızca $w = 1$ kalır.
2. $A = a + 1$ ve $B = b + 1$ koyun. $\nu - w\nu$ vektörleri $w = 1, s_1, s_2$ için $0$, $A\alpha_1$ ve $B\alpha_2$'dir. Öteki üç $w$ için $(A + B)\alpha_1 + B\alpha_2$, $A\alpha_1 + (A + B)\alpha_2$ ve $(A + B)(\alpha_1 + \alpha_2)$'dir. $\mu$ baskın olduğundan
$$ a - 2k + l \geq 0, \qquad b - 2l + k \geq 0 . $$
Birincinin iki katı artı ikincisi $3k \leq 2a + b$ verir, dolayısıyla $k < A + B$'dir. Aynı biçimde $l < A + B$'dir. Demek ki son üç $w$, $0$ verir ve
$$ m_\lambda(\mu) = p(k\alpha_1 + l\alpha_2) - p((k - A)\alpha_1 + l\alpha_2) - p(k\alpha_1 + (l - B)\alpha_2) . $$
@eq:hwm-partition-a2 gereğince birinci terim $\min(k, l) + 1$'dir. $k \leq a$ ve $l \leq b$ ise öteki terimler $0$'dır. O zaman $\min(k, l) \leq a$ ve $\min(k, l) \leq b$'dir ve iddia geçerlidir. $k > a$ olsun. Birinci eşitsizlik $l \geq k + (k - a) > k$ verir. İkincisi $b \geq l + (l - k) > l$ verir. Demek ki üçüncü terim $0$'dır ve $m_\lambda(\mu) = (k + 1) - (k - A + 1) = A = a + 1$'dir. $a < k < l < b$ olduğundan bu, $\min(k, l, a, b) + 1$'dir. $l > b$ durumu, iki kökün yerleri değiştirildiğinde aynıdır.
3. $(2, 2)$, $(0, 3)$, $(3, 0)$, $(1, 1)$ ve $(0, 0)$ ağırlıkları için $(k, l) = (0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$ ve $(2, 2)$'dir. Demek ki katlılıklar, @ex:wchf-freudenthal-22 örneğindeki gibi, $1, 1, 1, 2, 3$'tür.
:::

::: solution exr:wchf-adjoint-zero
1. Killing formunun Casimir elemanı $\mathfrak{g} = L(\theta)$ üzerinde bir $s$ sayısı olarak etki eder. Oradaki izi, dual tabanlar için $\sum_i \operatorname{tr}(\operatorname{ad} x_i \operatorname{ad} y_i) = \sum_i \kappa(x_i, y_i) = \dim \mathfrak{g}$'dir, dolayısıyla $s = 1$'dir. $\mu = 0$ ile @eq:wchf-freudenthal içindeki çarpan $\lvert\theta + \rho\rvert^2 - \lvert\rho\rvert^2 = 1$'dir. Sıfırdan farklı ağırlıklar, katlılığı $1$ olan köklerdir. Bir $\alpha$ kökü için $k \geq 2$ olan $k\alpha$ vektörü bir kök değildir. Demek ki $m(0) = 2\sum_{\alpha \in \Phi^+} (\alpha, \alpha) = \sum_{\alpha \in \Phi} (\alpha, \alpha)$'dır. Burada $m(0) = \dim H$'dir.

   Öteki ispat için $u_1, \dots, u_\ell$, $E$'nin bir ortonormal tabanı olsun. @eq:rtsp-form-as-sum gereğince $1 = (u_j, u_j) = \sum_{\alpha \in \Phi} (\alpha, u_j)^2$'dir. $j$ üzerinden toplam $\ell = \sum_{\alpha \in \Phi} (\alpha, \alpha)$'dır.
2. Bir kısa kökün yörüngesi baskın bir vektör içerir ve bu bir kısa köktür. $\beta \neq \beta'$'nün iki baskın kısa kök olduğunu varsayalım. Baskın bir $\beta = \sum k_i\alpha_i$ kökü pozitiftir ve bütün $k_i$'ler pozitiftir. Çünkü $k_i = 0$ olsun. O zaman $(\beta, \alpha_i) = \sum_j k_j(\alpha_j, \alpha_i) \leq 0$'dır. Demek ki bu $0$'dır ve $\alpha_i$, $k_j > 0$ olan bütün $\alpha_j$'lere ortogonaldir. O zaman taban, indirgenemezliğe aykırı olarak, iki ortogonal parçaya ayrılır (@prop:rsys-irreducible-base). Demek ki, $\beta' \neq 0$ baskın olduğundan, $(\beta, \beta') = \sum k_i(\alpha_i, \beta') > 0$'dır. Uzunlukları aynı olan ve çarpımları pozitif olan iki farklı kök $\langle\beta, \beta'\rangle = 1$'i sağlar. Demek ki $\beta - \beta' = s_{\beta'}\beta$ bir köktür. Negatifse, pozitif olması için iki adın yerlerini değiştirin. O zaman $\beta'$ baskın olduğundan $(\beta', \beta - \beta') \geq 0$'dır. Ama $(\beta', \beta) - (\beta', \beta') = -\tfrac12(\beta', \beta') < 0$'dır; bu bir çelişkidir.
3. @eq:hwm-norm gereğince $L(\theta_s)$'nin her $\mu$ ağırlığı $(\mu, \mu) \leq (\theta_s, \theta_s)$'yi sağlar. Modülü, bir en yüksek ağırlık vektöründen basit köklerin $f_i$'leriyle elde ettiğimiz vektörler gerer (@lem:hwm-generators). Demek ki her ağırlığa $\theta_s$'den, ağırlıklar üzerinden, her seferinde tek bir basit kök çıkararak ulaşılır. Her adımın bir kısa kökten ya da $0$'dan bir kısa köke ya da $0$'a götürdüğünü gösteriyoruz.

   - $\nu$ bir kısa kök ve $\nu - \alpha_i$ bir ağırlık olsun. $\nu = \alpha_i$ ise sonuç $0$'dır. $\nu \neq \alpha_i$ olsun. $\lvert\nu - \alpha_i\rvert^2 \leq \lvert\nu\rvert^2$'den $2(\nu, \alpha_i) \geq (\alpha_i, \alpha_i)$, dolayısıyla $\langle\nu, \alpha_i\rangle \geq 1$ elde ederiz. $\nu$, $\alpha_i$'den uzun olmadığından ve onun bir katı olmadığından, Cauchy ve Schwarz eşitsizliği gereğince $\langle\nu, \alpha_i\rangle < 2$'dir. Demek ki $\nu - \alpha_i = s_i\nu$ bir kısa köktür.
   - $\nu = 0$ ve $-\alpha_i$ bir ağırlık olsun. O zaman $(\alpha_i, \alpha_i) \leq (\theta_s, \theta_s)$'dir, dolayısıyla $-\alpha_i$ bir kısa köktür.

   2\. maddeye göre bütün kısa kökler $\theta_s$'nin yörüngesindedir. Demek ki hepsi, katlılığı $1$ olan ağırlıklardır. Şimdi Freudenthal formülünde $\mu = 0$ alın. $k \geq 1$ ve $\alpha \in \Phi^+$ olan $k\alpha$ ağırlıkları, $k = 1$ ile, pozitif kısa köklerdir. Demek ki
$$ (\theta_s, \theta_s + 2\rho)\,m(0) = 2 \cdot \tfrac12N_s\,(\theta_s, \theta_s) . $$
$(\theta_s, \theta_s)$'ye bölün ve $2(\rho, \theta_s)/(\theta_s, \theta_s) = \langle\rho, \theta_s\rangle$'yi kullanın.
4. Boyut $N_s + m(0)$'dır.

   - $B_n$: kısa kökler $\pm\varepsilon_i$'lerdir, dolayısıyla $N_s = 2n$ ve $\theta_s = \varepsilon_1$'dir. Burada $\rho = (n - \tfrac12, \dots, \tfrac12)$'dir, dolayısıyla $\langle\rho, \varepsilon_1\rangle = 2n - 1$ ve $m(0) = 1$'dir. Boyut $2n + 1$'dir.
   - $n \geq 2$ olan $C_n$: kısa kökler $i < j$ olan $\pm\varepsilon_i \pm \varepsilon_j$'lerdir, dolayısıyla $N_s = 2n(n - 1)$ ve $\theta_s = \varepsilon_1 + \varepsilon_2$'dir. Burada $\rho = (n, n - 1, \dots, 1)$'dir, dolayısıyla $\langle\rho, \theta_s\rangle = 2n - 1$ ve $m(0) = n - 1$'dir. Boyut $(n - 1)(2n + 1)$'dir.
   - $F_4$: kısa kökler $\pm\varepsilon_i$ olan $8$ kök ve yarımlı $16$ köktür, dolayısıyla $N_s = 24$'tür. Baskın olanı $\varepsilon_1$'dir, çünkü $(\varepsilon_1, \rho)$, bir kısa kökün $\rho$ ile en büyük çarpımıdır. O zaman $\langle\rho, \varepsilon_1\rangle = 11$ ve $m(0) = 2$'dir. Boyut $26$'dır.
   - $G_2$: $N_s = 6$ ve $\theta_s = 2\alpha_1 + \alpha_2$'dir. $(\alpha_1, \alpha_1) = 2$ ile $(\rho, \theta_s) = 2 + 3 = 5$'tir, dolayısıyla $\langle\rho, \theta_s\rangle = 5$ ve $m(0) = 1$'dir. Boyut $7$'dir.
:::

::: solution exr:wchf-compute
1. `examples/A9/characters` içindeki `Freudenthal` ve `Dimension` fonksiyonları aşağıdaki tabloları verir. $(a, b)$'nin yörüngesinin, $a, b > 0$ ise $6$, bunlardan tam olarak biri $0$ ise $3$, $(0, 0)$ için $1$ elemanı vardır.

   | $L(2, 2)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- |
   | yörünge | $6$ | $3$ | $3$ | $6$ | $1$ |
   | katlılık | $1$ | $1$ | $1$ | $2$ | $3$ |

   Toplam $6 + 3 + 3 + 12 + 3 = 27$'dir.

   | $L(3, 3)$ | $(3, 3)$ | $(4, 1)$ | $(1, 4)$ | $(2, 2)$ | $(3, 0)$ | $(0, 3)$ | $(1, 1)$ | $(0, 0)$ |
   | --- | --- | --- | --- | --- | --- | --- | --- | --- |
   | yörünge | $6$ | $6$ | $6$ | $6$ | $3$ | $3$ | $6$ | $1$ |
   | katlılık | $1$ | $1$ | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

   Toplam $18 + 12 + 12 + 18 + 4 = 64$'tür.
2. $\dim L(\omega_8) = 248$ ve $\dim L(\omega_1) = 3875$'tir.
:::

::: solution exr:wchf-lean
```lean
import Mathlib

example :
    ((2 + 1) / 1 * ((2 + 1) / 1) * ((2 + 2 + 2) / 2) : ℚ) = 27 ∧
      ((3 + 1) / 1 * ((3 + 1) / 1) * ((3 + 3 + 2) / 2) : ℚ) = 64 := by
  constructor <;> norm_num
```

Çarpanlar $\alpha_1$, $\alpha_2$ ve $\alpha_1 + \alpha_2$ için $\langle\lambda + \rho, \alpha\rangle/\langle\rho, \alpha\rangle$'dır. `norm_num` taktiği iki rasyonel sayıyı da hesaplar.
:::

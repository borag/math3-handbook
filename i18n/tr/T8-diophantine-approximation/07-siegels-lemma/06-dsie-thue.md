---
title: Thue teoremi
source: content/T8-diophantine-approximation/07-siegels-lemma/06-dsie-thue.md
source_hash: "46af4c2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi dört adımı bir araya getiriyoruz.

::: theorem thm:dsie-thue (Thue) {lean="none: Mathlib has no approximation theorem for algebraic numbers beyond Liouville's"}
$\alpha$, derecesi $n \geq 3$ olan gerçek bir cebirsel sayı ve $\varepsilon > 0$ olsun. O zaman yalnızca sonlu sayıda $p/q$ kesri şu eşitsizliği sağlar:
$$ \left\lvert\alpha - \frac pq\right\rvert < \frac1{q^{\frac n2 + 1 + \varepsilon}} . $$ {#eq:dsie-thue}
:::

Bu teoreme **yaklaşım üzerine Thue teoremi** (Thue's theorem on approximation) denir. $n = 2$ için Liouville'in sınırı daha iyidir. Önce $P$'yi ve türevlerini $(\alpha, \alpha)$ yakınında sınırlıyoruz.

::: lemma lem:dsie-upper (Değer küçüktür) {lean="none: rests on the auxiliary polynomial of this chapter"}
$P$ ve $c$, @prop:dsie-thue-polynomial içindeki gibi olsun ve şunu koyalım:
$$ C = c\,(2 + \lvert\alpha\rvert)^{2n} . $$ {#eq:dsie-big-c}
$\lvert x - \alpha\rvert \leq 1$ koşulunu sağlayan gerçek $x, y$ için ve $0 \leq j \leq m$ için şu geçerlidir:
$$ \lvert\partial_{j0}P(x, y)\rvert \leq C^m\bigl(\lvert x - \alpha\rvert^{m-j} + \lvert y - \alpha\rvert\bigr) . $$ {#eq:dsie-upper}
:::

::: proof
$R(x) = P(x, \alpha) = \sum_lr_lx^l$ olsun; buna göre $\lvert r_l\rvert \leq c^m(1 + \lvert\alpha\rvert)$ olur. Ayrıca $B = 2 + \lvert\alpha\rvert$ olsun. @eq:dsie-split gereğince
$$ \partial_{j0}P(x, y) = \partial_{j0}R(x) - (y - \alpha)\,\partial_{j0}P_1(x) . $$
*Birinci parça.* $R$'nin $\alpha$ noktasındaki $i$ mertebeli Taylor katsayısı $\sum_l\binom lir_l\alpha^{l-i}$ sayısıdır ve $i < m$ için $0$'dır. Buna göre
$$ \partial_{j0}R(x) = \sum_{i \geq m}\binom ij(x - \alpha)^{i-j}\sum_{l \geq i}\binom lir_l\alpha^{l-i} . $$
$\lvert x - \alpha\rvert^{i-j} \leq \lvert x - \alpha\rvert^{m-j}$, $\binom ij \leq 2^i$ ve $\sum_i\binom li2^i\lvert\alpha\rvert^{l-i} = B^l$ bağıntılarını kullanın. $B \geq 2$ olduğundan $\lvert x - \alpha\rvert^{m-j}c^m(1 + \lvert\alpha\rvert)\sum_{l \leq k}B^l \leq \lvert x - \alpha\rvert^{m-j}c^mB^{k+2}$ sınırını elde ederiz.

*İkinci parça.* $\lvert x\rvert \leq 1 + \lvert\alpha\rvert$ olduğundan $\lvert\partial_{j0}P_1(x)\rvert \leq c^m\sum_{l \leq k}(1 + \lvert x\rvert)^l \leq c^mB^{k+1}$ olur.

Son olarak $k + 2 \leq nm + 1 \leq 2nm$ olduğundan her iki çarpan da en çok $c^mB^{2nm} = C^m$ olur.
:::

## Seçimlerin sırası

$\tau = \frac n2 + 1 + \varepsilon$ olsun. $\varepsilon \leq 1$ durumunu ele almak yeter, çünkü daha küçük bir $\varepsilon$, $p/q$ üzerinde daha zayıf bir koşul verir. Sayılar şu sırayla seçilir.

1. $\varepsilon$ verilmiştir. $\delta = \frac\varepsilon{2n}$ koyalım; buna göre $0 < \delta < 1$ olur.
2. $c = (8H)^{n/\delta}$ ve $C = c\,(2 + \lvert\alpha\rvert)^{2n}$ sabitleri $\alpha$'ya ve $\varepsilon$'a bağlıdır. Şu eşitliklerle verilen $Q_0$ ve $m_0$ sayıları da öyledir:
$$ \log Q_0 = \frac4\varepsilon\bigl(3(\tau - 1)\log c + \log(2C)\bigr), \qquad m_0 = \Bigl\lfloor\frac{2\tau}\varepsilon\Bigr\rfloor + 1 . $$ {#eq:dsie-q-zero}
3. $p_1/q_1$, $q_1 \geq Q_0$ olan bir çözümdür.
4. $p_2/q_2$, $q_2 \geq q_1^{m_0}$ olan bir çözümdür.
5. $m$, $q_1^m \leq q_2 < q_1^{m+1}$ koşulunu sağlayan tam sayıdır. Buna göre $m \geq m_0$ olur.
6. $P$, bu $m$ için Thue'nun polinomudur ve $j$, @lem:dsie-nonvanishing ile elde edilir.

Polinom en son gelir, çünkü $m$ her iki kesre de bağlıdır. Bu işe yarar, çünkü $c$, $m$'ye bağlı değildir. @fig:dsie-two-solutions, değeri aldığımız noktayı gösteriyor.

::: figure fig:dsie-two-solutions {fig=t8-dsie-two-solutions width=0.8}
$(p_1/q_1, p_2/q_2) = (\frac54, \frac{63}{50})$ noktası, $(\alpha, \alpha)$ yakınında, $\alpha = \sqrt[3]{2}$ için. Kutu, $\lvert x - \alpha\rvert \leq q_1^{-2.4}$, $\lvert y - \alpha\rvert \leq q_2^{-2.4}$ kümesidir. Düşey ölçek $100$ kat büyütülmüştür. $P = 0$ eğrisi, $P = 2x^3 + 2 - 3x^2y$ için, bu noktadan geçer.
:::

Sıradaki önerme, Thue teoreminin kesin bir biçimidir.

::: proposition prop:dsie-two-solutions (İki çözüm birbirini dışlar) {lean="none: rests on the auxiliary polynomial of this chapter"}
$\alpha$, derecesi $n \geq 3$ olan gerçek bir cebirsel sayı olsun; $0 < \varepsilon \leq 1$ ve $\tau = \frac n2 + 1 + \varepsilon$ olsun. $Q_0$ ve $m_0$, @eq:dsie-q-zero içindeki sayılar olsun. $p_1/q_1$, @eq:dsie-thue eşitsizliğinin $q_1 \geq Q_0$ olan bir çözümüyse, her $p_2/q_2$ çözümü için $q_2 < q_1^{m_0}$ olur.
:::

::: proof
$q_1 \geq Q_0$ ve $q_2 \geq q_1^{m_0}$ olan, her ikisi de en sade biçimde çözümler bulunduğunu varsayalım. $m$ ve $P$'yi listedeki gibi seçin. $\theta = \frac{3\log c}{\log q_1}$ ve $\gamma = \frac{\log(2C)}{\log q_1}$ olsun. @eq:dsie-q-zero gereğince
$$ (\tau - 1)\theta + \gamma \leq \frac\varepsilon4 . $$ {#eq:dsie-small-parameters}
@lem:dsie-nonvanishing, $j \leq 1 + \theta m$ olan ve $u = \partial_{j0}P(p_1/q_1, p_2/q_2) \neq 0$ koşulunu sağlayan bir $j$ tam sayısı verir. $\tau - 1 \geq \frac32$ olduğundan $\theta \leq \frac16$ olur. $m \geq m_0 \geq 2$ olduğundan $j \leq m$ sonucu çıkar.

*Alt sınır.* $\partial_{j0}P$ polinomunun katsayıları tam sayıdır, $x$'e göre derecesi en çok $k - j$ ve $y$'ye göre derecesi en çok $1$'dir. Buna göre $q_1^{k-j}q_2u$ bir tam sayıdır. Bu sayı sıfır değildir ve $\lvert u\rvert \geq q_1^{-(k-j)}q_2^{-1}$ olur.

*Üst sınır.* Birinci çözüm $\lvert p_1/q_1 - \alpha\rvert^{m-j} \leq q_1^{-\tau(m-j)}$ verir. İkincisi $\lvert p_2/q_2 - \alpha\rvert < q_2^{-\tau} \leq q_1^{-\tau m} \leq q_1^{-\tau(m-j)}$ verir. @lem:dsie-upper gereğince $\lvert u\rvert \leq 2C^mq_1^{-\tau(m-j)}$ elde ederiz.

*Birlikte.* $q_2 < q_1^{m+1}$ ve $2C^m \leq (2C)^m = q_1^{\gamma m}$ bağıntılarını kullanırız. İki sınır şunu verir:
$$ 1 \leq q_1^{k-j}\,q_2\,\lvert u\rvert < q_1^E, \qquad E = k - j + (m + 1) + \gamma m - \tau(m - j) . $$
Şimdi $k \leq \frac n2(1 + \delta)m$, $j \leq 1 + \theta m$ ve $\tau = \frac n2 + 1 + \varepsilon$ bağıntılarını yerine koyun:
$$ \begin{aligned} E &= k + m + 1 - \tau m + (\tau - 1)j + \gamma m \\ &\leq \Bigl(\frac n2(1 + \delta) + 1 - \tau + (\tau - 1)\theta + \gamma\Bigr)m + \tau \\ &= \Bigl(\frac{n\delta}2 - \varepsilon + (\tau - 1)\theta + \gamma\Bigr)m + \tau \\ &\leq \Bigl(\frac\varepsilon4 - \varepsilon + \frac\varepsilon4\Bigr)m + \tau = \tau - \frac\varepsilon2m < 0 , \end{aligned} $$ {#eq:dsie-chain}
çünkü $m \geq m_0 > 2\tau/\varepsilon$ olur. Buna göre $1 < q_1^E < 1$ olur, bu bir çelişkidir.
:::

::: proof (@thm:dsie-thue için ispat)
$\varepsilon \leq 1$ olsun. Her $q$ için @eq:dsie-thue eşitsizliğini sağlayan sonlu sayıda $p$ vardır. Bu yüzden paydaları sınırlamak yeter. Bütün çözümlerde $q < Q_0$ ise iş bitmiştir. Değilse $q_1 \geq Q_0$ olan bir $p_1/q_1$ çözümü alın. @prop:dsie-two-solutions gereğince diğerlerinin hepsinde $q < q_1^{m_0}$ olur.
:::

$E$'nin ana terimleri şunlardır: $x$'teki payda için $\frac n2m$, $q_2$ için $m$ ve büyüklük için $-\tau m$. $\frac n2 + 1$ buradan gelir. $\delta$, $\theta$ ve $\gamma$ parametreleri $\varepsilon$'dan küçük bir hata oluşturur.

::: example ex:dsie-constants (Sabitlerin büyüklüğü)
$\alpha = \sqrt[3]{2}$ ve $\varepsilon = \frac1{10}$ olsun; buna göre $\tau = 2.6$ olur. O zaman $\delta = \frac1{60}$ ve $c = 16^{180}$ olur. $\log c = 499.06\ldots$, $\log C = 506.15\ldots$ ve $m_0 = 53$ elde ederiz. $Q_0$ sayısı yaklaşık $10^{50419}$'dur. $q_1 = Q_0$ ve $m = 53$ için kesin $E$ üssü, izin verilen bütün $j$'ler için en çok $-1.968$'dir; yani zincirde çok az pay kalır.
:::

::: check chk:dsie-thue
1. $\delta$, $c$, $Q_0$, $m$ sayılarından hangileri $p_1/q_1$'e ya da $p_2/q_2$'ye bağlıdır?
2. @eq:dsie-chain içinde, $\tau = \frac n2 + 1$ için ne ters gider?
3. $n = 4$ ve $\varepsilon = \frac12$ için $m_0$'ı hesaplayın.
:::

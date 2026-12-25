---
title: "Bölüm grupları ve Herbrand fonksiyonu"
source: content/T5-local-fields/07-ramification-groups/05-lrmg-herbrand.md
source_hash: "07930227"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, $G$'nin sabit cismi $M$ olan bir normal alt grubu olsun. Demek ki $H = \operatorname{Gal}(L/M)$ ve $G/H = \operatorname{Gal}(M/K)$'dir. Alt grup için $H_i = H \cap G_i$'dir. Bölüm grubu için $(G/H)_i$'nin $G_i$'nin görüntüsü olduğu umulabilir. Bu yanlıştır.

::: example ex:lrmg-quotient-fails (Bölüm grubunun numarası farklıdır)
$L = \mathbb{Q}_2(\zeta_8)$ ve $\sqrt2 = \zeta + \zeta^{-1}$ ile $M = \mathbb{Q}_2(\sqrt2)$ olsun. O zaman $H = \{1, \sigma_7\}$'dir. @ex:lrmg-zeta-eight örneğindeki $G_3 = \{1, \sigma_5\}$ grubunun $\operatorname{Gal}(M/\mathbb{Q}_2)$'deki görüntüsü $G/H$'dir, çünkü $\sigma_5(\sqrt2) = -\sqrt2$'dir. Ama @ex:lrmg-quadratic-two gereğince $\mathbb{Q}_2(\sqrt2)$'nin sıçraması $2$'dir, dolayısıyla $(G/H)_3 = 1$'dir. $L$'nin $3$ sıçraması $M$'nin $2$ sıçraması olur.
:::

$3$'ü $2$ yapan kuralı arıyoruz. İlk adım, $M/K$'nin $i_{G/H}$ fonksiyonu için bir formüldür.

::: proposition prop:lrmg-quotient-function (Bölüm grubunun fonksiyonu) {lean="none: the proof needs one generator for the ring of integers, which this library has not stated yet"}
Her $s \in G/H$ için
$$ i_{G/H}(s) = \frac1{e(L/M)} \sum_{\sigma \mapsto s} i_G(\sigma) , $$ {#eq:lrmg-quotient-sum}
geçerlidir; burada $\sigma$, $G$'nin görüntüsü $s$ olan elemanlarını dolaşır.
:::

::: proof
$s = 1$ için iki taraf da $\infty$'dur. $s \neq 1$ olsun. $L/K$, $L/M$ ve $M/K$'nin kalan sınıfı cismi genişlemeleri ayrılabilirdir. @thm:lrmg-monogenic gereğince $\mathcal{O}_L = \mathcal{O}_K[x]$ ve $\mathcal{O}_M = \mathcal{O}_K[y]$ olan $x$ ve $y$ vardır. Görüntüsü $s$ olan bir $\sigma$'yı sabit tutun. Ötekiler, $\tau \in H$ olmak üzere $\sigma\tau$'lardır. $M$ üzerinde $v_L = e(L/M)v_M$'dir. Demek ki iddia, şu iki elemanın
$$ a = \sigma(y) - y , \qquad b = \prod_{\tau \in H} (\sigma\tau(x) - x) $$
değerlemelerinin aynı olduğudur. Her birinin ötekini $\mathcal{O}_L$'de böldüğünü gösteriyoruz. $g(X) = \prod_{\tau \in H}(X - \tau(x))$, $x$'in $M$ üzerindeki minimal polinomu olsun. Katsayıları $\mathcal{O}_M$'dedir. $\sigma$'nın katsayılara uygulandığı polinom için $\sigma g$ yazıyoruz. Demek ki $\sigma g(X) = \prod_\tau (X - \sigma\tau(x))$ ve $\sigma g(x) = \pm b$'dir.

*$a$, $b$'yi böler.* $g(X)$'in her $c$ katsayısı, katsayıları $\mathcal{O}_K$'de olan, $y$'ye göre bir polinomdur. Demek ki @lem:lrmg-one-element ispatındaki gibi $a$, $\sigma(c) - c$'yi böler. O hâlde $a$, $\sigma g(x) - g(x) = \pm b$'yi böler.

*$b$, $a$'yı böler.* $r \in \mathcal{O}_K[X]$ ile $y = r(x)$ yazın. $r(X) - y$ polinomunun katsayıları $\mathcal{O}_M$'dedir ve $x$ onun bir köküdür. Onu $g(X)$ monik polinomuna bölüyoruz ve $h \in \mathcal{O}_M[X]$ ile $r(X) - y = g(X)h(X)$ elde ediyoruz. Şimdi katsayılara $\sigma$'yı uygulayın. $r$'nin katsayıları değişmez, dolayısıyla $r(X) - \sigma(y) = \sigma g(X) \cdot \sigma h(X)$'tir. $X = x$ için bu, $y - \sigma(y) = \pm b \cdot \sigma h(x)$'tir.
:::

Örnekte $e(L/M) = 2$'dir ve görüntüsü $s \neq 1$ olan elemanlar $\sigma_3$ ve $\sigma_5$'tir. Demek ki $i_{G/H}(s) = \frac{2 + 4}2 = 3$'tür ve sıçrama, olması gerektiği gibi, $2$'dir.

## Fonksiyon

@eq:lrmg-quotient-sum içindeki toplam bir ortalamadır ve bir integral onu iyi betimler.

::: definition def:lrmg-herbrand (Herbrand fonksiyonu)
$L/K$'nin **Herbrand fonksiyonu** (Herbrand function) şudur:
$$ \varphi_{L/K}(u) = \int_0^u \frac{dt}{[G_0 : G_t]} \quad (u \geq 0) , \qquad \varphi_{L/K}(u) = u \quad (-1 \leq u \leq 0) . $$ {#eq:lrmg-herbrand}
:::

::: lean def:lrmg-herbrand
:::

$-1 < t \leq 0$ için $G_t = G_0$'dır, dolayısıyla iki parça da aynı integrandı kullanır. Fonksiyon sürekli ve kesin artandır ve eğimi yalnızca küçülür. $[-1, \infty)$'u $[-1, \infty)$ üzerine gönderir, çünkü eğim en az $\frac1{\lvert G_0 \rvert}$'dır. Bir $m \geq 0$ tam sayısı için şu geçerlidir:
$$ \varphi_{L/K}(m) = \frac1{\lvert G_0 \rvert} \bigl( \lvert G_1 \rvert + \lvert G_2 \rvert + \dots + \lvert G_m \rvert \bigr) . $$ {#eq:lrmg-herbrand-sum}
Ters fonksiyon için $\psi_{L/K}$ yazıyoruz. $\varphi_{L/K}$'yi Euler'in $\varphi(m)$ fonksiyonuyla ya da bir Frobenius otomorfizmasıyla karıştırmayın: bu fonksiyon her zaman bir genişlemenin adını taşır.

::: example ex:lrmg-herbrand-eight ($\mathbb{Q}_2(\zeta_8)$'in fonksiyonu)
$G_1, G_2, G_3, G_4$'ün mertebeleri $4, 2, 2, 1$'dir. Demek ki $\varphi_{L/K}(1) = 1$, $\varphi_{L/K}(2) = \frac32$, $\varphi_{L/K}(3) = 2$ ve $\varphi_{L/K}(4) = \frac94$'tür. Fonksiyonun eğimleri $1$, $\frac12$ ve $\frac14$'tür ve köşeleri, @fig:lrmg-herbrand içindeki gibi, $1$ ve $3$ sıçramalarındadır. $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cismi için $G_0, \dots, G_4$'ün mertebeleri $6, 3, 3, 3, 1$'dir. Demek ki $\varphi(3) = \frac96 = \frac32$'dir.
:::

::: figure fig:lrmg-herbrand {fig=t5-lrmg-herbrand width=0.95}
$\mathbb{Q}_2(\zeta_8)/\mathbb{Q}_2$'nin Herbrand fonksiyonu. Eğim $\frac1{[G_0 : G_u]}$'dur. $u = 1$ ve $u = 3$ sıçramalarında değişir. Oradaki değerler $1$ ve $2$'dir.
:::

::: lemma lem:lrmg-herbrand-sum (Bir toplam olarak fonksiyon) {lean="none: the proof is long and is left to a later pass"}
Bütün $u \geq -1$'ler için
$$ \varphi_{L/K}(u) + 1 = \frac1{\lvert G_0 \rvert} \sum_{\sigma \in G} \min\bigl( i_G(\sigma), u + 1 \bigr) . $$ {#eq:lrmg-min-sum}
:::

::: proof
İki taraf da $u$'nun sürekli fonksiyonlarıdır. $u = 0$'da toplam, $i_G(\sigma) \geq 1$ olan $\sigma$'ları sayar. Bunlar $G_0$'ın elemanlarıdır, dolayısıyla iki taraf da $1$'dir. $u > -1$ bir tam sayı değilse iki tarafın da orada bir türevi vardır. Sağda, $i_G(\sigma) > u + 1$ olan her $\sigma$, $\frac1{\lvert G_0 \rvert}$ verir, ötekiler $0$ verir. Demek ki türev $\frac{\lvert G_u \rvert}{\lvert G_0 \rvert}$'dır. Bu, sol tarafın türevidir.
:::

## Herbrand teoremi

::: theorem thm:lrmg-herbrand (Herbrand teoremi) {lean="none: the proof needs the function of the quotient, which this library has not stated yet"}
$H$, $G$'nin sabit cismi $M$ olan bir normal alt grubu olsun. Bütün $u \geq -1$'ler için $G_u$'nun $G/H$'deki görüntüsü şudur:
$$ G_uH/H = (G/H)_{\varphi_{L/M}(u)} . $$ {#eq:lrmg-herbrand-theorem}
:::

::: proof
$s = 1$ elemanı iki tarafta da vardır. $s \neq 1$ olan $s \in G/H$ için $m(s)$, görüntüsü $s$ olan $\sigma$'lar için $i_G(\sigma)$'nın en büyük değeri olsun. Önce şunu gösteriyoruz:
$$ i_{G/H}(s) - 1 = \varphi_{L/M}(m(s) - 1) . $$ {#eq:lrmg-largest}
$\sigma$'nın görüntüsü $s$ ve $i_G(\sigma) = m = m(s)$ olsun. $\tau \in H$ için $i_G(\sigma\tau) = \min(i_G(\tau), m)$ olduğunu öne sürüyoruz. $i_G(\tau) \geq m$ ise @prop:lrmg-lower önermesinin 2. maddesi gereğince $i_G(\sigma\tau) \geq m$'dir ve $m$'nin seçimi gereğince en çok $m$'dir. $i_G(\tau) < m$ ise $i_G(\sigma\tau) \geq i_G(\tau)$'dur. Daha büyük bir değer olamaz, çünkü o zaman $\tau = \sigma^{-1} \cdot \sigma\tau$'nun da değeri daha büyük olurdu. Bu, iddiayı ispatlar. Şimdi $i_G(\tau) = i_H(\tau)$ ve $e(L/M) = \lvert H_0 \rvert$'dır. Demek ki @prop:lrmg-quotient-function ve $L/M$ genişlemesi için @lem:lrmg-herbrand-sum şunu verir:
$$ i_{G/H}(s) = \frac1{\lvert H_0 \rvert} \sum_{\tau \in H} \min(i_H(\tau), m) = \varphi_{L/M}(m - 1) + 1 . $$

Gerisi denk ifadelerin bir zinciridir. $s$ elemanı ancak ve ancak $m(s) \geq u + 1$ ise $G_u$'nun görüntüsündedir. $\varphi_{L/M}$ kesin artan olduğundan bu, $\varphi_{L/M}(m(s) - 1) \geq \varphi_{L/M}(u)$ demektir. @eq:lrmg-largest gereğince bu, $i_{G/H}(s) \geq \varphi_{L/M}(u) + 1$'dir. Bu da $s \in (G/H)_{\varphi_{L/M}(u)}$'nun tanımıdır.
:::

Örnekte $\varphi_{L/M}$, sıçraması $1$ olan $H = \{1, \sigma_7\}$ grubunun fonksiyonudur. Demek ki $\varphi_{L/M}(3) = 1 + \frac12(3 - 1) = 2$'dir. Bu, $3$'ten $2$'ye değişimdir.

::: proposition prop:lrmg-tower (Kuleler) {lean="none: the proof needs Herbrand's theorem, which this library has not stated yet"}
$H$, $G$'nin sabit cismi $M$ olan bir normal alt grubu olsun. O zaman
$$ \varphi_{L/K} = \varphi_{M/K} \circ \varphi_{L/M} , \qquad \psi_{L/K} = \psi_{L/M} \circ \psi_{M/K} . $$ {#eq:lrmg-tower}
:::

::: proof
Birinci formülün iki tarafı da süreklidir ve $0$'daki değerleri $0$'dır. Demek ki, limit noktası olmayan bir kümenin dışındaki bütün $u > -1$'ler için, eğimleri karşılaştırıyoruz. $w = \varphi_{L/M}(u)$ olsun. Sağ tarafın eğimi şudur:
$$ \frac{\lvert (G/H)_w \rvert}{e(M/K)} \cdot \frac{\lvert H_u \rvert}{e(L/M)} . $$
Herbrand teoremi gereğince $(G/H)_w \cong G_u/(G_u \cap H) = G_u/H_u$'dur. Demek ki çarpım $\frac{\lvert G_u \rvert}{e(L/K)}$, yani sol tarafın eğimidir. İkinci formül bundan çıkar, çünkü $\psi$ ters fonksiyondur.
:::

::: check chk:lrmg-herbrand
1. $L = \mathbb{Q}_2(\zeta_8)$ ve $M = \mathbb{Q}_2(i)$ için $\varphi_{L/M}$'yi hesaplayın. $G_1$'in $\operatorname{Gal}(M/\mathbb{Q}_2)$'deki görüntüsünün numarası nedir?
2. $L/M$ uysal ve $e(L/M) = e'$ olsun. $u \geq 0$ için $\varphi_{L/M}(u)$ nedir?
3. $L = \mathbb{Q}_3(\zeta_9)$, $M = \mathbb{Q}_3(\zeta_3)$ ve aşikâr olmayan $s$ için @eq:lrmg-quotient-sum eşitliğini kontrol edin.
:::

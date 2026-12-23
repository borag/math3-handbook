---
title: Zayıf karıştırıcı genişlemeler
source: content/N16-ergodic-theory/11-multiple-recurrence/06-fmr-weak-mixing-extensions.md
source_hash: "22e9fd21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sistem ancak ve ancak $T \times T$, $\mu \times \mu$ için ergodikse zayıf karıştırıcıdır (@thm:wmx-forms). Bir çarpana göre, iki noktayı aynı lif üzerinde seçeriz. $\mathcal{Y}$ değişmez bir σ-cebir olsun. Bir çarpana aittir (@thm:edc-factors), dolayısıyla @def:edc-relative içindeki $\lambda = \mu \times_{\mathcal{Y}} \mu$ ölçüsü tanımlıdır. @eq:edc-relative-integral gereğince bu ölçü yalnızca $\mathcal{Y}$'ye bağlıdır ve $T \times T$ onu korur.

::: definition def:fmr-weakly-mixing-extension (Zayıf karıştırıcı genişleme)
$T \times T$, $\mu \times_{\mathcal{Y}} \mu$ için ergodikse $(X, \mathcal{B}, \mu, T)$ sistemine $\mathcal{Y}$'nin, ya da $\mathcal{Y}$'ye ait çarpanın, bir **zayıf karıştırıcı genişleme**si (weakly mixing extension) denir.
:::

Burada $T$ ergodik olduğundan ikinci bir biçim vardır: *$X \times X$ üzerinde, $\lambda$ için hemen her yerde $T \times T$ altında değişmez olan her sınırlı $H$, çarpanın bir fonksiyonudur*. Bu, $\mathcal{Y}$-ölçülebilir bir $h$ ile hemen her yerde $H(x, x') = h(x)$ olması demektir. $T \times T$ ergodikse $H$ sabittir. Tersine, $H(x, x') = h(x)$ değişmez olsun. $\lambda$'nın birinci izdüşümü $\mu$'dür, dolayısıyla $\mu$ için hemen her yerde $h \circ T = h$'dir ve $h$ sabittir. Ergodik olmayan bir $T$ dönüşümü için doğru olan biçim ikincisidir.

İki uç durum: aşikâr σ-cebir üzerinde bu, zayıf karıştırmadır. $\mathcal{Y} = \mathcal{B}$ için $\lambda$ ölçüsü köşegen üzerinde yaşar, dolayısıyla $\mathcal{B}$ kendisinin zayıf karıştırıcı bir genişlemesidir.

::: example ex:fmr-product (Bir dönme ile bir yazı tura kaydırmasının çarpımı)
$R$, çemberin irrasyonel bir $\alpha$ kadar dönmesi, $\sigma$ da hilesiz para ölçüsüyle $\{0, 1\}^{\mathbb{Z}}$ üzerindeki kaydırma olsun. $T = R \times \sigma$ olsun ve $\mathcal{Y}$, birinci koordinatın σ-cebiri olsun. @exr:fmr-product gereğince $T$, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesidir. $A$, $x \in [0, 0.1)$ ve $y_0 = 1$ olan $(x, y)$'lerin kümesi olsun. $n \ge 1$ için $y_0, y_n, y_{2n}$ sembolleri bağımsızdır. Demek ki @eq:fmr-rotation içindeki $c$ ile
$$ \mu(A \cap T^{-n}A \cap T^{-2n}A) = \tfrac18 \, c(n\alpha) , \qquad \text{ve ortalamalar şuna yakınsar: } \tfrac18 \cdot 0.005 = 0.000625 . $$
$\mathbb{E}[1_A \mid \mathcal{Y}] = \frac12 1_{[0, 0.1)}(x)$'tir. $1_A$ yerine bu fonksiyonu koyarsak aynı $\frac18 c(n\alpha)$ sayılarını elde ederiz. $\mu(A) = 0.05$'in küpü ise yalnızca $0.000125$'tir.
:::

Örnek, genel olarak doğru olan şeyi gösterir: ortalamalarda her fonksiyonun yerine koşullu beklenen değerini koyabiliriz. Önce, lifler üzerinde iki fonksiyon durumuna ihtiyacımız var.

::: lemma lem:fmr-fiber-correlations (Lifler üzerinde korelasyonlar)
$(X, \mathcal{B}, \mu, T)$, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesi olsun, $f$ ve $g$ sınırlı olsun ve $\mathbb{E}[f \mid \mathcal{Y}] = 0$ olsun. O zaman
$$ \frac1N \sum_{n=0}^{N-1} \int \big\lvert \mathbb{E}[g \cdot U^n f \mid \mathcal{Y}] \big\rvert^2 \, d\mu \to 0 . $$ {#eq:fmr-fiber-correlations}
:::

::: proof
$F(x, x') = f(x) \overline{f(x')}$ ve $G(x, x') = g(x) \overline{g(x')}$ olsun. @eq:edc-correlation gereğince integral $\int G \cdot F \circ (T \times T)^n \, d\lambda$'dır. $T \times T$, $\lambda$ için ergodik olduğundan ortalama ergodik teorem, ortalamaların $\int G \, d\lambda \int F \, d\lambda$'ya yakınsadığını söyler. @eq:edc-relative-integral gereğince $\int F \, d\lambda = \int \lvert \mathbb{E}[f \mid \mathcal{Y}] \rvert^2 \, d\mu = 0$'dır.
:::

::: theorem thm:fmr-weak-mixing-extension (Zayıf karıştırıcı genişlemeler)
$(X, \mathcal{B}, \mu, T)$ standart, tersinir ve ergodik olsun ve değişmez $\mathcal{Y}$ σ-cebirinin zayıf karıştırıcı bir genişlemesi olsun.

1. $m \ge 1$ ve sınırlı $f_1, \dots, f_m$ için
$$ \frac1N \sum_{n=0}^{N-1} \Big( \prod_{j=1}^{m} U^{jn} f_j - \prod_{j=1}^{m} U^{jn} \mathbb{E}[f_j \mid \mathcal{Y}] \Big) \to 0 \quad \text{şurada: } L^2(\mu) . $$ {#eq:fmr-replace}
2. $\mathcal{Y}$ SZ ise $\mathcal{B}$ SZ'dir.
:::

::: proof
*Madde 1, lifler üzerinde ortalaması olmayan bir fonksiyon.* $m \ge 1$ için şu iddiayı ele alıyoruz: bir $i \le m$ için $\mathbb{E}[f_i \mid \mathcal{Y}] = 0$ ise $u_n = \prod_{j \le m} U^{jn} f_j$'nin ortalamaları $L^2(\mu)$'de $0$'a yakınsar. $m$ için iddia, $m$ için madde 1'i gerektirir. Çünkü @eq:fmr-replace içindeki fark, @lem:fmr-telescope ispatındaki gibi, aynı biçimde $m$ çarpımın toplamıdır. Bunların her birinin bir $U^{jn}(f_j - \mathbb{E}[f_j \mid \mathcal{Y}])$ çarpanı vardır. İddiayı $m$ üzerinden tümevarımla ispatlıyoruz. Bütün $j$'ler için $\lvert f_j \rvert \le 1$ olduğunu varsayabiliriz.

*Tek çarpan.* $m = 1$ için $\int f_1 \, d\mu = \int \mathbb{E}[f_1 \mid \mathcal{Y}] \, d\mu = 0$'dır. $T$ ergodik olduğundan, ortalama ergodik teorem gereğince $U^n f_1$'in ortalamaları $0$'a yakınsar.

*Farklar.* $m \ge 2$ olsun ve iddianın $m - 1$ çarpan için doğru olduğunu varsayalım. $h \ge 0$ ve $F_j = U^{jh} f_j \cdot \overline{f_j}$ olsun. O zaman $u_{n+h} \overline{u_n} = \prod_j U^{jn} F_j$'dir. $T^n$ dönüşümü integrali korur, dolayısıyla
$$ \langle u_{n+h}, u_n \rangle = \int F_1 \cdot \prod_{j=2}^{m} U^{(j-1)n} F_j \, d\mu . $$ {#eq:fmr-extension-differences}
Çarpımın, $n, 2n, \dots, (m-1)n$ zamanlarında $m - 1$ çarpanı vardır. $m - 1$ için madde 1 gereğince $F_2, \dots, F_m$ yerine $F'_j = \mathbb{E}[F_j \mid \mathcal{Y}]$ koyabiliriz: bu, $n$ üzerinden ortalamaları yalnızca $0$'a yakınsayan bir dizi kadar değiştirir. Yeni çarpım $\mathcal{Y}$-ölçülebilirdir, dolayısıyla bundan sonra $F_1$ yerine de $F'_1 = \mathbb{E}[F_1 \mid \mathcal{Y}]$ koyabiliriz ve integral değişmez. Bütün bu fonksiyonlar mutlak değerce en çok $1$'dir. Demek ki yeni integral, her $n$ için, mutlak değerce en çok $\int \lvert F'_i \rvert \, d\mu \le \lVert F'_i \rVert$'dir. Böylece @lem:wmx-van-der-corput içindeki $\gamma_h$ sayısı şunu sağlar:
$$ \gamma_h \le b_{ih}^{1/2} \qquad \text{burada} \qquad b_l = \int \big\lvert \mathbb{E}[\overline{f_i} \cdot U^l f_i \mid \mathcal{Y}] \big\rvert^2 \, d\mu . $$ {#eq:fmr-gamma}

*Farklar üzerinden ortalamalar.* @lem:fmr-fiber-correlations gereğince $b_l$'nin ortalamaları $0$'a yakınsar. $b_l$ sayıları negatif değildir. Cauchy-Schwarz eşitsizliğiyle
$$ \frac1H \sum_{h=0}^{H-1} b_{ih}^{1/2} \le \Big( \frac1H \sum_{h=0}^{H-1} b_{ih} \Big)^{1/2} \le \Big( i \cdot \frac{1}{iH} \sum_{l=0}^{iH-1} b_l \Big)^{1/2} \to 0 \qquad (H \to \infty) . $$
Demek ki @lem:wmx-van-der-corput iddiayı $m$ için verir.

*Madde 2.* $\mu(A) > 0$ ve $f = \mathbb{E}[1_A \mid \mathcal{Y}]$ olsun. O zaman $0 \le f \le 1$ ve $\int f \, d\mu = \mu(A) > 0$'dır. $k = 1$ için ispatlanacak bir şey yoktur. $k \ge 2$ için madde 1'i $m = k - 1$ ve bütün $j$'ler için $f_j = 1_A$ ile alalım ve $1_A$ ile iç çarpımı alalım. Şu iki ifadenin ortalamalarının farkı $0$'a yakınsar:
$$ \mu\big( A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A \big) \qquad \text{ve} \qquad \int 1_A \cdot U^n f \cdots U^{(k-1)n} f \, d\mu $$
$U^n f \cdots U^{(k-1)n} f$ çarpımı $\mathcal{Y}$-ölçülebilirdir, dolayısıyla son integral $\int f \cdot U^n f \cdots U^{(k-1)n} f \, d\mu$'dür. @eq:fmr-sz-functions gereğince ortalamalarının alt limiti pozitiftir.
:::

Aşikâr $\mathcal{Y}$ için madde 1, @thm:wmx-multiple teoremidir.

::: check chk:fmr-weak-mixing-extensions
1. $F(x, y) = (x + \alpha, y + x)$ çarpık çarpımı, birinci koordinatının zayıf karıştırıcı bir genişlemesi midir?
2. $m = 2$ için madde 1 neden @lem:fmr-fiber-correlations sonucundan hemen çıkmaz?
3. İspat, $\gamma_h$'ye $i$'nin katları boyunca ihtiyaç duyar. $i$ sayısı nereden gelir?
:::

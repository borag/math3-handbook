---
title: Kronecker teoremi
source: content/T8-diophantine-approximation/01-dirichlet/07-dgeo-kronecker.md
source_hash: "35ffcbed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\beta \in \mathbb{R}^n$ bir hedef olsun. Her $q\alpha_i$, modulo $1$, $\beta_i$'ye yakın olacak şekilde bir $q$ tam sayısı bulabilir miyiz? Bir bağıntı bunu engelleyebilir: $\alpha_2 = 2\alpha_1$ ise, modulo $1$ $\beta_2 \neq 2\beta_1$ olan bir noktaya ulaşılamaz. Kronecker teoremi, tek engelin bağıntılar olduğunu söyler.

::: theorem thm:dgeo-kronecker (Kronecker yaklaşım teoremi) {lean="none: Mathlib has the theorem only for one number"}
$\alpha \in \mathbb{R}^n$ olsun ve $1, \alpha_1, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. Her $\beta \in \mathbb{R}^n$, her $\varepsilon > 0$ ve her $Q_0$ için öyle bir $q > Q_0$ tam sayısı vardır ki $\lVert q\alpha_i - \beta_i \rVert < \varepsilon$ eşitsizliği $i = 1, \dots, n$ için sağlanır.
:::

Bu teorem **Kronecker yaklaşım teoremi** (Kronecker's approximation theorem) adını taşır [@kronecker1884]. İspat için bir lemma gerekir: $n$ tane bağımsız kısa kafes vektörü varsa, uzayın her noktası bir kafes noktasına yakındır.

::: lemma lem:dgeo-round (Bir kafes noktasına yuvarlama) {lean="none: Mathlib has no successive minima of a lattice"}
$K$ bir dışbükey cisim ve $\Lambda$, $\mathbb{R}^n$ içinde bir kafes olsun. Her $z \in \mathbb{R}^n$ için öyle bir $v \in \Lambda$ vardır ki $|z - v|_K \leq \frac12(\lambda_1 + \dots + \lambda_n) \leq \frac n2\lambda_n$ olur.
:::

::: proof
$v_1, \dots, v_n$ vektörleri minimumlara ulaşsın ve gerçek $t_i$ sayılarıyla $z = \sum t_iv_i$ yazalım. $k_i$, $t_i$'ye en yakın bir tam sayı olsun ve $v = \sum k_iv_i$ olsun. Üçgen eşitsizliği gereğince $|z - v|_K \leq \sum|t_i - k_i|\lambda_i \leq \frac12\sum\lambda_i$ olur.
:::

Asıl ispatın planı şudur: bağımsızlık gereğince dual kafesin uzun bir kutuda kısa vektörü yoktur. Bu yüzden kafesin kendisinin son minimumu küçüktür. Ardından lemma, $\mathbb{R}^{n+1}$ uzayının seçilen bir noktasının yakınına bir kafes noktası koyar.

::: proof (of @thm:dgeo-kronecker)
$N = n + 1$ olsun ve $\Lambda$ ile $\Lambda^*$, @eq:dgeo-two-lattices ile verilen kafesler olsun. $\eta = \frac\varepsilon2$ olsun. $T \geq 1$ için $K_T$, $|x_0| \leq T$ ve $i = 1, \dots, n$ için $|x_i| \leq \eta$ ile verilen kutu olsun.

*Adım 1: $T \to \infty$ iken $\lambda_1(K_T^*, \Lambda^*) \to \infty$ olur.* $R > 0$ olsun. $RK_T^*$ cismi $|y_0| \leq \frac RT$, $|y_i| \leq \frac R\eta$ kutusunun içindedir. $(r - a \cdot \alpha, a) \neq 0$, $\Lambda^*$ kafesinin bu kutudaki bir noktası olsun. $a = 0$ ise $1 \leq |r| \leq \frac RT$ olur ve bu, $T > R$ için yanlıştır. $a \neq 0$ ise $a$, sonlu sayıda vektörden biridir. Bunların her biri için bağımsızlık gereğince $\lVert a \cdot \alpha \rVert > 0$ olur. $\mu > 0$ bu sayıların en küçüğü olsun. O zaman $\mu \leq \frac RT$ olur ve bu, $T > \frac R\mu$ için yanlıştır. Demek ki bütün büyük $T$ değerleri için böyle bir nokta yoktur.

*Adım 2.* @thm:dgeo-dual-minima gereğince $\lambda_N(K_T, \Lambda) \leq c(N)/\lambda_1(K_T^*, \Lambda^*)$ olur. Adım 1 gereğince bu $0$'a yakınsar. $\frac N2\lambda_N(K_T, \Lambda) \leq 1$ olacak şekilde bir $T > Q_0$ seçelim.

*Adım 3.* @lem:dgeo-round lemmasını $z = (2T, \beta)$ noktasına uygulayalım. Öyle $q \in \mathbb{Z}$ ve $p \in \mathbb{Z}^n$ vardır ki $(2T, \beta) - (q, q\alpha - p) \in K_T$ olur. Buna göre $|2T - q| \leq T$ olur ve bu $q \geq T > Q_0$ verir. Ayrıca $|\beta - q\alpha + p|_\infty \leq \eta < \varepsilon$ olur.
:::

$\lVert a \cdot \alpha \rVert$ için bir alt sınır biliyorsak ispat $q$ için bir sınır verir. Kötü yaklaşılabilir bir $\alpha$ için bu sınır $q \leq C\varepsilon^{-n}$ olur (@exr:dgeo-quantitative). Böyle bir alt sınır olmadan ispat $q$ için sınır vermez. İyi bilinen iki ispat daha vardır. Biri, katların simit üzerindeki kapanışının bir alt grup olduğunu gösterir. Öbürü $e^{2\pi i q(a \cdot \alpha)}$ sayılarının toplamlarını kullanır ve katların düzgün biçimde yayıldığını gösterir.

::: example ex:dgeo-half (Ortada bir hedef)
$\alpha = (\sqrt2, \sqrt3)$ ve $\beta = (\frac12, \frac12)$ olsun. $1, \sqrt2, \sqrt3$ sayıları bağımsızdır (@exr:dgeo-independent). $q = 88$ katında iki hatadan büyük olanı $0.0795\ldots$, $q = 752$ katında ise $0.0114\ldots$ olur. $q = 8970$ için bu hata $0.00434\ldots$ olur, çünkü $8970\sqrt2 = 12685.4956\ldots$ ve $8970\sqrt3 = 15536.4957\ldots$ olur.
:::

## Bağıntılar varsa

::: corollary cor:dgeo-kronecker-relations (Yaklaşılan noktalar) {lean="none: Mathlib has no Kronecker theorem for several numbers"}
$\alpha, \beta \in \mathbb{R}^n$ olsun. Aşağıdakiler denktir.

1. Her $\varepsilon > 0$ için öyle bir $q \geq 1$ tam sayısı vardır ki bütün $i$ için $\lVert q\alpha_i - \beta_i \rVert < \varepsilon$ olur.
2. $a \cdot \alpha \in \mathbb{Z}$ olan her $a \in \mathbb{Z}^n$ için $a \cdot \beta \in \mathbb{Z}$ olur.
:::

::: proof
*1'den 2'ye.* $a \cdot \alpha \in \mathbb{Z}$ ise ve $q\alpha - p$, $\beta$'ya yakınsa, $a \cdot (q\alpha - p)$ tam sayısı $a \cdot \beta$'ya yakındır. Buna göre $a \cdot \beta$ tam sayıların bir limitidir ve bir tam sayıdır.

*2'den 1'e.* $A_0 = \{ a \in \mathbb{Z}^n : a \cdot \alpha \in \mathbb{Z} \}$ olsun. A4, @prop:snf-stacked gereğince $\mathbb{Z}^n$'nin öyle bir $b_1, \dots, b_n$ tabanı ve öyle $d_1, \dots, d_s \geq 1$ tam sayıları vardır ki $d_1b_1, \dots, d_sb_s$, $A_0$'ın bir tabanıdır. Satırları $b_1, \dots, b_n$ olan $U$ matrisinin determinantı $\pm1$'dir, bu yüzden $U$, $\mathbb{Z}^n$'yi kendi üzerine örten biçimde götürür. $\alpha$ ve $\beta$ yerine $U\alpha$ ve $U\beta$ alabiliriz. Bu yüzden $b_i$'nin $i$'inci birim vektör olduğunu varsayabiliriz. Şimdi $i \leq s$ için $d_i\alpha_i \in \mathbb{Z}$ ve $d_i\beta_i \in \mathbb{Z}$ olur. $1, \alpha_{s+1}, \dots, \alpha_n$ sayıları $\mathbb{Q}$ üzerinde bağımsızdır, çünkü bir bağıntı, $A_0$'ın ilk $s$ birim vektörün germesi dışında kalan bir elemanını verirdi.

*İlk $s$ koordinat.* $\alpha' = (\alpha_1, \dots, \alpha_s)$ ve $\Gamma = \mathbb{Z}^s + \mathbb{Z}\alpha'$ olsun. Bu kafes, bütün $i$ için $d_ix_i \in \mathbb{Z}$ olan bütün $x \in \mathbb{R}^s$ noktalarının $M$ kafesinin içindedir. Bir $a \in \mathbb{Z}^s$ için, ancak ve ancak bütün $i$ için $d_i$, $a_i$'yi bölüyorsa $a \cdot \alpha' \in \mathbb{Z}$ olur. Buna göre $\Gamma^* = M^*$ olur. @eq:dgeo-dual-lattice gereğince $\Gamma$ ile $M$'nin eş hacimleri aynıdır, dolayısıyla $\Gamma = M$ olur. Bu nedenle $(\beta_1, \dots, \beta_s) \in \Gamma$ olur ve öyle bir $q_0$ tam sayısı vardır ki bütün $i \leq s$ için $q_0\alpha_i - \beta_i \in \mathbb{Z}$ olur.

*Öbür koordinatlar.* $D = d_1 \cdots d_s$ olsun. $1, D\alpha_{s+1}, \dots, D\alpha_n$ sayıları bağımsızdır. @thm:dgeo-kronecker gereğince, istediğimiz kadar büyük öyle bir $k$ tam sayısı vardır ki $\lVert kD\alpha_i - (\beta_i - q_0\alpha_i) \rVert < \varepsilon$ eşitsizliği bütün $i > s$ için sağlanır. $q = q_0 + kD \geq 1$ olsun. $i \leq s$ için yine $q\alpha_i - \beta_i \in \mathbb{Z}$ olur, çünkü $D\alpha_i \in \mathbb{Z}$ olur.
:::

$(\sqrt2, 1 - \sqrt2)$ noktasının @fig:dgeo-kronecker içindeki katları bir doğru üzerinde kalır.

::: figure fig:dgeo-kronecker {fig=t8-dgeo-kronecker width=0.98}
Bir noktanın modulo $1$ ilk $100$ katı (büyük noktalar) ve ilk $700$ katı (küçük noktalar). Solda: $(\sqrt2, \sqrt3)$, bağıntı yok. Sağda: $(\sqrt2, 1 - \sqrt2)$. Orada koordinatların toplamı bir tam sayıdır.
:::

## Kuvvetlerin ilk basamakları

$2^k$ sayısı, ancak ve ancak $k\log_{10}2$ sayısının ondalık noktadan sonraki $x$ kısmı için $\log_{10}2.026 \leq x < \log_{10}2.027$ ise $2026$ basamaklarıyla başlar. $\log_{10}2$ sayısı irrasyoneldir. Bu yüzden $n = 1$ için teorem gereğince böyle sonsuz çoklukta $k$ vardır. İlki $2^{589} = 20261306\ldots$ sayısını verir. $2027$ basamakları için ilki $2^{6997} = 20271209\ldots$ sayısını verir.

::: pitfall pit:dgeo-digits (Bağımsız olmayan iki kuvvet)
$\log_{10}2$ ve $\log_{10}5$ sayılarının her ikisi de irrasyoneldir ama toplamları $1$'dir. $2^k$ sayısı $2026$ ile başlıyorsa $5^k$ sayısı $493$ ile başlar, çünkü $\frac{10}{2.027} = 4.933\ldots$ ve $\frac{10}{2.026} = 4.935\ldots$ olur. $2^k$ ve $3^k$ için bağıntı yoktur (@exr:dgeo-digits).
:::

::: check chk:dgeo-kronecker
1. Hangi $\beta \in \mathbb{R}$ sayıları için $\alpha = \frac34$ sayısının katları modulo $1$ $\beta$'nın yakınına gelir?
2. $\alpha = (\sqrt2, 2\sqrt2)$ olsun. Hangi $\beta$ noktalarına yaklaşılır?
3. Teoremin ispatı, yalnızca $\alpha_1, \dots, \alpha_n$ sayılarının değil, $1, \alpha_1, \dots, \alpha_n$ sayılarının bağımsız olduğunu nerede kullanır?
:::

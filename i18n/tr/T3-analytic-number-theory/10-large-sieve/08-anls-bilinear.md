---
title: "Maksimumlu bir çift doğrusal form"
source: content/T3-analytic-number-theory/10-large-sieve/08-anls-bilinear.md
source_hash: "0c617d3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 11, bir $mn \le u$ koşuluyla ve her karakter için en kötü $u$ ile, $mn$ çarpımları üzerinden toplamlara gerek duyar. Koşulun bedelinin yalnızca bir logaritma olduğunu gösteririz.

## Koşulsuz

$a_1, \dots, a_M$ ve $b_1, \dots, b_N$ karmaşık sayılar olsun; $A, B \ge 0$ olmak üzere $A^2 = \sum_m |a_m|^2$ ve $B^2 = \sum_n |b_n|^2$ koyun. $\chi(mn) = \chi(m) \chi(n)$ olduğundan bütün ikililer üzerinden bir toplam bir çarpımdır. Cauchy-Schwarz eşitsizliği ve @thm:anls-multiplicative teoreminin iki kez kullanılması gereğince
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \Big| \sum_{m \le M} \sum_{n \le N} a_m b_n \chi(mn) \Big| \le \sqrt{M + Q^2} \, \sqrt{N + Q^2} \, A B . $$ {#eq:anls-product}
$Q^2$'ye yakın $M$ ve $N$ için bu, yaklaşık $Q^2 A B$'dir. Aşikâr sınır yaklaşık $Q^2 \sqrt{MN} \, A B$'dir. Demek ki iki değişkenin her biri bir karekök kazandırır.

## Değişkenlerin ayrılması

Dirichlet integrali, $mn \le u$ koşulunu bir çarpımın integrali olarak yazar (@prop:res-dirichlet-integral).

::: lemma lem:anls-separation
$T > 0$, $\beta > 0$ olsun ve $\alpha \ne \pm\beta$ gerçek bir sayı olsun. $|\alpha| < \beta$ ise $\kappa = 1$, $|\alpha| > \beta$ ise $\kappa = 0$ koyun. O zaman
$$ \Big| \frac1\pi \int_{-T}^T e^{i\alpha t} \, \frac{\sin \beta t}t \, dt - \kappa \Big| \le \frac2{T \, \big| |\alpha| - \beta \big|} . $$
:::

::: proof
$e^{i\alpha t}$'nin yalnız çift fonksiyon olan $\cos \alpha t$ kısmı önemlidir, dolayısıyla $\alpha \ge 0$ alabiliriz. $2 \cos \alpha t \, \sin \beta t = \sin (\beta + \alpha)t + \sin (\beta - \alpha)t$ ile ilk terim şudur:
$$ \frac1\pi \int_0^T \frac{\sin (\beta + \alpha)t}t \, dt + \frac1\pi \int_0^T \frac{\sin (\beta - \alpha)t}t \, dt . $$
$c > 0$ için $\int_0^T \frac{\sin ct}t \, dt = \frac\pi2 - \int_{cT}^\infty \frac{\sin t}t \, dt$ olur. Bir kısmi integrasyon son integrali $\frac2{cT}$ ile sınırlar. $c < 0$ için işaret değişir. Demek ki iki terim, toplam hatası en çok $\frac1\pi \cdot \frac4{T|\beta - \alpha|}$ olmak üzere, $\frac12$ ve $\pm\frac12$'dir; $\frac4\pi < 2$'dir.
:::

Bunu $\alpha = \log mn$ ve $\beta = \log u$ ile kullanırız. O zaman $e^{i\alpha t} = m^{it} n^{it}$ bir çarpımdır ve $|m^{it}| = |n^{it}| = 1$'dir. Demek ki katsayılar değişir, ama mutlak değerleri değişmez.

::: theorem thm:anls-bilinear (Maksimumlu çift doğrusal büyük elek)
Öyle bir $C$ mutlak sabiti vardır ki bütün $M, N, Q \ge 1$ tam sayıları ve bütün $a_m$ ve $b_n$ karmaşık sayıları için
$$ \sum_{q \le Q} \frac q{\varphi(q)} {\sum_{\chi \bmod q}}^{\!\!*} \, \max_u \Big| \sum_{\substack{m \le M, \, n \le N \\ mn \le u}} a_m b_n \chi(mn) \Big| \le C \sqrt{M + Q^2} \, \sqrt{N + Q^2} \, A B \log(2MN) . $$ {#eq:anls-bilinear}
Maksimum bütün $u$ gerçek sayıları üzerindendir ve karakterler üzerinden toplamın içindedir.
:::

::: proof
*$u$'nun değerleri.* İç toplam $u < 1$ için 0'dır. Yalnız $u$, $MN$'ye kadar bir tam sayıyı geçtiğinde değişir. Demek ki $1 \le k \le MN$ olan bir $k$ tam sayısıyla $u = k + \frac12$ alabiliriz. O zaman $1 \le j \le MN$ olan her $j$ tam sayısı için $j \ne u$'dur ve
$$ \Big| \log \frac ju \Big| \ge \log \frac{k + 1}{k + \frac12} \ge \frac{1/2}{k + 1} \ge \frac1{4MN} , $$
çünkü $\log \frac{k + 1/2}k$, yani $j = k$ için değer, $\log \frac{k + 1}{k + 1/2}$'den büyüktür.

*İntegral.* $T = (MN)^{3/2}$ olsun ve bir $\chi$ karakteri için şunları tanımlayalım:
$$ F(t) = \sum_{m \le M} a_m m^{it} \chi(m) , \qquad G(t) = \sum_{n \le N} b_n n^{it} \chi(n) . $$
$\alpha = \log mn \ge 0$ ve $\beta = \log u > 0$ ile @lem:anls-separation gereğince, $a_m b_n \chi(mn)$ ile çarpıp toplayarak,
$$ \sum_{mn \le u} a_m b_n \chi(mn) = \frac1\pi \int_{-T}^T F(t) \, G(t) \, \frac{\sin(t \log u)}t \, dt + E , $$
$$ |E| \le \sum_{m, n} |a_m b_n| \, \frac{8MN}T \le \sqrt M A \cdot \sqrt N B \cdot \frac{8MN}T = 8AB . $$

*Maksimum ortadan kalkar.* $\ell = \log(2MN)$ koyun. $1 < u \le 2MN$ olduğundan bütün bu $u$'lar için $\big| \frac{\sin(t \log u)}t \big| \le \min\big(\ell, \frac1{|t|}\big)$ olur. Demek ki her karakter için $u$ üzerinden maksimum en çok şudur:
$$ \frac1\pi \int_{-T}^T |F(t) \, G(t)| \min\Big(\ell, \frac1{|t|}\Big) \, dt + 8AB . $$
@eq:anls-bilinear eşitsizliğinin sol tarafı bunların sonlu bir toplamıdır ve integralin altında toplayabiliriz. Her $t$ için $\frac q{\varphi(q)} |F(t) G(t)|$'nin toplamı, $a_m m^{it}$ ve $b_n n^{it}$ katsayıları için @eq:anls-product gereğince, en çok $\sqrt{M + Q^2} \sqrt{N + Q^2} \, AB$'dir. Minimumun integrali en çok şudur:
$$ 2 \int_0^1 \ell \, dt + 2 \int_1^T \frac{dt}t = 2\ell + 3 \log(MN) \le 5\ell . $$
$q$ modülünde en çok $\varphi(q)$ ilkel karakter vardır, dolayısıyla $8AB$ terimlerinin toplamı en çok $8AB \sum_{q \le Q} q \le 8Q^2 AB$'dir. Bu en çok $8 \sqrt{M + Q^2} \sqrt{N + Q^2} \, AB$'dir ve $8 \le 12\ell$'dir. Hepsi birlikte $C = \frac5\pi + 12 < 14$ alabiliriz.
:::

Logaritma, $\frac1{|t|}$'nin integralinden gelir. Bir test olarak $M = 30$, $N = 50$ ve $Q = 10$ ile rastgele $a_m$ ve $b_n$ işaretleri alın. @eq:anls-product içindeki toplam 392.9'dur, maksimumla ise 610.2'dir. @eq:anls-product eşitsizliğinin sağ tarafı $\sqrt{130 \cdot 150 \cdot 30 \cdot 50} = 5408.3$'tür.

::: check chk:anls-bilinear
1. $u$ üzerinden maksimum, $\chi$ üzerinden toplamın dışında da durabilirdi. İki ifadeden hangisi daha güçlüdür?
2. $N = 1$ olsun. @thm:anls-bilinear, $\sum_{m \le u} a_m \chi(m)$ toplamları hakkında ne söyler?
:::

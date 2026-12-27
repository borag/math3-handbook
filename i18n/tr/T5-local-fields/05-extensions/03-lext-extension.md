---
title: "Mutlak değerin genişlemesi"
source: content/T5-local-fields/05-extensions/03-lext-extension.md
source_hash: "6ecc57fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi genişlemeyi kuruyoruz. Arşimetçi tam bir cisim durumu kısadır. @thm:labs-archimedean gereğince cisim, alışılmış mutlak değerin bir kuvvetiyle $\mathbb{R}$ ya da $\mathbb{C}$'dir. Biricik öz sonlu genişleme $\mathbb{R}$ üzerinde $\mathbb{C}$'dir ve $\lvert z \rvert = \lvert z\bar z \rvert^{1/2} = \lvert N_{\mathbb{C}/\mathbb{R}}(z) \rvert^{1/2}$'dir. Demek ki formül orada geçerlidir. Bu kısmın geri kalanında mutlak değerler Arşimetçi değildir.

$L$'yi üretmeyen bir elemanın normu gerekir. $a \in L$'nin $K$ üzerindeki minimal polinomu $f(x) = x^m + \dots + a_1x + a_0$ ve $n = [L : K]$ olsun. $K(a)$ üzerinde bir vektör uzayı olarak $L$, $K(a)$'nın $n/m$ kopyasının toplamıdır. Demek ki $a$ ile çarpmanın $L$ üzerindeki determinantı şudur:
$$ N_{L/K}(a) = \bigl( (-1)^ma_0 \bigr)^{n/m} , $$ {#eq:lext-norm-power}
Bu, @prop:fext-norm-multiplicative önermesinin 4. maddesinden çıkar.

::: theorem thm:lext-extension (Bir mutlak değerin genişlemesi)
$K$, Arşimetçi olmayan bir mutlak değerle tam olsun ve $L$, $K$'nin sonlu $n$ dereceli bir genişlemesi olsun. O zaman
$$ \lvert a \rvert = \lvert N_{L/K}(a) \rvert^{1/n} , \qquad a \in L , $$ {#eq:lext-extension}
$L$ üzerinde $K$'ninkini genişleten biricik mutlak değerdir. Arşimetçi değildir ve $L$ tamdır. $\mathcal{O}_L$ değerleme halkası, $\mathcal{O}_K$'nin $L$'deki [[integral-closure|tam kapanışıdır]].
:::

::: proof
**Plan.** Biriciklik ve tamlık @cor:lext-unique sonucudur. Varlık için, $\lvert a \rvert \leq 1$ olan elemanların tam elemanlar olduğunu gösteriyoruz. Bunlar bir halka oluşturur ve bu, üçgen eşitsizliğini verir.

**Tam elemanlar.** $B$, $\mathcal{O}_K$'nin $L$'deki tam kapanışı olsun. $a \in L$ için şunu ileri sürüyoruz:
$$ a \in B \iff N_{L/K}(a) \in \mathcal{O}_K . $$ {#eq:lext-integral}
$f(x)$, $a$'nın minimal polinomu ve $a_0$ onun sabit terimi olsun. @eq:lext-norm-power gereğince $a$'nın normu ancak ve ancak $a_0$, $\mathcal{O}_K$'de ise $\mathcal{O}_K$'dedir. $a \in B$ ise @lem:intx-minpoly gereğince $f(x) \in \mathcal{O}_K[x]$'tir, çünkü bir değerleme halkası tam kapalıdır. Demek ki $a_0 \in \mathcal{O}_K$ olur. Tersine, $a_0 \in \mathcal{O}_K$ olsun. $f(x)$ polinomu indirgenemez ve moniktir, dolayısıyla @cor:lhen-ends sonucunun 2. maddesi gereğince $f(x) \in \mathcal{O}_K[x]$ olur. Tam bir cisim gerektiren adım budur. Dolayısıyla $a \in B$'dir.

**Mutlak değer.** @eq:lext-extension fonksiyonu çarpımsaldır, yalnızca $0$'da $0$'dır ve $c \in K$ için $\lvert c^n \rvert^{1/n} = \lvert c \rvert$ verir. $\lvert a \rvert \leq \lvert b \rvert$ ve $b \neq 0$ olan $a, b \in L$ alalım. O zaman $\lvert a/b \rvert \leq 1$'dir, dolayısıyla @eq:lext-integral gereğince $a/b \in B$ olur. $B$ kümesi bir halkadır, dolayısıyla $1 + a/b \in B$ ve $\lvert 1 + a/b \rvert \leq 1$ olur. $\lvert b \rvert$ ile çarpıyor ve $\lvert a + b \rvert \leq \lvert b \rvert = \max(\lvert a \rvert, \lvert b \rvert)$ elde ediyoruz. Yine @eq:lext-integral gereğince $\mathcal{O}_L = B$'dir.
:::

::: lean thm:lext-extension
:::

Mutlak değer, onu hesapladığımız $L$ cismine bağlı değildir. $a$'nın $K$ üzerindeki minimal polinomu $x^m + \dots + a_0$ ise şu geçerlidir:
$$ \lvert a \rvert = \lvert a_0 \rvert^{1/m} , \qquad v(a) = \tfrac1m v(a_0) . $$ {#eq:lext-from-minpoly}
Bu da @eq:lext-norm-power eşitliğinden çıkar. Demek ki mutlak değer, sonlu olsun ya da olmasın, her cebirsel genişlemeye genişler.

::: corollary cor:lext-conjugates (Cebirsel kapanış)
$K$ tam olsun ve Arşimetçi olmasın; $\bar K$, $K$'nin bir [[algebraic-closure|cebirsel kapanışı]] olsun.

1. $\bar K$ üzerinde $K$'ninkini genişleten yalnız bir mutlak değer vardır.
2. $M$ ve $M'$, $K$ ile $\bar K$ arasındaki cisimler ve $\sigma \colon M \to M'$, $K$ üzerinde birim dönüşüm olan bir homomorfizma olsun. O zaman bütün $x \in M$ için $\lvert \sigma(x) \rvert = \lvert x \rvert$'tir. Özel olarak, $K$ üzerinde eşlenik elemanların mutlak değerleri aynıdır.
3. $K$'nin değerlemesi ayrık ve $K$ üzerinde $v = v_K$ ise $v(\bar K^\times) = \mathbb{Q}$'dur.
:::

::: proof
1. $\bar K$'nin herhangi iki elemanı $K$'nin sonlu bir genişlemesindedir, dolayısıyla @eq:lext-from-minpoly, $\bar K$ üzerinde bir mutlak değer tanımlar. Bu biriciktir, çünkü her sonlu genişleme üzerinde biriciktir.
2. $x$ ve $\sigma(x)$ elemanlarının $K$ üzerindeki minimal polinomu aynıdır.
3. @eq:lext-from-minpoly gereğince değerler rasyoneldir. $x^m = \pi$'nin bir kökünün değerlemesi $\frac1m$'dir, dolayısıyla bütün rasyonel sayılar ortaya çıkar.
:::

::: lean cor:lext-conjugates
:::

::: example ex:lext-sizes (Dört büyüklük)
1. $\mathbb{Q}_2$ üzerinde $6 + \sqrt2$ elemanının normu $34$'tür. Demek ki $\lvert 6 + \sqrt2 \rvert = \lvert 34 \rvert^{1/2} = 2^{-1/2}$ olur.
2. $\zeta$, $\bar{\mathbb{Q}}_3$'te mertebesi $3$ olan bir birim kök ve $a = \zeta - 1$ olsun. O zaman $a$, $(x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$'ün bir köküdür. Bu, $\mathbb{Q}_3$ üzerinde indirgenemezdir, çünkü $-3$ diskriminantının değerlemesi tek sayıdır ve $-3$ bir kare değildir. Demek ki $\lvert \zeta - 1 \rvert = 3^{-1/2}$ olur.
3. $a \in \bar{\mathbb{Q}}_2$, $x^2 - x + 8$'in bir kökü olsun. Bu polinom $\mathbb{Q}_2$ üzerinde indirgenebilirdir: $2$ modülünde $x(x - 1)$'dir ve Hensel lemması $\mathbb{Z}_2$'de iki kök verir. Çarpımları $8$ ve toplamları $1$'dir, dolayısıyla birinin büyüklüğü $\frac18$, ötekininki $1$'dir. @eq:lext-from-minpoly formülü bu polinom için değildir.
:::

::: pitfall pit:lext-minimal (Önce polinomun indirgenemez olduğunu kontrol edin)
Son örnek alışılmış hatayı gösterir. Sabit terim bir kökün büyüklüğünü yalnızca $K$ üzerinde indirgenemez bir polinom için verir. İndirgenebilir bir polinom için yalnızca bütün köklerin büyüklüklerinin çarpımını verir. @sec:lext-newton-polygon, bütün köklerin büyüklüklerinin çarpanlara ayırmadan nasıl bulunacağını gösterir.
:::

::: check chk:lext-extension
1. $\mathbb{Q}_5(i)$'de $\lvert 2 + i \rvert$'yi hesaplayın. Cevabı neden $2 + i$'nin $\mathbb{Q}$ üzerindeki $5$ normu belirlemez?
2. $\mathbb{Q}(\sqrt2)$ ve $7$-adik mutlak değer için teoremin hangi varsayımı bozulur ve ispatın hangi adımı bozulur?
3. $K$ tam olsun ve Arşimetçi olmasın; $a \in \bar K$, $\lvert a \rvert < 1$ olsun. $a$'nın minimal polinomunun, birincisi dışındaki bütün katsayılarının $\mathfrak{m}_K$'de olduğunu gösterin.
:::

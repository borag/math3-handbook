---
title: "Serbest cisim"
source: content/C8-classical-mechanics/06-rigid-bodies/05-rigb-euler-poinsot.md
source_hash: "4ecd6e2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Serbest bir cismin sabit bir nokta etrafındaki hareketine **Euler-Poinsot hareketi** (Euler-Poinsot motion) denir. İki integrali onu neredeyse hesapsız gösterir. Bu kısımda $\mathbb{I}$ pozitif tanımlıdır ve eksenler asal eksenlerdir.

## Polhodlar

@prop:rigb-integrals gereğince $\mathbf{M}(t)$ vektörü $\lvert\mathbf{M}\rvert = \text{sabit}$ küresi üzerinde kalır. $M_1^2/I_1 + M_2^2/I_2 + M_3^2/I_3 = 2E$ elipsoidi üzerinde de kalır. Demek ki arakesit üzerinde hareket eder.

::: definition def:rigb-polhode (Polhod)
Euler denklemlerinin sabit olmayan bir çözümünde $\mathbf{M}(t)$'nin cisim çatısında üzerinde hareket ettiği eğriye **polhod** (polhode) denir. $\boldsymbol{\Omega} = \mathbb{I}^{-1}\mathbf{M}$'nin eğrilerinin adı da aynıdır.
:::

::: lean def:rigb-polhode
:::

$I_1 < I_2 < I_3$ ve $\mathbf{M} \ne \mathbf{0}$ olsun. Küre üzerinde $2E$, $\pm\lvert\mathbf{M}\rvert\mathbf{e}_3$'teki $\lvert\mathbf{M}\rvert^2/I_3$ ile $\pm\lvert\mathbf{M}\rvert\mathbf{e}_1$'deki $\lvert\mathbf{M}\rvert^2/I_1$ arasındadır. @fig:rigb-polhodes eğrileri gösteriyor. $2E > \lvert\mathbf{M}\rvert^2/I_2$ olanlar birinci eksenin, $2E < \lvert\mathbf{M}\rvert^2/I_2$ olanlar üçüncü eksenin etrafını dolaşır. $2E = \lvert\mathbf{M}\rvert^2/I_2$ için, $2E$'den $\lvert\mathbf{M}\rvert^2/I_2$'yi çıkarın:
$$ \Bigl(\frac1{I_1} - \frac1{I_2}\Bigr)M_1^2 = \Bigl(\frac1{I_2} - \frac1{I_3}\Bigr)M_3^2 . $$ {#eq:rigb-separatrix}
Bunlar ikinci eksenden geçen iki düzlemdir. Küreyi, $\pm\lvert\mathbf{M}\rvert\mathbf{e}_2$'de kesişen iki büyük çember boyunca keserler. İki nokta arasındaki dört yay [[separatrix|ayırıcı eğrilerdir]].

::: figure fig:rigb-polhodes {fig=c8-rigb-polhodes width=0.7}
$I = (1, 2, 3)$ cisminin $\lvert\mathbf{M}\rvert = 1$ küresi üzerindeki polhodları. Birinci ve üçüncü eksenin etrafındaki eğriler kapalıdır. Dört kalın yay, @eq:rigb-separatrix denkleminin ayırıcı eğrileridir ve orta eksenin bir ucundan öbür ucuna gider.
:::

## Durağan dönmeler

::: proposition prop:rigb-stationary (Sabit bir eksen etrafındaki dönmeler)
Euler denklemlerinin bir çözümü, ancak ve ancak $\boldsymbol{\Omega} = \mathbf{0}$ ise ya da $\boldsymbol{\Omega}$ bir asal eksen üzerindeyse sabittir. O zaman $R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$'dır: cisim, hem uzayda hem cisimde sabit olan bir eksen etrafında sabit bir hızla döner.
:::

::: lean prop:rigb-stationary
:::

İspat @exr:rigb-stationary alıştırmasıdır. $I_1 < I_2 < I_3$ ise üç eksen vardır. İki moment eşitse, düzlemlerindeki sıfırdan farklı her vektör $\mathbb{I}$'nın bir özvektörüdür, dolayısıyla düzlemdeki her eksen bir asal eksendir. @fig:rigb-polhodes içindeki polhodlar hangi eksenlerin kararlı olduğunu sezdirir.

::: theorem thm:rigb-stability (Kararlı ve kararsız eksenler)
$I_1 < I_2 < I_3$ ve $c \ne 0$ olsun. Euler denklemlerinin denge noktaları olarak $(c, 0, 0)$ ve $(0, 0, c)$ kararlıdır, $(0, c, 0)$ kararsızdır.
:::

::: proof
Birinci eksen, $\mathbf{p} = (c, 0, 0)$. Şu fonksiyon çözümler üzerinde sabittir, $V \ge 0$'dır ve $V(\mathbf{p}) = 0$'dır:
$$ V = \bigl(\lvert\mathbf{M}\rvert^2 - 2I_1E\bigr) + (2E - I_1c^2)^2 , \qquad \lvert\mathbf{M}\rvert^2 - 2I_1E = I_2(I_2 - I_1)\Omega_2^2 + I_3(I_3 - I_1)\Omega_3^2 , $$
$V = 0$ ise $\Omega_2 = \Omega_3 = 0$ ve $\Omega_1^2 = c^2$'dir. Demek ki $\mathbf{p}$, $V$'nin, $\mathbf{p}$ merkezli ve $\lvert c\rvert$ yarıçaplı yuvardaki biricik sıfırıdır. Böylece $V$ bir Lyapunov fonksiyonudur (@def:lyap-function) ve @thm:lyap-stability gereğince $\mathbf{p}$ kararlıdır. Üçüncü eksen için aynı yolla $2I_3E - \lvert\mathbf{M}\rvert^2$'yi kullanın.

İkinci eksen, $\mathbf{p} = (0, c, 0)$. $c > 0$ ve $V = -\Omega_1\Omega_3$ olsun. @eq:rigb-euler-components gereğince
$$ V' = \Omega_2\Bigl(\frac{I_3 - I_2}{I_1}\,\Omega_3^2 + \frac{I_2 - I_1}{I_3}\,\Omega_1^2\Bigr) . $$ {#eq:rigb-chetaev}
$B$, $\mathbf{p}$ merkezli ve $c/2$ yarıçaplı yuvar, $G$ ise onun $V > 0$ olan noktalarının kümesi olsun. $G$'de $\Omega_2 > 0$ ve $\Omega_1, \Omega_3 \ne 0$'dır, dolayısıyla $V' > 0$'dır. $G$'nin $B$ içindeki sınırında $V = 0$'dır. $G$'nin $\mathbf{p}$'ye istediğimiz kadar yakın noktaları vardır. Demek ki Chetaev teoremi (@thm:lyap-chetaev) gereğince $\mathbf{p}$ kararsızdır. $c < 0$ için $V = \Omega_1\Omega_3$'ü kullanın.
:::

::: lean thm:rigb-stability
:::

Bir hata ne kadar hızlı büyür? $(0, c, 0)$'ın yakınında, birinci ve üçüncü denklemde $\Omega_2 = c$ koyun. $\Omega_1$ ve $\Omega_3$ için doğrusal denklemlerin çözümleri $e^{\pm\sigma\lvert c\rvert t}$'dir; burada
$$ \sigma = \sqrt{\frac{(I_3 - I_2)(I_2 - I_1)}{I_1I_3}} . $$ {#eq:rigb-rate}
$I = (1, 2, 3)$ için bu, $\sigma = 1/\sqrt3 = 0.57735$'tir. $2\pi/\lvert c\rvert$ süren bir turda, bir hatanın büyüyen kısmı $e^{2\pi\sigma} \approx 38$ ile çarpılır. @fig:rigb-stability üç ekseni karşılaştırıyor.

::: figure fig:rigb-stability {fig=c8-rigb-stability width=0.8}
$I = (1, 2, 3)$ için ve başlangıçta $10^{-3}$ olan bir hatayla, $\boldsymbol{\Omega}(t)$'nin eksenden uzaklığı. Orta eksenin yakınında uzaklık, büyük oluncaya kadar, kısa sürede $10^{-3}e^{\sigma t}$ doğrusuna (kesikli) paralel olarak büyür. Öbür iki eksenin yakınında $2 \cdot 10^{-3}$'ün altında kalır.
:::

::: pitfall pit:rigb-stable-meaning (Cisimde kararlı, grupta değil)
Teorem, cisimdeki $\boldsymbol{\Omega}$ hakkındadır. $R(t)$'nin, hata olmasaydı olacağı dönmenin yakınında kaldığını söylemez. Başlangıç, $c, \varepsilon > 0$ olmak üzere $(c + \varepsilon, 0, 0)$ ise cisim biraz daha hızlı döner ve $\pi/\varepsilon$ süresi sonra yarım tur öndedir. Küçük kalan, cismin ekseni ile sabit $\mathbf{M}_s$ vektörü arasındaki açıdır.
:::

::: example ex:rigb-equal-moments (İki eşit moment)
$I_1 = I_2 < I_3$ olsun. Üçüncü eksen, aynı $2I_3E - \lvert\mathbf{M}\rvert^2$ fonksiyonuyla, kararlıdır. $(c, 0, 0)$ dönmesi kararlı değildir. @ex:rigb-symmetric gereğince $(c, 0, \varepsilon)$'dan başlayan çözümde, $\kappa = \frac{I_3 - I_1}{I_1}\varepsilon$ olmak üzere, $\Omega_1 = c\cos\kappa t$'dir. Her $\varepsilon \ne 0$ için bu çözüm $t = \pi/\lvert\kappa\rvert$'da $\Omega_1 = -c$'ye ulaşır. Yavaş uzaklaşır, ama uzaklaşır. Demek ki kararlılık için en küçük moment olmak yetmez: momentin öbürlerinin ikisinden de küçük olması gerekir.
:::

## Poinsot'nun resmi

Poinsot uzaydaki hareketi koordinatsız betimledi [@poinsot1834]. $t$ anında cismin $\mathcal{E} = \{\mathbf{w} : \mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1\}$ eylemsizlik elipsoidi $R(t)\mathcal{E}$ kümesini kaplar.

::: proposition prop:rigb-poinsot (Elipsoit bir düzlem üzerinde yuvarlanır)
Serbest cisim $E > 0$ ile hareket etsin. Şu düzlem uzayda sabittir ve $\mathbf{0}$'dan uzaklığı $\sqrt{2E}/\lvert\mathbf{M}\rvert$'dir:
$$ \Pi = \{\mathbf{x} : \mathbf{x} \cdot \mathbf{M}_s = \sqrt{2E}\} $$ {#eq:rigb-poinsot}
Her anda $R(t)\mathcal{E}$, $\Pi$'ye tam olarak bir noktada, $\mathbf{x} = \boldsymbol{\Omega}_s/\sqrt{2E}$'de değer. Cismin $\mathbf{x}$'teki noktasının hız vektörü $\mathbf{0}$'dır. Demek ki elipsoit, merkezi durgun olmak üzere, $\Pi$ üzerinde kaymadan yuvarlanır.
:::

::: proof
$\mathbf{M}_s$ ve $E$ sabit olduğundan düzlem sabittir. $\mathbf{x}$'in cisim bileşenleri $\mathbf{w} = \boldsymbol{\Omega}/\sqrt{2E}$'dir. $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 2E/2E = 1$'dir, dolayısıyla $\mathbf{x} \in R\mathcal{E}$'dir; $\mathbf{x} \cdot \mathbf{M}_s = \boldsymbol{\Omega} \cdot \mathbf{M}/\sqrt{2E} = \sqrt{2E}$'dir, dolayısıyla $\mathbf{x} \in \Pi$'dir.

$\mathbf{y}$, $R\mathcal{E}$'nin, cisim bileşenleri $\mathbf{v}$ olan bir noktası olsun. O zaman
$$ \mathbf{y} \cdot \mathbf{M}_s = \mathbf{v} \cdot \mathbb{I}\boldsymbol{\Omega} = \sqrt{2E}\;\mathbb{I}\mathbf{v} \cdot \mathbf{w} , \qquad 0 \le \mathbb{I}(\mathbf{v} - \mathbf{w}) \cdot (\mathbf{v} - \mathbf{w}) = 2 - 2\,\mathbb{I}\mathbf{v} \cdot \mathbf{w} . $$
Demek ki $\mathbf{y} \cdot \mathbf{M}_s \le \sqrt{2E}$'dir ve eşitlik yalnızca $\mathbf{v} = \mathbf{w}$ için geçerlidir. Elipsoit $\Pi$'nin bir yanındadır ve onunla yalnızca $\mathbf{x}$'te buluşur. @prop:rigb-velocities gereğince $\mathbf{x}$'teki cisim noktasının hız vektörü $\boldsymbol{\Omega}_s \times \mathbf{x} = \mathbf{0}$'dır.
:::

::: lean prop:rigb-poinsot
:::

Değme noktası elipsoit üzerinde bir eğri çizer. Bu, $\boldsymbol{\Omega}$'nın polhodunun $\sqrt{2E}$'ye bölünmüşüdür. Düzlem üzerinde ise başka bir eğri, @fig:rigb-poinsot içindeki resimde görülen herpolhodu çizer. Bir ayırıcı eğri üzerinde olmadıkça polhod kapalıdır. Herpolhod genel olarak kapalı değildir ve o zaman cisim eski konumuna dönmez.

::: figure fig:rigb-poinsot {fig=c8-rigb-poinsot width=0.8}
$I = (1, 2, 3)$ cisminin eylemsizlik elipsoidi, sabit $\Pi$ düzlemi üzerinde yuvarlanıyor. Nokta, değme noktasıdır ve $\mathbf{M}_s$ vektörü düzleme diktir. Elipsoit üzerindeki kalın kapalı eğri polhoddur. Düzlemdeki eğri herpolhoddur.
:::

::: check chk:rigb-euler-poinsot
1. Bir kutunun kenarları $1$, $2$ ve $3$'tür. Hangi eksen kararsızdır?
2. $I = (1, 2, 3)$ ve $\lvert\mathbf{M}\rvert = 1$ için @eq:rigb-separatrix ile verilen iki düzlem arasındaki açıyı bulun.
3. Bir durağan dönmede Poinsot'nun resmindeki elipsoit ne yapar?
:::

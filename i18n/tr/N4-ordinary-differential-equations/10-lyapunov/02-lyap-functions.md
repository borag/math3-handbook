---
title: Lyapunov fonksiyonları
source: content/N4-ordinary-differential-equations/10-lyapunov/02-lyap-functions.md
source_hash: "b3dd0dfc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:exu-pendulum sarkacının, yani $x_1' = x_2$, $x_2' = -\sin x_1$ sisteminin, temel fonksiyonlarla yazılan bir çözümü yoktur. Yine de en alçak konumunun kararlı olduğunu görebiliriz. $E(\mathbf{x}) = \frac12 x_2^2 + 1 - \cos x_1$ enerjisi her çözüm boyunca sabittir, çünkü şu eşitlik geçerlidir:
$$ \frac{d}{dt} E(\mathbf{x}(t)) = x_2 x_2' + \sin x_1 \, x_1' = -x_2 \sin x_1 + x_2 \sin x_1 = 0 . $$
Orijinin yakınında $E$, $\mathbf{0}$ dışında pozitiftir ve küçük düzey eğrileri $\mathbf{0}$ çevresinde kapalı eğrilerdir. Küçük bir düzey eğrisinden başlayan çözüm o eğri üzerinde kalır, dolayısıyla $\mathbf{0}$ yakınında kalır. Lyapunov'un fikri bu akıl yürütmeyi korumak ve fiziği bırakmaktır. Denge noktasında kesin bir minimumu olan ve çözümler boyunca artmayan her fonksiyon aynı işi görür ve çözümler için bir formüle ihtiyacımız olmaz.

## Çözümler boyunca türev

$U \subseteq W$ açık bir küme olsun ve $V \colon U \to \mathbb{R}$ fonksiyonu $C^1$ sınıfından olsun. $V$'nin $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ çözümleri boyunca türevi şu fonksiyondur:
$$ \dot V(\mathbf{x}) = \nabla V(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) , \qquad \mathbf{x} \in U . $$ {#eq:lyap-vdot}
$U$ içinde kalan bir $\mathbf{x}(t)$ çözümü için N2'deki zincir kuralı şunu verir:
$$ \frac{d}{dt} V(\mathbf{x}(t)) = \nabla V(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = \dot V(\mathbf{x}(t)) . $$ {#eq:lyap-chain}
@eq:lyap-vdot denkleminin sağ tarafı yalnızca $V$'ye ve $\mathbf{f}$'ye ihtiyaç duyar, çözümlere değil. $U$ üzerinde $\dot V \le 0$ ise çözüm $U$ içinde kaldığı sürece $V$ çözüm boyunca artmaz. İlk integral (@def:exu-first-integral), $\dot V = 0$ olan durumdur.

::: example ex:lyap-find-quadratic (Katsayıları bilinmeyen ikinci dereceden bir fonksiyon)
Şu sistemi alın:
$$ x_1' = -x_1 - 2 x_1 x_2 , \qquad x_2' = -x_2 + x_1^2 . $$ {#eq:lyap-level-system}
$\mathbf{0}$ yakınındaki tek denge noktası $\mathbf{0}$'dır. $a, b > 0$ olmak üzere $V = a x_1^2 + b x_2^2$ deneyin. O zaman şu eşitlik elde edilir:
$$ \dot V = 2 a x_1 (-x_1 - 2 x_1 x_2) + 2 b x_2 (-x_2 + x_1^2) = -2 a x_1^2 - 2 b x_2^2 + (2b - 4a) x_1^2 x_2 . $$
Üçüncü dereceden terim her iki işareti de alabilir, bu yüzden onu yok etmek için $b = 2a$ seçeriz. $a = 1$ ile $V = x_1^2 + 2 x_2^2$ ve $\dot V = -2 x_1^2 - 4 x_2^2 = -2V$ elde ederiz. @eq:lyap-chain denklemine göre her çözüm boyunca $V(\mathbf{x}(t)) = V(\boldsymbol{\xi}) e^{-2t}$ olur.
:::

@fig:lyap-level-sets, $\dot V < 0$ koşulunun bir resimde ne anlama geldiğini gösteriyor. $V$'nin düzey eğrileri elipslerdir ve her elips üzerinde alan içeri doğru bakar. Böylece bir çözüm her elipsi dıştan içe doğru bir kez geçer ve bir daha geri dönmez.

::: figure fig:lyap-level-sets {fig=n4-lyap-level-sets width=1.0}
@eq:lyap-level-system sistemi ve $\dot V = -2V$ olan $V = x_1^2 + 2 x_2^2$. Solda: $V = 0.5$, $1$, $2$ ve $3$ elipsleri ve her birinin on iki noktasında alanın yönü. Her ok elipsin içine bakar. Sağda: $V = 3.5$ elipsinin sekiz noktasından başlayan yörüngeler daha küçük elipsleri içeri doğru geçer.
:::

## Lyapunov teoremi

::: definition def:lyap-function (Lyapunov fonksiyonu)
$\mathbf{p}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun ve $U \subseteq W$, $\mathbf{p}$'yi içeren açık bir küme olsun. $C^1$ sınıfından bir $V \colon U \to \mathbb{R}$ fonksiyonu, aşağıdaki koşulları sağlıyorsa $\mathbf{f}$ için $\mathbf{p}$ noktasında bir **Lyapunov fonksiyonu** (Lyapunov function) olur:

1. $V(\mathbf{p}) = 0$ ve $\mathbf{x} \ne \mathbf{p}$ olan her $\mathbf{x} \in U$ için $V(\mathbf{x}) > 0$,
2. her $\mathbf{x} \in U$ için $\dot V(\mathbf{x}) \le 0$.
:::

::: lean def:lyap-function
:::

Birinci koşul, $V$'nin $\mathbf{p}$'de $0$ değeriyle kesin bir minimumu olduğunu söyler. $\mathbf{p}$'de kesin minimumu olan bir fonksiyondan $\mathbf{p}$'deki değerini çıkardığımızda böyle bir $V$ elde ederiz ve $\dot V$ değişmez. $U$ kümesi küçük olabilir: yalnızca $\mathbf{p}$ yakınındaki davranış önemlidir.

::: theorem thm:lyap-stability (Lyapunov kararlılık teoremi)
$\mathbf{f}$, $W \subseteq \mathbb{R}^n$ açık kümesinde $C^1$ sınıfından olsun ve $\mathbf{p} \in W$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun. $\mathbf{f}$'nin $\mathbf{p}$ noktasında bir Lyapunov fonksiyonu varsa $\mathbf{p}$ kararlı bir denge noktasıdır.
:::

::: proof
Plan: $V$'nin küçük olduğu yerden başlayan bir çözüm, $\mathbf{p}$ çevresindeki bir küre üzerindeki $V$ değerlerinin üstüne çıkamaz.

$V \colon U \to \mathbb{R}$ Lyapunov fonksiyonu olsun ve $\varepsilon > 0$ olsun. @def:lyap-stable tanımından sonra belirtildiği gibi $\varepsilon$'u küçültebiliriz, bu yüzden $\overline{B}_\varepsilon$ kapalı yuvarının $U$ içinde kaldığını varsayabiliriz. $S_\varepsilon = \{ \mathbf{x} : \lVert \mathbf{x} - \mathbf{p} \rVert = \varepsilon \}$ küresi kompakttır ve üzerinde $V > 0$ olduğundan $m = \min_{S_\varepsilon} V$ pozitiftir. $V$ sürekli ve $V(\mathbf{p}) = 0$ olduğundan, tüm $\mathbf{x} \in B_\delta$ için $V(\mathbf{x}) < m$ olacak şekilde bir $\delta \in (0, \varepsilon)$ vardır.

$\boldsymbol{\xi} \in B_\delta$ olsun ve $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$, maksimal çözümün $J(\boldsymbol{\xi})$ aralığında tanımlı olsun. $J(\boldsymbol{\xi})$ içindeki tüm $t \ge 0$ için $\mathbf{x}(t) \in B_\varepsilon$ olduğunu iddia ediyoruz. Öyle olmasaydı, $\lVert \mathbf{x}(t_1) - \mathbf{p} \rVert = \varepsilon$ olan ilk bir $t_1 > 0$ anı olurdu, çünkü $\mathbf{p}$'ye olan uzaklık süreklidir ve $t = 0$ anında $\varepsilon$'dan küçüktür. $[0, t_1]$ üzerinde çözüm $\overline{B}_\varepsilon \subseteq U$ içinde kalır, bu yüzden @eq:lyap-chain denklemine ve $\dot V \le 0$ koşuluna göre $t \mapsto V(\mathbf{x}(t))$ fonksiyonu orada artmaz. Böylece $V(\mathbf{x}(t_1)) \le V(\boldsymbol{\xi}) < m$ olur. Ama $\mathbf{x}(t_1) \in S_\varepsilon$ ve orada $V \ge m$ olur. Bu çelişki iddiayı ispatlar.

Demek ki çözüm $t \ge 0$ için $\overline{B}_\varepsilon \subseteq W$ kompakt kümesinde kalır. $[0, T] \times \overline{B}_\varepsilon$ kompakt kümelerine uygulanan @thm:exu-blowup gereğince çözüm tüm $t \ge 0$ için vardır. İddiayla birlikte bu, @eq:lyap-stable ifadesidir.
:::

İspat $\delta$'yı yalnızca $V$'den bulur. Böylece bir Lyapunov fonksiyonu açık sınırlar verir: $V < m$ olan yerden başlayan bir çözüm $B_\varepsilon$ içinde kalır.

## Örnekler

::: example ex:lyap-pendulum (Sarkaç)
@eq:exu-pendulum sarkacı için $U = \{ \mathbf{x} : |x_1| < 2\pi \}$ olsun. $E = \frac12 x_2^2 + 1 - \cos x_1$ enerjisi, $U$ üzerinde $\mathbf{0}$ dışında pozitiftir, çünkü $0 < |x_1| < 2\pi$ için $1 - \cos x_1 > 0$ olur; ayrıca $\dot E = 0$'dır. Yani $E$ bir Lyapunov fonksiyonudur ve en alçak konum @thm:lyap-stability gereğince kararlıdır.

Asimptotik kararlı değildir. $\boldsymbol{\xi} \in U$ ve $\boldsymbol{\xi} \ne \mathbf{0}$ olsun. O zaman her $t$ için $E(\varphi_t(\boldsymbol{\xi})) = E(\boldsymbol{\xi}) > 0$ olur. $\varphi_t(\boldsymbol{\xi})$, $\mathbf{0}$'a yakınsasaydı süreklilik gereğince $E(\varphi_t(\boldsymbol{\xi}))$, $E(\mathbf{0}) = 0$'a yakınsardı.

Sürtünmeyle denklem, $b > 0$ olmak üzere $x_1' = x_2$, $x_2' = -\sin x_1 - b x_2$ olur. Şimdi $\dot E = x_2 (-\sin x_1 - b x_2) + x_2 \sin x_1 = -b x_2^2 \le 0$ olur. Yani $E$ hâlâ bir Lyapunov fonksiyonudur ve $\mathbf{0}$ kararlıdır. Enerji, $x_2 = 0$ olduğu anlar dışında azalır ve @fig:lyap-opening çözümlerin $\mathbf{0}$'a yakınsadığını düşündürür. $\dot E$ tüm $x_1$ ekseni üzerinde sıfır olduğundan @thm:lyap-stability bunu gösteremez. Kısım 10.5 bunu gösterir (@ex:lyap-damped-pendulum).
:::

::: example ex:lyap-center-cubic (Doğrusallaştırma bir merkezdir)
$x_1' = x_2$, $x_2' = -x_1 - x_2^3$ sistemini alın. $\mathbf{0}$'daki doğrusallaştırma $x_1' = x_2$, $x_2' = -x_1$ sistemidir ve bir merkezdir, bu yüzden Bölüm 9'daki yöntem karar vermez. $V = x_1^2 + x_2^2$ ile
$$ \dot V = 2 x_1 x_2 + 2 x_2 (-x_1 - x_2^3) = -2 x_2^4 \le 0 . $$
Yani $V$, $U = \mathbb{R}^2$ üzerinde bir Lyapunov fonksiyonudur ve $\mathbf{0}$ kararlıdır. Üçüncü dereceden terim zayıf bir sürtünme gibi davranır. $x_1$ ekseni üzerinde $\dot V = 0$ olduğundan bu, çözümlerin $\mathbf{0}$'a yakınsadığını henüz göstermez. Yakınsarlar: bunu @exr:lyap-cubic-friction gösterir.
:::

Mekanik bir sistemde ilk aday enerjidir. Başka sistemlerde ikinci aday, @ex:lyap-find-quadratic örneğindeki gibi katsayıları bilinmeyen bir kuadratik formdur. Kısım 10.4, doğrusallaştırmasının tüm özdeğerleri sol yarı düzlemde olan bir denge noktasının yakınında kuadratik formun her zaman işe yaradığını gösterir. Bunun ötesinde genel bir yöntem yoktur ve bir Lyapunov fonksiyonu bulmak çoğu kez bir ispatın zor kısmıdır.

::: pitfall pit:lyap-not-definite (Pozitif olmayan bir fonksiyon)
$\dot V \le 0$ koşulu tek başına hiçbir şeyi ispatlamaz. $x_1' = -x_1$, $x_2' = x_2$ eyeri için $V = x_1^2$ fonksiyonu için $\dot V = -2 x_1^2 \le 0$ olur, ama orijin kararsızdır. Fonksiyon 1. koşulu sağlamaz, çünkü her $x_2$ için $V(0, x_2) = 0$'dır. @def:lyap-function tanımının her iki koşulunu da, yalnızca eksenler üzerinde değil, $\mathbf{p}$'nin bütün bir komşuluğunda kontrol edin.
:::

::: check chk:lyap-functions
1. $V = x^2$ ve $x' = -x^3$ için $\dot V$ değerini hesaplayın. @thm:lyap-stability ne verir?
2. $V = x_1^2 + x_2^2$ fonksiyonunun $x_1' = x_2$, $x_2' = -x_1$ için $\mathbf{0}$ noktasında bir Lyapunov fonksiyonu olduğunu gösterin. $\mathbf{0}$ asimptotik kararlı mıdır?
3. $x_1' = -x_1 + x_2$, $x_2' = -x_2$ için, $V = x_1^2 + a x_2^2$ fonksiyonunun her yerde $\dot V \le 0$ olmasını sağlayan bir $a > 0$ bulun.
:::

---
title: Bir yayın denklemi
source: content/N1-calculus/17-differential-equations/05-ode-oscillator.md
source_hash: "d3710d24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $m$ kütlesi bir yaydan asılıdır. $y(x)$, kütlenin $x$ anında denge konumundan uzaklığı olsun. Yay onu $-\kappa y$ kuvvetiyle geri çeker. Burada $\kappa > 0$ yayın sertliğini ölçer, bu yüzden Newton yasası $m y'' = -\kappa y$ verir. $m = \kappa = 1$ olan birimlerde bu denklem şudur:
$$ y'' + y = 0 . $$ {#eq:ode-oscillator}
Bu denklemin mertebesi 2'dir. Bir çözüm başlangıçta iki sayıya ihtiyaç duyar: konum $y(0)$ ve hız $y'(0)$. @thm:sin-cos-derivatives gereğince $\sin'' = -\sin$ ve $\cos'' = -\cos$ olur, bu yüzden her gerçek $a$ ve $b$ için $a \cos x + b \sin x$, @eq:ode-oscillator denklemini çözer. Başka çözüm yoktur.

::: theorem thm:sin-cos-ode (y'' + y = 0 denkleminin çözümleri)
$y : \mathbb{R} \to \mathbb{R}$ iki kez türevlenebilir olsun ve $\mathbb{R}$ üzerinde $y'' + y = 0$ eşitliğini sağlasın. O zaman
$$ y(x) = a \cos x + b \sin x, \qquad a = y(0), \quad b = y'(0) . $$
Yani verilen $y(0)$ ve $y'(0)$ için denklemin $\mathbb{R}$ üzerinde tek bir çözümü vardır.
:::

::: proof
$z = y - a \cos - b \sin$ olsun. O zaman $z'' + z = 0$, $z(0) = y(0) - a = 0$ ve $z'(0) = y'(0) - b = 0$ olur. $E = z^2 + (z')^2$ olsun. O zaman
$$ E' = 2 z z' + 2 z' z'' = 2 z' (z + z'') = 0 , $$
bu yüzden @prop:zero-derivative-constant gereğince $E$ sabittir ve $E = E(0) = 0$ olur. İki karenin toplamı yalnızca ikisi de 0 ise 0'dır, bu yüzden $z = 0$ ve $y = a \cos + b \sin$ olur.
:::

::: lean thm:sin-cos-ode
:::

İspattaki $E$ fonksiyonu yayın enerjisidir. Her $y$ çözümü için $y^2 + (y')^2$ toplamı sabittir: yaydaki enerji ile hareketin enerjisinin toplamı değişmez. Bu yüzden $(y(x), y'(x))$ noktası, @fig:ode-harmonic-oscillator ile gösterildiği gibi, orijin etrafında bir çember üzerinde hareket eder.

::: figure fig:ode-harmonic-oscillator {fig=n1-harmonic-oscillator width=0.5}
$(y, y')$ koordinatlarıyla düzlemde $y'' + y = 0$ denkleminin çözümleri. Her çözüm, orijin etrafında $\sqrt{a^2 + b^2}$ yarıçaplı bir çember üzerinde saat yönünde ilerler ve $2\pi$ sürede bir tur atar. İşaretli noktalar, $y(0) = 1$, $y'(0) = 0$ olan çözümü (yani $\cos$ fonksiyonunu) $x = k\pi/4$ anlarında gösterir.
:::

Teorem, seriden ve Bölüm 16'daki çemberden sonra sinüs ve kosinüsün üçüncü bir betimlemesini verir. Sinüs, $y'' = -y$, $y(0) = 0$ ve $y'(0) = 1$ olan tek fonksiyondur. Kosinüs ise $y'' = -y$, $y(0) = 1$ ve $y'(0) = 0$ olan tek fonksiyondur. Teklik özdeşlikleri de ispatlar. $c$ sabit olsun ve $y(x) = \sin(x + c)$ alalım. O zaman $y'' + y = 0$, $y(0) = \sin c$ ve $y'(0) = \cos c$ olur, bu yüzden @thm:sin-cos-ode gereğince
$$ \sin(x + c) = \sin c \cos x + \cos c \sin x . $$
Bu, @prop:elem-addition önermesindeki toplam formülüdür; burada yeni bir ispatla elde edildi.

Her çözüm $a \cos x + b \sin x = R \cos(x - \varphi)$ biçiminde yazılabilir. Burada $R = \sqrt{a^2 + b^2}$ genliktir ve $\varphi$ fazı $\cos \varphi = a/R$, $\sin \varphi = b/R$ koşullarını sağlar. Bunu kosinüs için toplam formülü gösterir. Bütün çözümlerin periyodu $2\pi$'dir. $m$ kütleli ve $\kappa$ sertlikli bir yay için $my'' + \kappa y = 0$ denkleminin çözümleri, $\omega = \sqrt{\kappa/m}$ olmak üzere $a\cos \omega x + b \sin \omega x$ biçimindedir (@exr:ode-oscillator), bu yüzden periyot $2\pi\sqrt{m/\kappa}$ olur. Daha ağır bir kütle daha yavaş, daha sert bir yay daha hızlı salınır.

::: check chk:ode-oscillator
1. $y(0) = 2$, $y'(0) = -1$ olmak üzere $y'' + y = 0$ denklemini çözün.
2. $\cos x + \sin x$ ifadesini $R \cos(x - \varphi)$ biçiminde yazın.
3. $\sin 2x$ fonksiyonunun $y'' + y = 0$ denklemini çözmediğini gösterin. $y'' + cy = 0$ biçimindeki hangi denklemi çözer?
:::

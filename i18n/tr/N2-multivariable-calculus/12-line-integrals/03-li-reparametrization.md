---
title: Parametreyi değiştirmek
source: content/N2-multivariable-calculus/12-line-integrals/03-li-reparametrization.md
source_hash: "88001cbf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğri bir dönüşümdür, ama çoğu problemde bizi ilgilendiren, eğrinin çizdiği yol ve gittiği yöndür. $0 \le t \le 2\pi$ için $(\cos t, \sin t)$ çemberi ile $0 \le u \le \pi$ için $(\cos 2u, \sin 2u)$ çemberi aynı yolu aynı yönde, farklı hızlarda çizer. Bu kısım, bir eğrisel integralin hızı görmediğini gösterir. Yönü ise yalnızca bir işaret olarak görür.

## Yeniden parametrizasyon

@def:reparametrization tanımını hatırlayın: $\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ eğrisinin bir yeniden parametrizasyonu, $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$ eğrisidir. Burada $\varphi \colon [c, d] \to [a, b]$, $C^1$ sınıfından bir birebir örten dönüşümdür ve her $u$ için $\varphi'(u) \ne 0$ olur. $\varphi'$ sürekli olduğundan ve hiçbir yerde 0 olmadığından, $[c, d]$ üzerinde tek bir işareti vardır.

- $\varphi' > 0$ ise $\varphi$ artandır, $\varphi(c) = a$ ve $\varphi(d) = b$ olur. $\varphi$ yönü korur deriz.
- $\varphi' < 0$ ise $\varphi$ azalandır, $\varphi(c) = b$ ve $\varphi(d) = a$ olur. $\varphi$ yönü ters çevirir deriz.

@sec:li-integrals içindeki ters eğri $-\boldsymbol{\gamma}$, $\varphi(t) = a + b - t$ ile elde edilen yeniden parametrizasyondur ve yönü ters çevirir. Parçalı pürüzsüz bir eğri için $\varphi$, $\boldsymbol{\delta}$'nın bölüntü noktalarını $\boldsymbol{\gamma}$'nın bölüntü noktalarına götürür ve $\boldsymbol{\delta}$ yine parçalı pürüzsüzdür.

::: theorem thm:line-integral-reparametrization (Eğrisel integraller ve yeniden parametrizasyon)
$\boldsymbol{\gamma} \colon [a, b] \to \mathbb{R}^n$ parçalı pürüzsüz olsun, $\boldsymbol{\delta} = \boldsymbol{\gamma} \circ \varphi$ bir yeniden parametrizasyon olsun ve $\mathbf{F}$ ile $f$, izi içeren bir açık küme üzerinde sürekli olsun.

1. $\varphi$ yönü koruyorsa $\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ olur.
2. $\varphi$ yönü ters çeviriyorsa $\int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ olur. Özel olarak $\int_{-\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = -\int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ olur.
3. Her iki durumda da $\int_{\boldsymbol{\delta}} f \, ds = \int_{\boldsymbol{\gamma}} f \, ds$ olur.
:::

::: proof
Teoremi tek bir pürüzsüz parça için ispatlamak ve sonra parçaları toplamak yeter. O hâlde $\boldsymbol{\gamma}$, $[a, b]$ üzerinde $C^1$ sınıfından olsun. Zincir kuralına göre $\boldsymbol{\delta}'(u) = \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u)$ olur, dolayısıyla
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_c^d \mathbf{F}(\boldsymbol{\gamma}(\varphi(u))) \cdot \boldsymbol{\gamma}'(\varphi(u)) \, \varphi'(u) \, du . $$
$g(t) = \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t)$ olsun; bu, $[a, b]$ üzerinde sürekli bir fonksiyondur. İntegral $\int_c^d g(\varphi(u)) \, \varphi'(u) \, du$ olur ve değişken değiştirme kuralı (@thm:substitution) gereğince $\int_{\varphi(c)}^{\varphi(d)} g(t) \, dt$ değerine eşittir.

$\varphi$ yönü koruyorsa sınırlar $a$ ve $b$ olur ve $\int_a^b g(t) \, dt = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ bulunur. $\varphi$ yönü ters çeviriyorsa sınırlar $b$ ve $a$ olur ve $\int_b^a g(t) \, dt = -\int_a^b g(t) \, dt$ bulunur. Bu, 1. ve 2. maddeleri ispatlar.

Üçüncü madde için integrand, $\varphi'$ türevinin mutlak değerini içeren $f(\boldsymbol{\gamma}(\varphi(u))) \, \lVert \boldsymbol{\gamma}'(\varphi(u)) \rVert \, |\varphi'(u)|$ ifadesidir. $\varphi' > 0$ ise değişken değiştirme $\int_a^b f(\boldsymbol{\gamma}(t)) \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ verir. $\varphi' < 0$ ise $|\varphi'| = -\varphi'$ olur ve değişken değiştirme, aynı fonksiyonun $-\int_b^a$ değerini verir; bu da yine $\int_a^b$ değeridir.
:::

::: lean thm:line-integral-reparametrization
:::

Demek ki bir vektör alanının eğrisel integrali izin yanı sıra bir yöne de bağlıdır. Bu yöne eğrinin yönlendirmesi diyoruz. Bir fonksiyonun eğrisel integrali ise yalnızca ize bağlıdır. @fig:li-reversal nedenini gösteriyor. Yön değişince her hız vektörü ters döner ve her $\mathbf{F} \cdot \boldsymbol{\gamma}'$ iç çarpımı işaret değiştirir, ama $\lVert \boldsymbol{\gamma}' \rVert$ hızı aynı kalır.

::: figure fig:li-reversal {fig=n2-reversal width=0.85}
Birim çemberin iki yönde dolaşılan üst yarısı boyunca $\mathbf{F}(x, y) = (-y, x)$ dönme alanı. Üç noktada hız (kısa, siyah) ve alan (uzun, renkli) eğriden başlar. Solda eğri $(1, 0)$ noktasından $(-1, 0)$ noktasına saat yönünün tersine gider, her hız $\mathbf{F}$ ile aynı yönü gösterir ve eğrisel integral $\pi$ olur. Sağda aynı yarım çember saat yönünde dolaşılır, her hız $\mathbf{F}$'nin ters yönünü gösterir ve eğrisel integral $-\pi$ olur.
:::

::: example ex:li-speed-free (Hız önemli değildir)
$\mathbf{F}(x, y) = (-y, x)$ olsun ve $0 \le u \le \sqrt{\pi}$ için $\boldsymbol{\delta}(u) = (\cos u^2, \sin u^2)$ olsun. Bu eğri üst yarım çember boyunca $2u$ hızıyla gider: başta yavaş, sonda hızlı. O zaman $\boldsymbol{\delta}'(u) = 2u(-\sin u^2, \cos u^2)$ ve $\mathbf{F}(\boldsymbol{\delta}(u)) \cdot \boldsymbol{\delta}'(u) = 2u$ olur, dolayısıyla şu bulunur:
$$ \int_{\boldsymbol{\delta}} \mathbf{F} \cdot d\mathbf{r} = \int_0^{\sqrt{\pi}} 2u \, du = \pi , $$
bu da @fig:li-reversal içindeki $0 \le t \le \pi$ için $(\cos t, \sin t)$ eğrisinin değeriyle aynıdır.
:::

## Yönlendirilmiş yollar ve toplamlar

@thm:line-integral-reparametrization nedeniyle bir eğriyi izi ve yönüyle verebiliriz ve bir parametrenin adını vermemiz gerekmez. “$\mathbf{p}$ noktasından $\mathbf{q}$ noktasına giden doğru parçası”, o yöndeki herhangi bir parametrizasyon demektir. Biz $0 \le t \le 1$ için $\boldsymbol{\gamma}(t) = \mathbf{p} + t(\mathbf{q} - \mathbf{p})$ parametrizasyonunu kullanırız. “Birim çember, saat yönünün tersine”, $0 \le t \le 2\pi$ için $(\cos t, \sin t)$ demektir ya da aynı yönde çemberin çevresinde bir kez dolanan herhangi bir parametrizasyon demektir. Kapalı bir eğri için eğrinin kapalı olduğunu göstermek amacıyla bazen $\oint_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r}$ yazarız.

@prop:li-rules ile, parçalardan oluşan bir yol boyunca integral, her biri kendi yönüyle parçalar boyunca alınan integrallerin toplamıdır. Bir parça boyunca gidip sonra aynı parça boyunca geri dönen bir yol, teoremin 2. maddesi gereğince hiçbir şey eklemez.

::: example ex:li-square (Bir karenin çevresinde)
$\boldsymbol{\gamma}$, $[0, 1]^2$ karesinin sınırı boyunca saat yönünün tersine dolaşsın ve $\mathbf{F}(x, y) = (-y, x)$ olsun. Dört kenar ve integralleri şöyledir.

- Alt kenar, $0 \le t \le 1$ için $(t, 0)$: $\mathbf{F} = (0, t)$ ve $\boldsymbol{\gamma}' = (1, 0)$ olur, dolayısıyla integral 0'dır.
- Sağ kenar, $0 \le t \le 1$ için $(1, t)$: $\mathbf{F} = (-t, 1)$ ve $\boldsymbol{\gamma}' = (0, 1)$ olur, dolayısıyla integral 1'dir.
- Üst kenar, $(1, 1)$ noktasından $(0, 1)$ noktasına; bu, $0 \le t \le 1$ için $(t, 1)$ eğrisinin ters eğrisidir. $(t, 1)$ üzerinde $\mathbf{F} = (-1, t)$ ve hız $(1, 0)$ olur, dolayısıyla integral $-1$'dir; üst kenarda ise $+1$'dir.
- Sol kenar, $(0, 1)$ noktasından $(0, 0)$ noktasına, yani $(0, t)$ eğrisinin ters eğrisi. $(0, t)$ üzerinde $\mathbf{F} = (-t, 0)$ ve hız $(0, 1)$ olur, dolayısıyla integral 0'dır.

Toplam 2'dir ve bu, karenin alanının iki katıdır. @sec:li-winding ve sonraki bölüm bunu açıklar.
:::

::: pitfall pit:li-not-reparametrization
İzi aynı olan iki eğri her zaman birbirinin yeniden parametrizasyonu değildir. $0 \le t \le 4\pi$ için $(\cos t, \sin t)$ eğrisi çemberin çevresinde iki kez dolanır ve $(-y, x)$ alanının bu eğri boyunca eğrisel integrali $2\pi$ değil, $4\pi$'dir. $[0, 2\pi]$ aralığından $[0, 4\pi]$ aralığına giden $t \mapsto 2t$ dönüşümü iki eğriyi eşit yapmaz. “İntegral yalnızca ize ve yöne bağlıdır” kuralı, izi boyunca bir kez dolaşan eğriler içindir.
:::

::: check chk:li-reparametrization
1. $\boldsymbol{\gamma}$, $(0, 0)$ noktasından $(1, 1)$ noktasına giden doğru parçası olsun ve $\mathbf{F}(x, y) = (y^2, x)$ olsun. $(1, 1)$ noktasından $(0, 0)$ noktasına giden doğru parçası boyunca eğrisel integrali bulmak için @ex:li-two-paths kullanın.
2. $f(x, y) = x^2$ fonksiyonunun yay uzunluğuna göre eğrisel integrali, $(1, 0)$ noktasından $(0, 1)$ noktasına giden doğru parçası boyunca, $(0, 1)$ noktasından $(1, 0)$ noktasına giden doğru parçası boyunca alınanla aynı mıdır?
3. $\boldsymbol{\gamma}$ kapalı bir eğri olsun. Aynı kapalı eğri üzerinde, aynı yönle, farklı bir başlangıç noktası aynı eğrisel integrali verir. Neden?
:::

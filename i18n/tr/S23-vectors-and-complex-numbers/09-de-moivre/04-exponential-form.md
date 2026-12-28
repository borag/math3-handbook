---
title: Üstel biçim
source: content/S23-vectors-and-complex-numbers/09-de-moivre/04-exponential-form.md
source_hash: "63968da1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\cos\theta + i\sin\theta$ sayısı bu bölümün her formülünde karşımıza çıkar. Kuralları kuvvetlerin kurallarına benzer: çarpım açıları toplar, $n$. kuvvet ise açıyı $n$ ile çarpar. Gerçek bir $a > 0$ tabanı için de aynı kurallar geçerlidir: $a^x a^y = a^{x + y}$ ve $(a^x)^n = a^{nx}$. Bu durum, $\cos\theta + i\sin\theta$ sayısını üssü $i\theta$ olan bir kuvvet olarak yazmayı akla getirir.

## Tanım

::: definition def:moivre-exp-i-theta ($e^{i\theta}$ sayısı)
$\theta$ gerçek bir sayı olsun. Şu tanımı yaparız:
$$ e^{i\theta} = \cos\theta + i\sin\theta. $$ {#eq:moivre-euler}
$r > 0$ ve $\theta$ gerçek olmak üzere $z = re^{i\theta}$ biçiminde yazılan sıfırdan farklı bir karmaşık sayı **üstel biçim**dedir.
:::

::: lean def:moivre-exp-i-theta
:::

Üstel biçim, kutupsal biçimin daha kısa bir adla yazılmış hâlidir. Yani $r = |z|$ ve $\theta$, $z$'nin bir argümanıdır. $e^{i\theta}$ sayısının kendisi, birim çember üzerinde $\theta$ açısındaki noktadır (@fig:moivre-unit-circle-exp). Burada @eq:moivre-euler bir tanımdır. $e$ sayısının $i\theta$ kuvvetini hesaplamadık, çünkü karmaşık üslü bir kuvvet için henüz bir anlamımız yok. Bu seçimin bazı nedenleri kısmın sonundadır.

::: figure fig:moivre-unit-circle-exp {fig=s23-moivre-unit-circle-exp width=0.55}
$\theta = 55^\circ$ için birim çember üzerindeki $e^{i\theta}$ noktası; dik kenarları $\cos\theta$ ve $\sin\theta$'dır. Gerçek eksene göre yansıması $e^{-i\theta}$'dır.
:::

Bazı değerler: $e^{i \cdot 0} = 1$, $e^{i\pi/2} = i$, $e^{i\pi} = -1$ ve $e^{2\pi i} = 1$. $e^{i\pi} + 1 = 0$ eşitliği $0$, $1$, $i$, $\pi$ ve $e$ sayılarını bir arada içerir.

## Üstel biçimin kuralları

::: proposition prop:moivre-exp-rules ($e^{i\theta}$ için kurallar)
$\alpha$, $\beta$, $\theta$ gerçek sayılar ve $n$ herhangi bir tam sayı olmak üzere:

1. $e^{i\alpha} e^{i\beta} = e^{i(\alpha + \beta)}$;
2. $|e^{i\theta}| = 1$ ve $\dfrac{1}{e^{i\theta}} = e^{-i\theta} = \overline{e^{i\theta}}$;
3. $(e^{i\theta})^n = e^{in\theta}$;
4. ancak ve ancak bir $k$ tam sayısı için $\alpha - \beta = 2\pi k$ ise $e^{i\alpha} = e^{i\beta}$ olur.
:::

::: proof
Kural 1, modülü $1$ olan iki sayı için @thm:polar-product teoremidir. Kural 2 için $|e^{i\theta}|^2 = \cos^2\theta + \sin^2\theta = 1$ ve $e^{-i\theta} = \cos\theta - i\sin\theta$ eşleniktir. Kural 1 gereğince $e^{i\theta} e^{-i\theta} = e^{0} = 1$. Kural 3, @thm:moivre-formula teoremidir. Kural 4, modülü $1$ olan iki sayı için @prop:polar-equal önermesidir.
:::

::: lean prop:moivre-exp-rules
:::

Bu kurallarla üstel biçimde, gerçek sayıların kuvvetlerinde olduğu gibi hesap yaparız:
$$ re^{i\alpha} \cdot se^{i\beta} = rs\, e^{i(\alpha + \beta)}, \qquad \frac{re^{i\alpha}}{se^{i\beta}} = \frac{r}{s} e^{i(\alpha - \beta)}, \qquad (re^{i\theta})^n = r^n e^{in\theta}. $$

::: example ex:moivre-exp-compute
$1 + i = \sqrt{2}e^{i\pi/4}$ olduğundan $(1 + i)^{20} = 2^{10} e^{5\pi i} = 1024 e^{i\pi} = -1024$ olur, bölümün başındaki gibi. Ayrıca $-2 + 2i = 2\sqrt{2}\, e^{3\pi i/4}$ ve $2e^{i\pi/3} \cdot 3e^{i\pi/6} = 6e^{i\pi/2} = 6i$.
:::

$e^{i\theta}$ ve $e^{-i\theta}$ sayılarını toplar ve çıkarırsak $n = 1$ için @prop:moivre-z-plus-inverse önermesini yeni bir biçimde elde ederiz:
$$ \cos\theta = \frac{e^{i\theta} + e^{-i\theta}}{2}, \qquad \sin\theta = \frac{e^{i\theta} - e^{-i\theta}}{2i}. $$ {#eq:moivre-cos-sin-exp}

::: pitfall pit:moivre-exp-equal (Eşit kuvvetler, farklı açılar)
$e^{i\alpha} = e^{i\beta}$ eşitliğinden $\alpha = \beta$ sonucunu çıkaramayız. Örneğin $e^{0} = e^{2\pi i} = 1$. Gerçek sayılarda $e^x = e^y$ eşitliği $x = y$ verir, ama bu $e^{i\theta}$ için yanlıştır. @prop:moivre-exp-rules önermesindeki kural 4 doğru sonucu verir: bir $k$ tam sayısı için $\alpha = \beta + 2\pi k$. $e^{3i\theta} = e^{i\pi/2}$ gibi bir denklemi çözerken $2\pi k$ terimini her zaman yazın.
:::

## Neden $e$ harfi

@eq:moivre-euler tanımı, $e^{x}$ gerçek fonksiyonunun iki özelliğiyle uyumludur.

::: remark rem:moivre-euler-limit (Bir limit)
Gerçek $x$ için $n$ büyüdükçe $(1 + x/n)^n$, $e^x$'e yaklaşır. Aynısını $x = i\theta$ ile deneyin. $1 + i\theta/n$ sayısının modülü $\sqrt{1 + \theta^2/n^2}$'dir ve bu $1$'e yakındır, argümanı ise $\theta/n$'e yakındır. @thm:moivre-formula gereğince $(1 + i\theta/n)^n$ sayısının modülü $1$'e, argümanı $\theta$'ya yakındır. Yani sayı $\cos\theta + i\sin\theta$'ya yaklaşır (@fig:moivre-euler-limit).
:::

::: figure fig:moivre-euler-limit {fig=s23-moivre-euler-limit width=0.95}
$w = 1 + i\pi/n$ sayısının kuvvetleri, $1$'den $w^n$'ye sırayla birleştirilmiş. (a) $n = 4$. (b) $n = 16$. (c) $n = 64$. $n$ büyüdükçe $w^n$, $-1 = e^{i\pi}$'ye yaklaşır ve yol, birim çemberin üst yarısına yaklaşır.
:::

::: remark rem:moivre-derivative (Bir türev)
Gerçek $k$ için $e^{kt}$ fonksiyonunun türevi $ke^{kt}$'dir. Şimdi $f(t) = e^{it} = \cos t + i\sin t$ alın ve gerçek kısmın ile sanal kısmın türevini alın:
$$ f'(t) = -\sin t + i\cos t = i(\cos t + i\sin t) = ie^{it}. $$
Yani kural $k = i$ için de geçerlidir. Bir hareket olarak $e^{it}$ birim çember üzerinde döner ve hızı $ie^{it}$, konumun bir dik açı kadar döndürülmüş hâlidir (@fig:moivre-velocity).
:::

::: figure fig:moivre-velocity {fig=s23-moivre-velocity width=0.5}
$e^{it}$ noktası birim çember üzerinde $ie^{it}$ hızıyla hareket eder. Hız, konumun çeyrek dönüş kadar döndürülmüş hâlidir, bu yüzden çembere teğettir ve uzunluğu $1$'dir.
:::

Üniversite kitapları $e^{w}$ sayısını her karmaşık $w$ için bir kuvvet serisiyle tanımlar, sonra @eq:moivre-euler eşitliğini bir teorem olarak ispatlar. Mathlib de aynısını yapar. `Complex.exp_mul_I` teoremi $e^{x i} = \cos x + i\sin x$ eşitliğini söyler.

::: check chk:moivre-exp
1. $-3i$ ve $1 - \sqrt{3}i$ sayılarını üstel biçimde yazın.
2. $\left(e^{i\pi/12}\right)^{8}$ sayısını hesaplayın ve $a + bi$ biçiminde yazın.
3. $e^{3i\theta} = i$ eşitliğini sağlayan bütün gerçek $\theta$ sayılarını bulun.
:::

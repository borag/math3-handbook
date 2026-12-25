---
title: "Gizli bir simetri"
source: content/C8-classical-mechanics/05-symmetry-noether/08-symn-hidden.md
source_hash: "0c3d9d24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kepler probleminin simetri grubu $SO(3)$'tür ve momentum dönüşümü $\mathbf{M}$'yi verir. Zaman $E$'yi verir. Bölüm 1 bir sabit daha buldu: $\mathbf{A} = \mathbf{x}' \times \mathbf{M} - k\mathbf{x}/\lvert\mathbf{x}\rvert$ Runge-Lenz vektörü (@def:nwtn-runge-lenz, @thm:nwtn-runge-lenz). Bu hangi simetriden gelir?

## Uzayın hiçbir dönüşümü onu vermez

::: proposition prop:symn-not-from-space (Runge-Lenz vektörü uzayın bir Noether integrali değildir)
$k > 0$ ile, $Q = \mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde $L = \frac12m\lvert\mathbf{v}\rvert^2 + k/\lvert\mathbf{x}\rvert$ olsun ve $\mathbf{w} \ne \mathbf{0}$ olsun. $TQ$ üzerinde $\mathbf{A} \cdot \mathbf{w} = I_X - f$ olacak biçimde, $Q$ üzerinde pürüzsüz bir $X$ vektör alanı ve pürüzsüz bir $f$ fonksiyonu yoktur.
:::

::: proof
Burada $I_X - f = m\mathbf{v} \cdot X(\mathbf{x}) - f(\mathbf{x})$'tir. Sabit tutulan $\mathbf{x}$ için bu, $\mathbf{v}$'ye göre derecesi en çok $1$ olan bir polinomdur. İki katlı vektörel çarpım kuralı gereğince
$$ \mathbf{A} \cdot \mathbf{w} = m\bigl( \lvert\mathbf{v}\rvert^2(\mathbf{x} \cdot \mathbf{w}) - (\mathbf{x} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{w}) \bigr) - \frac{k\,\mathbf{x} \cdot \mathbf{w}}{\lvert\mathbf{x}\rvert} . $$ {#eq:symn-a-quadratic}
$\mathbf{x} = \mathbf{w}$ koyun ve $\mathbf{w}$'ye ortogonal bir $\mathbf{n}$ birim vektörüyle $\mathbf{v} = s\mathbf{n}$ olsun. Sağ taraf $ms^2\lvert\mathbf{w}\rvert^2 - k\lvert\mathbf{w}\rvert$'dir ve bunun $s$'ye göre derecesi $2$'dir. Demek ki iki fonksiyon farklıdır.
:::

::: lean prop:symn-not-from-space
:::

Önermedeki $f$ fonksiyonu, @prop:symn-up-to-derivative önermesindeki gibi, $L$'yi bir zaman türevi farkıyla koruyan alanları da kapsar. Orada $X$ ve $f$, $t$'ye de bağlı olabilir ve aynı ispat sabit tutulan her anda geçerlidir. Önerme yalnızca $Q$ üzerindeki alanlardan söz eder. $\mathbf{A}$'nın simetrisi konumlarla hız vektörlerini karıştırır ve Bölüm 7 bunun araçlarını kurar. Bölüm 8, $\mathbf{M}$ ile $\mathbf{A}$'nın, daha büyük bir grubun üreteçleri gibi, Poisson parantezi altında kapandığını gösterir.

## Tek bir enerjinin yörüngeleri

Gizli simetrinin etkisini bu araçlar olmadan görebiliriz. Uzayın bir dönmesi bir yörüngenin biçimini korur. Kepler probleminde farklı biçimdeki yörüngeler de birbirine aittir.

::: proposition prop:symn-same-axis (Tek bir enerjinin yörüngeleri)
Kepler probleminin, $\mathbf{M} \ne \mathbf{0}$ olan ve $E < 0$ enerjisi sabit tutulan hareketlerini ele alın. Bütün yörüngelerinin $a = -k/(2E)$ yarı asal ekseni aynıdır ve periyodu aynıdır. Her $0 \le e < 1$ dış merkezliği ortaya çıkar. $\mathbf{D} = \sqrt{m/(-2E)}\,\mathbf{A}$ için
$$ \mathbf{M} \cdot \mathbf{D} = 0 , \qquad \lvert\mathbf{M}\rvert^2 + \lvert\mathbf{D}\rvert^2 = \frac{mk^2}{-2E} . $$ {#eq:symn-spheres}
:::

::: proof
Eksen @thm:nwtn-kepler-orbit içinde verilmiştir ve @prop:nwtn-third-law içindeki $2\pi\sqrt{ma^3/k}$ periyodu yalnızca $a$'ya bağlıdır. $0 \le e < 1$ için, $r = a(1 - e)$ uzaklığında, $\mathbf{x}$'e ortogonal ve $\frac12mv^2 = E + k/r$ olan bir hız vektörüyle başlamak olanaklıdır, çünkü $E + k/r = \frac{k(1 + e)}{2a(1 - e)} > 0$'dır. O zaman $M^2 = m^2r^2v^2 = mka(1 - e^2)$'dir ve @eq:nwtn-p-e, $e$ dış merkezliğini verir. @thm:nwtn-runge-lenz gereğince $\mathbf{A}$ ve $\mathbf{M}$ vektörleri ortogonaldir. @cor:nwtn-orbit-from-a ve @eq:nwtn-p-e gereğince $\lvert\mathbf{A}\rvert^2 = k^2e^2 = k^2 + 2E\lvert\mathbf{M}\rvert^2/m$'dir. Bunu $m/(-2E)$ ile çarpın.
:::

::: lean prop:symn-same-axis
:::

Böyle bir yörüngeler ailesi @fig:symn-same-axis içindedir.

::: figure fig:symn-same-axis {fig=c8-symn-same-axis width=0.8}
$m = k = 1$ için, aynı güneşin çevresinde, enerjisi $-0.28$ olan dört Kepler yörüngesi. Dış merkezlikleri $0$, $0.272$, $0.44$ ve $0.72$'dir. Hepsinin yarı asal ekseni $1.785714$ ve periyodu $14.993321$'dir.
:::

@eq:symn-spheres gereğince $\mathbf{M} + \mathbf{D}$ ve $\mathbf{M} - \mathbf{D}$ vektörlerinin uzunluğu aynıdır ve yalnızca $E$'ye bağlıdır. Uzayın dönmeleri iki vektörü birlikte döndürür. Onları ayrı ayrı döndüren bir simetri, bir yörüngenin biçimini değiştirir ve enerjisini korur. Bu resim, dört boyutlu bir uzayın dönmeler grubuna aittir.

::: check chk:symn-hidden
1. $\mathbf{M} \cdot \mathbf{w}$, $\mathbf{v}$'ye göre derecesi $1$ olan bir polinom mudur? $Q$ üzerindeki hangi alan onu verir?
2. İki uydu aynı noktadan aynı hızla, farklı yönlerde geçiyor ve elipsler üzerinde kalıyor. Oraya aynı süreden sonra mı dönerler?
3. Örnek yörünge için $\lvert\mathbf{M}\rvert^2$'yi, $\lvert\mathbf{D}\rvert^2$'yi hesaplayın ve @eq:symn-spheres eşitliklerini kontrol edin.
:::

---
title: Bir logaritmanın sıçraması
source: content/N24-integral-equations/06-cauchy-plemelj/01-plem-opening.md
source_hash: "41e76232"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek eksen üzerinde $-1$'den 1'e giden doğru parçasını ve bunun üzerinde olmayan bir $z$ noktasını alın. $\tau \mapsto \frac{1}{\tau - z}$ fonksiyonu doğru parçası üzerinde süreklidir, dolayısıyla şu integral
$$ \Phi(z) = \frac{1}{2\pi i} \int_{-1}^1 \frac{d\tau}{\tau - z} $$ {#eq:plem-segment}
vardır. @prop:cif-integral-holomorphic gereğince bu, $z$'nin doğru parçası üzerinde olmayan noktalarda holomorf bir fonksiyonudur. $z$, doğru parçasının içindeki bir $x$ noktasına yaklaşınca ne olur?

İntegrali hesaplayabiliriz. $y \ne 0$ ile $z = x + iy$ olsun. Gerçek $\tau$ için $\tau - z$ sayısı bir yarı düzlemde kalır, dolayısıyla $\tau - z$'nin esas logaritması bir ilkeldir. Buradan
$$ \Phi(z) = \frac{1}{2\pi i} \big( \operatorname{Log}(1 - z) - \operatorname{Log}(-1 - z) \big) = \frac{1}{2\pi i} \log \frac{z - 1}{z + 1} . $$ {#eq:plem-log}
Sağdaki logaritma, $z \to \infty$ iken 0'a yakınsayan logaritmadır. Sanal kısmı, doğru parçasının $z$'den görüldüğü, işaretli açıdır. Doğru parçasının üstündeki $z$ için pozitif, altındaki $z$ için negatiftir (@fig:plem-cut).

::: example ex:plem-log (Doğru parçasının üstünde ve altında)
$x = 0.5$ ve $z = x \pm i\varepsilon$ olsun. @eq:plem-log formülü bu tablonun sayılarını verir ve @eq:plem-segment integralini hesaplayan bir program aynı sayıları verir.

| $\varepsilon$ | $\Phi(x + i\varepsilon)$ | $\Phi(x - i\varepsilon)$ | fark |
| --- | --- | --- | --- |
| 0.1 | $0.45799 + 0.17208 i$ | $-0.45799 + 0.17208 i$ | 0.91598 |
| 0.01 | $0.49576 + 0.17482 i$ | $-0.49576 + 0.17482 i$ | 0.99151 |
| 0.001 | $0.49958 + 0.17485 i$ | $-0.49958 + 0.17485 i$ | 0.99915 |

İki sütunun da bir limiti vardır ve limitler farklıdır. $\varepsilon \to 0$ iken doğru parçasının $x + i\varepsilon$'dan görüldüğü açı $\pi$'ye yakınsar. $\frac{z - 1}{z + 1}$'in modülü $\frac{1 - x}{1 + x}$'e yakınsar. Demek ki limitler şunlardır:
$$ \Phi^+(x) = \frac12 + \frac{1}{2\pi i} \log \frac{1 - x}{1 + x} , \qquad \Phi^-(x) = -\frac12 + \frac{1}{2\pi i} \log \frac{1 - x}{1 + x} . $$ {#eq:plem-log-limits}
$x = 0.5$ için bu $\pm 0.5 + 0.17485 i$'dir.
:::

::: figure fig:plem-cut {fig=n24-plem-cut width=0.72}
Solda: $z = 0.5 + iy$ ve $-2 \le y \le 2$ için $\frac{z - 1}{z + 1}$'in argümanı. Bu doğrunun, doğru parçasını kestiği yerde argüman $2\pi$ kadar sıçrar. Sağda: doğru parçasının $z$'den görüldüğü açı.
:::

İki limitin farkı 1'dir. Bu, yoğunluğun değeridir: @eq:plem-segment içinde $\frac{1}{\tau - z}$'nin önünde 1 fonksiyonu durur. Bir $\varphi$ yoğunluğunun $\varphi(x)$ sıçramasını verdiğini göreceğiz.

İki limitin ortalaması nedir? $\frac{1}{2\pi i} \log \frac{1 - x}{1 + x}$'tir. Bunun, @eq:plem-segment integralinin $z = x$ için değeri olduğunu söylemek isteriz. Ama $\int_{-1}^1 \frac{d\tau}{\tau - x}$ yakınsamaz: $x$'in yakınında integrand iki tarafta da $\frac1u$ gibidir. Ne var ki $x - \varepsilon$'dan $x + \varepsilon$'a kadar olan aralığı dışarıda bırakırsak iki büyük parça birbirini götürür ve her küçük $\varepsilon$ için
$$ \int_{-1}^{x - \varepsilon} \frac{d\tau}{\tau - x} + \int_{x + \varepsilon}^1 \frac{d\tau}{\tau - x} = \log \frac{\varepsilon}{1 + x} + \log \frac{1 - x}{\varepsilon} = \log \frac{1 - x}{1 + x} $$ {#eq:plem-log-principal}
olur. Bu, @def:res-principal-value içindeki [[cauchy-principal-value|esas değer]]dir ve onun için $\operatorname{PV} \int$ yazarız. $x = 0.5$ için $-\log 3 = -1.0986$'dır.

::: pitfall pit:plem-unequal (İki taraf eşit kesilmelidir)
Simetrik aralık yerine $x - \varepsilon$'dan $x + 2\varepsilon$'a kadar olan aralığı dışarıda bırakın. O zaman @eq:plem-log-principal eşitliğine $-\log 2$ ek terimi gelir ve $x = 0.5$ için sonuç $-1.7918$ olur. Bu, her $\varepsilon$ için böyledir. Demek ki bir esas değer bir integralden fazlasıdır: nasıl kestiğimiz onun tanımının bir parçasıdır.
:::

Bu bölümün gösterimiyle, doğru parçası üzerinde $\varphi = 1$ ile, şunu bulduk:
$$ \Phi^\pm(x) = \pm \frac12 \varphi(x) + \frac{1}{2\pi i} \operatorname{PV} \int_{-1}^1 \frac{\varphi(\tau)}{\tau - x} \, d\tau . $$
Bunlar Sokhotski ve Plemelj'in formülleridir. Bu bölüm onları bir kapalı eğri üzerindeki $\varphi$ fonksiyonları için ispatlar ve onlardan sonuçlar çıkarır. Önce hangi $\varphi$ fonksiyonlarına izin verdiğimizi söylemeliyiz. @exr:plem-not-continuous alıştırmasının göstereceği gibi süreklilik yetmez.

::: check chk:plem-opening
1. @eq:plem-segment integrali için $\Phi^+(0)$ ve $\Phi^-(0)$'ı hesaplayın.
2. Gerçek bir $x > 1$ için $\Phi(x + i\varepsilon)$ ve $\Phi(x - i\varepsilon)$'un limitleri nedir?
3. @eq:plem-segment içinde $d\tau$ yerine $3 \, d\tau$ koyun. Sıçrama şimdi nedir?
:::

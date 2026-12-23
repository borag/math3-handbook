---
title: "Alıştırmalar"
source: content/C6-signal-processing/08-image-processing/exercises.md
source_hash: "4ab2212c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:imgp-mean {level=1}
$3 \times 3$ pikselin ortalamasını şu görüntüye uygulayın:
$$ \begin{pmatrix} 0 & 0 & 9 & 9 \\ 0 & 0 & 9 & 9 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \end{pmatrix} $$
Dışarıda en yakın pikseli alın. Önce satırlar, sonra sütunlar boyunca olmak üzere iki geçiş kullanın.
:::

::: exercise exr:imgp-median-rows {level=1}
Bir görüntünün satırları $(1, 1, 5, 5)$, $(1, 9, 5, 5)$ ve $(1, 1, 5, 5)$'tir. Ortadaki satırın iki iç pikseli için $3 \times 3$ penceresinin ortancasını hesaplayın. Aynı pencerelerin ortalamasını da hesaplayın.
:::

::: exercise exr:imgp-binomial {level=1}
Satırları $(1, 2, 1)$, $(2, 4, 2)$, $(1, 2, 1)$ olan maske ayrılabilir midir? Sabit görüntüleri koruması için onu hangi sayıya bölmelisiniz?
:::

::: exercise exr:imgp-separable {level=2}
@prop:imgp-separable önermesini ispatlayın. İkinci kısmın, iki geçişte de dışarıda en yakın piksel alınınca, sınırda da geçerli olduğunu gösterin.
:::

::: exercise exr:imgp-ramp {level=2}
$f[i, j] = \alpha j + \beta i + \gamma$ olsun. @eq:imgp-sobel maskelerinin bir iç pikseldeki iki çıktısını da hesaplayın. Birinci maske ilk sütunda ne verir?
:::

::: exercise exr:imgp-equalization {level=2}
@prop:imgp-equalization önermesinin 2. maddesini ispatlayın. Payın $t$'den küçük olduğu bir görüntü ve bir $t$ verin.
:::

::: exercise exr:imgp-median {level=2}
@prop:imgp-median önermesini ispatlayın. Pencerenin piksel sayısı çift olduğunda ve ortadaki iki değerin küçük olanı alındığında, azalmayan bir fonksiyon yerine azalan bir fonksiyon için 1. maddenin doğru olmadığını bir örnekle gösterin.
:::

::: exercise exr:imgp-square {level=2}
$f$, $|x_1| \le \frac12$, $|x_2| \le \frac12$ karesinde $1$, dışında $0$ olsun. $0^\circ$ ve $45^\circ$ açılarındaki izdüşümleri hesaplayın. İkisinin de integralinin aynı olduğunu kontrol edin.
:::

::: exercise exr:imgp-two-pixels {level=2}
$X = (X_1, X_2)$'nin kovaryans matrisinin satırları, $0 < \rho < 1$ olmak üzere, $(1, \rho)$ ve $(\rho, 1)$ olsun. Karhunen-Loève dönüşümünü ve kodlama kazancını bulun. Onu $N = 2$ için kosinüslerle karşılaştırın ve $\rho = 0.95$ için kazancı dB olarak hesaplayın.
:::

::: exercise exr:imgp-ramp-kernel {level=2}
$K(s) = \int_{-1/(2d)}^{1/(2d)} |\sigma| \, e^{2\pi i s \sigma} \, d\sigma$ integralini $s = ld$ noktalarında hesaplayın ve @eq:imgp-ramp-kernel formülünü türetin.
:::

::: exercise exr:imgp-dct {level=3}
@prop:imgp-dct önermesini ispatlayın.
:::

::: exercise exr:imgp-gradient-norm {level=3}
$D$, @def:imgp-total-variation tanımındaki dönüşüm olsun.

1. Her $u$ görüntüsü için $\lVert Du \rVert^2 \le 8 \lVert u \rVert^2$ olduğunu gösterin.
2. $N \ge 2$ olmak üzere $N \times N$ piksellik görüntüler için en küçük sabiti @prop:imgp-dct önermesini kullanarak bulun.
:::

::: exercise exr:imgp-box {level=3}
$f$, $n_1$ tane sıfır, sonra $w$ tane $h > 0$ elemanı, sonra $n_2$ tane sıfırdan oluşan tek bir satır olsun. Küçük $\lambda > 0$ için @eq:imgp-rof probleminin çözümünü bulun ve $\lambda$'nın ne kadar küçük olması gerektiğini söyleyin. Onu $n_1 = n_2 = 4$, $w = 2$, $h = 3$ ve $\lambda = 1$ için hesaplayın.
:::

::: exercise exr:imgp-wiener {level=3}
@prop:imgp-wiener-deconvolution önermesini şu adımlarla ispatlayın.

1. $\mathbb{E} \, \overline{\hat f[k]} \, \hat f[k']$'nin iki farklı frekans için $0$, eşit frekanslar için $MN \, S_f[k]$ olduğunu gösterin.
2. $V$, $v$ ile evrişim olsun. Bütün $x, y$ pikselleri için $\mathbb{E} \, (Vg - f)[x] \, g[y] = 0$ olduğunu gösterin.
3. $\mathbb{E} \lVert Bg - f \rVert^2 = \mathbb{E} \lVert (B - V) g \rVert^2 + \mathbb{E} \lVert Vg - f \rVert^2$ olduğu sonucunu çıkarın ve ispatı bitirin.
:::

::: exercise exr:imgp-zero-crossings {level=4 source=marrhildreth1980}
Marr ve Hildreth kenarları $\Delta (G_s * f)$'nin sıfırlarında arar. Bir rapor yazın.

1. $\Delta G_s$'yi hesaplayın ve integralinin $0$ olduğunu gösterin.
2. Gradyan iki filtre gerektirdiği hâlde neden tek bir $\Delta G_s$ filtresi yeter? Bu filtre ayrılabilir midir?
3. Bir doğru boyunca bir basamak ve yarıçapı $R$ olan bir disk için sıfırları en büyük eğimle karşılaştırın. Disk için birbirlerinden ne kadar uzaktırlar?
4. $\Delta u$'nun bir sıfırı bir kenar olmayabilir. Bir boyutta bir örnek verin.
:::

::: exercise exr:imgp-scale-axioms {level=4 source=witkin1983}
Bir doğru üzerinde hangi özellikler Gauss fonksiyonunu zorunlu kılar? $k$, $\mathbb{R}$ üzerinde ortalaması $0$ ve varyansı $1$ olan bir olasılık yoğunluğu olsun ve $t > 0$ için $k_t(x) = \frac{1}{\sqrt t} k(\frac{x}{\sqrt t})$ olsun. Bütün $s, t > 0$ için $k_s * k_t = k_{s+t}$ olduğunu varsayalım.

1. $k$'nin standart normal dağılımın yoğunluğu olduğunu gösterin.
2. Varsayımlardan hangisi bütün genişliklere aynı biçimde davranıldığını, hangisi iki kez yumuşatmanın bir kez yumuşatmak olduğunu söyler?
3. Witkin'in makalesinde, ikinci türevin sıfırlarını bütün genişlikler boyunca nasıl izlediğini okuyun.
:::

::: exercise exr:imgp-compute {level=2 compute=true}
`examples/C6/imaging` içindeki `Phantom` elipslerinin izdüşümlerini $8$, $16$, $32$, $64$ ve $180$ açıda hesaplayın. Resmi @alg:imgp-back-projection ile $64 \times 64$ piksel üzerinde yeniden kurun ve ortalama karesel hatanın karekökünü yazdırın. Kaç açıdan sonra hatanın azalması neredeyse durur?
:::

::: exercise exr:imgp-lean {level=2 lean=true}
Lean'de, gerçek $x$ ve $y$ için $e^{-x^2} e^{-y^2} = e^{-(x^2 + y^2)}$ olduğunu ispatlayın. Bu, @thm:imgp-gaussian teoremine mi, yoksa karşıtına mı aittir?
:::

::: lean exr:imgp-lean
:::

## Konuşalım

- Bir arkadaşınıza, diski bulan programın neden önce resmi daha az keskin yaptığını açıklayın.
- Grubunuzla tartışın: bir metin sayfasının fotoğrafında gürültü vardır. Bu bölümün hangi filtrelerini denersiniz ve her biri ince çizgilere ne yapar?
- Birine, bir tarayıcının bir cismin içini nasıl gördüğünü öğretin. Bir fincanın ve bir kalemin üç yönden gölgelerini kullanın.
- Proje: gri tonlu bir fotoğraf çekin ve @alg:imgp-jpeg algoritmasının adımlarını, birkaç ölçek için, bütün bloklarında çalıştırın. $0$ olmayan katsayıların sayısını hataya karşı çizin.

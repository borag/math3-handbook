---
title: "Bir bulanıklığı geri almak"
source: content/C6-signal-processing/08-image-processing/05-imgp-deblurring.md
source_hash: "ef9d2c1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kamera, örtücüsü açıkken hareket eder ve her nokta bir satırda birkaç pikseli işaretler. Hareketi biliyorsak keskin resmi hesaplayabilir miyiz?

Cebir tam kalsın diye bu kısımda indisleri dairesel alıyoruz. Demek ki $i$, $M$ modülünde, $j$, $N$ modülünde alınır. $\omega_n$, $e^{-2\pi \mathrm{i}/n}$ sayısı olsun. Bir görüntünün DFT'si şudur:
$$ \hat f[k, l] = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} f[i, j] \, \omega_M^{ki} \, \omega_N^{lj} . $$ {#eq:imgp-dft}

::: definition def:imgp-blur (Bulanık bir görüntünün modeli)
Gürültülü ve bulanık bir görüntü şudur:
$$ g = h * f + w , \qquad (h * f)[i, j] = \sum_{k=0}^{M-1} \sum_{l=0}^{N-1} h[k, l] \, f[i - k, \, j - l] , $$ {#eq:imgp-blur}
burada $f$ keskin görüntü, $h$ bilinen gerçek bir maske, yani *bulanıklık*, $w$ ise gürültüdür. İndisler daireseldir.
:::

::: lean def:imgp-blur
:::

İki indiste de kullanılan evrişim teoremi (@thm:tgi-convolution) bunu $\hat g = \hat h \hat f + \hat w$ biçimine, her frekans için bir denkleme, çevirir. $g$ ve $h$'den $f$'yi bulma işine **ters evrişim** (deconvolution) denir. İlk fikir $\hat h$'ye bölmektir. Sonuç $\hat f + \hat w / \hat h$'dir. Standart sapması $\sigma$ olan beyaz gürültü için karesel hatasının ortalaması, piksel başına, şudur:
$$ \sigma^2 \cdot \frac{1}{MN} \sum_{k, l} \frac{1}{|\hat h[k, l]|^2} $$ {#eq:imgp-plain-error}
yeter ki hiçbir $\hat h[k, l]$ $0$ olmasın.

Örneğin $h$, $64$ sütunlu bir resimde, bir satırdaki $7$ pikselin ortalaması olsun. En küçük $|\hat h|$ $0.0164$'tür ve @eq:imgp-plain-error içindeki ortalamanın kökü $19.5$'tir. Demek ki hiç kimsenin görmediği $0.01$'lik gürültü $0.195$'lik gürültü olur.

## Wiener filtresi

@sec:fltr-wiener kısmındaki gibi görüntüyü ve gürültüyü ortalama davranışlarıyla betimliyoruz. $f$ ve $w$, ortalaması $0$ olan ve elemanlarının ikinci momentleri sonlu olan rastgele görüntüler olsun. $f$'nin kovaryansının yalnızca piksellerin farkına bağlı olduğunu,
$$ \mathbb{E} \, f[i, j] \, f[i + k, \, j + l] = r_f[k, l] \qquad \text{hepsi için: } i, j , $$ {#eq:imgp-stationary}
ve $r_w$ ile $w$ için de aynısını varsayalım. $f$'nin her elemanının $w$'nin her elemanıyla ilişkisiz olduğunu da varsayalım. $S_f = \hat r_f$ ve $S_w = \hat r_w$ dönüşümleri *güç spektrumlarıdır*. Gerçektirler ve en az $0$'dırlar, çünkü $\mathbb{E} |\hat f[k, l]|^2 = MN \, S_f[k, l]$'dir. Beyaz gürültü için $S_w = \sigma^2$'dir.

::: proposition prop:imgp-wiener-deconvolution (Wiener filtresiyle ters evrişim) {lean="none: the least mean error among linear maps needs the two-dimensional discrete Fourier transform of random images with the power spectra of the model, which Mathlib does not combine"}
Bu modelde her $k, l$ için $S_w[k, l] > 0$ olsun. Bütün $B \colon \mathbb{R}^{M \times N} \to \mathbb{R}^{M \times N}$ doğrusal dönüşümleri arasında $\mathbb{E} \lVert Bg - f \rVert^2$ ortalama hatası yalnız biri için en küçüktür; bu, şunu sağlayan $v$ maskesiyle evrişimdir:
$$ \hat v = \frac{\overline{\hat h} \, S_f}{|\hat h|^2 S_f + S_w} . $$ {#eq:imgp-wiener}
Piksel başına en küçük ortalama hata $\displaystyle \frac{1}{MN} \sum_{k, l} \frac{S_f S_w}{|\hat h|^2 S_f + S_w}$'dir.
:::

Fikir, [[orthogonal-projection|ortogonal izdüşümün]] fikridir. En iyi $Bg$, hatayı $g$'nin her elemanıyla ilişkisiz yapar. Bu koşul yine bir evrişimdir ve DFT onu frekans frekans çözer. Bunu @exr:imgp-wiener alıştırmasında yapacaksınız. $h = \delta$ için, yani bulanıklık yokken, $\hat v = \frac{S_f}{S_f + S_w}$, @sec:fltr-wiener kısmının filtresidir.

$|\hat h|^2 S_f$, $S_w$'den çok büyükse filtre yaklaşık olarak $\hat h$'ye böler. Çok küçükse görüntünün üzerindeki $\hat h \hat v$ çarpanı yaklaşık $0$'dır.

Spektrumlar üzerine hiçbir şey bilmediğimizi ve $S_w / S_f$ oranını bir $\lambda^2 > 0$ sabitine eşit aldığımızı varsayalım. O zaman
$$ \hat v = \frac{\overline{\hat h}}{|\hat h|^2 + \lambda^2} . $$ {#eq:imgp-tikhonov}
Bu, $f \mapsto h * f$ dönüşümünün $A$ matrisi için [[tikhonov-regularization|Tikhonov yöntemidir]] (@def:svdc-tikhonov). DFT, $A$'yı $\hat h[k, l]$ sayılarıyla köşegenleştirir, dolayısıyla tekil değerleri $|\hat h[k, l]|$'lerdir. $\hat h \hat v = \frac{|\hat h|^2}{|\hat h|^2 + \lambda^2}$ çarpanı @thm:svdc-filter içindeki çarpandır.

@fig:imgp-deblurring Wiener filtresini düz bölmeyle karşılaştırır.

::: figure fig:imgp-deblurring {fig=c6-imgp-deblurring width=0.95}
Soldan sağa: $64 \times 64$ piksellik bir test resmi, her satırda $7$ piksel üzerinden bulanıklaştırılmış ve $0.01$ gürültülü resim, $\hat h$'ye bölme ve Wiener filtresi.
:::

Test resminin değerleri $0$ ile $1$ arasındadır. Hata, bütün pikseller üzerinden karelerin ortalamasının köküdür. Bulanık resim için $0.120$, bölmeden sonra $0.196$'dır ve bu, öngörüye yakındır. Demek ki bölme resmi kötüleştirir.

Wiener filtresi için ortalamayı çıkarırız ve kovaryans için bir model alırız. Bu model, resmin $v_0$ varyansıyla, $(k, l)$'nin $64$ modülündeki bütün kopyaları üzerinden toplanan $v_0 \, 0.95^{|k| + |l|}$'dir. Hata $0.070$'e iner. Tikhonov yöntemi, $10^{-4}$'ten $10^{-1}$'e kadar yedi $\lambda^2$ değerinin en iyisiyle $0.072$ verir. Ama gürültüyü gideren doğrusal bir filtre yüksek frekansları da giderir. Demek ki keskin bir kenar yumuşar ya da yanında dalgalar oluşur. Sonraki kısım doğrusal filtreleri bırakır.

::: check chk:imgp-deblurring
1. Bir frekans için $\hat h[k, l] = 0$ olsun. @eq:imgp-wiener içindeki $\hat v[k, l]$ orada nedir ve bu neden akla uygundur?
2. Gürültü $0$'a yakınsarsa ve hiçbir $\hat h[k, l]$ $0$ değilse $\hat v$'ye ne olur?
3. Örnekte gürültü $0.01$'den $0.02$'ye çıkar. Düz bölmenin hatası nasıl değişir?
:::

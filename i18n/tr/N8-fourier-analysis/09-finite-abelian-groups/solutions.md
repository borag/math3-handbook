---
title: "Çözümler"
source: content/N8-fourier-analysis/09-finite-abelian-groups/solutions.md
source_hash: "1f847003"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fagr-examples
1. Yalın toplamlar $\sqrt4 \, X_k$, yani $10, -2 + 2i, -2, -2 - 2i$'dir. Ortalamalar $\frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2}$'dir.
2. Modülleri $1$'dir ve bir toplamı bir çarpıma dönüştürürler.
3. $1024^2 = 1\,048\,576$.
:::

::: answer chk:fagr-characters
1. $\chi(x)\chi(-x) = \chi(0) = 1$'dir, dolayısıyla $\chi(-x) = \chi(x)^{-1}$ olur. Modülü $1$ olan bir karmaşık sayının tersi, eşleniğidir.
2. @prop:fagr-product gereğince dokuz. Her değer 3. dereceden iki birim kökün çarpımıdır, dolayısıyla 3. dereceden bir birim köktür.
3. $\overline{\chi_2}\chi_5 = \chi_3$ aşikâr değildir, dolayısıyla ortalama $0$'dır.
:::

::: answer chk:fagr-fourier
1. Bunlar $H$'nin aşikâr karakterinin genişlemeleridir, dolayısıyla $\frac{24}{4} = 6$ tanedir.
2. $\hat\chi(\psi) = \langle \psi, \chi \rangle$, $\psi = \chi$ için $1$, bütün öbür $\psi$'ler için $0$'dır.
3. Bütün $f$'ler için $\hat f \hat g = \hat f$ gerekir, dolayısıyla her yerde $\hat g = 1$ ve $g = |G| \, \delta_0$ olur.
:::

::: answer chk:fagr-dirichlet
1. $\varphi(12) = 4$.
2. $n \equiv 4 \pmod 5$ için.
3. O zaman her $\chi$ için $\chi(a) = 0$'dır, dolayısıyla $n \equiv a$ olduğu hâlde sol taraf $0$'dır.
:::

::: answer chk:fagr-uses
1. Burada $c(1) = 1$ ve $c(0) = c(2) = 0$'dır, dolayısıyla $\lambda_k = e^{-2\pi i k/3}$, yani $1$, $e^{-2\pi i/3}$ ve $e^{2\pi i/3}$ sayılarıdır.
2. @eq:fagr-sum-rule toplam kuralı gereğince $2^n \delta_0$.
3. $\cos^2 \frac{\pi k}{N}$'nin $1$'e en yakın olduğu $k = 1$ ve $k = N - 1$.
:::

::: answer chk:fagr-fft
1. $\frac{16}{2} \cdot 4 = 32$.
2. $3$, ikili yazımda $011$'dir ve $110$, $6$'dır. Demek ki $a_3$, $6$ yerinde durur.
3. Diğer durumda $q$'nun $p$ modülünde tersi yoktur. O zaman farklı $(u, v)$ çiftleri aynı $j = qu + pv$'yi verir ve bazı $j$'ler ortaya çıkmaz.
:::

::: answer chk:fagr-multiplication
1. Çarpımın $201$ katsayısı vardır, dolayısıyla $N = 256$'dır.
2. $x^2$'nin $-1$ katsayısı sabit terime eklenir, dolayısıyla sonuç $(0, 0)$'dır.
3. Hesaplanan katsayıların küçük hataları vardır; basamaklar ve eldeler ise yalnızca tam sayılar için tanımlıdır.
:::

## Çözümler

::: solution exr:fagr-z4
$\chi_k(j) = i^{jk}$'dir, dolayısıyla $j = 0, 1, 2, 3$ için satırlar $\chi_0 = (1, 1, 1, 1)$, $\chi_1 = (1, i, -1, -i)$, $\chi_2 = (1, -1, 1, -1)$ ve $\chi_3 = (1, -i, -1, i)$'dir. O zaman $4 \langle \chi_1, \chi_3 \rangle = 1 \cdot 1 + (-i)(-i) + (-1)(-1) + i \cdot i = 1 - 1 + 1 - 1 = 0$ olur.
:::

::: solution exr:fagr-indicator
Yalnızca $j = 0$ katkı verir, dolayısıyla her $k$ için $\hat f(k) = \frac1N$'dir. $|f|^2$'nin ortalaması $\frac1N$'dir ve $\sum_k |\hat f(k)|^2 = N \cdot \frac{1}{N^2} = \frac1N$'dir.
:::

::: solution exr:fagr-count-64
$\frac{64}{2} \log_2 64 = 32 \cdot 6 = 192$. Doğrudan toplam $64^2 = 4096$ çarpma yapar; bu, yaklaşık $21$ katıdır.
:::

::: solution exr:fagr-bits
@eq:fagr-walsh-character gereğince bunlar $a \in (\mathbb{Z}/2\mathbb{Z})^3$ olmak üzere sekiz $(-1)^{a_1 x_1 + a_2 x_2 + a_3 x_3}$ fonksiyonudur. $(1, 1, 0)$'daki değer $a_1 = a_2$ olduğunda, $(0, 1, 1)$'deki değer $a_2 = a_3$ olduğunda $1$'dir. Demek ki iki tanedir: $a = (0, 0, 0)$ ve $a = (1, 1, 1)$ için. Bu @thm:fagr-dual-size ile uyuşur: iki eleman $4$ elemanlı bir alt grup üretir ve $\frac84 = 2$'dir.
:::

::: solution exr:fagr-mod-eight
Tersinir elemanlar $1, 3, 5, 7$'dir ve $9$, $25$ ve $49$, $8$ modülünde $1$'dir. Demek ki $\chi(n)^2 = 1$'dir ve bütün değerler $1$ ya da $-1$'dir. $7 \equiv 3 \cdot 5$ olduğundan bir karakteri $\chi(3)$ ve $\chi(5)$ belirler. $\varphi(8) = 4$ karakter vardır, dolayısıyla dört seçimin hepsi ortaya çıkar. $1, 3, 5, 7$'deki değerler şunlardır:
$$ \chi_0 = (1, 1, 1, 1) , \quad \chi_1 = (1, 1, -1, -1) , \quad \chi_2 = (1, -1, 1, -1) , \quad \chi_3 = (1, -1, -1, 1) , $$
ve çift sayı olan $n$'lerde hepsi $0$'dır. $a = 3$ ile @eq:fagr-progression gereğince $3$ sınıfının gösterge fonksiyonu $\frac14 (\chi_0 + \chi_1 - \chi_2 - \chi_3)$'tür.
:::

::: solution exr:fagr-circulant-row
Matris simetriktir, dolayısıyla birinci satır aynı zamanda birinci sütundur ve $c = (2, -1, 0, -1)$'dir. @eq:fagr-eigenvalue gereğince $\lambda_k = 2 - e^{-2\pi i k/4} - e^{2\pi i k/4} = 2 - 2\cos \frac{\pi k}{2}$ olur. $k = 0, 1, 2, 3$ için bu $0, 2, 4, 2$'dir. $\frac12 (\chi_k(0), \chi_k(1), \chi_k(2), \chi_k(3))$ vektörleri $\mathbb{C}^4$'ün bir ortonormal tabanıdır.
:::

::: solution exr:fagr-walsh-square
$n = 0$ için iki iddia da $(1)$ matrisi için geçerlidir. Bunlar $V = W_{n-1}$ için geçerli olsun. Bir blok matrisin devriği köşegen dışındaki iki bloğun yerlerini değiştirir ve her bloğun devriğini alır. Burada bu iki blok eşittir ve bütün bloklar simetriktir, dolayısıyla $W_n$ simetriktir. Blokların çarpımı şudur:
$$ W_n^2 = \begin{pmatrix} V^2 + V^2 & V^2 - V^2 \\ V^2 - V^2 & V^2 + V^2 \end{pmatrix} = \begin{pmatrix} 2V^2 & 0 \\ 0 & 2V^2 \end{pmatrix} = 2 \cdot 2^{n-1} I = 2^n I . $$
:::

::: solution exr:fagr-six
Burada $j = 3u + 2v$'dir. $u = 0$ için içteki toplamlar $(a_0, a_2, a_4) = (1, 3, 5)$'in dönüşümü olan $(9, -3 + \sqrt3 \, i, -3 - \sqrt3 \, i)$'dir. $u = 1$ için $(a_3, a_5, a_1) = (4, 6, 2)$'nin dönüşümü olan $(12, -2\sqrt3 \, i, 2\sqrt3 \, i)$'dir. Şimdi $A_k$, birinci listenin $k \bmod 3$ elemanı ile ikincinin aynı elemanının $(-1)^k$ katının toplamıdır. Demek ki şu geçerlidir:
$$ A = \big( 21, \; -3 + 3\sqrt3 \, i, \; -3 + \sqrt3 \, i, \; -3, \; -3 - \sqrt3 \, i, \; -3 - 3\sqrt3 \, i \big) . $$
Yöntem $6 \cdot (2 + 3) = 30$, doğrudan toplam $36$ çarpma sayar.
:::

::: solution exr:fagr-cube-walk
1. Bir adım için $\mu(0) = \frac12$ ve tek bir $1$ içeren $n$ tane $e$ listesinin her biri için $\mu(e) = \frac{1}{2n}$'dir. @eq:fagr-eigenvalue gereğince $\lambda_a = \frac12 + \frac{1}{2n} \sum_{i=1}^n (-1)^{a_i}$ olur. Toplamda $|a|$ tane $-1$ terimi ve $n - |a|$ tane $1$ terimi vardır, dolayısıyla $\lambda_a = \frac12 + \frac{n - 2|a|}{2n} = 1 - \frac{|a|}{n}$ olur.
2. $n = 3$ için, $|a| = 0, 1, 2, 3$ olan $1, 3, 3, 1$ liste vardır. Her yerde $\hat p_0 = \frac18$ olduğundan, $x = 0$'da ters çevirme $t \ge 1$ için şunu verir:
$$ p_t(0) = \frac18 \Big( 1 + 3 \Big( \frac23 \Big)^t + 3 \Big( \frac13 \Big)^t \Big) . $$
$t = 2$ için bu $\frac18 \big( 1 + \frac43 + \frac13 \big) = \frac13$'tür. Yollar şunlardır: $\frac14$ olasılıkla iki kez yerinde kalmak ya da $\frac12 \cdot \frac16 = \frac{1}{12}$ olasılıkla bir biti değiştirip aynı biti geri değiştirmek. Toplam $\frac13$'tür.
:::

::: hint exr:fagr-poisson
Sol tarafa @eq:fagr-inversion eşitliğini koyun. $\chi$'nin $H$'ye kısıtlaması $H$'nin bir karakteridir, dolayısıyla $H$ üzerindeki ortalaması $1$ ya da $0$'dır. $\mathbb{Z}/N\mathbb{Z}$'de $H$, $m$'nin $n$ katının kümesi olsun. O zaman $\chi_k(mj) = e^{2\pi i jk/n}$'dir ve bu, ancak ve ancak $n$ sayısı $k$'yi bölüyorsa bütün $j$'ler için $1$'dir. $H = \{0\}$ için formül, $0$'da ters çevirmedir. $H = G$ için $\hat f(\chi_0)$'ın tanımıdır.
:::

::: hint exr:fagr-orthogonality-again
Değerler, çarpımlar altında kapalı sonlu bir küme oluşturur. Bu kümenin $m$ elemanı varsa, bir değerle çarpma onları permüte eder, dolayısıyla her $z$ değeri için $z^m = 1$'dir ve $m$ değer, $m$. dereceden bütün birim köklerdir. $\chi(a) = z$ ise $x \mapsto x + a$, $\chi(x) = 1$'in çözümlerini $\chi(x) = z$'nin çözümleri üzerine götürür.
:::

::: hint exr:fagr-inversion-again
$\psi$ ile çarpma $\hat G$'yi permüte eder, dolayısıyla $S = \sum_\chi \chi(x)$ için $\psi(x) S = S$ olur. @eq:fagr-inversion eşitliğinin sağ tarafı $\sum_y f(y) \, \frac{1}{|G|} \sum_\chi \chi(x - y)$'dir ve yalnızca $y = x$ kalır. Burada $|\hat G| = |G|$ gerekir.
:::

::: hint exr:fagr-radix-three
@eq:fagr-general-step içinde $p = 3$ alın ve $E_k, O_k, Q_k$, $s = 0, 1, 2$ için içteki toplamlar olsun. $k + lm$'de içteki toplamlar aynıdır ve $\omega_N^{-s(k + lm)} = \omega_N^{-sk} \omega_3^{-sl}$'dir. Sayı, $M(1) = 0$ ile $M(3m) = 3M(m) + 2m$ eşitliğini sağlar.
:::

::: hint exr:fagr-double-dual-again
$k \mapsto \chi_k$ dönüşümü $\hat G$'nin karakterlerini $\mathbb{Z}/N\mathbb{Z}$'ninkilere, yani $k \mapsto e^{2\pi i jk/N} = \chi_k(j)$'lere taşır. Çarpım için, $G \times H$'nin dualinin bir karakteri @prop:fagr-product gereğince $(\chi, \psi)$ çiftinin bir fonksiyonudur. Aynı önermeyi $\hat G \times \hat H$ için yeniden kullanın.
:::

::: hint exr:fagr-cooley-tukey
1. İçteki toplamlar, $r_1 r_2^2 = N r_2$ işlemle, $r_2$ uzunluğunda $r_1$ dönüşümdür. Dıştaki toplamın, $k$'nin $N$ değerinin her biri için $r_1$ terimi vardır.
2. Birinci maddeyi $r_2$ yerine $r_2 \cdots r_n$ ile ve $n$ üzerinden tümevarımla kullanın.
3. $\frac{r}{\log_2 r}$, $r = 2, 3, 4$ için $2$, $1.893$ ve $2$'dir. $\frac{x}{\log x}$ fonksiyonu $x = e$'ye kadar azalır, ondan sonra artar. Kazanç $\%5$ ile $\%6$ arasındadır.
:::

::: hint exr:fagr-dirichlet-four
1. Seri $1 - 3^{-s} + 5^{-s} - \cdots$'dir ve terimlerinin mutlak değerleri azalarak $0$'a yakınsar. $s = 1$ için, $|r_n(x)| \le x^{2n+2}$ olmak üzere $\frac{1}{1 + x^2} = 1 - x^2 + \dots \pm x^{2n} + r_n(x)$'in $[0, 1]$ üzerinde integralini alın.
2. $p \le P$ üzerinden sonlu çarpımı geometrik serilere açın ve $n$'nin çarpanlarına ayrılışının tekliğini kullanın. $|u| \le \frac12$ için $|\log(1 - u) + u| \le u^2$ olduğundan, çarpımın logaritmasının $\sum_p \chi(p) p^{-s}$'den farkı en çok $\sum_p p^{-2s}$'dir.
3. @eq:fagr-prime-sum eşitliğini $a = 1$ ve $a = 3$ için kullanın. $\chi_0$'lı terim sonsuza ıraksar.
:::

::: solution exr:fagr-compute
Programlar `examples/N8/fft/fft.go` içindeki `DFT` ve `InPlace`'tir. Tablo, 2.0 GHz işlemcili paylaşımlı bir sanal sunucuda Go 1.26 ile bir çalıştırmayı gösteriyor. Süreler milisaniyedir ve çalıştırmadan çalıştırmaya, makineden makineye değişir.

| $N$ | $N^2$ | $\frac N2 \log_2 N$ | doğrudan | hızlı | en büyük fark |
| --- | --- | --- | --- | --- | --- |
| $2^4$ | $256$ | $32$ | $0.0036$ | $0.0004$ | $1.1 \cdot 10^{-15}$ |
| $2^6$ | $4096$ | $192$ | $0.021$ | $0.0018$ | $4 \cdot 10^{-15}$ |
| $2^8$ | $65\,536$ | $1024$ | $0.34$ | $0.0083$ | $2.2 \cdot 10^{-14}$ |
| $2^{10}$ | $1\,048\,576$ | $5120$ | $8.6$ | $0.046$ | $8 \cdot 10^{-14}$ |
| $2^{12}$ | $16\,777\,216$ | $24\,576$ | $485$ | $0.215$ | $3.6 \cdot 10^{-13}$ |
| $2^{14}$ | $268\,435\,456$ | $114\,688$ | $9800$ | $0.98$ | $1.9 \cdot 10^{-12}$ |
| $2^{16}$ | $4\,294\,967\,296$ | $524\,288$ | $220\,000$ | $5.8$ | $8.2 \cdot 10^{-12}$ |

$N$ dört katına çıktığında doğrudan yöntemin çarpma sayısı $16$ katına çıkar. Bu çalıştırmada doğrudan süre $2^6$'dan başlayarak $16$ ile $56$ arasında katlara çıkar; bu, büyük $N$'de çarpma sayısındaki artıştan fazladır. Olası neden, $w_r$ kuvvetlerinin o zaman bellekte birbirinden uzak yerlerden okunmasıdır. Hızlı yöntemin çarpma sayısı $N = 2^n$'den $2^{n+2}$'ye $4 \cdot \frac{n + 2}{n}$ katına, hızlı süre ise $4$ ile $6$ arasında katlara çıkar. $N = 2^{16}$'da hızlı yöntemle bir dönüşüm ve tersi, girdiyi $1.2 \cdot 10^{-15}$ hatayla geri verir. Bu, tablodaki farkların çoğunlukla, $N$ yuvarlanmış terimi toplayan doğrudan toplamdan geldiğini akla getirir.
:::

::: solution exr:fagr-lean
Mathlib'de ifade, `ZMod.dft_dft` lemması olarak bulunur.

```lean
import Mathlib

example (N : ℕ) [NeZero N] (Φ : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft Φ) = fun j ↦ (N : ℂ) • Φ (-j) :=
  ZMod.dft_dft Φ
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.

Yalın toplam, $\mathbb{Z}/N\mathbb{Z}$ üzerindeki dönüşümümüzün $N$ katıdır. İki dönüşüm $N^2$ çarpanını verir ve $N^2 \cdot \frac1N = N$'dir.
:::

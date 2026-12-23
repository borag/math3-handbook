---
title: "Dört dönüşüm, ortak bir kalıp"
source: content/N8-fourier-analysis/10-pontryagin-duality/01-pont-examples.md
source_hash: "01882add"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğru üzerinde bir dalga $e^{2\pi i x \xi}$ fonksiyonudur, çember üzerinde bir dalga ise $e_n(\theta) = e^{in\theta}$'dır. Sabit bir $\theta$ için $n \mapsto e^{in\theta}$ fonksiyonu $\mathbb{Z}$ üzerinde bir dalgadır. $\mathbb{Z}/N\mathbb{Z}$ üzerinde dalgalar $\chi_k(j) = e^{2\pi i jk/N}$'dir. Hepsi aynı denklemi sağlar:
$$ \chi(x + y) = \chi(x) \, \chi(y) , \qquad |\chi(x)| = 1 . $$ {#eq:pont-wave}
Her dönüşüm, $f$'nin bir dalganın eşleniğiyle çarpımının integralini alır:

| grup | eleman | dalga | $f$'nin dönüşümü |
| --- | --- | --- | --- |
| çember | $\theta$ | $e^{in\theta}$, $n \in \mathbb{Z}$ | $\frac{1}{2\pi} \int_{-\pi}^{\pi} f(\theta) e^{-in\theta} \, d\theta$ |
| $\mathbb{R}$ | $x$ | $e^{2\pi i x\xi}$, $\xi \in \mathbb{R}$ | $\int_{\mathbb{R}} f(x) e^{-2\pi i x \xi} \, dx$ |
| $\mathbb{Z}$ | $n$ | $e^{in\theta}$, $\theta$ çemberde | $\sum_{n} f(n) e^{-in\theta}$ |
| $\mathbb{Z}/N\mathbb{Z}$ | $j$ | $e^{2\pi i jk/N}$, $k \in \mathbb{Z}/N\mathbb{Z}$ | $\sum_{j} f(j) e^{-2\pi i jk/N}$ |

Her grupta $f$'nin integrali ya da toplamı, $f$ yerine bir $f(\cdot - h)$ ötelemesi konunca değişmez. Öndeki çarpan bir seçimdir. $\frac{1}{2\pi}$ ile bütün çemberin ölçüsü $1$ olur. Son satırda noktaları sayarız, Bölüm 9 ise ortalama alır.

::: example ex:pont-decay (Dört grup üzerinde bir fonksiyon)
$0$'da bir tepesi olan bir fonksiyon alın.

1. $\mathbb{R}$ üzerinde $f(x) = e^{-|x|}$ olsun. O zaman $\hat f(\xi) = \frac{1}{1 + 2\pi i \xi} + \frac{1}{1 - 2\pi i \xi} = \frac{2}{1 + 4\pi^2 \xi^2}$ olur.
2. $\mathbb{Z}$ üzerinde $f(n) = 2^{-|n|}$ olsun. İki geometrik seri şunu verir:
$$ \sum_{n \in \mathbb{Z}} 2^{-|n|} e^{-in\theta} = \frac{1}{1 - \frac12 e^{-i\theta}} + \frac{1}{1 - \frac12 e^{i\theta}} - 1 = \frac{3}{5 - 4\cos\theta} . $$ {#eq:pont-geometric}
3. Çember üzerinde $f(\theta) = \frac{3}{5 - 4\cos\theta}$ olsun. Seri düzgün yakınsadığından, @eq:pont-geometric gereğince katsayıları $\hat f(n) = 2^{-|n|}$'dir.
4. $\mathbb{Z}/8\mathbb{Z}$ üzerinde $f(j) = 2^{-|j|}$ olsun; burada $|j|$, $j$'nin $0$'a uzaklığıdır, dolayısıyla $f$'nin değerleri $1, \frac12, \frac14, \frac18, \frac1{16}, \frac18, \frac14, \frac12$'dir. Dönüşüm $k = 0$'da $\frac{45}{16}$, $k = 4$'te $\frac{5}{16}$'dır.
:::

2 ve 3. maddeler, iki yönde okunan aynı çifttir. Dört durumun hepsinde dönüşüm pozitiftir ve bunun $f$ hakkında ne söylediğini Kısım 10.5 açıklar.

Dört satır aynı soruları ortaya çıkarır ve bunları bütün gruplar için bir arada yanıtlarız.

- Hangi grupların değişmez bir integrali vardır? (Kısım 10.2)
- $G$'nin dalgaları, üzerinde $\hat f$'nin tanımlı olduğu, topolojisi olan bir grup oluşturur mu? (Kısım 10.3 ve 10.4)
- Hangi fonksiyonlar pozitif ölçülerin dönüşümleridir? (Kısım 10.5)
- Ters çevirme formülünde hangi çarpan bulunur? (Kısım 10.6)
- Dalgalar grubunun dalgaları nelerdir? (Kısım 10.7)

Dual grubu kurar ve Riemann-Lebesgue lemmasını her grup için ispatlarız. Bochner teoremini $\mathbb{R}^n$ üzerinde, ters çevirmeyi ve Plancherel teoremini tablonun dört durumunda, dualiteyi de bu grupların çarpımları için ispatlarız. Genel biçimler kaynaklarıyla birlikte ifade edilir.

::: check chk:pont-examples
1. $\mathbb{Z}$ üzerinde @eq:pont-wave denklemini sağlayan bir $\chi$ fonksiyonunun $\chi(1)$ ile belirlendiğini gösterin.
2. @eq:pont-geometric toplamını $\theta = 0$'da ve $\theta = \pi$'de hesaplayın.
3. Sabit bir $\xi \ne 0$ için $\cos 2\pi x \xi$, @eq:pont-wave denkleminin $\mathbb{R}$ üzerinde bir çözümü müdür?
:::

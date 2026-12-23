---
title: "Üstel toplamlar"
source: content/T3-analytic-number-theory/09-exponential-sums/index.md
source_hash: "511dbf1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde 1 uzunluğunda adımlarla yürüyün. $x_1, x_2, \dots$ gerçek sayılardan oluşan bir dizi olmak üzere, $n$ numaralı adım $2\pi x_n$ açısının yönündedir. $N$ adımdan sonra $\sum_{n \le N} e(x_n)$ noktasında durursunuz; burada $e(x) = e^{2\pi i x}$'tir. @fig:anex-opening 1000 adımlık böyle üç yürüyüşü gösterir. Üçü de aynı $\alpha = \frac{\sqrt 5 - 1}{2}$ sayısını kullanır.

::: figure fig:anex-opening {fig=t3-anex-opening width=0.98}
İlk 1000 tam sayı $n$ ve ilk 1000 asal $p$ için $e(n\alpha)$, $e(n^2\alpha)$ ve $e(p\alpha)$'nın kısmi toplamları. Siyah nokta başlangıç, içi boş nokta bitiştir. Ölçek aynı değildir: çubuğun uzunluğu solda 1, öbür ikisinde 10'dur.
:::

İlk yürüyüş, yarıçapı 1'den küçük bir çemberin dışına hiç çıkmaz. Öbür ikisi rastgele adımlı yürüyüşlere benzer: 1000 adımdan sonra ikincisi başlangıcından 32.8 uzaktadır ve $\sqrt{1000} = 31.6$'dır. Ama burada hiçbir şey rastgele değildir ve yürüyüşün başlangıcının yakınında kaldığını ispatlamak istiyoruz.

Sayılar teorisindeki birçok hata bu türden toplamlardır: Dirichlet bölen problemindeki hata, $\zeta(\frac12 + it)$'nin büyüklüğü ve $p\alpha$ sayılarının 1 modülünde dağılma biçimi. $N$ terim için aşikâr sınır $N$'dir ve bu sınırın her iyileştirilmesi bir teorem verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- toplamları Weyl'in fark alma yöntemiyle ve van der Corput'un türev testleriyle sınırlamak;
- $\zeta(\frac12 + it) = O(t^{1/6} \log t)$'yi, Littlewood'un sıfırsız bölgesini ve bölen ile çember problemlerindeki $\frac13$ üssünü ispatlamak;
- asallar üzerinden toplamları Vaughan özdeşliğiyle sınırlamak ve irrasyonel $\alpha$ için $p\alpha$'nın 1 modülünde eşit dağılımlı olduğunu ispatlamak;
- bir Kloosterman toplamını ve bir eksik toplamı sınırlamak;
- bu tür toplamları bir milyon terimle hesaplamak.

## Ön koşullar

Bölüm 1, 2 ve 6'dan kısmi toplamayı (@thm:ands-partial-summation), $\zeta(s)$ için sonlu bir toplamı (@lem:anzf-approximation) ve @thm:anzr-general-region teoremini kullanırız. Kısım 9.7, Bölüm 8'deki Siegel ve Walfisz teoremini kullanır. Aritmetik fonksiyonların evrişimi (@def:arf-convolution), Chebyshev sınırları (@thm:cheb-bounds) ve yakınsayanlar (@thm:cfr-error) T1'den gelir.

$x$ gerçek sayısının en yakın tam sayıya uzaklığı için $\lVert x \rVert$ yazarız. Demek ki $0 \le \lVert x \rVert \le \frac12$, $\lVert -x \rVert = \lVert x \rVert$ ve $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$ olur.

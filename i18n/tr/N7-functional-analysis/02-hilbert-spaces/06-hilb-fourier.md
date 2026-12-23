---
title: "Fourier serileri ve Haar sistemi"
source: content/N7-functional-analysis/02-hilbert-spaces/06-hilb-fourier.md
source_hash: "ea8d3407"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A2, Bessel eşitsizliğinden $\sum_k 1/k^2 \le \pi^2/6$ olduğunu buldu ve eşitliği varsaydı (@ex:cip-sawtooth). Bu kısım eşitliği Parseval özdeşliğiyle ispatlar, sonra basamak fonksiyonlarından oluşan Haar sistemini kurar.

$[-\pi, \pi]$ üzerinde $f(x) = x$ ve $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$ iç çarpımını alın. $e_n(x) = e^{i n x}$ ile kısmi integrasyon $\langle e_0, f \rangle = 0$ ve şunu verir:
$$ c_n = \langle e_n, f \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} x e^{-i n x} \, dx = \frac{(-1)^n i}{n} \qquad (n \ne 0) . $$
$n$ ve $-n$ terimleri birleşip bir sinüs verir ve $N$ dereceli Fourier toplamı şudur:
$$ S_N(x) = \sum_{0 < |n| \le N} c_n e^{i n x} = 2 \sum_{n = 1}^{N} \frac{(-1)^{n+1}}{n} \sin n x . $$
@fig:hilb-fourier içindeki soldaki resim $S_1$, $S_3$ ve $S_{10}$ toplamlarını gösteriyor. @thm:hilb-decomposition gereğince hatanın karesi $\lVert x - S_N \rVert^2 = \lVert x \rVert^2 - \sum_{0 < |n| \le N} |c_n|^2 = \frac{\pi^2}{3} - 2 \sum_{n \le N} \frac{1}{n^2}$ olur. Bu değer $N = 1$ için $1.290$, $N = 3$ için $0.568$ ve $N = 10$ için $0.190$'dır.

::: figure fig:hilb-fourier {fig=n7-hilb-fourier width=0.95}
Solda: $[-\pi, \pi]$ üzerinde $x$ fonksiyonu (siyah) ve $S_1$, $S_3$, $S_{10}$ Fourier toplamları. Her toplam $\pm \pi$ noktalarında $0$'dır ve $\pm \pi$ yakınında toplamlar fonksiyonu aşar. Sağda: $x^2$ fonksiyonu ve onun bütün aralıkta kendisine yakın olan $1$ ve $3$ dereceli Fourier toplamları.
:::

## Trigonometrik sistem tamdır

::: theorem thm:hilb-trig-complete (Trigonometrik sistem)
$n \in \mathbb{Z}$ için $e_n(x) = e^{i n x}$ fonksiyonları, $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f} g$ iç çarpımıyla $L^2[-\pi, \pi]$ uzayının bir tam ortonormal sistemini oluşturur.
:::

::: proof
Ortonormallik doğrudan bir integral hesabıdır. Tamlık için $f$'ye $L^2$'de kompakt destekli sürekli bir fonksiyonla yaklaşın, bu fonksiyonu $\pm \pi$ noktalarında sıfır olacak biçimde kırpın ve sonuca bir trigonometrik polinomla düzgün olarak yaklaşın (@cor:sw-trigonometric). Ayrıntıları @exr:hilb-trig-complete verir.
:::

::: lean thm:hilb-trig-complete
:::

@thm:hilb-parseval gereğince her $f \in L^2[-\pi, \pi]$, $L^2$ normunda Fourier serisinin toplamıdır ve $\lVert f \rVert^2 = \sum_{n \in \mathbb{Z}} |\langle e_n, f \rangle|^2$ olur.

::: proposition prop:hilb-basel (Karelerin terslerinin toplamı)
$$ \sum_{n = 1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} . $$
:::

::: proof
Parseval özdeşliğini $f(x) = x$ fonksiyonuna uygulayın. Katsayılar $c_0 = 0$ ve $n \ne 0$ için $|c_n|^2 = \frac{1}{n^2}$ eşitliklerini sağlar; ayrıca $\lVert f \rVert^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} x^2 \, dx = \frac{\pi^2}{3}$ olur. Demek ki $\frac{\pi^2}{3} = \sum_{n \ne 0} \frac{1}{n^2} = 2 \sum_{n \ge 1} \frac{1}{n^2}$ olur.
:::

::: lean prop:hilb-basel
:::

Aynı adımlar, katsayıları $c_0 = \frac{\pi^2}{3}$ ve $c_n = \frac{2 (-1)^n}{n^2}$ olan $x^2$ ile @exr:hilb-basel-four alıştırmasında $\sum 1/n^4 = \pi^4/90$ sonucunu verir.

## $L^2$'de ve noktalarda yakınsaklık

$L^2$'de yakınsaklık tek tek noktalar hakkında az şey söyler. $x = \pi$ noktasında her $S_N$ $0$'dır, oysa $f(\pi) = \pi$'dir. $x = \frac{\pi}{2}$ noktasında toplamlar Leibniz serisini, yani $2 (1 - \frac13 + \frac15 - \dots) = \frac{\pi}{2}$ değerini verir, dolayısıyla orada seri $f$'ye yakınsar. N3, Baire kategori teoremiyle, bir sürekli fonksiyonun Fourier serisinin $0$'da ıraksadığını gösterdi (@cor:baire-fourier-divergence). Fourier analizi üzerine sonraki bir cilt noktalardaki yakınsaklığı inceler.

## Haar sistemi

Fourier serileri pürüzsüz dalgalar kullanır ve $f$'nin bir sıçraması bütün katsayılara yayılır. Haar sistemi bunun yerine basamaklar kullanır. $[0, 1]$ üzerinde $\psi = \mathbf{1}_{[0, 1/2)} - \mathbf{1}_{[1/2, 1)}$ olsun. $j \ge 0$ ve $0 \le k < 2^j$ için şunu tanımlayın:
$$ \psi_{j,k}(x) = 2^{j/2} \, \psi(2^j x - k) . $$
Demek ki $\psi_{j,k}$, $[k 2^{-j}, (k + 1) 2^{-j})$ aralığının sol yarısında $2^{j/2}$, sağ yarısında $-2^{j/2}$ ve başka her yerde $0$'dır. Haar sistemi, $1$ sabiti ile bütün $\psi_{j,k}$ fonksiyonlarından oluşur. @fig:hilb-haar içindeki resim sistemin ilk sekiz fonksiyonunu gösteriyor.

::: figure fig:hilb-haar {fig=n7-hilb-haar width=0.95}
Haar sisteminin $[0, 1]$ üzerindeki ilk sekiz fonksiyonu: $1$ sabiti ve $j = 0, 1, 2$ düzeylerindeki, yükseklikleri $\pm 1$, $\pm \sqrt 2$ ve $\pm 2$ olan $\psi_{j,k}$ fonksiyonları. Bunlar, $8$ eşit basamaklı basamak fonksiyonlarını gerer.
:::

Aynı düzeydeki iki Haar fonksiyonunun destekleri ayrıktır. $j < j'$ olan iki düzey için $\psi_{j,k}$ fonksiyonu $\psi_{j',k'}$'nün desteği üzerinde sabittir ve $\psi_{j',k'}$'nün integrali $0$'dır. Demek ki Haar sistemi ortogonaldir ve $\int \psi_{j,k}^2 = 2^j \cdot 2^{-j} = 1$ onu ortonormal yapar.

::: proposition prop:hilb-haar-complete (Haar sistemi tamdır)
Haar sistemi, $L^2[0, 1]$ uzayının bir tam ortonormal sistemidir. Her $n$ için $V_n$, her $[m 2^{-n}, (m + 1) 2^{-n})$ aralığında sabit olan basamak fonksiyonlarının uzayı olsun. $V_n$, $1$ ile $j < n$ olan $\psi_{j,k}$ fonksiyonlarının germesidir ve $P_{V_n} f$ izdüşümü, bu aralıkların her birinde $f$'nin ortalama değerini alır.
:::

::: lean prop:hilb-haar-complete
:::

İspatı @exr:hilb-haar-complete verir. $1$ ve $j < n$ olan $\psi_{j,k}$ fonksiyonları $V_n$'nin $2^n$ ortonormal vektörüdür ve $V_n$'lerin birleşimi yoğundur.

::: example ex:hilb-haar-x ($x$'in Haar serisi)
$f(x) = x$ olsun. O zaman $\langle 1, f \rangle = \frac12$ ve $\langle \psi_{0,0}, f \rangle = \int_0^{1/2} x \, dx - \int_{1/2}^1 x \, dx = \frac18 - \frac38 = -\frac14$ olur. Demek ki $P_{V_1} f = \frac12 - \frac14 \psi_{0,0}$ olur; bu, $[0, \frac12)$ üzerinde $\frac14$, $[\frac12, 1)$ üzerinde $\frac34$'tür ve bunlar iki ortalama değerdir. Aynı biçimde $\langle \psi_{j,k}, f \rangle = -\frac14 \, 2^{-3j/2}$ olur ve Parseval özdeşliği bunu kontrol eder:
$$ \frac14 + \sum_{j \ge 0} 2^j \cdot \frac{1}{16} \, 2^{-3j} = \frac14 + \frac{1}{16} \cdot \frac43 = \frac13 = \int_0^1 x^2 \, dx . $$
Uzunluğu $h$ olan bir basamakta, $x$ ile ortalama değerinin farkının karesinin ortalaması $\frac{h^2}{12}$'dir, dolayısıyla $\lVert f - P_{V_n} f \rVert^2 = \frac{4^{-n}}{12}$ olur.
:::

::: check chk:hilb-fourier
1. $[-\pi, \pi]$ üzerinde $f = \mathbf{1}_{[0, \pi]}$ fonksiyonunun Fourier katsayılarını bulun ve Parseval özdeşliğiyle $\sum_{n \text{ tek}, \, n > 0} \frac{1}{n^2}$ toplamını bulun.
2. $f = \mathbf{1}_{[0, 1/4)}$ fonksiyonunun Haar katsayılarını bulun ve Parseval özdeşliğini kontrol edin.
3. $x$'in Fourier toplamlarının hepsi $x = \pi$ noktasında $0$'dır. Bu neden $L^2$'de $S_N \to f$ olmasıyla çelişmez?
:::

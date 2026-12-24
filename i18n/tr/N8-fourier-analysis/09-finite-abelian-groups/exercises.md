---
title: "Alıştırmalar"
source: content/N8-fourier-analysis/09-finite-abelian-groups/exercises.md
source_hash: "7e8e8ccd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fagr-z4 {level=1}
$\mathbb{Z}/4\mathbb{Z}$'nin karakterlerinin tablosunu yazın ve $\chi_1$ ile $\chi_3$'ün ortogonalliğini dört sayıyı toplayarak kontrol edin.
:::

::: exercise exr:fagr-indicator {level=1}
$f$, $\mathbb{Z}/N\mathbb{Z}$'nin $0$ sınıfında $1$, öbürlerinde $0$ olsun. $\hat f$'yi bulun ve onun için Plancherel özdeşliğini kontrol edin.
:::

::: exercise exr:fagr-count-64 {level=1}
2 tabanlı dönüşüm $64$ nokta üzerinde, Kısım 9.6'nın kuralıyla, kaç karmaşık çarpma yapar? Doğrudan toplamla karşılaştırın.
:::

::: exercise exr:fagr-bits {level=2}
$(\mathbb{Z}/2\mathbb{Z})^3$'ün bütün karakterlerini bulun. Bunların kaçının değeri hem $(1, 1, 0)$'da hem $(0, 1, 1)$'de $1$'dir?
:::

::: exercise exr:fagr-mod-eight {level=2}
$(\mathbb{Z}/8\mathbb{Z})^\times$'nin her elemanının karesinin $1$ olduğunu gösterin. $8$ modülündeki Dirichlet karakterlerini bulun ve $3$ sınıfının gösterge fonksiyonunu onların bir doğrusal bileşimi olarak yazın.
:::

::: exercise exr:fagr-circulant-row {level=2}
Birinci satırı $(2, -1, 0, -1)$ olan dolaşımlı matrisin özdeğerlerini ve özvektörlerinden oluşan bir ortonormal taban bulun.
:::

::: exercise exr:fagr-walsh-square {level=2}
$W_n$'nin simetrik ve $W_n^2 = 2^n I$ olduğunu @eq:fagr-walsh-blocks eşitliğinden, karakter kullanmadan, tümevarımla ispatlayın.
:::

::: exercise exr:fagr-six {level=2}
$a = (1, 2, 3, 4, 5, 6)$'nın yalın toplamlarını $p = 2$ ve $q = 3$ ile @eq:fagr-coprime-step kullanarak hesaplayın. Yöntem kaç çarpma sayar, doğrudan toplam kaç çarpma sayar?
:::

::: exercise exr:fagr-cube-walk {level=2}
$(\mathbb{Z}/2\mathbb{Z})^n$ üzerinde bir yürüyen $0$'dan başlar. Her adımda $\frac12$ olasılıkla yerinde kalır. Diğer durumlarda, her biri aynı olasılıkla, $n$ bitten birini değiştirir.

1. Adımın, $\chi_a$'nın katsayısını $1 - \frac{|a|}{n}$ ile çarptığını gösterin; burada $|a|$, $a$'daki 1'lerin sayısıdır.
2. $n = 3$ için $t$ adımdan sonra $0$'da olmanın $p_t(0)$ olasılığını bulun. $t = 2$ durumunu yolları listeleyerek kontrol edin.
:::

::: exercise exr:fagr-poisson {level=3}
$H$, $G$'nin bir alt grubu olsun. Şu Poisson toplama formülünü ispatlayın:
$$ \frac{1}{|H|} \sum_{x \in H} f(x) = \sum_{\chi = 1 \text{ şurada: } H} \hat f(\chi) , $$
ve $N = mn$ olmak üzere $G = \mathbb{Z}/N\mathbb{Z}$ için şunu çıkarın:
$$ \frac1n \sum_{j=0}^{n-1} f(mj) = \sum_{l=0}^{m-1} \hat f(ln) . $$
Kısım 9.3'ün hangi formülü $H = G$ durumudur?
:::

::: exercise exr:fagr-orthogonality-again {level=3}
@thm:fagr-orthogonality teoremini ikinci bir yolla ispatlayın. Bir $\chi \ne \chi_0$ karakterinin değerlerinin, bir $m \ge 2$ için, $m$. dereceden bütün birim kökler olduğunu ve her değerin eşit sayıda alındığını gösterin. Sonra @thm:uni-sum-zero teoremini kullanın.
:::

::: exercise exr:fagr-inversion-again {level=3}
@thm:fagr-inversion teoremini karakterlerin bir taban oluşturduğunu kullanmadan ispatlayın. Önce, $\psi(x) \ne 1$ olan bir $\psi$ karakteriyle, $x \ne 0$ için $\sum_\chi \chi(x) = 0$ olduğunu gösterin. Sonra $\hat f(\chi)$'nin tanımını @eq:fagr-inversion eşitliğinin sağ tarafına koyun.
:::

::: exercise exr:fagr-radix-three {level=3}
$N = 3m$ olsun. $0 \le k < m$ olmak üzere $A_k$, $A_{k+m}$ ve $A_{k+2m}$ için @eq:fagr-step gibi üç formül bulun. $N = 3^n$ için yöntemin, 3. dereceden sabit birim köklerle yapılan çarpımlar sayılmazsa, $s = 1, 2$ olan $\omega_N^{-sk}$ çarpanlarıyla $\frac{2N}{3} \log_3 N$ çarpma yaptığını ispatlayın.
:::

::: exercise exr:fagr-double-dual-again {level=3}
@thm:fagr-double-dual teoremini $G = \mathbb{Z}/N\mathbb{Z}$ için elle ispatlayın: $\hat G$'nin karakterlerini listeleyin. Sonra teorem $G$ ve $H$ için geçerliyse $G \times H$ için de geçerli olduğunu gösterin.
:::

::: exercise exr:fagr-cooley-tukey {level=4 source=cooley1965}
Cooley ve Tukey, bir toplamanın izlediği her çarpım için bir işlem sayar.

1. $N = r_1 r_2$ için @eq:fagr-general-step toplamını $p = r_1$ ve $m = r_2$ ile, doğrudan toplamlarla hesaplayın. $N(r_1 + r_2)$ işlemin yettiğini gösterin.
2. $N = r_1 \cdots r_n$ için $N(r_1 + \dots + r_n)$ işlemin yettiğini gösterin.
3. Bütün $r_i$'ler $r$'ye eşit olsun. Sayının $N \log_2 N \cdot \frac{r}{\log_2 r}$ olduğunu gösterin ve bunun en küçük olduğu $r \ge 2$ tam sayısını bulun. $r = 2$'ye göre ne kadar kazanılır?
:::

::: exercise exr:fagr-dirichlet-four {level=4 source=dirichlet1837}
Dirichlet'nin ispatını $q = 4$ için izleyin. $\chi$, $4$ modülünde $\chi(3) = -1$ olan karakter olsun.

1. $s \ge 1$ için $\frac23 \le L(s, \chi) \le 1$ olduğunu ve $L(1, \chi) = \frac{\pi}{4}$ olduğunu gösterin.
2. $s > 1$ için $L(s, \chi) = \prod_p \big( 1 - \chi(p) p^{-s} \big)^{-1}$ olduğunu gösterin. $\sum_p \chi(p) p^{-s}$'nin $s \to 1$ iken sınırlı kaldığını çıkarın.
3. Sonsuz sayıda $p \equiv 1$ asalı ve sonsuz sayıda $p \equiv 3 \pmod 4$ asalı bulunduğu sonucuna varın.
:::

::: exercise exr:fagr-compute {level=2 compute=true}
Doğrudan dönüşümü ve yerinde 2 tabanlı dönüşümü programlayın. $N = 2^4, 2^6, \dots, 2^{16}$ ve $[-1, 1]$'deki rastgele $a_j$ gerçek sayıları için iki çarpma sayısını, iki süreyi ve iki sonuç arasındaki en büyük farkı yazdırın. $2^{16}$'da doğrudan toplam $4.3 \cdot 10^9$ çarpma yapar, bu da birkaç dakika sürebilir; bu yüzden daha küçük $N$'lerle başlayın. $N$ dört katına çıktığında her süre kaç katına çıkar?
:::

::: exercise exr:fagr-lean {level=2 lean=true}
Mathlib'in `ZMod.dft`'si `ZMod N` üzerindeki yalın toplamdır. `Φ : ZMod N → ℂ`'nin dönüşümünün dönüşümünün $j \mapsto N \, \Phi(-j)$ olduğunu Lean'de ifade edin ve ispatlayın. @eq:fagr-twice içinde $\frac{1}{|G|}$ olan çarpan burada neden $N$'dir?
:::

## Konuşalım

- Sekiz saatlik bir kadran üzerindeki bir dalga $\chi_4$'ten daha hızlı dönemez. Bir sınıf arkadaşınıza $\chi_7$'nin neden yavaş bir dalga olduğunu ve bunun, bir filmde geriye dönüyormuş gibi görünen tekerleklerle nasıl ilgili olduğunu açıklayın.
- $G$ üzerindeki dönüşüm hiçbir integral ve hiçbir limit gerektirmez. Bölüm 3'ün hangi adımlarının sonlu bir grup için kısaldığını tartışın.
- Proje: bir müzik sesinin bir saniyesini kaydedin, hızlı dönüşümünü hesaplayın ve notaları en büyük katsayılardan bulun. Kaydın uzunluğunun frekansların kesinliğini nasıl sınırladığını açıklayın.

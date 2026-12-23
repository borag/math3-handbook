---
title: Geriye doğru kararlılık
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/02-nla-stability.md
source_hash: "b09df988"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir algoritma, verilerden cevaplara giden $(A, b) \mapsto A^{-1} b$ gibi bir $f$ dönüşümünü hesaplar ve $y = f(x)$ yerine $\hat{y}$ değerini döndürür. $\hat{y}$ ile $y$ arasındaki uzaklık ileri hatadır. Bunu doğrudan sınırlamak çoğu zaman zordur; @fig:nla-backward-error içindeki resim sorulacak öbür soruyu gösteriyor: $\hat{y}$ hangi veriler için kesin cevaptır?

::: figure fig:nla-backward-error {fig=a2-nla-backward-error width=0.9}
Kesin $f$ dönüşümü $x$'i $y$'ye götürür, algoritma ise $\hat{y}$ döndürür. $\hat{y} = f(\hat{x})$ ise $x$ ile $\hat{x}$ arasındaki uzaklık bir geri hatadır, $y$ ile $\hat{y}$ arasındaki uzaklık ise ileri hatadır.
:::

::: definition def:nla-backward-stable (Geriye doğru kararlı algoritma) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
$f$ için bir algoritmanın her $x$ girdisinde @eq:nla-model altındaki $\hat{y}$ çıktısı, $\lVert \hat{x} - x \rVert \le c \, u \lVert x \rVert$ koşulunu sağlayan bir $\hat{x}$ için $f(\hat{x})$ değerine eşitse bu algoritmaya **geriye doğru kararlı** (backward stable) denir. Burada $c$ problemin büyüklüğüne bağlıdır, ama $x$'e ve $u$'ya bağlı değildir.
:::

Bir hesabın verileri nadiren kesindir. Veriler ölçümlerden ya da kendi hataları olan önceki bir hesaptan gelir. Geriye doğru kararlı bir algoritma, verilerin belirsizliği sınırları içinde kalan bir problemin kesin cevabını verir ve hiçbir algoritmadan bundan fazlası istenemez. Yalnızca $y$'nin değişmesine izin verirsek, @prop:nla-dot gereğince iç çarpım $c = \gamma_n / u \approx n$ ile geriye doğru kararlıdır. İleri hata bundan sonra problemin koşul sayısından çıkar: $\kappa \, c \, u$ küçük kaldıkça şu geçerlidir:
$$ \text{bağıl ileri hata} \lesssim \kappa \times \text{bağıl geri hata} . $$ {#eq:nla-rule}
Bir doğrusal denklem sistemi için bu, @thm:man-perturbation teoreminin $E = \hat{A} - A$ ve $e = 0$ durumudur. Dolayısıyla geriye doğru kararlı bir çözücü, @fig:man-error-bound içindeki resimde görüldüğü gibi, `float64` biçiminin 16 ondalık basamağından yaklaşık $\log_{10} \kappa(A)$ kadarını kaybeder ve bu kayıp çözücüden değil, problemden gelir.

Doğruluğu yüksek her algoritma geriye doğru kararlı olmak zorunda değildir. $x y^{\mathsf T}$ dış çarpımı her elemanında en çok $u$ bağıl hatayla hesaplanır, ama hesaplanan matrisin rankı genellikle 2'dir (@exr:nla-outer-product); bu yüzden bu matris hiçbir $\hat{x}, \hat{y}$ vektörleri için $\hat{x} \hat{y}^{\mathsf T}$ biçiminde değildir.

## Householder QR ve yok etme

A1'deki iki ayrışım farklı davranır. Householder QR (@alg:householder-qr) ortogonal olan yansımalarla çarpar ve ortogonal bir dönüşüm hataları 2-normunda büyütmez.

::: proposition prop:nla-householder-stable (Householder QR geriye doğru kararlıdır) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
$m \times n$ boyutlu bir $A$ matrisi için @alg:householder-qr algoritmasının @eq:nla-model altında hesapladığı üçgen çarpan $\hat{R}$ olsun. $A + \Delta A = Q \hat{R}$ olacak biçimde ortogonal bir $Q$ vardır ve her sütun için $\lVert \Delta a_j \rVert_2 \le c_{mn} u \lVert a_j \rVert_2$ sağlanır. Burada $c_{mn}$, $mn$'nin ılımlı bir katıdır.
:::

Bunu ispatlamıyoruz; ispatı [@higham2002], Bölüm 19 verir. Yok etme farklıdır, çünkü çarpanları büyük olabilir. Kısmi pivotlama ile her çarpanın mutlak değeri en çok 1'dir ama $U$'nun elemanları yine de büyüyebilir. $A$ üzerinde yok etmenin [büyüme çarpanı]{.idx} şudur:
$$ \rho_n = \frac{\max_{i, j} \lvert u_{ij} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
Burada paydaki maksimum, yok etmenin bütün ara matrisleri üzerinden alınır. Wilkinson'ın [@wilkinson1961] hata çözümlemesi, [@higham2002], Bölüm 9'daki biçimiyle, hesaplanan $\hat{L}$ ve $\hat{U}$ matrislerinin eleman eleman $\lvert \Delta A \rvert \le \gamma_n \lvert \hat{L} \rvert \lvert \hat{U} \rvert$ olmak üzere $\hat{L} \hat{U} = PA + \Delta A$ eşitliğini sağladığını gösterir. $\lvert \hat{l}_{ij} \rvert \le 1$ ile bu, $\lvert \Delta a_{ij} \rvert \le \gamma_n \, n \rho_n \max \lvert a_{ij} \rvert$ verir. Yani kısmi pivotlamalı yok etme, $\rho_n$ küçük olduğunda geriye doğru kararlıdır.

::: proposition prop:nla-growth (Büyüme çarpanı) {lean="none: the proof follows the entries through each step of elimination with partial pivoting, and it is long"}
Tersinir bir $n \times n$ matris üzerinde kısmi pivotlamalı yok etmede $\rho_n \le 2^{n - 1}$ olur. Bu sınıra, köşegeninde ve son sütununda 1, köşegenin altında $-1$, başka yerlerde 0 bulunan $W_n$ matrisi ulaşır.
:::

::: proof
Bir adım $a_{ij}$ elemanını $\lvert l_{ik} \rvert \le 1$ olmak üzere $a_{ij} - l_{ik} a_{kj}$ ile değiştirir, bu yüzden en büyük eleman en çok iki katına çıkar. $n - 1$ adım vardır. $W_n$ için hiçbir satır yer değiştirmez, çünkü pivot adaylarının hepsinin mutlak değeri 1'dir; $k$. adım da son sütunun $k$. satırın altındaki elemanlarını iki katına çıkarır. Böylece $U$'nun son sütunu $(1, 2, 4, \dots, 2^{n - 1})$ olur. @fig:nla-growth-factor bu sınırı rastgele matrislerdeki büyümeyle karşılaştırıyor.
:::

::: figure fig:nla-growth-factor {fig=a2-nla-growth-factor width=0.95}
$n = 2, \dots, 40$ için kısmi pivotlamalı yok etmenin büyüme çarpanı. Wilkinson'ın $W_n$ matrisi (noktalar) $2^{n - 1}$ değerine ulaşır. Elemanları bağımsız normal dağılımlı rastgele matrislerde (daireler, her $n$ için 25 matrisin ortalaması) büyüme 10'un altında kalır.
:::

$n = 60$ için $2^{59}$ çarpı $u$ değeri 1'den büyüktür, bu yüzden sınır hiçbir şey vaat etmez. @fig:nla-growth-factor, uygulamada karşılaşılan matrislerin çok daha iyi davrandığını gösteriyor. Büyük büyümenin neden bu kadar nadir olduğu hâlâ tam olarak anlaşılmış değildir. Bu soruyu [@trefethenbau1997], Ders 22 tartışır. Kütüphaneler kısmi pivotlamayı kullanır, çünkü ucuzdur ve uygulamada kararlıdır.

::: check chk:nla-stability
1. $\kappa(A) = 10^{8}$ olan bir $Ax = b$ sistemi için kullanılan çözücü, $c = 10$ ile geriye doğru kararlıdır. `float64` ile kaç doğru basamak bekleyebilirsiniz?
2. $W_3$ üzerinde kısmi pivotlamalı yok etmeyi uygulayın ve $\rho_3$ değerini bulun.
3. Ortogonal bir $Q$ için neden $\lVert Q (v + e) - Qv \rVert_2 = \lVert e \rVert_2$ olur?
:::

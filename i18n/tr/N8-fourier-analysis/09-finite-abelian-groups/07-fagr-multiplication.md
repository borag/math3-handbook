---
title: "Hızlı çarpma"
source: content/N8-fourier-analysis/09-finite-abelian-groups/07-fagr-multiplication.md
source_hash: "420c5f89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a(x) = \sum_{i=0}^{r-1} a_i x^i$ ve $b(x) = \sum_{j=0}^{s-1} b_j x^j$, $r$ ve $s$ katsayılı polinomlar olsun. Çarpımlarının $r + s - 1$ katsayısı şunlardır:
$$ c_l = \sum_{i + j = l} a_i b_j , \qquad l = 0, \dots, r + s - 2 . $$ {#eq:fagr-coefficients}
Doğrudan yol $rs$ çarpma gerektirir. Ama @eq:fagr-coefficients bir evrişime benzer ve bir dönüşüm bir evrişimi bir çarpıma dönüştürür.

İki listeyi sıfırlarla bir $N$ uzunluğuna tamamlayın ve $A_k$ ile $B_k$, bunların $\mathbb{Z}/N\mathbb{Z}$ üzerindeki yalın toplamları olsun. Çarpımı açın:
$$ A_k B_k = \sum_{i, j} a_i b_j \, \omega_N^{-(i + j)k} . $$
Demek ki $A_k B_k$ sayıları, elemanları $i + j \equiv l \pmod N$ olan bütün $i, j$'ler üzerinden $\sum a_i b_j$ olan listenin yalın toplamlarıdır. Bu liste, Kısım 9.3'ün evrişiminin $N$ katıdır. Hiçbir $i + j$ toplamı $N - 1$'i geçmiyorsa, yani $N \ge r + s - 1$ ise $c_l$ ile çakışır. $N$ daha küçükse son katsayılar ilk katsayılara eklenir.

::: corollary cor:fagr-multiplication (Üç dönüşümle çarpma) {lean="none: Mathlib has no fast Fourier transform and no fast multiplication"}
$N = 2^n \ge r + s - 1$ olsun. O zaman $a(x) b(x)$'in katsayıları şunlardır:
$$ c_l = \frac1N \sum_{k=0}^{N-1} A_k B_k \, \omega_N^{lk} , \qquad 0 \le l \le r + s - 2 . $$ {#eq:fagr-product-coefficients}
Üç tane 2 tabanlı dönüşüm ve $N$ tane $A_k B_k$ çarpımı bunları $\frac{3N}{2} \log_2 N + N$ karmaşık çarpma ve $N$ sayısına yapılan $N$ bölmeyle hesaplar. Derecesi $d \ge 2$ olan iki polinom için bunlar $O(d \log d)$ işlemdir.
:::

::: proof
$0 \le i < r$ ve $0 \le j < s$ için $i + j \le r + s - 2 < N$'dir. Demek ki $0 \le l < N$ ile $i + j \equiv l \pmod N$ olması $i + j = l$ demektir ve $A_k B_k$ sayıları $c_0, \dots, c_{r+s-2}, 0, \dots, 0$ listesinin yalın toplamlarıdır. Ters çevirme @eq:fagr-product-coefficients eşitliğini verir. @thm:fagr-fft gereğince $a$'nın dönüşümü, $b$'nin dönüşümü ve ters dönüşümün her biri $\frac N2 \log_2 N$ çarpma gerektirir. $d$ derecesi için $r = s = d + 1$'dir ve $2$'nin $N \ge 2d + 1$ olan en küçük kuvveti $N < 2(2d + 1) \le 6d$ eşitsizliğini sağlar.
:::

::: algorithm alg:fagr-multiply (Polinomların çarpımı)
1. girdi: $a_0, \dots, a_{r-1}$ ve $b_0, \dots, b_{s-1}$ katsayıları.
2. $N$, $2$'nin $N \ge r + s - 1$ olan en küçük kuvveti olsun. İki listeyi de sıfırlarla $N$ uzunluğuna tamamlayın.
3. $A$ ve $B$ dönüşümlerini @alg:fagr-fft ile hesaplayın ve $A_k$'nin yerine $A_k B_k$ koyun.
4. çıktı: $A$'nın ters dönüşümünün ilk $r + s - 1$ elemanı.
:::

```go file=examples/N8/fft/fft.go region=multiply
size := len(a) + len(b) - 1
N := 1
for N < size {
    N *= 2
}
A, B := make([]complex128, N), make([]complex128, N)
copy(A, a)
copy(B, b)
InPlace(A)
InPlace(B)
for k := range A {
    A[k] *= B[k]
}
return Inverse(A)[:size]
```

::: example ex:fagr-multiply (İki polinomun ve iki tam sayının çarpımı)
$a(x) = 1 + 2x + 3x^2$ ve $b(x) = 4 + 5x + x^2$ olsun. Çarpımın beş katsayısı vardır, dolayısıyla $N = 8$'dir. $A_k B_k$'nin ters dönüşümü $4, 13, 23, 17, 3$ ve üç sıfır verir (@fig:fagr-multiplication). $N = 4$ ile son katsayı olan $3$ birinciye eklenir ve sonuç $7, 13, 23, 17$ olurdu.

Şimdi $x = 10$ koyun. O zaman $a(10) = 321$ ve $b(10) = 154$'tür ve $a(10) b(10)$'un sağdan “basamakları” $4, 13, 23, 17, 3$'tür. Onlukları elde olarak aktarın: $4$; $13$, $3$ verir ve $1$ aktarır; $24$, $4$ verir ve $2$ aktarır; $19$, $9$ verir ve $1$ aktarır; $4$. Demek ki $321 \cdot 154 = 49\,434$'tür.
:::

::: figure fig:fagr-multiplication {fig=n8-fagr-multiplication width=1.0}
$N = 8$ ile $1 + 2x + 3x^2$ ve $4 + 5x + x^2$'nin çarpımı. Üstte: iki çarpanın ve çarpımın katsayıları. Altta: iki dönüşümün ve ters dönüşümü üstündeki $c_j$ listesi olan $A_k B_k$ çarpımının modülleri.
:::

## 1000 basamaklı tam sayılar

Bir tam sayının basamakları, bir polinomun $x = 10$'daki katsayılarıdır. $1000$ basamaklı iki tam sayı için çarpım polinomunun $1999$ katsayısı vardır, dolayısıyla $N = 2048$'dir. Üç dönüşüm $3 \cdot 11\,264 = 33\,792$ karmaşık çarpma, $A_k B_k$ çarpımları ise $2048$ çarpma daha gerektirir. Okul yöntemi, basamaklar arasında $10^6$ çarpım gerektirir.

Bir bilgisayar dönüşümleri yuvarlanmış sayılarla hesaplar. $c_l$ katsayıları tam sayıdır, dolayısıyla en yakın tam sayıya yuvarlama, her hata $\frac12$'den küçük olduğu sürece onları kesin olarak verir. Burada $c_l \le 81 \cdot 1000$'dir. Böyle yirmi çarpımla yaptığımız testte, $53$ ikili basamaklı sayılarla, bütün hatalar $10^{-9}$'un altındaydı. 2 tabanlı dönüşümün doğruluğu genel olarak da iyidir. $\omega_N$'nin kuvvetleri iyi hesaplanırsa, hesaplanan $A$ vektörünün Öklid normundaki bağıl hatası en çok $u \log_2 N$'nin bir sabit katıdır; burada $u = 2^{-53}$ yuvarlama birimidir [@higham2002, Kısım 24.1].

::: check chk:fagr-multiplication
1. @alg:fagr-multiply, derecesi $100$ olan iki polinom için hangi $N$'yi seçer?
2. Yanlışlıkla $N = 2$ kullanılırsa yöntem $(1 + x)(1 - x)$ için ne döndürür?
3. Sonuçlar elde aktarımından önce neden yuvarlanmalıdır?
:::

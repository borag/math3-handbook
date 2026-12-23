---
title: Evrişim
source: content/C1-numerical-analysis/05-trigonometric-fft/04-tgi-convolution.md
source_hash: "3a4c74da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a(x) = 1 + 2x + 3x^2$ ile $b(x) = 4 + 5x$ polinomlarını çarpın. Çarpımda $x^{j}$ teriminin katsayısı $\sum_m a_m b_{j - m}$ toplamıdır. Bu toplam, $j$ sayısını $m + (j - m)$ biçiminde yazmanın bütün yolları üzerinden alınır:
$$ (1 + 2x + 3x^2)(4 + 5x) = 4 + 13x + 22x^2 + 15x^3 . $$
$b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$ çekirdeği ile aynı toplam, bir $a$ sinyalinin hareketli ortalamasıdır. Bu toplam $a$ ve $b$'nin evrişimidir. Uzunlukları $L$ ve $M$ olan listeler için sonucun uzunluğu $L + M - 1$'dir ve $LM$ çarpma gerektirir. Bu kısımda evrişimi üç FFT ile hesaplıyoruz.

## Dairesel evrişim

Dönüşüm girdisini periyodik kabul eder, bu yüzden doğal eşi toplamın periyodik bir biçimidir.

::: definition def:tgi-circular-convolution (Dairesel evrişim)
$a, b \in \mathbb{C}^{N}$ vektörlerinin **dairesel evrişim**i (circular convolution), elemanları şunlar olan $a \circledast b \in \mathbb{C}^{N}$ vektörüdür:
$$ (a \circledast b)_j = \sum_{m = 0}^{N - 1} a_m \, b_{(j - m) \bmod N}, \qquad j = 0, \dots, N - 1 . $$
:::

::: lean def:tgi-circular-convolution
:::

$b$'nin indisi vektörün sonundan başa sarılır. $N = 4$ için $(a \circledast b)_0 = a_0 b_0 + a_1 b_3 + a_2 b_2 + a_3 b_1$ olur. $m \mapsto j - m$ yer değiştirmesi $a$ ile $b$'nin rollerini birbiriyle değiştirdiği için bu çarpım değişmelidir. Matris biçiminde $a \circledast b = C b$ yazılır. Burada $C$, $m$ numaralı sütunu $a$'nın döngüsel olarak $m$ basamak aşağı kaydırılmışı olan dairesel matristir.

$a$'nın ölçeklenmemiş dönüşümünü, @eq:tgi-coefficients içindeki gibi, $\hat{a}$ ile gösteririz.

::: theorem thm:tgi-convolution (Evrişim teoremi)
$a, b \in \mathbb{C}^{N}$ için dairesel evrişimin dönüşümü, dönüşümlerin eleman eleman çarpımıdır:
$$ \widehat{a \circledast b}_k = \hat{a}_k \, \hat{b}_k, \qquad k = 0, \dots, N - 1 . $$ {#eq:tgi-convolution}
:::

::: proof
$l = (j - m) \bmod N$ alalım. $m$ sabitken $j$, $0, \dots, N - 1$ değerlerini aldıkça $l$ de aynı değerleri alır ve $j \equiv m + l \pmod N$ olduğundan $\omega^{-jk} = \omega^{-mk} \omega^{-lk}$ olur. Böylece
$$ \widehat{a \circledast b}_k = \sum_{j} \sum_{m} a_m b_{(j - m) \bmod N} \, \omega^{-jk} = \sum_{m} a_m \omega^{-mk} \sum_{l} b_l \, \omega^{-lk} = \hat{a}_k \hat{b}_k . $$
:::

::: lean thm:tgi-convolution
:::

Bu sonuç **evrişim teoremi** (convolution theorem) olarak bilinir. @prop:tgi-inverse ile birlikte bir algoritma verir: $a$ ve $b$'yi dönüştürün, dönüşümleri eleman eleman çarpın ve geri dönüştürün. $N = 2^{p}$ için bu üç FFT ve $N$ çarpımdır. Toplamla hesabın $N^{2}$ çarpmasına karşılık yaklaşık $\frac{3}{2} N \log_2 N + N$ karmaşık çarpma yapılır. Matris diliyle söylersek, Fourier tabanı her dairesel matrisi köşegenleştirir ve $\hat{a}$ onun özdeğerlerini listeler.

## Sıfır doldurmayla doğrusal evrişim

Polinom çarpımı, sarılmayan bir doğrusal evrişimdir. Dairesel evrişim ise sonucun sonunu başına karıştırır. @fig:tgi-convolution, 16 örnekli bir sinyal ve hareketli ortalama için ikisini de gösterir.

::: figure fig:tgi-convolution {fig=c1-tgi-convolution width=0.95}
(a) $j = 10, \dots, 15$ için $a_j = 1$ olan, uzunluğu 16 olan bir $a$ sinyali ve $b = (\frac{1}{4}, \frac{1}{4}, \frac{1}{4}, \frac{1}{4})$ çekirdeği (vurgulu). (b) Uzunluğu 16 olan dairesel evrişim: düzleştirilmiş sinyalin son üç değeri $\frac{3}{4}, \frac{1}{2}, \frac{1}{4}$, $j = 0, 1, 2$ konumlarına sarılmıştır. (c) 32'ye sıfır doldurarak hesaplanan, uzunluğu 19 olan doğrusal evrişim: aynı değerler $j = 16, 17, 18$ konumlarında durur.
:::

Çare, vektörleri hiçbir şeyin sona ulaşmayacağı kadar uzun yapmaktır.

::: proposition prop:tgi-zero-padding (Sıfır doldurma)
$a$ vektörünün uzunluğu $L$, $b$ vektörünün uzunluğu $M$ olsun ve $N \ge L + M - 1$ olsun. İkisini de sıfırlarla $N$ uzunluğuna tamamlayın. Bu işleme **sıfır doldurma** (zero padding) denir. O zaman doldurulmuş vektörlerin dairesel evrişiminin ilk $L + M - 1$ elemanı, $a$ ve $b$'nin $\sum_m a_m b_{j - m}$ doğrusal evrişimidir ve diğer elemanlar sıfırdır.
:::

::: proof
$0 \le j \le N - 1$ olan bir $j$ seçelim. $m \ge L$ için $a_m b_{(j - m) \bmod N}$ terimi sıfırdır. $m < L$ ve $m > j$ için $(j - m) \bmod N = N + j - m$ indisi en az $N - L + 1 \ge M$ olduğundan, doldurulmuş $b$ orada sıfırdır. Geriye kalan terimlerde $0 \le j - m$ olur, sarılma yoktur ve bunlar doğrusal evrişimin terimleridir. $j \ge L + M - 1$ için bunların her birinde $j - m \ge M$ olur, dolayısıyla hepsi sıfırdır.
:::

::: lean prop:tgi-zero-padding
:::

Go fonksiyonu, $L + M - 1$'e eşit ya da ondan büyük en küçük 2 kuvvetine kadar doldurur ve dairesel evrişimi çağırır:

```go file=examples/C1/fourier/fourier.go region=convolve
m := len(a) + len(b) - 1
n := 1
for n < m {
    n *= 2 // the padded length: a power of 2 that is at least m
}
pa, pb := make([]float64, n), make([]float64, n)
copy(pa, a)
copy(pb, b)
return Circular(pa, pb)[:m]
```

Uzunluğu 1000 olan iki liste için toplam $10^{6}$ çarpma, FFT yolu ise yaklaşık $3.6 \cdot 10^{4}$ çarpma gerektirir. 4 değerlik bir çekirdek için doğrudan toplam daha ucuzdur.

## Uzun tam sayılar

Bir tam sayı, tabanında hesaplanmış bir polinomdur: $123 = 3 + 2 \cdot 10 + 1 \cdot 10^{2}$. Tam sayıları çarpmak için basamaklarını, en düşük basamak önce gelecek biçimde evrişime sokun, sonra elde taşıyın. $123 \times 45$ için $(3, 2, 1)$ ile $(5, 4)$'ün evrişimi $(15, 22, 13, 4)$'tür. Soldan başlayarak elde taşımak $5$, $22 + 1 = 23 \to 3$, $13 + 2 = 15 \to 5$ ve $4 + 1 = 5$ basamaklarını verir, yani $123 \times 45 = 5535$.

Go'daki `Multiply` fonksiyonu 3 ondalık basamaklık blokları, yani 1000 tabanını kullanır, blokları FFT ile evrişime sokar, her elemanı en yakın tam sayıya yuvarlar ve elde taşır. $n$ basamaklı sayılar için okul yöntemi $O(n^{2})$ basamak çarpımı, FFT yöntemi $O(n \log n)$ kayan noktalı işlem gerektirir. Paketin testi, 10 000 basamağa kadar olan sayılar için sonucu Go'nun `math/big` paketiyle karşılaştırır. Schönhage ve Strassen [@schonhage1971], karmaşık sayılar yerine $2^{K} + 1$ modülünde aritmetik kullanarak yöntemi kesin hâle getirdi. Bunun bedeli $O(n \log n \log \log n)$ bit işlemidir. Harvey ve van der Hoeven [@harvey2021] $O(n \log n)$'e ulaştı.

::: pitfall pit:tgi-convolution-rounding
FFT, tam sayıların evrişimini kayan noktalı sayılarla hesaplar. Yöntem ancak her eleman doğru tam sayıya yuvarlanırsa, yani hatası $\frac{1}{2}$'nin altındaysa kesindir. $B$ tabanında $n$ blok için elemanlar $n B^{2}$ gibi büyür ve yuvarlama hataları da onlarla birlikte büyür. 1000 tabanında, her biri $3334$ bloktan oluşan 10 000 basamaklı iki rastgele sayı için elemanlar yaklaşık $8 \cdot 10^{8}$'e ulaşır ve ölçülen hatalar yaklaşık $2 \cdot 10^{-7}$'dir. $10^{6}$ tabanında aynı sayılar $4 \cdot 10^{14}$ civarında elemanlar ve $0.14$ hata verir. Bu, $\frac{1}{2}$'ye fazla yakındır ve biraz daha uzun sayılarda yuvarlama başarısız olur. Tabanı seçmeden önce büyüklüğü kontrol edin.
:::

::: check chk:tgi-convolution
1. $b = (b_0, b_1, b_2, b_3)$ için $(1, 0, 0, 0) \circledast b$ ve $(0, 1, 0, 0) \circledast b$ vektörlerini hesaplayın.
2. $(1, 0, \dots, 0)$ vektörünün dönüşümü nedir ve @eq:tgi-convolution bu konuda ne söyler?
3. Go fonksiyonu, uzunlukları 100 ve 29 olan listeler için hangi $N$ değerini seçer?
:::

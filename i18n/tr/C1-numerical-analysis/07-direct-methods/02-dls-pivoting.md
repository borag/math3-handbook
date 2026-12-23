---
title: Pivotlama
source: content/C1-numerical-analysis/07-direct-methods/02-dls-pivoting.md
source_hash: "bfba709d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:dls-opening içindeki sistemde $10^{-20}$ pivotu sıfır değildir, bu yüzden kesin aritmetikte yok etme çalışır. Kayan noktalı aritmetikte $l_{21} = 10^{20}$ çarpanı çok büyüktür ve $U$'nun $1 - 10^{20}$ elemanı $-10^{20}$'ye yuvarlanır: $A$'nın $1$ elemanı kaybolur. Hesaplanan çarpanlar, $A$'dan çok uzak bir matris olan $\begin{pmatrix} 10^{-20} & 1 \\ 1 & 0 \end{pmatrix}$ matrisinin kesin çarpanlarıdır. Yani sorun küçük pivotun kendisi değil, onun yarattığı büyük elemanlardır.

## Kısmi pivotlama

[[partial-pivoting|Kısmi pivotlama]], $k$. adımdan önce $k$. satırı, $\lvert a_{rk}^{(k)} \rvert$ değeri en büyük olan $r \ge k$ satırıyla değiştirir. Böylece her çarpan için $\lvert l_{ik} \rvert \le 1$ olur. Satır değişimleri bir permütasyon matrisi $P$ içinde toplanır ve ayrışım $PA = LU$ olur. Go programı $P$'yi bir satır numaraları listesi olarak saklar ve değişimleri dizinin satırlarının yerini değiştirerek yapar.

```go file=examples/C1/linsys/linsys.go region=lu-partial
for k := 0; k < n; k++ {
    r := k
    if pivot { // the row with the largest |a_ik| in column k
        for i := k + 1; i < n; i++ {
            if math.Abs(a[i][k]) > math.Abs(a[r][k]) {
                r = i
            }
        }
    }
    if a[r][k] == 0 {
        return nil, ErrSingular
    }
    a[k], a[r] = a[r], a[k]
    p[k], p[r] = p[r], p[k]
    for i := k + 1; i < n; i++ {
        l := a[i][k] / a[k][k] // the multiplier l_ik
        a[i][k] = l
        for j := k + 1; j < n; j++ {
            a[i][j] -= l * a[k][j]
        }
    }
}
```

Go paketinin testi, yukarıdaki sistemin iki çözümünü yazdırır.

```text
no pivoting:      [0 1]
partial pivoting: [1 1]
growth of W_10:   512
```

Örnek: $A = \begin{pmatrix} 1 & 2 \\ 3 & 4 \end{pmatrix}$ için kısmi pivotlama satırların yerini değiştirir ve $PA = LU$ elde edilir; burada $L = \begin{pmatrix} 1 & 0 \\ 1/3 & 1 \end{pmatrix}$ ve $U = \begin{pmatrix} 3 & 4 \\ 0 & 2/3 \end{pmatrix}$'tür.

Her tersinir matrisin kısmi pivotlamayla bir $PA = LU$ ayrışımı vardır: $k$. adımda kalan bloğun ilk sütunu sıfır olamaz, çünkü o zaman $A$ tekil olurdu. Maliyet $\frac{1}{2} n^{2}$ karşılaştırmadır ve bu, $\frac{2}{3} n^{3}$ flop yanında küçüktür.

## Büyüme çarpanı

Küçük çarpanlar elemanların büyümesini durdurmaz. Elemanların büyüklüğü, @sec:dls-backward içindeki hata sınırına girer, bu yüzden ona bir ad veririz.

::: definition def:dls-growth-factor (Pivot büyüme çarpanı)
$A$ üzerindeki yok etmenin **pivot büyüme çarpanı** (pivot growth factor) şudur:
$$ \rho_n = \frac{\max_{i, j, k} \lvert a_{ij}^{(k)} \rvert}{\max_{i, j} \lvert a_{ij} \rvert} , $$
Burada $A^{(1)} = A, A^{(2)}, \dots, A^{(n)} = U$ yok etmenin matrisleridir.
:::

::: lean def:dls-growth-factor
:::

Go fonksiyonu `Growth` aynı döngüleri çalıştırır ve en büyük elemanı tutar:

```go file=examples/C1/linsys/linsys.go region=growth
for j := k + 1; j < n; j++ {
    a[i][j] -= l * a[k][j]
    big = math.Max(big, math.Abs(a[i][j])) // the largest entry so far
}
```

Örnek: @fig:dls-opening içindeki sistem için pivotlamasız $\rho_2 = 10^{20}$ olur. Kısmi pivotlamayla matrisler $A$ ve $U = \begin{pmatrix} 1 & 1 \\ 0 & 1 - 10^{-20} \end{pmatrix}$ olur, dolayısıyla $\rho_2 = 1$ bulunur.

::: proposition prop:dls-growth-bound (Kısmi pivotlamada büyüme)
Tersinir bir $n \times n$ matris üzerinde kısmi pivotlamalı yok etme için $\rho_n \le 2^{n - 1}$ olur. Bu sınıra, köşegeninde ve son sütununda $1$, köşegenin altında $-1$, başka yerlerde $0$ bulunan $W_n$ matrisiyle ulaşılır.
:::

::: proof
Bu, A2'nin @prop:nla-growth önermesidir ve ispatı kısadır. Bir adım $a_{ij}$ elemanını $a_{ij} - l_{ik} a_{kj}$ ile değiştirir ve $\lvert l_{ik} \rvert \le 1$ olduğundan en büyük eleman en çok iki katına çıkar; $n - 1$ adım vardır. $W_n$ için pivot adaylarının hepsinin büyüklüğü 1'dir, bu yüzden hiçbir satırın yeri değişmez ve $k$. adım, son sütunun $k$. satırın altında kalan kısmını iki katına çıkarır. $U$'nun son sütunu $(1, 2, 4, \dots, 2^{n - 1})^{\mathsf T}$ olur.
:::

::: lean prop:dls-growth-bound
:::

$n = 60$ için $2^{59} \approx 5.8 \cdot 10^{17}$ sınırının $u$ ile çarpımı 1'den büyüktür, yani hiçbir şey garanti etmez. Yine de kısmi pivotlama her kütüphanenin yöntemidir. @fig:dls-growth nedenini gösterir: rastgele matrislerde büyüme küçüktür ve $n$ ile yavaş artar. Büyümesi fazla olan matrisler vardır ve bazıları uygulamada ortaya çıkar, ama nadirdir [@trefethenbau1997, Ders 22].

::: figure fig:dls-growth {fig=c1-dls-growth width=0.9}
Kısmi pivotlamanın büyüme çarpanının $n$'ye göre grafiği; iki eksen de 10'un kuvvetleri ölçeğindedir. Noktalar, elemanları bağımsız standart normal olan 1000 rastgele matristir: her $n = 10, 20, \dots, 100$ için 100 tane. Ortalamalarından geçen doğrunun bu eksenlerdeki eğimi $\frac{1}{2}$'ye yakındır. Vurgulu doğru, $\rho_n = 2^{n - 1}$ olan Wilkinson'un $W_n$ matrisidir ve $n = 34$'te grafikten çıkar.
:::

## Tam pivotlama

$k$. adımın pivotu olarak kalan bloğun tamamındaki en büyük elemanı seçen ve onu $(k, k)$ konumuna getirmek için hem satırların hem sütunların yerini değiştiren yönteme **tam pivotlama** (complete pivoting) denir. Sonuç, iki permütasyonlu bir $PAQ = LU$ ayrışımıdır. En kötü durumda büyümesi çok daha küçüktür: Wilkinson şunu ispatlamıştır [@wilkinson1961]
$$ \rho_n \le n^{1/2} \bigl( 2 \cdot 3^{1/2} \cdot 4^{1/3} \cdots n^{1/(n - 1)} \bigr)^{1/2} , $$
Bu sınır $n = 10$ için yaklaşık $19$, $n = 100$ için $3.6 \cdot 10^{3}$ eder ve her $2^{cn}$ kuvvetinden daha yavaş büyür. Pivot araması yaklaşık $\frac{1}{3} n^{3}$ karşılaştırmaya mal olur; bu, flop sayısının yarısıdır. Arama ayrıca verileri matrisin her yerinde taşır. Kısmi pivotlama uygulamada karşılaşılan matrisler için kararlı olduğundan, tam pivotlama yalnızca garantili bir sınır gerektiğinde kullanılır.

::: pitfall pit:dls-scaling
Kısmi pivotlama elemanların büyüklüklerini karşılaştırır, bu yüzden satırların ölçeklenmesine bağlıdır. @fig:dls-opening içindeki sistemin ilk denklemini $10^{30}$ ile çarpın: denklem $10^{10} x_1 + 10^{30} x_2 = 10^{30}$ olur, kısmi pivotlama artık ilk satırı pivot satır olarak tutar ve hesaplanan $x_1$ yine 0 çıkar. Kötü ölçeklenmiş bir sistemin satırlarını, pivot seçimine güvenmeden önce benzer büyüklüklere getirin.
:::

::: check chk:dls-pivoting
1. $A = \begin{pmatrix} 2 & 1 \\ 4 & 1 \end{pmatrix}$ için kısmi pivotlamayla $P$, $L$ ve $U$ matrislerini bulun.
2. $W_3$ için kısmi pivotlama altında büyüme çarpanını hesaplayın.
3. Kısmi pivotlama neden $\lvert l_{ik} \rvert \le 1$ verir ve bu neden $\rho_n$'yi 1 ile sınırlamaz?
:::

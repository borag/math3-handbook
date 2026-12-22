---
title: Rogers-Ramanujan özdeşlikleri
source: content/D2-combinatorics/05-partition-identities/06-ptid-rogers-ramanujan.md
source_hash: "1d136aa6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün şimdiye kadarki özdeşliklerinin ispatları, doğru eşleme ya da involüsyon bulunduktan sonra birkaç satırdan ibaretti. Bu kısmın iki özdeşliği de aynı derecede yalın görünür, ama ispatları bu bölümün sahip olduğundan daha fazla araç ister. Özdeşlikleri iki biçimde ifade ediyoruz, bölüntüler hakkında birer önerme olarak okuyoruz ve makineyle kontrol ediyoruz. İspatlar burada verilmiyor. Bölümün sonundaki notlar onlara yönlendirir.

## Özdeşliklerin iki biçimi

::: theorem thm:ptid-rogers-ramanujan (Rogers-Ramanujan özdeşlikleri) {lean="none: a long proof"}
$q$ değişkenli formal kuvvet serileri olarak,
$$ \sum_{k \ge 0} \frac{q^{k^2}}{(q)_k} = \prod_{n \ge 0} \frac{1}{(1 - q^{5n+1})(1 - q^{5n+4})} , $$ {#eq:ptid-rr-first}
$$ \sum_{k \ge 0} \frac{q^{k^2 + k}}{(q)_k} = \prod_{n \ge 0} \frac{1}{(1 - q^{5n+2})(1 - q^{5n+3})} . $$ {#eq:ptid-rr-second}
:::

Bunlara **Rogers-Ramanujan özdeşlikleri** (Rogers-Ramanujan identities) denir. @def:ptid-q-pochhammer içindeki gösterimle sağ taraflar $1/((q; q^5)_\infty (q^4; q^5)_\infty)$ ve $1/((q^2; q^5)_\infty (q^3; q^5)_\infty)$ olur. Birinci özdeşliğin iki tarafı da $1 + q + q^2 + q^3 + 2q^4$ ile başlar, ikincinin iki tarafı da $1 + q^2 + q^3 + q^4 + q^5 + 2q^6$ ile başlar. Sol taraflar @eq:qan-euler-distinct içindeki seriye benzer, sağ taraflar ise 5 modülünde sabit sınıflardaki parçalardan oluşan bölüntüleri sayar. Sol taraflarda 5 sayısına işaret eden hiçbir şey yoktur.

@eq:ptid-rr-first özdeşliğinin sağ tarafı, @sec:ptid-generating-functions kısmındaki gibi, 5 modülünde 1 ya da 4'e denk parçalardan oluşan bölüntüleri sayar. Sol taraf da bölüntüleri sayar. $\lambda_1 > \lambda_2 > \dots > \lambda_k$ biçiminde $k$ parçalı ve $\lambda_i - \lambda_{i+1} \ge 2$ olan bir bölüntü, $k^2$ hücreli $2k - 1, 2k - 3, \dots, 3, 1$ merdivenini içerir. Bu merdiveni çıkarın: $\lambda_i - (2k - 2i + 1)$ sayıları, sıfırlarla tamamlanmış, en çok $k$ parçalı bir bölüntü oluşturur. Bu bir eşlemedir, dolayısıyla @prop:ptid-at-most-k-parts gereğince $q^{k^2}/(q)_k$ terimi, parçaları arasındaki fark en az 2 olan $k$ parçalı bölüntüleri sayar. İkinci özdeşlik için merdiven $k^2 + k$ hücreli $2k, 2k - 2, \dots, 2$ merdivenidir ve en küçük parça en az 2'dir.

::: corollary cor:ptid-rr-partitions (Özdeşlikler, bölüntüler üzerine önermeler olarak) {lean="none: rests on Rogers-Ramanujan"}
Her $n \ge 0$ için:

1. $n$'nin parçaları arasındaki fark en az 2 olan bölüntülerinin sayısı, $n$'nin parçaları 5 modülünde $\pm 1$'e denk olan bölüntülerinin sayısına eşittir;
2. $n$'nin parçaları arasındaki fark en az 2 olan ve parçaları en az 2 olan bölüntülerinin sayısı, $n$'nin parçaları 5 modülünde $\pm 2$'ye denk olan bölüntülerinin sayısına eşittir.
:::

$n = 9$ için birinci özdeşlikteki her türden beş bölüntü vardır ve @fig:ptid-rogers-ramanujan içinde çizilmiştir. Parçaları arasındaki fark en az 2 olanlar $9$, $8 + 1$, $7 + 2$, $6 + 3$ ve $5 + 3 + 1$'dir. Parçaları $\{1, 4, 6, 9\}$ kümesinden olanlar $9$, $6 + 1 + 1 + 1$, $4 + 4 + 1$, $4 + 1 + 1 + 1 + 1 + 1$ ve dokuz tane 1'dir. İki sırayı eşleştiren doğal bir dönüşüm yoktur.

::: figure fig:ptid-rogers-ramanujan {fig=d2-ptid-rogers-ramanujan width=0.95}
9'un birinci Rogers-Ramanujan özdeşliğindeki bölüntüleri. Üst sıra: parçaları arasındaki fark en az 2 olan beş bölüntü. Alt sıra: 5 modülünde 1 ya da 4'e denk parçalardan oluşan beş bölüntü. Her sıra tek bir renkle boyanmıştır.
:::

@eq:ptid-rr-first özdeşliğinin sol tarafının üçüncü bir okuması vardır. $q^{k^2}/(q)_k$ terimi, Durfee karesinin kenarı $k$ olan ve altında hücre bulunmayan bölüntüleri de sayar, yani her biri en az $k$ olan tam $k$ parçalı bölüntüleri. Bu, iki bölgeden birinin atıldığı @eq:ptid-durfee Durfee özdeşliğidir.

## Kısa tarihçe

L. J. Rogers iki özdeşliği de 1893'te, sonsuz çarpımların açılımı üzerine yazdığı uzun bir makalede ispatladı [@rogers1893]. Makale ilgi görmedi. S. Ramanujan özdeşlikleri 1913'ten önce ispatsız buldu ve P. A. MacMahon bölüntüler üzerine kitabında onları @cor:ptid-rr-partitions içindeki biçimlerle ifade etti [@macmahon1916]. MacMahon'ın ispatı yoktu, iki tarafın katsayılarını elle kontrol etti. 1917'de Ramanujan Rogers'ın makalesini buldu ve I. Schur özdeşlikleri, iki toplamı yaklaşıklayan polinomlarla, bağımsız olarak yeniden ispatladı [@schur1917]. Schur özdeşlikleri bölüntü sınıfları arasındaki eşitlikler olarak ifade etti, kullandığımız biçim budur.

Eşleme yoluyla ispat için 1981'i beklemek gerekti. A. M. Garsia ve S. C. Milne, Bölüm 1'deki involüsyon ilkesiyle (@thm:invol-garsia-milne) bir ispat kurdu [@garsiamilne1981]. Onların dönüşümü birkaç daha yalın özdeşliğin eşlemelerini birleştirir ve uzundur. @fig:ptid-rogers-ramanujan içindeki iki aile arasında yalın bir eşleme bilinmemektedir.

## Makineyle kontrol

Her özdeşliğin iki tarafı, MacMahon'ın küçük $n$ için elle yaptığı gibi, $N$'ye göre polinom zamanda tüm $n \le N$ için karşılaştırılabilir. `examples/D2/partitions` içindeki `RogersRamanujan` fonksiyonu, $a = 0$ ya da $a = 1$ için üç liste hesaplar. Birincisi, en çok $k$ parçalı bölüntüler kullanılarak $\sum_k q^{k^2 + ak}/(q)_k$ toplamının katsayılarıdır. İkincisi, parçaları arasındaki fark en az 2 olan ve $a$'dan büyük olan bölüntüleri sayar. Bunun için, $n$'nin bu özellikteki ve parçaları en çok $m$ olan bölüntülerinin sayısı olan $g_m(n)$ sayılarını ve şu kuralı kullanır:
$$ g_m(n) = g_{m-1}(n) + g_{m-2}(n - m) , $$ {#eq:ptid-gap-recurrence}
Buradaki ikinci terim en büyük parçası $m$ olanları sayar, çünkü sonraki parça en çok $m - 2$'dir. Üçüncü liste, @alg:partition-numbers yöntemiyle, 5 modülünde $a + 1$ ya da $4 - a$'ya denk parçalardan oluşan bölüntüleri sayar.

```go file=examples/D2/partitions/partitions.go region=rogers-ramanujan
sum = make([]int64, N+1)
for k := 0; k*k+a*k <= N; k++ {
    // q^(k^2 + ak) times the partitions into at most k parts
    c := make([]int64, N+1)
    c[0] = 1
    for j := 1; j <= k; j++ {
        for m := j; m <= N; m++ {
            c[m] += c[m-j]
        }
    }
    for m := 0; m+k*k+a*k <= N; m++ {
        sum[m+k*k+a*k] += c[m]
    }
}
// g[m][n]: partitions of n, parts > a, at most m, differing by >= 2
g := make([][]int64, N+1)
for m := range g {
    g[m] = make([]int64, N+1)
    g[m][0] = 1
    for n := 1; n <= N; n++ {
        if m > 0 {
            g[m][n] = g[m-1][n]
        }
        if m > a && n >= m {
            g[m][n] += g[max(m-2, 0)][n-m]
        }
    }
}
gaps = g[N]
mod5 = make([]int64, N+1)
mod5[0] = 1
for j := 1; j <= N; j++ {
    if j%5 == a+1 || j%5 == 4-a {
        for m := j; m <= N; m++ {
            mod5[m] += mod5[m-j]
        }
    }
}
```

Testler fonksiyonu $N = 200$ ile $a$'nın her iki değeri için çalıştırır ve üç listenin uyuştuğunu kontrol eder. $n = 200$ için sayılar birinci özdeşlikte $36\,751\,595$, ikincide $22\,958\,885$'tir. Bu, @thm:ptid-rogers-ramanujan teoremini $n \le 200$ için kontrol eder ve bir ispattan çok uzaktır. Her ispatın geçmesi gereken bir testtir ve önermedeki bir baskı hatasını yakalardı.

::: check chk:ptid-rogers-ramanujan
1. 10'un parçaları arasındaki fark en az 2 olan bölüntülerini ve 10'un 5 modülünde $\pm 1$'e denk parçalardan oluşan bölüntülerini listeleyin.
2. İkinci özdeşlik ve $n = 10$ için aynısını yapın.
3. $\sum_k q^{k^2}/(q)_k$ serisinde $q^9$'un katsayısını terim terim bulun.
:::

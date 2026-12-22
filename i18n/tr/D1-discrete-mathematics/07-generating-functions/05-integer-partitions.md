---
title: Tam sayı bölüntüleri
source: content/D1-discrete-mathematics/07-generating-functions/05-integer-partitions.md
source_hash: "1d0463bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Terimlerin sırası önemli değilse, 5'i pozitif tam sayıların toplamı olarak kaç yolla yazabiliriz? Yedi yol vardır: $5$, $4 + 1$, $3 + 2$, $3 + 1 + 1$, $2 + 2 + 1$, $2 + 1 + 1 + 1$ ve $1 + 1 + 1 + 1 + 1$. Bu, bir kez daha para üstü verme problemidir; her $1, 2, 3, \dots$ değerinde bir madenî para vardır. Bölüm 2'deki on iki katlı yol bu toplamlarla özdeş toplar ve özdeş kutular hücrelerinde karşılaşmıştı (@fig:twelvefold-way).

::: definition def:integer-partition (Tam sayı bölüntüsü)
$n \ge 0$ bir tam sayı olsun. $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_\ell$ ve $\lambda_1 + \dots + \lambda_\ell = n$ olacak biçimde pozitif tam sayılardan oluşan sonlu bir $\lambda = (\lambda_1, \lambda_2, \dots, \lambda_\ell)$ listesine $n$'nin bir **tam sayı bölüntüsü** (integer partition) denir. $\lambda_i$ sayıları bölüntünün parçalarıdır. $n$'nin tam sayı bölüntülerinin sayısını $p(n)$ ile yazarız.
:::

::: lean def:integer-partition
:::

Parçalar en büyükten en küçüğe doğru sıralanır, bu yüzden $n$'yi sırayı yok sayarak toplam olarak yazmanın her yolu tek bir liste verir. Bir bölüntüyü $3 + 1 + 1$ gibi bir toplam olarak da yazarız. 0 sayısının tek bir bölüntüsü vardır, boş liste; bu yüzden $p(0) = 1$ olur. İlk değerler şunlardır:
$$ p(0), p(1), \dots, p(12) = 1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42, 56, 77 . $$
Bunlar, bir kümeyi bloklara ayıran F1 Bölüm 6'daki küme bölüntüleri değildir. Bölüm 8 iki türü karşılaştırır.

Bir bölüntünün bir resmi vardır. Ferrers diyagramında $\lambda_i$ parçası için $\lambda_i$ hücreli bir satır bulunur. Satırlar yukarıdan aşağıya dizilir ve sola yaslanır. @fig:gf-ferrers içindeki resim, 5'in yedi bölüntüsünü gösterir. Bölüm 8 diyagramları sütunlara göre okur ve bu, aynı sayının ikinci bir bölüntüsünü verir.

::: figure fig:gf-ferrers {fig=d1-ferrers width=0.95}
5'in yedi bölüntüsünün Ferrers diyagramları. Bir bölüntünün her parçası için bir hücre satırı vardır ve en büyük parça en üsttedir. Her diyagramda 5 hücre vardır.
:::

## Euler çarpımı

$n$'nin bir bölüntüsü, $k = 1, 2, \dots$ için $k$'ye eşit parçalarının sayısı olan $m_k$ sayılarıyla belirlenir ve bu sayılar $1 \cdot m_1 + 2 \cdot m_2 + 3 \cdot m_3 + \dots = n$ eşitliğini sağlar. Parçaları en çok $K$ olan bölüntüler için, $1, \dots, K$ değerleriyle @prop:gf-change şunu verir:
$$ \sum_{n \ge 0} p_{\le K}(n) \, x^n = \prod_{k=1}^{K} \frac{1}{1 - x^k} , $$ {#eq:gf-partitions-at-most}
burada $p_{\le K}(n)$, $n$'nin bütün parçaları en çok $K$ olan bölüntülerinin sayısıdır. $n$'nin bir bölüntüsünde $n$'den büyük parça olmaz. Bu yüzden her $K \ge n$ için $p_{\le K}(n) = p(n)$ olur ve @eq:gf-partitions-at-most içindeki $x^n$ katsayısı $K \ge n$ olduktan sonra değişmez.

Bunu serilerin sonsuz çarpımını tanımlamak için kullanırız. $B_1(x), B_2(x), \dots$ seriler olsun ve her $n$ için $B_1(x) \cdots B_K(x)$ içindeki $x^n$ katsayısı bütün büyük $K$ değerleri için aynı olsun. O zaman $\prod_{k \ge 1} B_k(x)$, $x^n$ katsayısı bu ortak değer olan seridir. Bu anlamda Euler'in teoremini ispatlamış olduk.

::: theorem thm:euler-partition-product (Bölüntüler için Euler çarpımı)
Bölüntü sayılarının üreteç fonksiyonu şudur:
$$ \sum_{n \ge 0} p(n) \, x^n = \prod_{k \ge 1} \frac{1}{1 - x^k} = \frac{1}{(1 - x)(1 - x^2)(1 - x^3) \cdots} . $$ {#eq:gf-euler-product}
:::

::: lean thm:euler-partition-product
:::

Aynı yöntem, parçalar üzerinde başka koşullar bulunan bölüntüleri de sayar. Parçalar pozitif tam sayılardan oluşan bir $S$ kümesinde olmak zorundaysa, yalnızca $k \in S$ için $\frac{1}{1 - x^k}$ çarpanlarını tutun. Her parça en çok bir kez kullanılabiliyorsa, bir $k$ parçası $m_k = 0$ ya da $1$ kez kullanılır. O zaman $k$ için çarpan $1 + x^k$ olur ve
$$ \sum_{n \ge 0} q(n) \, x^n = \prod_{k \ge 1} (1 + x^k) , $$ {#eq:gf-distinct-product}
burada $q(n)$, $n$'nin parçaları birbirinden farklı olan bölüntülerini sayar. $\prod_{k=1}^{K} (1 + x^k)$ içindeki $x^n$ katsayısı da yine $K \ge n$ olduğunda değişmez.

## Tek parçalar ve farklı parçalar

6'nın bütün parçaları tek sayı olan bölüntüleri $5 + 1$, $3 + 3$, $3 + 1 + 1 + 1$ ve $1 + 1 + 1 + 1 + 1 + 1$'dir. 6'nın parçaları birbirinden farklı olan bölüntüleri $6$, $5 + 1$, $4 + 2$ ve $3 + 2 + 1$'dir. Her türden dört bölüntü var ve bu bir rastlantı değildir.

::: theorem thm:odd-equals-distinct (Tek sayı olan parçalar ve farklı parçalar)
Her $n \ge 0$ için, $n$'nin bütün parçaları tek sayı olan bölüntülerinin sayısı, $n$'nin parçaları birbirinden farklı olan bölüntülerinin sayısına eşittir.
:::

::: proof
Her $k \ge 1$ için $1 + x^k = \frac{1 - x^{2k}}{1 - x^k}$ olur, çünkü $(1 + x^k)(1 - x^k) = 1 - x^{2k}$. Bir $K \ge 1$ sabitleyin ve $k = 1, \dots, K$ üzerinden çarpın:
$$ \prod_{k=1}^{K} (1 + x^k) = \frac{(1 - x^2)(1 - x^4) \cdots (1 - x^{2K})}{(1 - x)(1 - x^2) \cdots (1 - x^K)} . $$
Paydadaki $j$ çift olan her $1 - x^{j}$ çarpanı, payın $1 - x^{j}$ çarpanıyla sadeleşir, çünkü $j \le K \le 2K$. Geriye kalan şudur:
$$ \prod_{k=1}^{K} (1 + x^k) = \prod_{\substack{j \le K \\ j \text{ tek}}} \frac{1}{1 - x^j} \cdot \prod_{K < 2k \le 2K} (1 - x^{2k}) . $$
Son çarpım, 1 ile derecesi $K$'den büyük terimlerin toplamıdır. $n \le K$ için iki yandaki $x^n$ katsayılarını karşılaştırın: $n$'nin, parçaları birbirinden farklı ve en çok $K$ olan bölüntülerinin sayısı, bütün parçaları tek sayı ve en çok $K$ olan bölüntülerinin sayısına eşittir. $n \le K$ olduğundan, parçalar üzerindeki $K$ sınırı bir koşul değildir ve teorem çıkar.
:::

::: lean thm:odd-equals-distinct
:::

İspat, serilerle yapılan bir hesaptır ve bir türün bölüntüsünü öbür türün bölüntüsüne nasıl çevireceğimiz konusunda hiçbir ipucu vermez. J. W. L. Glaisher 1883'te böyle bir birebir eşleme buldu [@glaisher1883]. Eşleme iki olguyu kullanır. Her pozitif tam sayı, $m$ tek sayı ve $j \ge 0$ olmak üzere tek bir yolla $m \cdot 2^j$ olarak yazılır; ayrıca tek bir yolla farklı 2 kuvvetlerinin toplamı olarak yazılır, bu da onun ikili gösterimidir.

::: proof (Glaisher'in ispatı)
$\lambda$, $n$'nin bütün parçaları tek sayı olan bir bölüntüsü olsun ve $m$ tek sayısı parça olarak $r_m$ kez geçsin. $r_m$'yi ikili olarak, farklı $2^{j}$ kuvvetlerinin toplamı biçiminde yazın. $r_m$ tane $m$ parçasını, $r_m$ içindeki her $2^j$ kuvveti için bir tane olmak üzere $m \cdot 2^{j}$ parçalarıyla değiştirin. Parçaların toplamı değişmez, çünkü $\sum_j m 2^j = m r_m$. Yeni parçalar farklıdır: bunlardan ikisi $m$ ve $m'$ tek sayı olmak üzere $m 2^j$ ve $m' 2^{j'}$ biçimindedir ve eşitlerse $m = m'$ ve $j = j'$ olur. Tersine, $\mu$, $n$'nin parçaları birbirinden farklı olan bir bölüntüsü olsun. Her parçayı $m$ tek sayı olmak üzere $m 2^j$ biçiminde yazın ve onu $2^j$ tane $m$ parçasıyla değiştirin. Bu, bütün parçaları tek sayı olan bir bölüntü verir. Tek sayı olan her $m$ için, $\mu$'nün $m 2^j$ parçalarının $j$ değerleri farklıdır, bu yüzden bunlar $r_m = \sum 2^j$ tane $m$ parçası verir ve $r_m$'nin ikili gösterimi aynı parçaları geri verir. Yani iki fonksiyon birbirini geri alır ve ikisi de birebir örtendir.
:::

@fig:gf-glaisher içindeki resim, eşlemeyi 15'in $5 + 3 + 3 + 1 + 1 + 1 + 1$ bölüntüsü üzerinde gösterir. 5 parçası bir kez geçer ve olduğu gibi kalır. 3 parçası $2 = 2^1$ kez geçer ve $3 \cdot 2 = 6$ olur. 1 parçası $4 = 2^2$ kez geçer ve $1 \cdot 4 = 4$ olur. Görüntü $6 + 5 + 4$'tür.

::: figure fig:gf-glaisher {fig=d1-odd-distinct width=0.9}
Glaisher'in eşlemesi, 15'in bütün parçaları tek sayı olan $5 + 3 + 3 + 1 + 1 + 1 + 1$ bölüntüsü üzerinde. Eşit parçalar, büyüklükleri sayılarındaki 2 kuvvetleri olan gruplar hâlinde birleştirilir: iki 3 parçası bir 6 parçası, dört 1 parçası bir 4 parçası yapar. Görüntü olan $6 + 5 + 4$ bölüntüsünün parçaları farklıdır.
:::

## Bölüntü sayılarını hesaplamak

Euler çarpımı bir algoritma da verir. 1 serisiyle başlayın, $k = 1, 2, \dots, n$ için $\frac{1}{1 - x^k}$ ile çarpın ve katsayıları $x^n$'ye kadar tutun. $\frac{1}{1 - x^k}$ ile çarpma, $1 - x^k$ ile çarpmanın tersidir. $B(x) = \frac{A(x)}{1 - x^k}$ ise $B(x) = A(x) + x^k B(x)$ olur, yani $b_m = a_m + b_{m-k}$. $m = k, k + 1, \dots, n$ değerlerini artan sırayla dolaşırken $b_{m-k}$ değeri gerektiği anda zaten bilinir. Bu yüzden güncelleme katsayıların üzerine yazarak yapılabilir.

::: algorithm alg:partition-numbers (Bölüntü sayıları)
1. girdi: $n \ge 0$
2. $r_0 = 1$ ve $1 \le m \le n$ için $r_m = 0$ olsun
3. 1'den $n$'ye kadar her $k$ için
4. | $k$'den $n$'ye kadar her $m$ için
5. | | $r_m = r_m + r_{m-k}$ olsun
6. $p(0), \dots, p(n)$ olan $r_0, \dots, r_n$ sayılarını döndürün
:::

::: lean alg:partition-numbers
:::

$k$ için yapılan turdan sonra $r_m$ sayısı, @eq:gf-partitions-at-most gereğince $p_{\le k}(m)$ olur, yani $m$'nin parçaları en çok $k$ olan bölüntülerinin sayısı. Algoritma yaklaşık $n^2/2$ toplama yapar. Sayılar hızla büyür, bu yüzden `examples/D1/partitions` içindeki Go sürümü `math/big` paketinin büyük tam sayılarını kullanır:

```go file=examples/D1/partitions/partitions.go region=dp
row := make([]*big.Int, n+1)
for m := range row {
    row[m] = big.NewInt(0)
}
row[0].SetInt64(1) // the empty partition

// multiply by 1/(1 - x^k) for k = 1, ..., n
for k := 1; k <= n; k++ {
    for m := k; m <= n; m++ {
        row[m].Add(row[m], row[m-k]) // use the part k once more
    }
}
return row
```

Aynı paket $p(n)$'yi ikinci bir yolla da hesaplar: @exr:gf-pentagonal içindeki Euler beşgen indirgeme bağıntısıyla. Testler, iki yolun $n \le 1000$ için aynı sonucu verdiğini kontrol eder. Ayrıca @thm:odd-equals-distinct teoremini $n \le 200$ için, @eq:gf-distinct-product çarpanlarıyla ve tek sayı olan parçaların çarpanlarıyla aynı döngüyü kullanarak kontrol ederler. Paketteki örnek $p(100)$ ve $p(200)$ değerlerini, sonra $p(1000)$ değerini ve onun basamak sayısını yazdırır:

```text
190569292 3972999029388
24061467864032622473692149727991 32
```

Demek ki $p(n)$, $2^n$'den çok daha yavaş, ama $n$'nin her kuvvetinden daha hızlı büyür. G. H. Hardy ve S. Ramanujan onun büyümesini 1918'de buldu [@hardyramanujan1918]:
$$ p(n) \approx \frac{1}{4n\sqrt{3}} \, e^{\pi \sqrt{2n/3}} , $$
Bu, iki tarafın oranının 1'e yakınsaması anlamındadır. @fig:gf-partition-growth içindeki resim iki tarafı karşılaştırır. $n = 1000$ için oran yaklaşık $0.986$'dır.

::: figure fig:gf-partition-growth {fig=d1-partition-growth width=0.85}
$n \le 200$ için $p(n)$ bölüntü sayıları, logaritmik ölçekte noktalar olarak. Eğri, Hardy ve Ramanujan'ın tahminidir. $p(n)$'nin tahmine oranı $100 \le n \le 200$ için 0.9 ile 1 arasındadır ve 1'e yakınsar.
:::

::: check chk:gf-partitions
1. 7'nin, parçaları birbirinden farklı olan bölüntülerini ve bütün parçaları tek sayı olan bölüntülerini listeleyin.
2. Glaisher'in eşlemesini $3 + 3 + 3 + 1 + 1$ üzerinde, tersini de $12 + 5$ üzerinde uygulayın.
3. @alg:partition-numbers algoritmasını elle uygulayarak $m \le 6$ için $p_{\le 2}(m)$ değerlerini bulun.
:::

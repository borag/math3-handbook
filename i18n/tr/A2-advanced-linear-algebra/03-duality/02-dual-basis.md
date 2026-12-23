---
title: Dual taban
source: content/A2-advanced-linear-algebra/03-duality/02-dual-basis.md
source_hash: "969d7873"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$'nin bir tabanı koordinatlar verir ve her koordinat bir fonksiyoneldir. $V$ sonlu boyutlu olduğunda bu koordinat fonksiyonelleri $V^{*}$'nin bir tabanını oluşturur. Bu kısım bunu ispatlar ve $F^n$'nin bir tabanının dual tabanını hesaplar.

## Koordinatlar fonksiyonellerdir

$b_1, \dots, b_n$, $V$'nin bir tabanı olsun. $V$ içindeki her $v$, tek bir skaler listesi için $v = c_1 b_1 + \dots + c_n b_n$ biçimindedir. Bu liste $v$'nin [[coordinate-vector|koordinatları]]dır. $v \mapsto c_i$ dönüşümü doğrusaldır, çünkü $u + v$'nin koordinatları koordinatların toplamıdır. Bu dönüşüm $b_i$'yi 1'e, diğer $b_j$'leri 0'a götürür.

::: definition def:dual-basis (Dual taban)
$b_1, \dots, b_n$, $V$'nin bir tabanı olsun. **Dual taban** (dual basis), şu koşulu sağlayan $\varphi_1, \dots, \varphi_n$ fonksiyonelleri listesidir:
$$ \varphi_i(b_j) = \delta_{ij} = \begin{cases} 1 & \text{eğer } i = j , \\ 0 & \text{eğer } i \neq j . \end{cases} $$ {#eq:dual-delta}
:::

::: lean def:dual-basis
:::

@thm:fld-free-on-basis gereğince, tabanda bu değerleri alan tek bir $\varphi_i \colon V \to F$ doğrusal dönüşümü vardır. Bu yüzden tanım anlamlıdır. $\varphi_i$ fonksiyoneli $i$. koordinattır: $\varphi_i(v) = c_i$. $\delta_{ij}$ sembolü Kronecker deltasıdır.

::: theorem thm:dual-basis (Dual taban bir tabandır)
$b_1, \dots, b_n$, $V$'nin bir tabanı ve $\varphi_1, \dots, \varphi_n$ onun dual tabanı olsun. O zaman $\varphi_1, \dots, \varphi_n$, $V^{*}$'nin bir tabanıdır ve $V^{*}$ içindeki her $\varphi$ ile $V$ içindeki her $v$ için
$$ \varphi = \sum_{i=1}^{n} \varphi(b_i) \, \varphi_i , \qquad v = \sum_{i=1}^{n} \varphi_i(v) \, b_i . $$ {#eq:dual-expansions}
Özel olarak $\dim V^{*} = \dim V$.
:::

::: proof
İkinci formül, $\varphi_i(v)$'nin $v$'nin $i$. koordinatı olduğunu söyler. Bunu yukarıda gördük. Birinci formül için, her iki taraf da $V \to F$ doğrusal dönüşümleridir ve sağ taraf $b_j$ üzerinde $\sum_i \varphi(b_i) \delta_{ij} = \varphi(b_j)$ verir. Bir tabanda eşit olan iki doğrusal dönüşüm eşittir (@thm:fld-free-on-basis). Demek ki $\varphi_i$'ler $V^{*}$'yi gerer. Bunlar bağımsızdır: $\sum_i a_i \varphi_i = 0$ ise iki tarafı $b_j$'ye uygulayın, $a_j = 0$ bulursunuz.
:::

::: lean thm:dual-basis
:::

@eq:dual-expansions içindeki birinci formül, bir fonksiyonelin dual tabandaki koordinatlarının onun tabandaki değerleri olduğunu söyler. İki formül birbirinin ayna görüntüsüdür.

## F^n'nin dual tabanı

$b_1, \dots, b_n$, $F^n$'nin bir tabanı olsun ve $B$, sütunları $b_1, \dots, b_n$ olan matris olsun. $B$ tersinirdir. @ex:dual-rows gereğince her $\varphi_i$ fonksiyoneli bir satırdır. @eq:dual-delta koşulları, $\varphi_i$ satırı çarpı $B$'nin $j$. sütununun $\delta_{ij}$ olduğunu söyler. $\varphi_1, \dots, \varphi_n$ satırlarını bir $\Phi$ matrisine koyun. O zaman koşullar $\Phi B = I$ der, yani $\Phi = B^{-1}$.

::: algorithm alg:dual-basis (F^n tabanının dual tabanı)
1. sütunları $b_1, \dots, b_n$ olan $B$ matrisiyle $n \times 2n$ boyutlu $[B \mid I]$ matrisini kurun
2. onu @alg:fld-rref ile indirgenmiş basamak biçimine getirin
3. sol blok $I$ değilse durun: $b_j$'ler bir taban değildir
4. sağ blok $B^{-1}$'dir; satırlarını $\varphi_1, \dots, \varphi_n$ olarak döndürün
:::

```go file=examples/A2/dual/dual.go region=dualbasis
m := make([][]E, n) // the n by 2n matrix [B | I]
for i := 0; i < n; i++ {
    m[i] = make([]E, 2*n)
    for j := 0; j < n; j++ {
        m[i][j] = b[j][i] // column j of B is the vector b_j
        m[i][n+j] = f.Zero()
    }
    m[i][n+i] = f.One()
}
r, piv := field.RREF(f, m)
if len(piv) < n || piv[n-1] != n-1 {
    return nil, ErrNotBasis // B is singular
}
phi := make([][]E, n) // r is [I | B^-1]; row i of B^-1 is phi_i
for i := 0; i < n; i++ {
    phi[i] = r[i][n:]
}
```

Program, Bölüm 1'deki her cisim üzerinde çalışır. Testleri, $\mathbb{F}_7^4$ ve $\mathbb{Q}^3$ içindeki rastgele tabanlar için $\varphi_i(b_j) = \delta_{ij}$ olduğunu kontrol eder. Maliyet tek bir satır indirgemesininki kadardır, yaklaşık $n^3$ işlem.

::: example ex:dual-skew (Düzlemde eğik bir taban)
$\mathbb{R}^2$'de $b_1 = (2, 1)$ ve $b_2 = (1, 1)$ alın. O zaman
$$ B = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \qquad B^{-1} = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}, $$
yani $\varphi_1(x, y) = x - y$ ve $\varphi_2(x, y) = -x + 2y$. Kontrol edin: $\varphi_1(b_1) = 1$, $\varphi_1(b_2) = 0$, $\varphi_2(b_1) = 0$, $\varphi_2(b_2) = 1$. $v = (3, 1)$ vektörünün koordinatları $\varphi_1(v) = 2$ ve $\varphi_2(v) = -1$'dir ve gerçekten $2 b_1 - b_2 = (3, 1)$.
:::

@fig:dual-basis-skew içindeki resim bu örneği gösteriyor. $\varphi_1 = 0$ seviye doğrusu $b_2$'den geçen doğrudur ve $\varphi_1 = 1$ doğrusu $b_1$'in ucundan geçer. Yani $\varphi_1$, bir vektörün $b_1$ doğrultusunda ne kadar gittiğini, $b_2$ doğrultusu boyunca sayarak ölçer.

::: figure fig:dual-basis-skew {fig=a2-dual-basis-skew width=1}
$b_1 = (2, 1)$, $b_2 = (1, 1)$ tabanının dual tabanı. (a) $\varphi_1 = x - y$ fonksiyonelinin seviye doğruları $b_2$'ye paraleldir. $\varphi_1 = 0$ doğrusu $b_2$'yi, $\varphi_1 = 1$ doğrusu $b_1$'in ucunu içerir. (b) $\varphi_2 = -x + 2y$ fonksiyonelinin seviye doğruları $b_1$'e paraleldir ve roller yer değiştirmiştir.
:::

::: pitfall pit:dual-depends-on-all ($\varphi_1$ fonksiyoneli bütün tabana bağlıdır)
$\varphi_1$'in $b_1$ tarafından belirlendiğini düşünmek doğaldır. Ama öyle değildir. @ex:dual-skew içindeki $b_1 = (2, 1)$'i tutun ve $b_2$'yi $(0, 1)$ ile değiştirin. Yeni ters matris $\varphi_1(x, y) = x/2$ verir, $x - y$ değil. $\varphi_1$'in seviye doğruları $b_2$'ye paraleldir, bu yüzden $b_2$ döndüğünde onlar da döner. Tabanın geri kalanı olmadan “$b_1$ vektörünün dual fonksiyoneli” diye bir şey yoktur.
:::

## Matrisler ve iz

$F^{n \times n}$ uzayının, $(i, j)$ yerinde 1, başka yerlerde 0 olan $E_{ij}$ matris birimlerinden oluşan bir tabanı vardır. @thm:dual-basis gereğince dual taban, $X \mapsto x_{ij}$ eleman fonksiyonellerinden oluşur. Yani $F^{n \times n}$ üzerindeki her fonksiyonel $f(X) = \sum_{i, j} f(E_{ij}) \, x_{ij}$ biçimindedir. $E_{ij} E_{kl} = \delta_{jk} E_{il}$ çarpım kuralı da izi belirler.

::: proposition prop:dual-trace-unique (İz, f(XY) = f(YX) koşulunu sağlayan tek fonksiyoneldir) {lean="none: Mathlib has the trace, but not this property that fixes it up to a scalar; the proof is a computation with the matrix units"}
$f$, bütün $X$ ve $Y$ matrisleri için $f(XY) = f(YX)$ olan, $F^{n \times n}$ üzerinde bir fonksiyonel olsun. O zaman bir $c$ skaleri için $f = c \operatorname{tr}$ olur.
:::

::: proof
$i \neq j$ olsun. O zaman $E_{ij} = E_{ii} E_{ij}$, ama $E_{ij} E_{ii} = 0$, dolayısıyla $f(E_{ij}) = f(E_{ij} E_{ii}) = f(0) = 0$. Sonra, $E_{ij} E_{ji} = E_{ii}$ ve $E_{ji} E_{ij} = E_{jj}$, yani $f(E_{ii}) = f(E_{jj})$. Bu ortak değere $c$ deyin. O zaman $f(X) = \sum_{i, j} f(E_{ij}) x_{ij} = c \sum_i x_{ii} = c \operatorname{tr} X$.
:::

İz için $\operatorname{tr}(XY) = \operatorname{tr}(YX)$ geçerlidir, bu yüzden önerme, bu kuralı sağlayan tek fonksiyonelin, bir çarpan farkıyla, iz olduğunu söyler. İzin bu kadar sık karşımıza çıkmasının bir nedeni budur: iz kaçınılmazdır.

## Sonsuz boyut

@thm:dual-basis teoreminde taban sonludur ve ispat bunu @eq:dual-expansions içindeki birinci formülde, yani sonlu bir toplamda kullanır. Bu olmadan teorem geçerli değildir.

::: example ex:dual-polys-not-basis (Katsayı fonksiyonelleri germez)
$V = F[x]$ uzayını $1, x, x^2, \dots$ tabanıyla alın ve $\varphi_k$, $x^k$'nin katsayısını okuyan fonksiyonel olsun. Bu $\varphi_k$'ler @eq:dual-delta koşulunu sağlar ve bağımsızdır. $V^{*}$'yi germezler. $\operatorname{ev}_1(p) = p(1)$ fonksiyoneli, yani bütün katsayıların toplamı, $\sum_{k \leq N} a_k \varphi_k$ biçiminde sonlu bir bileşim değildir: böyle bir bileşim $x^{N+1}$ üzerinde 0'dır, oysa $\operatorname{ev}_1(x^{N+1}) = 1$.
:::

Yani sonsuz boyutta koordinat fonksiyonelleri bağımsızdır ama $V^{*}$, onların gerdiği uzaydan büyüktür. $F[x]$ üzerindeki bir fonksiyonel $x^k$ tabanında serbesttir, bu yüzden $\varphi(x^k)$ değerleri, sonsuz tanesi sıfırdan farklı olacak biçimde bile, herhangi değerler olabilir. Düzeyi 4 olan bir alıştırma, $V^{*}$'nin boyutunun $V$'ninkinden bile büyük olduğunu gösterir.

::: check chk:dual-basis
1. $\mathbb{R}^2$'de $b_1 = (1, 0)$, $b_2 = (1, 1)$ tabanının dual tabanını bulun.
2. Bu dual tabanla $v = (5, 3)$ vektörünün koordinatlarını bulun.
3. $\varphi_1, \varphi_2, \varphi_3$, $V$'nin bir tabanının dual tabanı olsun. $\varphi(b_1) = 2$, $\varphi(b_2) = 0$, $\varphi(b_3) = -1$ olan $\varphi$ fonksiyonelini dual tabanda yazın.
:::

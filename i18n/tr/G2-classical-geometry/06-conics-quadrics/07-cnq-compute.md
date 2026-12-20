---
title: Bilgisayarla konikler
source: content/G2-classical-geometry/06-conics-quadrics/07-cnq-compute.md
source_hash: "527dbe57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

examples/G2/conic paketi, katsayıları kesir olan koniklerle Go'nun `math/big` kütüphanesinin kesin aritmetiğiyle hesap yapar. Bir konik, $x^2$, $xy$, $y^2$, $x$, $y$ ve $1$ için katsayılarla saklanır. Bu yüzden program, @def:cnq-conic-matrix ile tanımlanan $\hat A$ matrisini bulmak için $xy$, $x$ ve $y$ katsayılarını ikiye böler. Kesin kesirler burada önemlidir: bir determinant $0$'dan geçerken tür değişir ve bir yuvarlama hatası dejenere bir koniği iki taraftan birine itebilir.

## Bir koniğin türü

@thm:cnq-affine-classification gereğince bir koniğin türü iki imza ile verilir. Program bir imzayı simetrik yok etme ile bulur: matrisi satır işlemleriyle köşegen yapar ve her işlemin ardından aynı işlemi sütunlara uygular, böylece her yeni matris bir öncekine kongrüenttir. Henüz kullanılmamış satırlardaki bir $a_{pp}$ köşegen elemanının $0$ olmadığını varsayın. O zaman program, öbür satır ve sütunlardan bunların katlarını çıkararak $p$ satırını ve sütununu temizler ve $a_{pp}$ sayısının işaretini sayar. Bu köşegen elemanların hepsi $0$ ise ama bir $a_{ij} \ne 0$ varsa, önce $j$ satırını ve sütununu $i$ satırına ve sütununa ekler. Yeni köşegen eleman $a_{ii} + 2 a_{ij} + a_{jj} = 2 a_{ij} \ne 0$ olur. Geriye kalan elemanların hepsi $0$ olunca sayım biter.

::: algorithm alg:cnq-classify (Bir koniğin afin türü)
1. $A$ ve $\hat A$ matrislerini kurun; $A = 0$ ise durun: $q$ bir konik değildir
2. $A$'nın $(n_+, n_-)$ ve $\hat A$'nın $(\hat n_+, \hat n_-)$ imzalarını hesaplayın
3. $n_- > n_+$ ise ya da $n_- = n_+$ ve $\hat n_- > \hat n_+$ ise $n_+$ ile $n_-$'nin ve $\hat n_+$ ile $\hat n_-$'nin yerini değiştirin; bu, $q$ yerine $-q$ almaktır
4. @thm:cnq-affine-classification içindeki tabloda bu imza çiftine karşılık gelen türü döndürün
:::

Paketin `Classify` fonksiyonu bu adımları yapar. Teoremdeki tabloyu imza çiftlerinden türlere bir eşleme olarak kullanır. Testler dokuz normal biçimi, aynı biçimlerin iki afin dönüşümle taşınmış hâllerini ve matrisinin köşegeninde yalnızca sıfırlar bulunan $xy - 1$ koniğini kontrol eder.

## Beş noktadan geçen konik

@thm:cnq-five-points ispatına göre $P_1, \dots, P_5$ noktalarından geçen konik, altı bilinmeyenli beş doğrusal denklemin sıfırdan farklı bir çözümüdür. Program, satırları $(x_i^2, x_i y_i, y_i^2, x_i, y_i, 1)$ olan $5 \times 6$ matrisi indirgenmiş satır basamak biçimine getirir. Matrisin beş pivotu varsa pivotu olmayan tek bir $f$ sütunu vardır. $f$ sütununun bilinmeyenini $1$ almak diğerlerini belirler.

::: algorithm alg:cnq-five-points (Beş noktadan geçen konik)
1. satırları $(x_i^2, \ x_i y_i, \ y_i^2, \ x_i, \ y_i, \ 1)$ olan $5 \times 6$ matrisi kurun
2. matrisi indirgenmiş satır basamak biçimine getirin; beşten az pivotu varsa durun: noktalar birden çok konik üzerindedir
3. $f$ pivotu olmayan sütun olsun; $c_f \gets 1$ ve her $r$ satırının $k$ pivot sütunu için $c_k \gets -m_{r f}$ alın
4. $c_1 x^2 + c_2 xy + c_3 y^2 + c_4 x + c_5 y + c_6$ polinomunu döndürün
:::

```go file=examples/G2/conic/conic.go region=fivepoints
// FivePoints returns the conic through five points. It fails when the
// conditions do not fix the conic up to a factor, that is when four of the
// points lie on a line.
func FivePoints(p [5]Point) (Conic, error) {
    m := make([][]*big.Rat, 5)
    for i, v := range p {
        m[i] = []*big.Rat{mul(v.X, v.X), mul(v.X, v.Y), mul(v.Y, v.Y), v.X, v.Y, R(1, 1)}
    }
    pivots := reduce(m)
    if len(pivots) < 5 {
        return Conic{}, errors.New("the five points lie on more than one conic")
    }
    free := 5
    for k, col := range pivots {
        if col != k {
            free = k
            break
        }
    }
    // The null vector has the entry 1 at the free column and -m[r][free]
    // at the pivot column of row r.
    c := make([]*big.Rat, 6)
    for k := range c {
        c[k] = R(0, 1)
    }
    c[free] = R(1, 1)
    for r, col := range pivots {
        c[col] = new(big.Rat).Neg(m[r][free])
    }
    return Conic{c[0], c[1], c[2], c[3], c[4], c[5]}, nil
}
```

@thm:cnq-five-points ve ondan sonraki açıklama gereğince, birbirinden farklı beş nokta için sıfır uzayının boyutu, ancak ve ancak hiçbir dördü bir doğru üzerinde değilse $1$ olur. `reduce` fonksiyonu, kesin pivotlarla Gauss-Jordan yok etmesidir. @ex:cnq-five-points örneğindeki noktalarda $11 x^2 + 10 xy + 11 y^2 - 35 x - 35 y$ koniğinin $1/11$ katını verir ve `Classify` onu elips olarak adlandırır.

## Bir doğru ve bir konik

$P + t v$ doğrusu üzerinde konik $q(P + t v) = \alpha t^2 + 2 \beta t + \gamma$ olur. Burada $\alpha = \hat v^{\mathsf T} \hat A \hat v$, $\beta = \hat P^{\mathsf T} \hat A \hat v$, $\gamma = q(P)$ ve $\hat v = (v_1, v_2, 0)$'dır. Bu, koniğin üzerinde olması gerekmeyen bir $P$ noktası için @eq:cnq-restrict ile verilen eşitliktir. $\alpha \ne 0$ ise doğru, $\beta^2 - \alpha \gamma$ pozitif, sıfır ya da negatif olduğuna göre konikle iki noktada ya da bir noktada kesişir ya da hiç kesişmez. $\alpha = 0$ ise $v$ yönü koniğin bir asimptotik yönüdür ve $\beta \ne 0$ ise doğru konikle bir kez kesişir. $\beta = 0 \ne \gamma$ ise konikle hiç kesişmez, $\alpha = \beta = \gamma = 0$ ise koniğin içinde yer alır.

`Meets` fonksiyonu bu sayıyı verir, koniğin içinde yer alan bir doğru için ise $-1$ verir. Bir parabolün eksenine ya da bir hiperbolün asimptotuna paralel bir doğru için $\alpha = 0$ olur. $\beta^2 = \alpha \gamma$ olan bir doğru, @def:cnq-tangent gereğince bir teğet doğrudur. @exr:cnq-compute-five ile programları rastgele noktalarda çalıştırabilirsiniz.

::: check chk:cnq-compute
1. $xy - 1$ koniğinin $A$ matrisi olan $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ üzerinde imza sayımını elle yapın.
2. @alg:cnq-classify, $q = -x^2 - y^2 + 1$ için hangi türü verir?
3. $x^2 - y$ parabolü ile $(0, 1)$ noktasından geçen ve yönü $(1, 0)$ olan doğru için $\alpha$, $\beta$, $\gamma$ değerlerini bulun. Kaç ortak noktaları vardır?
:::

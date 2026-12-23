---
title: "Özdeğerlerin hesaplanması"
source: content/N11-elliptic-equations/08-eigenvalue-problems/09-eei-computing.md
source_hash: "dc0b8d2a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki yandan sınırlar

@ex:eei-barta pozitif bir fonksiyon aldı, $L$'nin tersini uyguladı ve daha iyi bir alt sınır elde etti. Bunu bir ızgara üzerinde yineliyoruz. Sıfır sınır değerleriyle $(0, 1)$ üzerinde $-u'' + bu'$ için, uzunluğu $h = \frac1n$ olan $n$ adım ve merkezi farklar şu matrisi verir:
$$ (Lw)_i = - \frac{w_{i+1} - 2 w_i + w_{i-1}}{h^2} + b \, \frac{w_{i+1} - w_{i-1}}{2h} , \qquad w_0 = w_n = 0 . $$ {#eq:eei-grid}
$|b| < 2n$ ise $w_{i+1}$ ve $w_{i-1}$'in çarpanları negatiftir ve uçlardan uzaktaki her satırda elemanların toplamı $0$'dır. $Lw \ge 0$ olsun. $w$'nin en küçük olduğu bir noktada denklem, $w_i$'nin, iki komşusunun bir ortalamasından küçük olmadığını söyler. Demek ki $\le 0$ olan bir en küçük değer sınır değerlerine kadar yayılır ve $w = 0$'dır. Bu, ızgara üzerindeki maksimum ilkesidir. $L^{-1}$'in var olduğunu ve bütün elemanlarının pozitif olduğunu söyler.

$L^{-1}$ için Perron teoremi (@exr:eei-perron) gereğince $L$ matrisinin, pozitif bir özvektörü olan bir $\lambda_1 > 0$ özdeğeri vardır. Transpoz matris için aynı teorem, pozitif elemanlı ve $\ell^{\mathsf T} L^{-1} = \lambda_1^{-1} \, \ell^{\mathsf T}$ olan bir $\ell$ vektörü verir. (Özdeğer aynıdır: $L$'nin pozitif özvektörüyle çarpın.) $v$, pozitif elemanlı herhangi bir vektör ve $w = L^{-1} v$ olsun. O zaman
$$ \min_i \frac{v_i}{w_i} \le \lambda_1 \le \max_i \frac{v_i}{w_i} . $$ {#eq:eei-bounds}
İspat için $q$ minimum olsun. $v \ge qw$'den $\ell \cdot v \ge q \, \ell \cdot w = \frac{q}{\lambda_1} \, \ell \cdot v$ elde ederiz ve $\ell \cdot v > 0$'dır. Üst sınır aynı biçimde ispatlanır.

Şimdi $w$'yi yeni $v$ olarak alın. Sınırlar kötüleşemez: $v \ge qw$, $w = L^{-1} v \ge q L^{-1} w$ verir, bu da sonraki minimumun en az $q$ olduğunu söyler. $v$'yi en büyük elemanına bölen çarpanlar hiçbir şeyi değiştirmez.

::: algorithm alg:eei-principal (Sınırlarla ters yineleme)
Girdi: tersi pozitif elemanlı olan bir $L$ matrisi ve bir tolerans. Çıktı: $q_- \le \lambda_1 \le q_+$ sayıları ve pozitif bir $v$ vektörü. $v = (1, \dots, 1)$ ile başlayın. Yineleyin: $Lw = v$'yi çözün. $q_-$ ve $q_+$, $v_i / w_i$ oranlarının en küçüğü ve en büyüğü olsun. $v$ yerine $w / \max_i w_i$ koyun. $q_+ - q_-$ en çok tolerans olduğunda ya da $1000$ adımdan sonra durun.
:::

```go file=examples/N11/eigen/eigen.go region=principal
// Principal computes the principal eigenvalue of l by inverse iteration. The
// inverse of l must have positive entries. The eigenvalue lies between low and
// high in each step, and the loop ends when high - low <= tol, or after 1000
// steps.
func Principal(l Tridiagonal, tol float64) (low, high float64, v []float64, steps int) {
    v = make([]float64, len(l.Di))
    for i := range v {
        v[i] = 1
    }
    for {
        w := l.Solve(v)
        low, high = math.Inf(1), 0
        top := 0.0
        for i := range v {
            q := v[i] / w[i] // the quotient Lw / w at the point i
            low, high = math.Min(low, q), math.Max(high, q)
            top = math.Max(top, w[i])
        }
        for i := range v {
            v[i] = w[i] / top
        }
        steps++
        if high-low <= tol || steps == 1000 {
            return low, high, v, steps
        }
    }
}
```

Matrisin üç köşegeni vardır, dolayısıyla her adımın maliyeti $n$ işlemin sabit bir katıdır. $b = 4$ ve $n = 800$ için program şu sınırları verir.

| Adım | $q_-$ | $q_+$ | Adım | $q_-$ | $q_+$ |
| --- | --- | --- | --- | --- | --- |
| $1$ | $9.5817$ | $3458.8$ | $6$ | $13.8403$ | $13.9011$ |
| $2$ | $12.3713$ | $23.9819$ | $8$ | $13.8665$ | $13.8727$ |
| $3$ | $13.2229$ | $15.3181$ | $10$ | $13.8693$ | $13.8699$ |
| $4$ | $13.6164$ | $14.2295$ | $12$ | $13.8695$ | $13.8696$ |

Diferansiyel operatör için kesin değer $\pi^2 + 4 = 13.86960$'tır. $q_+ - q_-$ uzaklığı sonunda her adımda $\lambda_1 / \lambda_2 = \frac{\pi^2 + 4}{4 \pi^2 + 4} = 0.319$ çarpanıyla küçülür. Simetri gerekmez. Simetrik bir matris için Rayleigh bölümü üst sınırı verirdi, ama burada hiçbir anlamı yoktur.

::: pitfall pit:eei-grid-bounds (Sınırların arasında ne vardır?)
@eq:eei-bounds sınırları matris için geçerlidir. $n = 800$ ile, $13.86960$'a değil $13.86957$'ye doğru kapanırlar. Fark ızgaradan gelir ve $h^2$ gibi düşer. Daha küçük bir tolerans onu gidermez. Diferansiyel operatör için geçerli sınırlar istiyorsanız @cor:eei-min-max sonucunu bir vektörle değil bir fonksiyonla kullanın.
:::

## Parçaları saymak

Düğüm bölgelerini saymak için bir ızgara üzerindeki işaretlere bakarız. Aynı işaretli iki komşu aynı bölgeye aittir. Her nokta için birer bölgeyle başlarız ve bölgeleri her seferinde bir çift olarak birleştiririz. Her nokta kümesi, her noktanın ebeveynini bildiği bir ağaçtır ve kök kümeyi temsil eder.

::: algorithm alg:eei-nodal (Düğüm bölgelerinin sayısı)
Girdi: $u$'nun bir ızgaranın iç noktalarındaki değerleri ve bir $\varepsilon \ge 0$ sayısı. Çıktı: düğüm bölgelerinin sayısı. $|u| \le \varepsilon$ olan noktaları atlayın. Öteki noktaları satır satır dolaşın. Her nokta için sayaca $1$ ekleyin ve noktayı yeni bir ağacın kökü yapın. Onu üstündeki komşusuyla ve solundaki komşusuyla karşılaştırın. İşaretler aynıysa ve iki kök farklıysa ağaçları birleştirin ve $1$ çıkarın.
:::

```go file=examples/N11/eigen/eigen.go region=nodal
// NodalDomains counts the nodal domains of a function on a grid. Two neighbors
// in a row or a column belong together if their values have the same sign.
// Values of size at most eps count as zero.
func NodalDomains(u [][]float64, eps float64) int {
    m := len(u[0])
    parent := make([]int, len(u)*m)
    var root func(i int) int
    root = func(i int) int {
        if parent[i] != i {
            parent[i] = root(parent[i])
        }
        return parent[i]
    }
    count := 0
    for i, row := range u {
        for j, v := range row {
            k := i*m + j
            parent[k] = k
            if math.Abs(v) <= eps {
                continue
            }
            count++ // a new domain, until it meets an old one
            if i > 0 && v*u[i-1][j] > 0 && math.Abs(u[i-1][j]) > eps {
                if a, b := root(k), root(k-m); a != b {
                    parent[a] = b
                    count--
                }
            }
            if j > 0 && v*row[j-1] > 0 && math.Abs(row[j-1]) > eps {
                if a, b := root(k), root(k-1); a != b {
                    parent[a] = b
                    count--
                }
            }
        }
    }
    return count
}
```

Bir ızgara yalnızca adımlarından daha geniş olanı görür. Bir kesişme noktasında birbirine değen aynı işaretli iki bölge ayrı kalır, çünkü çapraz komşular komşu sayılmaz. Ama $h$'den daha dar bir kanal yitirilir ve o zaman sayı fazla büyüktür. Bu yüzden $n$'yi değiştirir ve sayının aynı kalıp kalmadığına bakarız.

$n = 240$ ile program @fig:eei-nodal içindeki karelerin altındaki sayıları bulur. Bunlar @ex:eei-square-ten örneğindeki teoriyle uyuşur. Kenarları $1$ ve $\sqrt2$ olan dikdörtgen için $\sin j \pi x \, \sin \frac{k \pi y}{\sqrt2}$ özfonksiyonunun $jk$ düğüm bölgesi vardır ve özdeğeri $\frac{\pi^2}{2} (2 j^2 + k^2)$'dir. İlk yerler şunlardır:

| Yer | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $(j, k)$ | $(1, 1)$ | $(1, 2)$ | $(2, 1)$ | $(1, 3)$ | $(2, 2)$ | $(2, 3)$ | $(1, 4)$ | $(3, 1)$ | $(3, 2)$ | $(2, 4)$ |
| bölge | $1$ | $2$ | $2$ | $3$ | $4$ | $6$ | $4$ | $3$ | $6$ | $8$ |

Courant sınırına $1$., $2$. ve $6$. yerlerde ulaşılır. @exr:eei-compute-nodal $50$. yere kadar gider ve başka bir yer bulmaz. Bunun bir nedeni vardır ve yalnızca ifadesini verdiğimiz iki teoremi kullanır. $u$, bir $U$ düzlem bölgesinde $\lambda_k$ için, $m$ tane $G$ düğüm bölgesi olan bir özfonksiyon olsun. Her biri için $\lambda_1(G) \le \lambda_k$'dir, dolayısıyla @eq:eei-faber-krahn gereğince $|G| \ge 18.168 / \lambda_k$'dir. Bütün $G$'ler üzerinden toplam $m \le \lambda_k |U| / 18.168$ verir. Weyl yasası gereğince büyük $k$ için $\lambda_k |U| \approx 4 \pi k$'dir ve böylece
$$ \limsup_{k \to \infty} \frac{m}{k} \le \frac{4 \pi}{18.168} = \frac{4}{j_{0,1}^2} = 0.692 . $$ {#eq:eei-pleijel}
Demek ki Courant sınırına yalnızca sonlu sayıda kez ulaşılır. Bu, Pleijel'in bir teoremidir [@pleijel1956].

## Kalan terimle Weyl yasası {#sec:eei-n12-link link=N12}

Bu isteğe bağlı kısım bölümü N12 Spektral Teori'ye bağlar. Kitabın geri kalanı ona bağlı değildir.

Geriye iki soru kalır ve onları N12 ele alır.

*Weyl yasası ne ölçüde kesindir?* $N(\lambda)$, bir $U$ düzlem bölgesinde $-\Delta$'nın $\lambda_k \le \lambda$ olan özdeğerlerinin sayısı olsun. $(0, a) \times (0, b)$ dikdörtgeni için bu, $\frac{j^2}{a^2} + \frac{k^2}{b^2} \le \frac{\lambda}{\pi^2}$ olan $j, k \ge 1$ çiftlerinin sayısıdır. Bunlar bir elipsin çeyreğindeki tam sayı koordinatlı noktalardır. Alanı $\frac{ab}{4\pi} \lambda$'dır. İki eksen üzerindeki noktalar dışarıda bırakılır ve bu, $\frac{a \sqrt\lambda}{\pi}$ ve $\frac{b \sqrt\lambda}{\pi}$ uzunluklarının yarısına mal olur. Demek ki şu beklenir:
$$ N(\lambda) \approx \frac{|U|}{4 \pi} \, \lambda - \frac{|\partial U|}{4 \pi} \, \sqrt\lambda , $$ {#eq:eei-weyl-two}
burada $|\partial U|$ sınırın uzunluğudur. Birim kare ve $\lambda = 10000$ için birinci terim $795.8$'dir, iki terim birlikte $763.9$ verir ve sayı $764$'tür. Weyl 1913'te ikinci bir terimin genel olarak var olduğu sanısını ortaya koydu [@weyl1913b]. Ivrii 1980'de, bir bilardo topunun periyodik yollarının sıfır ölçülü bir küme oluşturduğu pürüzsüz bölgeler için, var olduğunu ispatladı [@ivrii1980]. İspat dalgaları kısa bir süre izler ve N12 dalgalarla özdeğerlerin nasıl bağlı olduğunu gösterir.

*Ters kompakt değilse ne olur?* $\mathbb{R}^n$'nin tümünde $-\Delta u = \lambda u$ denkleminin her $\lambda \ge 0$ için $|\xi|^2 = \lambda$ olan $e^{i \xi \cdot x}$ sınırlı çözümleri vardır ve bunların hiçbiri $L^2$'de değildir. Özdeğerlerin listesi sürekli bir spektrum olur. Ondan söz etmek için $-\Delta$, yalnızca $L^2$'nin yoğun bir alt uzayında tanımlı, sınırsız bir operatör olarak ele alınır. Bir potansiyel listeyi geri getirebilir: $\mathbb{R}$ üzerinde $-u'' + x^2 u$'nun özdeğerleri $1, 3, 5, \dots$'tir ve tersi kompakttır.

::: check chk:eei-computing
1. @eq:eei-grid içinde $b = 4$ ve $n = 2$ olsun. Matrisi ve $\lambda_1$'i hesaplayın. @eq:eei-bounds neden ilk adımda kesin değeri verir?
2. @alg:eei-principal neden $\lambda_2$'yi bulamaz?
3. @alg:eei-nodal üstteki ve soldaki komşuları kullanır, ama alttakileri ve sağdakileri kullanmaz. Bunlar neden unutulmuş olmaz?
4. $b = 9$ ve $n = 3$ olsun, böylece $|b| < 2n$ sağlanmaz. @eq:eei-grid ile verilen $2 \times 2$ matrisi hesaplayın. Özdeğerleri gerçek midir?
:::

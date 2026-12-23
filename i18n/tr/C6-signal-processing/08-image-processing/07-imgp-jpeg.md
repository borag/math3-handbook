---
title: "Bir resmi sıkıştırmak"
source: content/C6-signal-processing/08-image-processing/07-imgp-jpeg.md
source_hash: "90b76389"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her piksel için üç bayt kullanan $4000 \times 3000$ piksellik bir resim $36$ milyon bayttır. Bir kameranın dosyası çoğu zaman bunun onda biri kadardır. **Dönüşüm kodlaması** (transform coding) bunu üç adımda yapar: her piksel bloğunu uygun bir ortonormal tabanda yazın, katsayıları yuvarlayın ve yuvarlanmış sayıları bir kodla saklayın. JPEG $8 \times 8$ piksellik bloklar kullanır.

## Bir kosinüs tabanı

::: proposition prop:imgp-dct (Kosinüsler ikinci farkı köşegenleştirir)
$N \ge 2$ olsun ve $T$, şu dönüşümün $N \times N$ matrisi olsun:
$$ (Tx)[n] = 2x[n] - x[n-1] - x[n+1] , \qquad x[-1] = x[0] , \quad x[N] = x[N-1] . $$ {#eq:imgp-second-difference}
$\alpha_0 = \sqrt{1/N}$ ve $k \ge 1$ için $\alpha_k = \sqrt{2/N}$ olsun. $0 \le k < N$ için
$$ c_k[n] = \alpha_k \cos \Big( \frac{\pi k}{N} \Big( n + \frac12 \Big) \Big) , \qquad 0 \le n < N , $$ {#eq:imgp-cosines}
vektörü, $T$'nin, özdeğeri $2 - 2 \cos \frac{\pi k}{N}$ olan bir özvektörüdür. $c_0, \dots, c_{N-1}$ vektörleri $\mathbb{R}^N$'nin bir ortonormal tabanıdır.
:::

::: lean prop:imgp-dct
:::

Uçlardaki kural satırı yansıtır ve kosinüslerde bu simetri vardır. Özdeğerler birbirinden farklı ve $T$ simetriktir, dolayısıyla vektörler ortogonaldir (@exr:imgp-dct).

$x$'ten $\langle c_k, x \rangle$ sayılarına giden dönüşüme **II. tip ayrık kosinüs dönüşümü** (discrete cosine transform of type II) denir. C1, Bölüm 5'in [[discrete-cosine-transform|ayrık kosinüs dönüşümü]] I. tiptir: kosinüsleri iki uçla birlikte $\frac{\pi j}{n}$ noktalarında örnekler ve uçlardaki terimlerin yarısını alır.

$C$, satırları $c_0, \dots, c_7$ olan matris olsun. $8 \times 8$ piksellik bir $F$ bloğunun katsayıları $Y = C F C^{\mathsf T}$'dir ve $F = C^{\mathsf T} Y C$'dir. Demek ki $F$, @fig:imgp-cosines içindeki $64$ tane $c_k c_l^{\mathsf T}$ bloğunun $Y[k, l]$ ağırlıklarıyla toplamıdır.

::: figure fig:imgp-cosines {fig=c6-imgp-cosines width=0.62}
$64$ tane $c_k c_l^{\mathsf T}$ bloğu; $k$ yukarıdan aşağıya, $l$ soldan sağa artar. Beyaz bir bloğun en büyük değeri, siyah onun ters işaretlisidir.
:::

## Hangi taban en iyisidir?

Rastgele bir bloğun enerjisinin çoğunun az sayıda katsayıda olmasını istiyoruz.

::: theorem thm:imgp-karhunen-loeve (Ortalamada en iyi taban) {lean="none: the best basis on average needs the Ky Fan maximum principle for the eigenvalues of a covariance matrix, which Mathlib does not have"}
$X$, $\mathbb{R}^N$'de, ortalaması $0$ ve ikinci momentleri sonlu olan rastgele bir vektör olsun. $\Sigma$ kovaryans matrisinin özdeğerleri $\lambda_1 \ge \dots \ge \lambda_N$ ve ortonormal özvektörleri $e_1, \dots, e_N$ olsun. Her $g_1, \dots, g_N$ ortonormal tabanı ve her $k \le N$ için şu geçerlidir:
$$ \sum_{i=1}^{k} \mathbb{E} \langle g_i, X \rangle^2 \le \lambda_1 + \dots + \lambda_k , $$ {#eq:imgp-kl}
ve bütün $i$ için $g_i = e_i$ ise bütün $k$ için eşitlik vardır.
:::

::: proof
$\mathbb{E} \langle g, X \rangle^2 = g^{\mathsf T} \Sigma g = \sum_j \lambda_j \langle g, e_j \rangle^2$'dir. Demek ki sol taraf, $w_j = \sum_{i \le k} \langle g_i, e_j \rangle^2$ ile, $\sum_j \lambda_j w_j$'dir. Bessel eşitsizliği gereğince $0 \le w_j \le 1$'dir ve $\sum_j w_j = \sum_{i \le k} \lVert g_i \rVert^2 = k$'dir. Bu nedenle şu geçerlidir:
$$ \sum_{j \le k} \lambda_j - \sum_{j} \lambda_j w_j = \sum_{j \le k} \lambda_j (1 - w_j) - \sum_{j > k} \lambda_j w_j \ge \lambda_k \Big( k - \sum_j w_j \Big) = 0 . $$
$g_i = e_i$ için @eq:imgp-kl eşitsizliğinin sol tarafı $\sum_{i \le k} \lambda_i$'dir.
:::

Bir özvektörler tabanındaki katsayılara $X$'in **Karhunen-Loève dönüşümü** (Karhunen-Loève transform) denir. Bunlar ilişkisizdir. $\Sigma$'ya bağlı olduğundan bir dosyanın tabanı da saklaması gerekirdi. Kosinüsler ise değişmez ve resimler için ona yaklaşırlar.

$8$ piksellik bir satır için model olarak, $\rho = 0.95$ ile, $\Sigma[j, k] = \rho^{|j-k|}$ alın. En büyük iki özdeğer enerjinin $\%95.07$'sini, ilk iki kosinüs $\%95.00$'ini tutar. Tabanları bir dosyanın boyutuyla da karşılaştırabiliriz. Bir tabanın katsayılarının varyanslarının $v_1, \dots, v_N > 0$ olduğunu ve hepsinin küçük, ortak bir adımın katlarına yuvarlandığını varsayalım. O zaman standart sapması iki kat olan bir katsayı yaklaşık bir bit daha ister. Demek ki ortalama bit sayısı $v_1 \cdots v_N$ çarpımına bağlıdır. Tabanın *kodlama kazancı* şudur:
$$ \frac{\frac1N (v_1 + \dots + v_N)}{(v_1 \cdots v_N)^{1/N}} . $$ {#eq:imgp-coding-gain}
Pay her taban için $\frac1N \operatorname{tr} \Sigma$'dır. $e_j$ özvektörleriyle $v_i = \sum_j \lambda_j \langle g_i, e_j \rangle^2$'dir; bu, $\lambda_j$'lerin, toplamı $1$ olan ağırlıklarla bir ortalamasıdır. Logaritma içbükeydir, dolayısıyla $\log v_i \ge \sum_j \langle g_i, e_j \rangle^2 \log \lambda_j$'dir. $i$ üzerinden toplam $v_1 \cdots v_N \ge \lambda_1 \cdots \lambda_N = \det \Sigma$ verir ve özvektörler için eşitlik vardır.

Kazanç varyansların, yani güçlerin bir oranıdır, dolayısıyla desibel olarak oranın $10 \log_{10}$'udur. $\rho = 0.95$ ve $N = 8$ için en iyi kazanç $(1 - \rho^2)^{-7/8} = 7.67$, yani $8.846$ dB'dir. Kosinüslerinki $8.826$ dB, piksellerin kendilerininki $0$ dB'dir.

## Bir blok

::: algorithm alg:imgp-jpeg (JPEG'in bir bloğu ve geri dönüş)
Girdi: $0$ ile $255$ arasında $8 \times 8$ gri değerden oluşan bir `f` bloğu ve bir `scale` sayısı. `Table`, standardın örnek olarak verdiği adımları tutar [@wallace1992]. Bunlar $10$ ile $121$ arasındadır ve yüksek frekanslar için daha büyüktür.

```go file=examples/C6/imaging/jpeg.go region=jpeg
c := Cosines(8)
step := func(k, l int) float64 { return math.Max(1, math.Round(scale*Table[k][l])) }
y := Mul(Mul(c, New(8, 8, func(i, j int) float64 { return f[i][j] - 128 })), T(c))
q = New(8, 8, func(k, l int) float64 { return math.Round(y[k][l] / step(k, l)) })
z := New(8, 8, func(k, l int) float64 { return q[k][l] * step(k, l) })
g = Mul(Mul(T(c), z), c)
g = New(8, 8, func(i, j int) float64 { return math.Max(0, math.Min(255, math.Round(g[i][j]+128))) })
```
:::

Yuvarlanmış `q` sayıları dosyaya girer ve son satırlar `g` bloğunu yeniden kurar. Hızlı kosinüslerin adımları büyüktür, çünkü göz ince değişimleri daha az iyi görür.

::: example ex:imgp-block (Bir rampa)
Bir bloğun bütün satırları $100, 108, 116, 124, 132, 140, 148, 156$ olsun. $128$ çıkarıldıktan sonra satır, ortasına göre tek simetriktir, dolayısıyla yalnızca tek numaralı kosinüsler ortaya çıkar. Bütün satırlar eşittir, dolayısıyla $Y$'nin yalnızca birinci satırı $0$ değildir. Bu satır şudur:
$$ (0, \; -145.77, \; 0, \; -15.24, \; 0, \; -4.55, \; 0, \; -1.15) . $$
Tablonun birinci satırındaki adımlar $16, 11, 10, 16, 24, 40, 51, 61$'dir. Oranları yuvarlamak $(0, -13, 0, -1, 0, 0, 0, 0)$ verir. Okuyucu bunları adımlarla çarpar ve $-143$ ve $-16$'yı elde eder. Yeniden kurulan bloğun her satırı şudur:
$$ 101, \; 108, \; 117, \; 125, \; 131, \; 139, \; 148, \; 155 , $$
ve hiçbir piksel $1$'den çok yanlış değildir.
:::

@fig:imgp-jpeg algoritmayı bir resmin bütün bloklarına uygular.

::: figure fig:imgp-jpeg {fig=c6-imgp-jpeg width=0.95}
Soldan sağa: $96 \times 96$ piksellik bir resim ve aynı resmin, $0.4$, $2$ ve $8$ ölçekleriyle @alg:imgp-jpeg algoritmasından sonraki hâli.
:::

$9216$ katsayının $1370$'i, $745$'i ve $336$'sı $0$ değildir. Ortalama karesel hatanın karekökü $3.05$, $7.05$ ve $13.04$ gri değerdir. $8$ ölçeğinde, kenar içeren her bloğu küçük dalgalanmalar doldurur. @sec:wvlt-image kısmının dalgacıkları bloklardan kaçınır.

::: check chk:imgp-jpeg
1. Bir bloğun bütün piksellerinin değeri $140$'tır. $Y$ nedir ve dosya $1$ ölçeği için ne içerir?
2. Bir katsayının adımı $24$'tür. Yuvarlamadan sonra hatası ne kadar büyük olabilir?
3. İki katsayının varyansları $9$ ve $1$'dir. Kodlama kazancı nedir?
:::

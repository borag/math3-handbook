---
title: Hadamard eşitsizliği ve seri
source: content/N24-integral-equations/02-fredholm-determinant/04-fdet-series.md
source_hash: "feef9277"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[a, b]^2$ üzerinde sürekli bir $k$ çekirdeğine dönüyor ve @sec:fdet-opening kısmındaki determinantların limitini arıyoruz. $\det(I - \lambda K_n)$'yi $\lambda$'nın kuvvetlerine açarsak her katsayı bir integrale dönüşür. Limitleri toplayabilmek için her boyuttaki determinantlara, determinantın $n!$ teriminin düşündürdüğünden çok daha iyi bir sınır gerekir.

::: theorem thm:fdet-hadamard-inequality (Hadamard eşitsizliği) {lean="none: the library has only the bound with n factorial terms"}
$A = (a_{ij})$ karmaşık bir $n \times n$ matris olsun. O zaman
$$ |\det A| \le \prod_{i=1}^n \Big( \sum_{j=1}^n |a_{ij}|^2 \Big)^{1/2} . $$
Özel olarak, her $i, j$ için $|a_{ij}| \le M$ ise $|\det A| \le M^n n^{n/2}$'dir.
:::

::: proof
Satırlar doğrusal bağımlıysa $\det A = 0$'dır. Aksi hâlde Gram-Schmidt yöntemi (@alg:cip-gram-schmidt), $A$'nın $i$ satırı $\sum_{j \le i} l_{ij} q_j$ olacak biçimde $\mathbb{C}^n$'nin ortonormal $q_1, \dots, q_n$ vektörlerini verir. Matrislerle $A = LQ$'dur; burada $L = (l_{ij})$ alt üçgenseldir ve $Q$'nun satırları $q_j$'lerdir. $Q$ matrisi üniterdir, dolayısıyla $|\det Q| = 1$ ve $|\det A| = \prod_i |l_{ii}|$'dir. $A$'nın $i$ satırının uzunluğunun karesi $\sum_{j \le i} |l_{ij}|^2 \ge |l_{ii}|^2$'dir.
:::

Gerçek sayılar için bu eşitsizliğin, yani **determinantlar için Hadamard eşitsizliği**nin (Hadamard's inequality), bir resmi vardır (@fig:fdet-hadamard). $|\det A|$ sayısı, ayrıtları $A$'nın satırları olan paralelyüzün hacmidir; sağ taraf ise aynı uzunluktaki ayrıtları birbirine dik olan bir kutunun hacmidir.

::: figure fig:fdet-hadamard {fig=n24-fdet-hadamard width=0.82}
Solda: ayrıtları $u = (2, 0, 0)$, $v = (1, 1.6, 0)$, $w = (0.6, 0.5, 1.3)$ olan paralelyüz. Hacmi, $4.16$ determinantıdır. Sağda: aynı uzunluktaki ayrıtları birbirine dik olan kutu. Hacmi yaklaşık $5.72$'dir.
:::

## Fredholm serisi

$[a, b]$'deki $x_1, \dots, x_n$ ve $y_1, \dots, y_n$ noktaları için şöyle yazarız:
$$ k\binom{x_1, \dots, x_n}{y_1, \dots, y_n} = \det \big( k(x_i, y_j) \big)_{i, j \le n} . $$

::: definition def:fdet-determinant (Fredholm determinantı)
$k$, $[a, b]^2$ üzerinde sürekli olsun. $k$'nin **Fredholm determinantı** (Fredholm determinant) şu fonksiyondur:
$$ D(\lambda) = \sum_{n=0}^\infty \frac{(-\lambda)^n}{n!} \, c_n , \qquad c_n = \int_a^b \!\! \cdots \! \int_a^b k\binom{x_1, \dots, x_n}{x_1, \dots, x_n} \, dx_1 \cdots dx_n , \quad c_0 = 1 . $$ {#eq:fdet-series}
Çekirdekleri karşılaştırırken $D$ için $D_k$ yazarız.
:::

İlk terimler şunlardır:
$$ D(\lambda) = 1 - \lambda \int_a^b k(x, x) \, dx + \frac{\lambda^2}{2} \int_a^b \!\! \int_a^b \big( k(x, x) \, k(y, y) - k(x, y) \, k(y, x) \big) \, dx \, dy - \cdots $$
@exr:fred-fredholm1903 alıştırmasında bu seri $[0, 1]$ üzerinde vardır. Şimdi onun, sonlu determinantların limiti olduğunu ispatlıyoruz. Bunu herhangi bir integrasyon kuralı için yaparız ve çekirdeğin de değişmesine izin veririz, çünkü sonra ikisine de ihtiyacımız olacak. Bir *yakınsak kural dizisi*, her $n$ için $\sum_i |w_{n,i}| \le W$ olan $x_{n,i} \in [a, b]$ düğümleri ve gerçek $w_{n,i}$ ağırlıkları, $1 \le i \le N_n$, olsun ve şu koşul sağlansın:
$$ \sum_{i=1}^{N_n} w_{n,i} \, f(x_{n,i}) \to \int_a^b f(x) \, dx \qquad \text{her sürekli fonksiyon için: } f . $$ {#eq:fdet-rules}
Adımı $\frac{b-a}{n}$ olan toplamlar, $W = b - a$ ile, böyle kurallardır. Gauss kuralları da öyledir: ağırlıkları pozitiftir, ağırlıklarının toplamı $b - a$'dır ve derecesi $2n$'den küçük polinomlar için kesindirler.

::: theorem thm:fdet-limit (Seri ve matrisler) {lean="none: the library has no Fredholm determinants"}
$k$, $[a, b]^2$ üzerinde $|k| \le M$ ile sürekli olsun.

1. @eq:fdet-series serisi her $\lambda \in \mathbb{C}$ için yakınsar ve $D$ bir tam fonksiyondur.
2. Bir yakınsak kural dizisi verilsin ve $k_n$, düzgün olarak $k_n \to k$ olan sürekli çekirdekler olsun. O zaman
$$ \det \big( I - \lambda \, ( k_n(x_{n,i}, x_{n,j}) \, w_{n,j} )_{i, j \le N_n} \big) \to D_k(\lambda) $$
yakınsaması, $\lambda$ sayılarının her sınırlı kümesi üzerinde düzgündür.
3. Düzgün olarak $k_n \to k$ ise her sınırlı küme üzerinde düzgün olarak $D_{k_n} \to D_k$'dir.
:::

::: proof
*Madde 1.* @thm:fdet-hadamard-inequality gereğince $|c_m| \le (b - a)^m M^m m^{m/2}$'dir. $m! \ge (m/e)^m$ olduğundan serinin $m$ terimi en çok $\big( \frac{e (b - a) M |\lambda|}{\sqrt m} \big)^m$'dir. $m \ge 4 e^2 (b - a)^2 M^2 |\lambda|^2$ için bu en çok $2^{-m}$'dir. Demek ki seri sınırlı kümeler üzerinde düzgün yakınsar ve $D$, @thm:cif-weierstrass gereğince bir tam fonksiyondur.

*Madde 2.* $B$, $N$ boyutlu bir matris olsun. @prop:eig-charpoly-coefficients gereğince $\det(I - \lambda B)$'de $(-\lambda)^m$'nin katsayısı, $B$'nin $m$ boyutlu esas minörlerinin toplamıdır. $B = (k_n(x_i, x_j) w_j)$ için $i_1 < \dots < i_m$ indisli minör $w_{i_1} \cdots w_{i_m} \, k_n\binom{x_{i_1}, \dots, x_{i_m}}{x_{i_1}, \dots, x_{i_m}}$'dir. İndislerin yerlerini değiştirirsek bu sayı değişmez ve iki indis eşitse determinant 0'dır. Demek ki
$$ \det(I - \lambda B) = \sum_{m \ge 0} \frac{(-\lambda)^m}{m!} \, c_{m,n} , \qquad c_{m,n} = \sum_{i_1, \dots, i_m = 1}^{N_n} w_{i_1} \cdots w_{i_m} \, k_n\binom{x_{i_1}, \dots, x_{i_m}}{x_{i_1}, \dots, x_{i_m}} . $$ {#eq:fdet-minor-sum}
$m > N_n$ için terim yoktur, çünkü o zaman iki indis eşittir.

$m$'yi sabitleyin. $c_{m,n} \to c_m$ olduğunu gösterelim. $F_n(t_1, \dots, t_m) = k_n\binom{t_1, \dots, t_m}{t_1, \dots, t_m}$ fonksiyonu $[a, b]^m$ üzerinde, $k$ çekirdeği için olan $F$ fonksiyonuna düzgün yakınsar. $|w_{i_1} \cdots w_{i_m}|$ çarpımlarının toplamı en çok $W^m$'dir, dolayısıyla $F_n$'nin yerine $F$ koyabiliriz. $F$ bir $f_1(t_1) \cdots f_m(t_m)$ çarpımıysa toplam, $m$ toplamın çarpımıdır ve @eq:fdet-rules $\int F$ limitini verir. @cor:sw-several-variables gereğince her sürekli $F$, polinomların düzgün bir limitidir ve polinomlar böyle çarpımların toplamlarıdır. Ağırlıkların sınırı $W^m$ olduğundan limit, her sürekli $F$ için $\int F = c_m$'dir.

Her $n$ için $M' \ge \max|k_n|$ olsun. Madde 1'deki gibi, @eq:fdet-minor-sum toplamının $m$ terimi her $n$ için en çok $\big( \frac{eWM'|\lambda|}{\sqrt m} \big)^m$'dir. $|\lambda| \le R$ için $m_0$'ı, bu sınırların $m > m_0$ üzerinden toplamı, $D_k$ için de, $\varepsilon$'dan küçük olacak biçimde seçin. $m \le m_0$ olan sonlu sayıda terim $|\lambda| \le R$ için düzgün yakınsar. Demek ki büyük $n$ için fark $3\varepsilon$'dan küçüktür.

*Madde 3.* İntegralleri alınan fonksiyonlar düzgün yakınsadığından, $k_n$ için $c_m$ integralleri $k$ için olanlara yakınsar. $m > m_0$ üzerinden toplam için sınır, madde 2'deki gibidir.
:::

Teorem dejenere çekirdeklere uygulanır ve söz verilen bağlantıyı verir. $k(x, y) = \sum_i a_i(x) b_i(y)$ ve $A_{ij} = \int b_i a_j$ olsun. $(k(x_r, x_s) w_s)$ matrisi, $P = (a_i(x_r))$ ve $Q = (b_i(x_s) w_s)$ ile bir $PQ$ çarpımıdır. @lem:fdet-sylvester gereğince $\det(I - \lambda PQ) = \det(I - \lambda QP)$'dir ve $QP$'nin elemanları için $\sum_s w_s b_i(x_s) a_j(x_s) \to A_{ij}$'dir. Demek ki
$$ D(\lambda) = \det(I - \lambda A) \qquad \text{şunun için: } k(x, y) = \sum_{i=1}^N a_i(x) \, b_i(y) . $$ {#eq:fdet-degenerate-determinant}

::: example ex:fdet-zero-corner ($D = 1$ olan sürekli bir çekirdek)
$k$, $y \ge x$ için $k(x, y) = 0$ ile $[0, 1]^2$ üzerinde sürekli olsun, örneğin $k(x, y) = \max(x - y, 0)$. $x_1 \le x_2 \le \dots \le x_n$ için $(k(x_i, x_j))$ matrisinin köşegeninde ve köşegeninin üstünde sıfırlar vardır, dolayısıyla determinantı 0'dır. Noktaların başka bir sırası için determinant aynıdır. Demek ki her $n \ge 1$ için $c_n = 0$ ve $D(\lambda) = 1$'dir. Bu, bir Volterra denklemidir (@def:volt-equation). @thm:volt-resolvent gereğince her $\lambda$ için tam olarak bir çözümü vardır ve bu, $D(\lambda) \ne 0$ ile uyuşur.
:::

::: algorithm alg:fdet-matrix (Bir çekirdeğin determinantının bir matrisle hesabı)
Girdi: $[a, b]^2$ üzerinde sürekli bir $k$ çekirdeği, bir $\lambda$ sayısı ve düğümleri $x_i$, ağırlıkları $w_i$ olan bir kural. Çıktı: $D(\lambda)$'nın yaklaşık bir değeri.

1. Elemanları $\delta_{ij} - \lambda \, k(x_i, x_j) \, w_j$ olan matrisi oluşturun.
2. Determinantını, satır değiştirmeli yok etmeyle hesaplayın: pivotların çarpımı, değiştirmelerin işaretiyle.

Bu, `examples/N24/fredholm` paketindeki `Det(k, r, lambda)` fonksiyonunun gövdesidir. `r.X` ve `r.W` listeleri kuralın düğümleri ve ağırlıklarıdır, `k` ise çekirdektir. `eliminate` fonksiyonu pivotların çarpımını işaretiyle birlikte döndürür.

```go file=examples/N24/fredholm/fredholm.go region=matrix
n := len(r.X)
m := make([][]complex128, n)
for i := range m {
    m[i] = make([]complex128, n)
    for j := range m[i] {
        m[i][j] = -lambda * complex(k(r.X[i], r.X[j])*r.W[j], 0)
    }
    m[i][i]++
}
return eliminate(m)
```
:::

::: example ex:fdet-exponential (Dört düğüm yeter)
$[0, 1]$ üzerinde $k(x, y) = e^{xy}$ ve $\lambda = \frac12$ alın. 1, 2, 3 ve 4 düğümlü Gauss kurallarıyla @alg:fdet-matrix sırasıyla $.357987$, $.307424$, $.305825$ ve $.305786$ verir. 5 ya da daha çok düğümle $.305786$'nın altı basamağı değişmez. Bu pürüzsüz çekirdek için hata hızla azalır. Kısım 12.4, F. Bornemann'ın bir yöntemiyle, ne kadar hızlı azaldığını ispatlar [@bornemann2010].
:::

## Determinant ne kadar hızlı büyür

$|\lambda| = r$ üzerindeki $M(r)$ maksimumu kabaca $e^{r^\rho}$ gibi büyüyen bir tam fonksiyonun mertebesi $\rho$'dur (@def:ent-order). @thm:ent-hadamard gereğince mertebe, sıfırların sayısını ve fonksiyonun biçimini kısıtlar. Daha pürüzsüz bir çekirdeğin $c_n$ katsayıları daha küçük, dolayısıyla mertebesi de daha küçüktür.

::: proposition prop:fdet-order (Determinantın mertebesi) {lean="none: the library has neither Fredholm determinants nor the order of an entire function"}
$k$, $[a, b]^2$ üzerinde sürekli olsun. O zaman $D$'nin mertebesi en çok $2$'dir. Her $x, x', y$ için $|k(x, y) - k(x', y)| \le L |x - x'|^\alpha$ olan $L > 0$ ve $0 < \alpha \le 1$ varsa $D$'nin mertebesi en çok şudur:
$$ \frac{2}{1 + 2\alpha} . $$
$k$, koşulu $y$ değişkenine göre sağlarsa da aynısı geçerlidir.
:::

::: proof
Birinci durumda $\alpha = 0$ ve $L = 2M$ koyun; böylece $k$ için olan eşitsizlik her iki durumda da doğrudur. $n \ge 2$ ve $x_1 < \dots < x_n$ olsun ve $\delta_i = x_{i+1} - x_i$ olsun. $(k(x_i, x_j))$ matrisinde $n$ satırından $n - 1$ satırını, sonra $n - 1$ satırından $n - 2$ satırını çıkarın ve böyle devam edin. Determinant değişmez. Artık $i + 1$ satırının elemanlarının büyüklüğü en çok $L\delta_i^\alpha$, ilk satırın elemanlarının büyüklüğü ise en çok $M$'dir. @thm:fdet-hadamard-inequality gereğince
$$ \Big| k\binom{x_1, \dots, x_n}{x_1, \dots, x_n} \Big| \le M L^{n-1} n^{n/2} \Big( \prod_{i=1}^{n-1} \delta_i \Big)^\alpha \le M L^{n-1} n^{n/2} \Big( \frac{b - a}{n - 1} \Big)^{\alpha(n - 1)} . $$
Son adım, $\sum \delta_i \le b - a$ ile, geometrik ve aritmetik ortalama arasındaki eşitsizliktir. Determinant noktaların her sırası için aynıdır, dolayısıyla sınır hepsi için geçerlidir. Şimdi $n^{\alpha n} \le (en)^\alpha (n-1)^{\alpha(n-1)}$ ve $n! \ge (n/e)^n$'dir. Demek ki şu koşulu sağlayan bir $C > 0$ vardır:
$$ \frac{|c_n|}{n!} \le \Big( \frac{C}{n^s} \Big)^n , \qquad s = \frac12 + \alpha , \quad n \ge 1 . $$ {#eq:fdet-coefficient-bound}

*Katsayılardan büyümeye.* $|\lambda| \leq r$ ve $r \ge 1$ olsun. $n^s \ge 2Cr$ olan terimlerin büyüklüğü en çok $2^{-n}$'dir, dolayısıyla toplamları en çok 1'dir. Geri kalan $n \ge 1$ değerlerinden en çok $(2Cr)^{1/s}$ tane vardır. $t > 0$ için $t \log(Cr) - st \log t$ fonksiyonunun maksimumu $\log t = \frac1s \log(Cr) - 1$'dedir ve bu maksimum $st = \frac se (Cr)^{1/s}$'dir. Demek ki
$$ |D(\lambda)| \le 2 + (2Cr)^{1/s} \, \exp\Big( \frac se \, (Cr)^{1/s} \Big) . $$
Her $\varepsilon > 0$ için bu, büyük $r$ için $\exp(r^{1/s + \varepsilon})$'den küçüktür. Demek ki mertebe en çok $\frac1s = \frac{2}{1 + 2\alpha}$'dır. $y$'ye göre koşul için sütunları birbirinden çıkarın.
:::

Bir Lipschitz çekirdeği ($\alpha = 1$) için mertebe en çok $\frac23$'tür. $\min(x, y) - xy$ çekirdeği Lipschitz'dir ve $\frac{\sin\sqrt\lambda}{\sqrt\lambda}$ determinantının mertebesi $\frac12$'dir. Sınır burada kesin değildir, ama 1'den küçüktür ve @sec:fdet-traces kısmının ihtiyaç duyduğu budur. @fig:fdet-coefficients pürüzsüz bir çekirdeği pürüzsüz olmayan bir çekirdekle karşılaştırır.

::: figure fig:fdet-coefficients {fig=n24-fdet-coefficients width=0.82}
Logaritmik ölçekte $\frac{c_n}{n!}$ katsayılarının büyüklüğü. Noktalar: sürekli ama pürüzsüz olmayan $\sum_{j \ge 1} j^{-3/2} \cos 2\pi j(x - y)$ çekirdeği. Kareler: $n \le 5$ için pürüzsüz $e^{xy}$ çekirdeği. Kesikli: Hadamard eşitsizliğinden gelen $\frac{n^{n/2}}{n!} M^n$ sınırı, $e^{xy}$ çekirdeği için $M = e$ ile.
:::

::: pitfall pit:fdet-diagonal (Köşegen önemlidir)
Yalnızca köşegen üzerinde farklı olan iki çekirdek aynı operatörü verir, çünkü köşegenin ölçüsü 0'dır. Ama $c_n$ integralleri $k(x_i, x_i)$ değerlerini kullanır. Sürekli bir çekirdek için bu değerleri ötekiler belirler. Köşegen üzerinde sıçraması olan bir çekirdek için onları seçmeniz gerekir ve $D$ bu seçime bağlıdır (@exr:fdet-step). $\log|x - y|$ için hiçbir seçim yoktur ve serinin bir anlamı yoktur. @sec:fdet-regularized kısmı bunu onarır.
:::

::: check chk:fdet-series
1. $[0, 1]$ üzerinde $k(x, y) = x + y$ için $c_0$, $c_1$, $c_2$'yi hesaplayın. $n \ge 3$ için $c_n = 0$ olduğunu gösterin ve $D(\lambda)$'yı yazın.
2. $A$, elemanlarının büyüklüğü en çok 1 olan bir $n \times n$ matris olsun. $n = 4$ ve $n = 10$ için @thm:fdet-hadamard-inequality sınırını, permütasyonlu formülden gelen $n!$ sınırıyla karşılaştırın.
3. Sabit bir $h$ ile $k_h(x, y) = k(x, y) + h$ olsun. $h \to 0$ iken neden $D_{k_h}(\lambda) \to D_k(\lambda)$'dır?
:::

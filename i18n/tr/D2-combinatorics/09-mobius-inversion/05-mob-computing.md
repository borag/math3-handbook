---
title: Möbius fonksiyonlarını hesaplamak
source: content/D2-combinatorics/09-mobius-inversion/05-mob-computing.md
source_hash: "0bb4e30b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İndirgeme bağıntısı $\mu$'yü her sonlu kısmi sıralı kümede bulur ama bir formül daha iyidir. Bölen kafesi için çarpım teoremi, sayı teorisinin klasik Möbius fonksiyonunu verir. Alt uzay kafesi ve bölüntü kafesi için dönüşümleri iki yolla sayarız ve sonra ters çeviririz. Bölüntü kafesi, Bölüm 8'deki bağlantılı çizgeleri bir kez daha verir.

## Bölenler

::: theorem thm:mob-divisor (Bölenlerin Möbius fonksiyonu) {lean="none: needs the divisibility order as a locally finite poset type"}
Pozitif tam sayıları bölünebilme ile sıralayın ve $a \mid b$ olsun. Bu durumda $\mu(a, b) = \mu(b/a)$ olur. Burada $m$, $r$ farklı asalın çarpımı ise $\mu(m) = (-1)^r$, bir asalın karesi $m$'yi bölüyorsa $\mu(m) = 0$ olur.
:::

::: proof
$d \mapsto d/a$ dönüşümü, $[a, b]$ aralığının $[1, b/a]$ üzerine bir izomorfizmadır. Bu aralık, $m = b/a$ için bölen kafesidir. Yani $\mu(a, b) = \mu(1, m)$ olur. $m = p_1^{e_1} \cdots p_r^{e_r}$ yazın. @ex:mob-divisors-product gereğince $D_m$, $C_{e_i}$ zincirlerinin çarpımıdır ve $1$ ile $m$, $(0, \dots, 0)$ ve $(e_1, \dots, e_r)$ vektörleridir. @thm:mob-product gereğince $\mu(1, m)$, $\mu_{C_{e_i}}(0, e_i)$ sayılarının çarpımıdır. Bunların her biri $e_i = 1$ iken $-1$, $e_i \ge 2$ iken $0$ olur.
:::

$\mu(m)$ fonksiyonuna [sayı teorisinin Möbius fonksiyonu]{.idx} denir. A. F. Möbius, değerlerini 1832'de kuvvet serilerini ters çevirmek için kullandı [@mobius1832]. @thm:mob-inversion-below $n$'nin bölenlerine uygulanınca bu teoremden klasik [Möbius ters çevirme formülü]{.idx} çıkar:
$$ g(n) = \sum_{d \mid n} f(d) \text{ şu değerlerin her biri için: } n \ge 1 \quad \text{ancak ve ancak} \quad f(n) = \sum_{d \mid n} \mu(n/d) \, g(d) \text{ şu değerlerin her biri için: } n \ge 1 . $$ {#eq:mob-classical}
$\sum_{d \mid n} \mu(d)$ toplamı, $[1, n]$ aralığı üzerinde $\mu(1, d)$ toplamıdır ve @eq:mob-recursion gereğince $n > 1$ için $0$'dır. Bunu formülden de görebilirsiniz: $n$'nin karesiz bölenleri, $r$ asal çarpanının alt kümelerinin çarpımlarıdır ve $r \ge 1$ için $\sum_k \binom{r}{k} (-1)^k = 0$ olur.

::: proposition prop:mob-totient-sum (Euler phi fonksiyonu)
Her $n \ge 1$ için $\sum_{d \mid n} \varphi(d) = n$ olur. Dolayısıyla şu eşitlik vardır:
$$ \varphi(n) = \sum_{d \mid n} \mu(d) \, \frac{n}{d} = n \prod_{p \mid n} \Bigl( 1 - \frac{1}{p} \Bigr) , $$
burada çarpım, $n$'yi bölen asallar üzerinden alınır.
:::

::: proof
$k \in [n]$ sayılarını, $n$'nin bir böleni olan $d = n/\gcd(k, n)$ değerine göre ayırın. $k = (n/d) j$ yazın. O zaman ancak ve ancak $1 \le j \le d$ ve $\gcd(j, d) = 1$ ise $\gcd(k, n) = n/d$ olur. Yani $d$'nin bu değerini veren $\varphi(d)$ tane $k$ sayısı vardır ve $d \mid n$ üzerinden $\varphi(d)$ toplamı $n$ eder.

$f = \varphi$ ve $g(n) = n$ ile @eq:mob-classical gereğince $\varphi(n) = \sum_{d \mid n} \mu(n/d) \, d$ olur. $d \mapsto n/d$ değişikliğinden sonra bu, ilk formüldür. Toplama yalnızca karesiz $d$'ler katkı verir ve $\mu(d)/d$, $p \mid d$ asalları üzerinden $-1/p$ sayılarının çarpımıdır. Dolayısıyla karesiz bölenler üzerinden $\mu(d)/d$ toplamı, $\prod_{p \mid n} (1 - 1/p)$ çarpımını açar.
:::

::: lean prop:mob-totient-sum
:::

## Alt uzaylar

$L_n(p)$ içinde, $\dim W - \dim U = k$ olan bir $[U, W]$ aralığı $L_k(p)$ ile izomorftur. Bunu görmek için $U$'nun bir tabanını alın ve onu $W$'nin bir tabanına tamamlayın. $k$ yeni vektör, $U \cap Y = \{\mathbf{0}\}$ ve $U + Y = W$ olan bir $Y$ alt uzayını gerer. $Z \mapsto Z \cap Y$ dönüşümü $[U, W]$'yi $Y$'nin alt uzaylarına gönderir ve $X \mapsto U + X$ geri götürür. İkisi de sıralamayı korur ve $Z \supseteq U$ olan her $Z$ için $U + (Z \cap Y) = Z$ olur, çünkü $z \in Z$ vektörü $u \in U$, $y \in Y$ ile $u + y$ biçimindedir ve o zaman $y = z - u \in Z$ olur. Yani $\mu(U, W)$ yalnızca $k$'ye bağlıdır ve biz $\mu(\{\mathbf{0}\}, \mathbb{F}_p^k)$ değerini hesaplarız.

::: theorem thm:mob-subspace (Alt uzayların Möbius fonksiyonu) {lean="none: needs the subspace lattice and Gaussian binomials, long"}
$U \subseteq W$, $\mathbb{F}_p^n$ içinde $\dim W - \dim U = k$ olan alt uzaylar olsun. Bu durumda şu eşitlik vardır:
$$ \mu(U, W) = (-1)^k p^{\binom{k}{2}} . $$
:::

::: proof
$V = \mathbb{F}_p^k$ olsun ve bir $m \ge k$ için $X = \mathbb{F}_p^m$ olsun. $V$'nin bir $W$ alt uzayı için $g(W)$, $W$'nin her vektörünü $\mathbf{0}$'a gönderen $V \to X$ doğrusal dönüşümlerinin sayısı olsun. $f(W)$ ise çekirdeği tam olarak $W$ olan dönüşümlerin sayısı olsun. O zaman $g(W) = \sum_{Z \supseteq W} f(Z)$ olur. $W$'yi sıfıra gönderen bir doğrusal dönüşüm, $W$'nin bir tabanını tamamlayan bir $V$ tabanının $k - \dim W$ yeni vektöründeki değerleriyle belirlenir, yani $g(W) = p^{m (k - \dim W)}$ olur. Çekirdeği $\{\mathbf{0}\}$ olan bir dönüşüm bir tabanı bağımsız vektörlere gönderir, dolayısıyla @eq:qan-independent gereğince $f(\{\mathbf{0}\}) = (p^m - 1)(p^m - p) \cdots (p^m - p^{k-1})$ olur.

$\{\mathbf{0}\}$ noktasında @thm:mob-inversion-above ile, $x = p^m$ ve $a_j$, $j$ boyutlu $W$'ler üzerinden $\mu(\{\mathbf{0}\}, W)$ toplamı olmak üzere şu eşitlik bulunur:
$$ \prod_{i=0}^{k-1} (x - p^i) = \sum_{j=0}^{k} a_j \, x^{k - j} . $$
$q = p$ için q-binom teoremi @eq:qan-q-binomial, $x$ yerine $-1/x$ konup $x^k$ ile çarpılınca sol tarafı $\sum_j (-1)^j p^{\binom{j}{2}} \binom{k}{j}_p x^{k-j}$ biçiminde yazar. İki taraf da $x$ cinsinden $k$ dereceli polinomlardır ve $m \ge k$ olan sonsuz sayıdaki $x = p^m$ değerinde aynı değeri alırlar. Yani katsayıları eşittir ve $a_j = (-1)^j p^{\binom{j}{2}} \binom{k}{j}_p$ olur. $j = k$ için tek bir $W = V$ alt uzayı vardır ve $\mu(\{\mathbf{0}\}, V) = a_k = (-1)^k p^{\binom{k}{2}}$ olur.
:::

$p = 2$ ve $k = 3$ için @fig:mob-subspace içindeki resimde $\mu(\{\mathbf{0}\}, W)$ değerleri şunlardır: en altta $1$, 7 doğru üzerinde $-1$, 7 düzlem üzerinde $2$ ve en üstte $-8$. Toplam $1 - 7 + 14 - 8 = 0$ eder, olması gerektiği gibi.

## Küme bölüntüleri

Aynı fikir $\Pi_n$ üzerinde de işler; doğrusal dönüşümlerin yerine bütün dönüşümler alınır. Bir $h : [n] \to [x]$ dönüşümünün bir çekirdeği vardır: $[n]$ kümesinin, blokları boş olmayan $h^{-1}(c)$ kümeleri olan küme bölüntüsü.

::: theorem thm:mob-partition-lattice ($\Pi_n$'nin Möbius fonksiyonu) {lean="none: rests on prop:mob-partition-intervals"}
$\Pi_n$ içinde $\mu(\hat{0}, \hat{1}) = (-1)^{n-1} (n - 1)!$ olur. Daha genel olarak $\sigma \le \tau$ olsun ve $\tau$'nun blokları $\sigma$'nın sırasıyla $c_1, \dots, c_m$ bloğunu içersin. O zaman şu eşitlik vardır:
$$ \mu(\sigma, \tau) = \prod_{j=1}^{m} (-1)^{c_j - 1} (c_j - 1)! . $$ {#eq:mob-partition-mu}
:::

::: proof
$x \ge 1$ bir tam sayı olsun. $\pi \in \Pi_n$ için $g(\pi)$, $\pi$'nin her bloğunda sabit olan $h : [n] \to [x]$ dönüşümlerinin sayısı, $f(\pi)$ ise çekirdeği tam olarak $\pi$ olan dönüşümlerin sayısı olsun. Bir dönüşüm ancak ve ancak çekirdeği $\pi$'den daha kaba ise $\pi$'nin bloklarında sabittir, yani $g(\pi) = \sum_{\tau \ge \pi} f(\tau)$ olur. $\lvert \tau \rvert$, $\tau$'nun blok sayısı olsun. $\tau$'nun bloklarında sabit bir dönüşüm, her blok için bir değer seçmektir, yani $g(\tau) = x^{\lvert \tau \rvert}$ olur. Çekirdeği $\hat{0}$ olan bir dönüşüm birebirdir, dolayısıyla $f(\hat{0}) = x^{\underline{n}}$ olur. $\hat{0}$ noktasında @thm:mob-inversion-above gereğince şu eşitlik vardır:
$$ x^{\underline{n}} = \sum_{\tau \in \Pi_n} \mu(\hat{0}, \tau) \, x^{\lvert \tau \rvert} . $$ {#eq:mob-falling}
İki taraf da $x$'in polinomlarıdır ve her pozitif tam sayıda aynı değeri alırlar, yani eşittirler. Yalnızca $\tau = \hat{1}$ tek bloklu olduğundan $\mu(\hat{0}, \hat{1})$, $x (x - 1) \cdots (x - n + 1)$ içindeki $x$'in katsayısıdır. Bu katsayı $(-1)(-2) \cdots (-(n - 1)) = (-1)^{n-1} (n - 1)!$ olur.

Genel formül için @prop:mob-partition-intervals, $[\sigma, \tau] \cong \Pi_{c_1} \times \dots \times \Pi_{c_m}$ verir. @thm:mob-product teoremini ve her çarpana ilk iddiayı uygulayın.
:::

@fig:mob-opening içindeki değerler buradan çıkar: $\mu(\hat{0}, \tau)$, bir ikili için $-1$, üçlü bir blok için $2$, iki ikili için $1$ ve en üstte $-6$ olur. @eq:mob-falling içindeki terimleri $\tau$'nun blok sayısı $k$'ye göre gruplayın ve D1'deki $x^{\underline{n}} = \sum_k (-1)^{n-k} c(n, k) \, x^k$ formülüyle karşılaştırın. $k$ bloklu $\tau$'lar üzerinden $\mu(\hat{0}, \tau)$ toplamı $(-1)^{n-k} c(n, k)$ olur; bu, işaretli bir [[stirling-first-kind|birinci tür Stirling sayısıdır]].

## Bağlantılı çizgeler

$[n]$ üzerindeki bir çizge, köşelerin bağlantılı bileşenlerine bir bölüntüsünü verir. $[n]$'nin bir $\sigma$ küme bölüntüsü için $a(\sigma)$, $\sigma$'nın farklı blokları arasında hiçbir ayrıtı olmayan çizgelerin sayısı, $c(\sigma)$ ise bileşenleri tam olarak $\sigma$'nın blokları olan çizgelerin sayısı olsun. Bir çizgenin $\sigma$'nın blokları arasında ayrıtı ancak ve ancak bileşenlere bölüntüsü $\sigma$'yı inceltiyorsa yoktur. Yani şu eşitlikler vardır:
$$ a(\sigma) = \sum_{\tau \le \sigma} c(\tau) , \qquad a(\sigma) = \prod_{B \in \sigma} 2^{\binom{\lvert B \rvert}{2}} , $$
çünkü blokların içindeki ayrıtlar serbesttir.

::: proposition prop:mob-connected-graphs (Ters çevirmeyle bağlantılı çizgeler) {lean="none: rests on the partition lattice"}
$[n]$ üzerindeki bağlantılı çizgelerin sayısı şudur:
$$ c_n = \sum_{\tau \in \Pi_n} (-1)^{\lvert \tau \rvert - 1} (\lvert \tau \rvert - 1)! \prod_{B \in \tau} 2^{\binom{\lvert B \rvert}{2}} . $$ {#eq:mob-connected}
:::

::: proof
Bağlantılı çizgeler, $c(\hat{1})$ ile sayılan çizgelerdir. $\hat{1}$ noktasında @thm:mob-inversion-below gereğince $c(\hat{1}) = \sum_\tau a(\tau) \, \mu(\tau, \hat{1})$ olur. @prop:mob-partition-intervals gereğince $[\tau, \hat{1}]$ aralığı $\Pi_{\lvert \tau \rvert}$ ile izomorftur, dolayısıyla @thm:mob-partition-lattice gereğince $\mu(\tau, \hat{1}) = (-1)^{\lvert \tau \rvert - 1} (\lvert \tau \rvert - 1)!$ olur.
:::

$n = 4$ için $\hat{1}$ bölüntüsü $64$ verir. $3 + 1$ tipindeki 4 bölüntü ve $2 + 2$ tipindeki 3 bölüntü $-(4 \cdot 8 + 3 \cdot 4) = -44$ verir. Bir ikili içeren 6 bölüntü $2 \cdot 6 \cdot 2 = 24$ verir ve $\hat{0}$, $-6$ verir. Böylece $c_4 = 64 - 44 + 24 - 6 = 38$ olur, @fig:lbl-opening içindeki resimdeki gibi. `examples/D2/poset` içindeki `ConnectedByInversion`, @eq:mob-connected toplamını $n = 6$'ya kadar hesaplar.

@eq:mob-connected toplamı, Bölüm 8'deki üstel formülün başka bir yönden okunuşudur. $G(x) = \sum_n 2^{\binom{n}{2}} x^n/n!$ olsun. $[n]$'nin büyüklükleri $b_1, \dots, b_k$ olan $k$ bloğa, verilen bir sırayla bölüntülerinin sayısı $\binom{n}{b_1, \dots, b_k}$'dir ve $k$ bloklu her bölüntünün $k!$ sırası vardır. Yani @eq:mob-connected içindeki $k$ bloklu terimlerin toplamı, $x^n$'nin şu ifadedeki katsayısının $n!$ katıdır:
$$ \frac{(-1)^{k-1} (k - 1)!}{k!} \bigl( G(x) - 1 \bigr)^k = \frac{(-1)^{k-1}}{k} \bigl( G(x) - 1 \bigr)^k . $$
$k$ üzerinden toplam $\log G(x)$ olur ve bu, @thm:lbl-connected-graphs ile aynıdır. Aynı argüman, nesneleri bağlantılı parçaların kümeleri olan her sınıf için işler.

::: check chk:mob-computing
1. Bölen sıralamasında $\mu(4, 360)$ ve $\mu(3, 105)$ değerlerini hesaplayın.
2. $L_5(3)$ içinde $\dim U = 1$ ve $\dim W = 4$ iken $\mu(U, W)$ değerini bulun.
3. $\sigma = \{1, 2\} \{3\} \{4, 5, 6\}$ için $\Pi_6$ içinde $\mu(\sigma, \hat{1})$ ve $\mu(\hat{0}, \sigma)$ değerlerini bulmak için @eq:mob-partition-mu kullanın.
:::

---
title: Çözümler
source: content/A4-rings/10-canonical-forms/solutions.md
source_hash: "ce7bea7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:canf-module
1. Evet. $v = e_1 + e_2$ için $Av = (1, 2)$ olur ve $v, Av$ doğrusal bağımsızdır, bu yüzden $v$, $V_A$'yı üretir. $\operatorname{Ann}(V_A) = (m_A) = ((x - 1)(x - 2))$ ve $Ae_1 = e_1$ olduğundan $\operatorname{Ann}(e_1) = (x - 1)$.
2. Burada $x$, $1$ olarak etki eder, bu yüzden her alt uzay bir alt modüldür ve $V_A = Fe_1 \oplus Fe_2$. Her $Fe_i$ doğrusu, sıfırlayanı $(x - 1)$ olan devirli bir modüldür, bu yüzden $F[x]/(x - 1)$ ile izomorftur. Her $v$ için $F[x]\,v = Fv$ en çok $1$ boyutludur, bu yüzden hiçbir $v$, $V_A$'yı üretmez.
3. $A$-değişmez alt uzaylar: $0$, $\mathbb{R}e_1$ doğrusu ve $\mathbb{R}^2$. $v = (a, b)$ ve $b \neq 0$ olan bir $\mathbb{R}v$ doğrusu değişmez değildir, çünkü $Av = (b, 0)$, $v$'nin bir skaler katı değildir.
:::

::: answer chk:canf-presentation
1. $xI - A = \begin{pmatrix} x - 1 & -1 \\ 0 & x - 1 \end{pmatrix}$. $-1$ elemanı tersinirdir ve determinant $(x - 1)^2$'dir, bu yüzden Smith normal biçimi $\operatorname{diag}(1, (x - 1)^2)$'dir.
2. $K$ alt modülüne göre $x e_1 \equiv Ae_1 = 2e_1$, dolayısıyla $x^2 e_1 \equiv 4 e_1$ ve $x e_2 \equiv 3 e_2$. Böylece $x^2 e_1 + x e_2 \equiv (4, 3)$.
3. Köşegen elemanların çarpımı, $\det(xI - A) = \chi_A$ polinomunun tersinir bir elemanla çarpımıdır. $\chi_A$, $n$ dereceli monik bir polinom olduğundan $0$ değildir.
:::

::: answer chk:canf-rational
1. $(x - 2)(x^2 + 3) = x^3 - 2x^2 + 3x - 6$, dolayısıyla
$$ R(A) = (2) \oplus (2) \oplus \begin{pmatrix} 0 & 0 & 6 \\ 1 & 0 & -3 \\ 0 & 1 & 2 \end{pmatrix} . $$
2. $A$ zaten rasyonel kanonik biçimdedir: $d_1 \mid \dots \mid d_s$ olan $C(d_1), \dots, C(d_s)$ eşlik matrislerinden oluşan bir blok köşegen matristir.
3. Dereceler toplamı $2$'dir, bu yüzden $d_1 = x - a$ ve $d_2 = x - a$. Bunlar $aI$ skaler matrisleridir.
:::

::: answer chk:canf-similarity
1. Evet. İkisi için de $\chi = (x - 2)^2$ olur ve hiçbiri skaler değildir, bu yüzden her birinin tek değişmez çarpanı $(x - 2)^2$'dir.
2. $\operatorname{diag}(x - 1, x - 2, x - 2)$ matrisinin Smith normal biçimi $\operatorname{diag}(1, x - 2, (x - 1)(x - 2))$'dir. Böylece benzerlik değişmezleri $x - 2$ ve $(x - 1)(x - 2)$'dir.
3. Evet. Son değişmez çarpan $m$'dir ve çarpım $\chi$'dir. $\deg m = 3$ ise liste $(m)$'dir. $\deg m = 2$ ise liste $(\chi/m, m)$'dir. $\deg m = 1$ ise liste $(m, m, m)$'dir. Böylece $\chi$ ve $m$ listeyi belirler ve @thm:canf-similarity uygulanır.
:::

::: answer chk:canf-jordan
1. $J_2(3) \oplus J_1(3) \oplus J_3(-1)$. Değişmez çarpanlar $x - 3$ ve $(x - 3)^2 (x + 1)^3$'tür.
2. Düşüşler $3$ ve $2$'dir: üç blok vardır, ikisinin boyutu en az $2$'dir, hiçbirinin boyutu en az $3$ değildir. Böylece boyutlar $2, 2, 1$'dir.
3. @prop:canf-block-count gereğince $r_{k-1} - r_k$, $e \geq k$ olan $(x - \lambda)^e$ elemanter bölenlerinin sayısıdır. $k$ büyüdüğünde bu sayı artamaz.
:::

::: answer chk:canf-cayley-hamilton
1. Her $d_i$, $(x - 1)^2$'yi böler ve derecesi en az $1$'dir, dereceler toplamı $6$'dır ve $d_s = (x - 1)^2$'dir. Listeler şunlardır: $(x - 1)^2, (x - 1)^2, (x - 1)^2$; sonra $x - 1, x - 1, (x - 1)^2, (x - 1)^2$; ve $x - 1, x - 1, x - 1, x - 1, (x - 1)^2$.
2. Hayır. @cor:canf-char-min gereğince $m_A$, $\chi_A$'yı böler ama $x^3 - x$, $x^3$'ü bölmez.
3. $A^2 = A$, $x^2 - x = x(x - 1)$ polinomunun $A$'yı sıfırladığını söyler, bu yüzden $m_A$, $x(x - 1)$'i böler. Çarpanları farklı ve doğrusaldır, bu yüzden $A$ köşegenleştirilebilirdir.
:::

::: answer chk:canf-dictionary
1. $\mathbb{Z}/2 \leftrightarrow F[x]/(x)$ ve $\mathbb{Z}/4 \leftrightarrow F[x]/(x^2)$ karşılıklarıyla operatör, $3$ boyutlu nilpotent $J_1(0) \oplus J_2(0)$'dır.
2. Her $T$ operatörünün, $m_{T,v} = m_T$ olan bir $v$ vektörü vardır.
3. $3$'ün bölüntüleri $3$, $2 + 1$ ve $1 + 1 + 1$'dir. Dolayısıyla $3$ grup ve nilpotent matrislerin $3$ sınıfı vardır.
:::

::: answer chk:canf-finite-fields
1. $5^2 + 5 = 30$ benzerlik sınıfı ve $\mathrm{GL}_2$'nin $5^2 - 1 = 24$ eşlenik sınıfı.
2. $A^2 = I$, bu cisim üzerinde $m_A$'nın $x^2 - 1 = (x - 1)^2$'yi böldüğü anlamına gelir. Böylece $m_A = x - 1$ ya da $(x - 1)^2$: $I$'nın sınıfı ve $3$ elemanlı $J_2(1)$ sınıfı.
3. $1 + 1 + 8 + 8 + 12 + 6 + 6 + 6 = 48$. Evet.
:::

## Alıştırmalar

::: solution exr:canf-rational-from-factors
Boyut $1 + 2 + 3 = 6$'dır. $\chi_A = (x + 1)^3 (x - 2)^3$ ve $m_A = (x + 1)(x - 2)^2$. $(x + 1)(x - 2) = x^2 - x - 2$ ve $(x + 1)(x - 2)^2 = x^3 - 3x^2 + 4$ olduğundan,
$$ R(A) = (-1) \oplus \begin{pmatrix} 0 & 2 \\ 1 & 1 \end{pmatrix} \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
:::

::: solution exr:canf-jordan-from-divisors
Jordan biçimi $J_3(1) \oplus J_1(1) \oplus J_2(-2) \oplus J_1(-2) \oplus J_1(i)$'dir ve boyutu $8$'dir. @thm:snf-elementary teoremindeki kural gereğince her çarpanın en büyük kuvvetleri son değişmez çarpana, diğerleri bir öncekine girer. Böylece $d_1 = (x - 1)(x + 2)$ ve $d_2 = (x - 1)^3 (x + 2)^2 (x - i)$. Sonra $\chi_A = (x - 1)^4 (x + 2)^3 (x - i)$ ve $m_A = d_2$.
:::

::: solution exr:canf-similar-three
$A - 2I$ ve $B - 2I$'nın rankı $1$'dir ve kareleri $0$'dır. Bu yüzden $A$ ve $B$ matrislerinin blokları $J_2(2)$ ve $J_1(2)$'dir, değişmez çarpanları $x - 2$ ve $(x - 2)^2$'dir. $C = J_3(2)$'nin tek değişmez çarpanı $(x - 2)^3$'tür. Böylece $A$ ve $B$ benzerdir, $C$ ise ikisine de benzer değildir.
:::

::: solution exr:canf-cayley-check
$\chi_A = x^2 - 5x - 2$. $A^2 = \begin{pmatrix} 7 & 10 \\ 15 & 22 \end{pmatrix}$ ve $A^2 - 5A - 2I = \begin{pmatrix} 7 - 5 - 2 & 10 - 10 \\ 15 - 15 & 22 - 20 - 2 \end{pmatrix} = 0$. $A$ skaler değildir, bu yüzden $s = 1$ ve tek değişmez çarpan $x^2 - 5x - 2$'dir.
:::

::: solution exr:canf-smith-three
$$ xI - A = \begin{pmatrix} x - 3 & -1 & 0 \\ 1 & x - 1 & 0 \\ 0 & 0 & x - 2 \end{pmatrix} . $$
İlk iki satırın yerini değiştirin. İkinci satırdan yeni ilk satırın $x - 3$ katını, ikinci sütundan ilk sütunun $x - 1$ katını çıkarın. $(2, 2)$ elemanı $-1 - (x - 3)(x - 1) = -(x - 2)^2$ olur. Böylece $xI - A \approx \operatorname{diag}(1, -(x - 2)^2, x - 2)$. Son iki satırın ve son iki sütunun yerini değiştirin ve elemanları monik yapın: Smith normal biçimi $\operatorname{diag}(1, x - 2, (x - 2)^2)$'dir. Buradan şunlar elde edilir:
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & -4 \\ 1 & 4 \end{pmatrix}, \qquad J = J_1(2) \oplus J_2(2) . $$
:::

::: solution exr:canf-minpoly-from-smith
Değişmez çarpanlar $x$, $x(x - 1)$ ve $x(x - 1)^2$'dir. Böylece $\chi_A = x^3 (x - 1)^3$ ve $m_A = x(x - 1)^2$. Elemanter bölenler $x, x, x, x - 1, (x - 1)^2$'dir ve Jordan biçimi $J_1(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(1) \oplus J_2(1)$'dir. $A$'nın çekirdeğinin boyutu $0$'daki her blok için bir olmak üzere $3$'tür, bu yüzden rank $3$'tür. $(x - 1)^2$, $m_A$'yı böldüğü için $A$ köşegenleştirilebilir değildir.
:::

::: solution exr:canf-nilpotent-classes
$3$'ün bölüntüleri üç sınıf verir.

| Bloklar | Değişmez çarpanlar | $\operatorname{rank} N$ | $\operatorname{rank} N^2$ |
| --- | --- | --- | --- |
| $J_3(0)$ | $x^3$ | $2$ | $1$ |
| $J_2(0) \oplus J_1(0)$ | $x, x^2$ | $1$ | $0$ |
| $0$ | $x, x, x$ | $0$ | $0$ |

$5$ boyutu için $7$ sınıf vardır; $5$, $4 + 1$, $3 + 2$, $3 + 1 + 1$, $2 + 2 + 1$, $2 + 1 + 1 + 1$ ve $1 + 1 + 1 + 1 + 1$ bölüntülerinin her biri için bir sınıf.
:::

::: solution exr:canf-transpose
$xI - A^{\mathsf T} = (xI - A)^{\mathsf T}$. $P(xI - A)Q = D$ Smith normal biçimi ise $Q^{\mathsf T}(xI - A^{\mathsf T})P^{\mathsf T} = D^{\mathsf T} = D$ olur ve $P^{\mathsf T}$, $Q^{\mathsf T}$ tersinirdir. Bu yüzden $xI - A$ ve $xI - A^{\mathsf T}$ aynı Smith normal biçimine sahiptir ve @thm:canf-similarity gereğince $A \sim A^{\mathsf T}$. İspat, $A^{\mathsf T} = S^{-1}AS$ olacak şekilde bir $S$'nin var olduğunu gösterir ama bir tane kurmaz.
:::

::: solution exr:canf-f2-classes
$q = 2$ ile @prop:canf-classes-gl2 gereğince $6$ sınıf vardır:

| Değişmez çarpanlar | Bir matris | Büyüklük |
| --- | --- | --- |
| $x, x$ | $0$ | $1$ |
| $x + 1, x + 1$ | $I$ | $1$ |
| $x^2$ | $J_2(0)$ | $3$ |
| $(x + 1)^2$ | $J_2(1)$ | $3$ |
| $x(x + 1)$ | $\operatorname{diag}(0, 1)$ | $6$ |
| $x^2 + x + 1$ | $\begin{pmatrix} 0 & 1 \\ 1 & 1 \end{pmatrix}$ | $2$ |

Büyüklüklerin toplamı $16 = 2^4$'tür. Tersinir sınıflar $I$, $J_2(1)$ ve $C(x^2 + x + 1)$ sınıflarıdır ve büyüklükleri $1$, $3$ ve $2$'dir. $\mathrm{GL}_2$ grubu, $F^2$'nin sıfırdan farklı $3$ vektörünü permüte eder ve hepsini yalnızca $I$ sabit tutar. Böylece $\mathrm{GL}_2 \cong S_3$ ve sınıflar örtüşür: birim eleman, $3$ transpozisyon ve uzunluğu $3$ olan $2$ devir.
:::

::: solution exr:canf-diagonalizable
1. $m = x^2 + 1$. $\mathbb{Q}$ ve $\mathbb{R}$ üzerinde indirgenemezdir, bu yüzden matris orada köşegenleştirilebilir değildir. $\mathbb{C}$ üzerinde $m = (x - i)(x + i)$ olur ve matris köşegenleştirilebilirdir.
2. $m = (x - 1)^2$, bu yüzden hiçbir cisim üzerinde köşegenleştirilebilir değildir.
3. $m_A$, $x^3 - x = x(x - 1)(x + 1)$'i böler. $\mathbb{Q}$ içinde üç kök birbirinden farklıdır, bu yüzden $A$ üç cismin hepsinde köşegenleştirilebilirdir. $2$ elemanlı cisim üzerinde $x^3 - x = x(x + 1)^2$ olur ve $A = J_2(1)$ için $A^2 = I$, dolayısıyla $A^3 = A$, ama köşegenleştirilebilir değildir.
4. $e_1$ devirli bir vektördür, bu yüzden $m = \chi = x^3 - 1 = (x - 1)(x^2 + x + 1)$. $x^2 + x + 1$ çarpanı $\mathbb{Q}$ ve $\mathbb{R}$ üzerinde indirgenemezdir, bu yüzden matris orada köşegenleştirilebilir değildir. $\mathbb{C}$ üzerinde $1$'in üç küp kökü farklıdır ve matris köşegenleştirilebilirdir.
:::

::: solution exr:canf-presentation-dimension
1. @thm:canf-presentation ispatı, her $f$'in $K$ alt modülüne göre sabit bir sütuna denk olduğunu gösterir. Böylece $e_1, \dots, e_n$'nin sınıfları $F[x]^n / K$'yı $F$ üzerinde gerer.
2. $K \subseteq \ker \varepsilon$ olduğundan $\varepsilon$, doğrusal bir $\bar\varepsilon: F[x]^n / K \to V_A$ dönüşümü belirler; $\varepsilon$ örten olduğu için bu dönüşüm de örtendir. Kaynağın boyutu en çok $n$'dir, hedefin boyutu $n$'dir. Böylece $\bar\varepsilon$ birebir örtendir ve $\ker \varepsilon = K$.
3. $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ Smith normal biçimiyle $F[x]^n / K \cong \bigoplus F[x]/(d_i)$ olur ve boyutu $\sum \deg d_i = \deg \det(xI - A) = n$'dir.
:::

::: solution exr:canf-real-similar
$AS = SB$ eşitliğinin gerçek ve sanal kısımları $AU = UB$ ve $AV = VB$ verir. Böylece her gerçek $t$ için $A(U + tV) = (U + tV)B$. $p(t) = \det(U + tV)$ fonksiyonu $t$ değişkenine göre derecesi en çok $n$ olan bir polinomdur ve $p(i) = \det S \neq 0$. Bu yüzden $p$ sıfır polinomu değildir ve en çok $n$ kökü vardır. Kök olmayan bir gerçek $t$ seçin. O zaman $R = U + tV$ gerçek ve tersinirdir ve $B = R^{-1}AR$.
:::

::: solution exr:canf-classes-three
@thm:canf-similarity gereğince, dereceleri toplamı $3$ olan, $d_1 \mid \dots \mid d_s$ koşulunu sağlayan monik polinom listelerini sayın.

- $s = 1$: herhangi bir monik kübik, $q^3$ liste.
- $s = 2$: $\deg d_1 = 1$ ve $\deg d_2 = 2$, $d_1 = x - a$, $d_2 = (x - a)(x - b)$'yi böler, $q^2$ liste.
- $s = 3$: $d_1 = d_2 = d_3 = x - a$, $q$ liste.

Böylece $q^3 + q^2 + q$ sınıf vardır. $\mathrm{GL}_3$ için kökü $0$ olan listeleri çıkarın: sabit terimi sıfırdan farklı $q^3 - q^2$ kübik, $a, b \neq 0$ olan $(q - 1)^2$ çift ve $a \neq 0$ olan $q - 1$ değer kalır. Toplam $q^3 - q$'dür. $q = 2$ için sayılar @exr:rcf-f2-classes içindeki gibi $14$ ve $6$'dır.
:::

::: solution exr:canf-commuting
1. $v \mapsto Sv$ dönüşümü $F$-doğrusaldır. Bu dönüşüm ancak ve ancak her $v$ için $S(Av) = A(Sv)$, yani $SA = AS$ ise $x$ ile çarpmayı korur. O zaman her polinomla çarpmayı da korur.
2. Bir $\varphi$ homomorfizması $\bar g = \varphi(\bar 1)$ ile belirlenir, çünkü $\varphi(\bar f) = f \cdot \varphi(\bar 1) = \bar f \bar g$. Her $\bar g$ bir tane verir. $V_A$ içinde bu $S = g(A)$ demektir. İki polinom, ancak ve ancak $d = m_A$ farklarını bölüyorsa aynı matrisi verir, bu yüzden bu matrislerin uzayı $F[x]/(d)$ ile izomorftur ve boyutu $\deg d = n$'dir.
3. Madde 1 gereğince $A$ ile değişmeli olan matrisler, $V_A \cong \bigoplus_i F[x]/(d_i)$ uzayının endomorfizmalarıdır. Bunlar $F[x]/(d_i) \to F[x]/(d_j)$ homomorfizmalarının matrisleridir. Böyle bir homomorfizma, $F[x]/(d_j)$ içinde $d_i \bar g = 0$, yani $d_j \mid d_i g$ olan $\bar g = \varphi(\bar 1)$ ile belirlenir. $h = \gcd(d_i, d_j)$ ile bu, $(d_j / h) \mid g$ demektir. Böylece homomorfizmalar, $F[x]/(h)$ ile izomorf, boyutu $\deg h$ olan $(d_j/h)F[x] / (d_j)$ uzayını oluşturur. $i$ ve $j$ üzerinden toplamak $\sum_{i,j} \deg \gcd(d_i, d_j)$ verir.
:::

::: solution exr:canf-weierstrass
1. $P = B^{-1}$ ve $Q = I$ alın: $B^{-1}(xB - A) = xI - B^{-1}A$.
2. Sabit tersinir $P$ ve $Q$ ile $P(xB - A)Q = xB' - A'$ ise $P$ ve $Q$, $F[x]$ üzerinde tersinirdir ve @prop:snf-minors gereğince iki demet aynı Smith normal biçimine sahiptir. Tersine, madde 1 gereğince demetler, $M = B^{-1}A$ ve $M' = B'^{-1}A'$ için $xI - M$ ve $xI - M'$ demetlerine kesin denktir ve bunlar aynı Smith normal biçimine sahiptir. @thm:canf-similarity gereğince sabit tersinir bir $S$ için $M' = S^{-1}MS$. O zaman $xI - M' = S^{-1}(xI - M)S$ ve demetler kesin denktir.
3. Makale $(x - \lambda)^e$ çarpanlarına *Elementartheiler* der ve elemanter bölenler adı buradan gelir. Makale demeti iki değişkenle, bizim gösterimimizle $uB - vA$ olarak ele alır ve yalnızca determinantının özdeş olarak $0$ olmamasını ister.
:::

::: solution exr:canf-frobenius
1. @prop:snf-minors gereğince $\Delta_{n-1}$, Smith normal biçiminin ilk $n - 1$ köşegen elemanının çarpımı olan $d_1 \cdots d_{s-1}$'dir ve $\Delta_n = \chi_A$ hepsinin çarpımıdır. Böylece @thm:canf-cayley-hamilton gereğince $\chi_A / \Delta_{n-1} = d_s = m_A$.
2. $(xI - A)\operatorname{adj}(xI - A) = \chi_A I$, bu yüzden $\Delta_{n-1}(xI - A)C(x) = \Delta_{n-1} m_A I$. $F[x]$ bir tamlık bölgesi olduğundan $\Delta_{n-1} \neq 0$ çarpanını sadeleştirebiliriz.
3. @ex:canf-ranks içindeki matris için $\operatorname{adj}(xI - A)$'nın her elemanı $x - 2$'nin katıdır. $(4, 4)$ elemanı $(x - 2)^3$, $(1, 2)$ elemanı $(x - 2)(x + 1)$'dir, bu yüzden $\Delta_3 = x - 2$ ve $m_A = (x - 2)^3(x + 1)/(x - 2) = (x - 2)^2(x + 1)$, örnekteki gibi.
:::

::: solution exr:canf-compute
1. $A$ için paket $x - 2$ ve $x^3 - 3x^2 + 4 = (x - 2)^2(x + 1)$ verir ve
$$ R(A) = (2) \oplus \begin{pmatrix} 0 & 0 & -4 \\ 1 & 0 & 0 \\ 0 & 1 & 3 \end{pmatrix} . $$
Simetrik $A + A^{\mathsf T}$ matrisinin tek değişmez çarpanı $x^4 - 10x^3 + 3x^2 + 92x - 32 = (x - 4)(x^3 - 6x^2 - 21x + 8)$'dir, bu yüzden rasyonel biçimi, bu polinomun son sütunu $(32, -92, -3, 10)$ olan eşlik matrisidir.
2. `Jordan`, her $S$ için $J_3(1)$, $J_2(1)$ ve $J_1(-2)$ bloklarını verir ve bunların $\mathbb{Q}^5$'i doldurduğunu bildirir. Paketin testleri bunu $300$ rastgele durum için yapar.
3. $2 \times 10^4$ örneklemli bir çalıştırma, yaklaşık $\%99.5$ devirli matris ve yaklaşık $\%13$ oranında $\chi_A$'sı doğrusal çarpanlara ayrılan matris verdi. Bir matrisin devirli olmaması için $\chi_A$'nın katlı bir kökü olması ve matrisin ayrıca özel bir yapıda olması gerekir, bu yüzden bu durum nadirdir. Rastgele bir kübik $\chi_A$'nın üç rasyonel kökü nadiren olur.
:::

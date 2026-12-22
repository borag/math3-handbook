---
title: Çözümler
source: content/D2-combinatorics/12-lagrange-inversion/solutions.md
source_hash: "0ff87e66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lgi-equations
1. $t_1 = 1$, $t_2 = 2$, $t_3 = 5$ ve $t_4 = 14$, yani $C_1, \dots, C_4$ Catalan sayıları.
2. $G(x) = x/(1 - x)$. O zaman $G(F(x)) = \frac{x/(1 + x)}{1 - x/(1 + x)} = \frac{x/(1 + x)}{1/(1 + x)} = x$.
3. $w + w^2$ ve $e^w - 1$ serilerinin sabit terimi 0'dır ve $w$ teriminin katsayısı sıfırdan farklıdır, bu yüzden tersleri vardır. $w^2 + w^3$ serisinde $w$ terimi yoktur, bu yüzden tersi yoktur.
:::

::: answer chk:lgi-formula
1. $[x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w)^{2n} = \frac{1}{n} \binom{2n}{n - 1} = C_n$. Bu, @chk:lgi-equations içindeki gibi $1, 2, 5, 14$ verir.
2. $\frac{2}{5} \binom{7}{4} = 14$. Kare alınınca $x^5$'in terimleri $(1, 4), (2, 3), (3, 2), (4, 1)$ derece ikililerinden gelir ve $5 + 2 + 2 + 5 = 14$ olur.
3. İlki $[w^2] \, (1 + w)^5 = 10$. İkincisi, bir türevin $w^{-1}$ terimi olmadığı için @prop:lgi-residue gereğince 0'dır.
:::

::: answer chk:lgi-plane-trees
1. $2\,0\,3\,0\,0\,0$.
2. $3\,0\,1\,0\,0$. Harflerin 1 eksiğinin kısmi toplamları $2, 1, 1, 0, -1$'dir.
3. 4 yaprak vardır ve @eq:lgi-degrees $\frac{1}{7} \cdot \frac{7!}{1! \, 1! \, 1! \, 4!} = 30$ verir.
:::

::: answer chk:lgi-cayley
1. $5^4 = 625$ köklü etiketli ağaç ve $5^3 = 125$ ağaç.
2. Kökleri 1 ve 2 olan $2 \cdot 5^2 = 50$ orman vardır ve iki ağaçlı olanlar $\binom{5}{2} \cdot 50 = 500$ tanedir.
3. $\frac{4!}{2! \, 2!} = 6$.
:::

::: answer chk:lgi-burmann
1. $b = 2$ ile @cor:lgi-mappings gereğince $[x^3] \, e^{2T} = 2 \cdot 5^2/3! = 25/3$. Seriden, $e^{2T} = 1 + 2T + 2T^2 + \frac43 T^3 + \dots$ ve $x^3$'ün terimleri $2 \cdot \frac32 + 2 \cdot 2 + \frac43 = \frac{25}{3}$ olur.
2. $k = 0$ terimi $b + 1$, $k = 1$ terimi $a$'dır ve toplam $a + b + 1$ olur.
3. Ters seri $T$, $T = x \, e^{-2T}$ denklemini sağlar, bu yüzden $[x^n] \, T = \frac{1}{n} \cdot \frac{(-2n)^{n-1}}{(n - 1)!}$. İlk terimler $x - 2x^2 + 6x^3$'tür.
:::

::: answer chk:lgi-random-trees-link
1. $S_n$, parametreleri $n$ ve $\frac12$ olan bir binom değişkeninin iki katıdır, bu yüzden $S_n = n - 1$ olması için $n = 2m + 1$ tek sayı olmalıdır ve o zaman $\mathbb{P}(N = 2m + 1) = \frac{1}{2m + 1} \binom{2m + 1}{m} 2^{-2m-1} = C_m \, 2^{-2m-1}$. Her düğümün 0 ya da 2 çocuğu vardır, bu yüzden ayrıt sayısı çift, düğüm sayısı tek sayıdır.
2. $\mathbb{P}(N = 3) = 3^2 e^{-3}/3! = 1.5 \, e^{-3} \approx 0.0747$ ve $3^{-3/2}/\sqrt{2\pi} \approx 0.0768$.
3. $\mathbb{E}[N] = \sum_n \mathbb{E}[Z_n] = \sum_n \mu^n = 1/(1 - \mu)$, çünkü P1'e göre $\mathbb{E}[Z_n] = \mu^n$ olur. Aynı sonuç, $T(1) = 1$ olan $x = 1$ noktasında $T = x \, \phi(T)$ denkleminin türevini alarak da bulunur: $T'(1) = 1/(1 - \phi'(1))$.
:::

## Alıştırmalar

::: solution exr:lgi-motzkin-iteration
1. Yineleme $T_1 = x$, $T_2 = x + x^3$, $T_3 = x + x^3 + 2x^5 + x^7$ ve $T_4 = x + x^3 + 2x^5 + 5x^7 + \dots$ verir. Sonraki adımlar yalnızca $x^7$'den sonraki terimleri değiştirir, bu yüzden $T = x + x^3 + 2x^5 + 5x^7 + \dots$ olur.
2. $[x^n] \, T = \frac{1}{n} [w^{n-1}] \, (1 + w^2)^n$. Bu çift $n$ için 0'dır, $n = 2m + 1$ için $\frac{1}{2m + 1} \binom{2m + 1}{m} = C_m$ olur.
3. Her düğümün 0 ya da 2 çocuğu olan düzlem ağaçları, bütün düğümleri sayılarak. $2m + 1$ düğümlü böyle bir ağacın $m$ iç düğümü vardır.
:::

::: solution exr:lgi-fuss-small
1. $n = 0, \dots, 5$ için $C^{(3)}_n = 1, 1, 3, 12, 55, 273$ ve $n = 0, \dots, 4$ için $C^{(4)}_n = 1, 1, 4, 22, 140$.
2. Her iki durumda da kökün $m$ çocuğu vardır ve bunlardan tek biri iç düğümdür. Bu, $m$ ağaç verir.
3. $C^{(2)}_n = \frac{1}{n + 1} \binom{2n}{n} = C_n$ ve $C^{(1)}_n = \binom{n}{n} = 1$. $m = 1$ için her iç düğümün bir çocuğu vardır, bu yüzden ağaç $n + 1$ düğümlü bir yoldur.
:::

::: solution exr:lgi-rooted-small
1. $\{1, 2, 3\}$ üzerindeki 3 ağaç yollardır ve her birinde kök için 3 seçenek vardır.
2. Etiketlerin bir permütasyonu, kökü 1 olan ağaçları kökü $i$ olanlara eşler, bu yüzden $64/4 = 16$ ağacın kökü 1'dir. Üç çocuklu bir kök bir yıldızın merkezidir, bu yüzden böyle 4 ağaç vardır.
3. $T = x + x^2 + \frac32 x^3 + \frac83 x^4 + \dots$ ve $n = 1, 2, 3, 4$ için $n^{n-1}/n!$ değerleri $1, 1, \frac32, \frac83$'tür.
:::

::: solution exr:lgi-inverses
1. Ters $\arcsin x = x + \frac16 x^3 + \frac{3}{40} x^5 + \frac{5}{112} x^7 + \dots$ serisidir. Örneğin $\phi(w) = w/\sin w = 1 + \frac16 w^2 + \dots$ ve $[x^3] \, T = \frac13 [w^2] \, \phi^3 = \frac16$.
2. $\phi(w) = w/\log(1 + w)$ ve ters $x + \frac12 x^2 + \frac16 x^3 + \frac{1}{24} x^4 + \dots = e^x - 1$ olur.
3. $\phi(w) = e^{w^2}$, bu yüzden $[x^{2m+1}] \, T = \frac{1}{2m + 1} \cdot \frac{(2m + 1)^m}{m!}$. Ters $x + x^3 + \frac52 x^5 + \frac{49}{6} x^7 + \dots$ serisidir.
:::

::: solution exr:lgi-powers
1. $[x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1}$. $k = 2$ ve $n = 2, \dots, 5$ için bu $1, 2, 5, 14$ olur ve $P^2 = x^2 + 2x^3 + 5x^4 + 14x^5 + \dots$.
2. $P(1 - P) = x$, denklemin $1 - P$ ile çarpılmış hâlidir. $P(0) = 0$ olan kök $(1 - \sqrt{1 - 4x})/2$'dir. Böylece $n \ge 2$ için $[x^n] \, P^2 = [x^n] \, P = C_{n-1}$ ve gerçekten $\frac{2}{n}\binom{2n - 3}{n - 1} = C_{n-1}$.
3. $k$ dönüşü olan bir yol, her biri bir $p$ Dyck yolu ile $U p D$ biçiminde olan $k$ asal Dyck yolundan oluşan bir dizidir. $2m$ uzunluğunda bir asal yol, Bölüm 1'deki gibi $m$ düğümlü bir düzlem ağacının konturudur. Böylece sayı $[x^n] \, P^k = \frac{k}{n} \binom{2n - k - 1}{n - 1} = \frac{k}{2n - k} \binom{2n - k}{n}$ olur.
:::

::: solution exr:lgi-leaves
1. Kökün ya hiç çocuğu yoktur ve ağırlığı $u$'dur ya da $c \ge 1$ çocuğu vardır. Böylece $T(x, u)$ serisi bu $\phi$ ile $T = x \, \phi(T)$ denklemini sağlar ve $[x^n u^j] \, T = \frac{1}{n} [u^j w^{n-1}] \, \bigl(u + w/(1 - w)\bigr)^n$.
2. $j$ tane $u$ çarpanı seçin, bu durumda katsayı $\frac{1}{n} \binom{n}{j} [w^{n-1}] \, w^{n-j}(1 - w)^{-(n-j)} = \frac{1}{n} \binom{n}{j} \binom{n - 2}{j - 1}$ olur. Her iki tarafı faktöriyellerle yazmak, bunun $\frac{1}{n - 1} \binom{n - 1}{j} \binom{n - 1}{j - 1} = N(n - 1, j)$ olduğunu gösterir.
3. $n = 5$ için sayılar $j = 1, 2, 3, 4$ için $1, 6, 6, 1$'dir. Örneğin $j = 2$ için derece dizilerinde $n_0 = 2$ olur ve tek seçenek $(n_1, n_2) = (2, 1)$'dir; bu da $\frac15 \cdot \frac{5!}{2! \, 2! \, 1!} = 6$ ağaç verir.
:::

::: solution exr:lgi-forests-count
1. 3 köşesi 1'in ya da 2'nin çocuğudur, bu yüzden $2 = 2 \cdot 3^0$ orman vardır.
2. Köklere yeni bir $0$ köşesi bağlayın. Bu, $\{0, 1, \dots, n\}$ üzerindeki ağaçlarla bir eşleme verir ve bunların sayısı $(n + 1)^{n-1}$'dir.
3. Köklü bir orman, köklü ağaçlardan oluşan bir kümedir, bu yüzden seri $e^T$'dir. $H = \phi = e^w$ ile @eq:lgi-burmann gereğince $[x^n] \, e^T = \frac{1}{n} [w^{n-1}] \, e^{(n + 1) w} = \frac{(n + 1)^{n-1}}{n!}$.
:::

::: solution exr:lgi-abel-small
1. $n = 1$ için @chk:lgi-burmann cevabına bakın. $n = 2$ için sol taraf $(b + 2)^2 + 2a(b + 1) + a(a + 2) = a^2 + 2ab + b^2 + 4a + 4b + 4$ olur.
2. $n = 3$ için sol taraf $27 + 3 \cdot 4 + 3 \cdot 3 + 16 = 64 = 4^3$ olur. $k$ terimi, $[3]$'ten $[4]$'e giden ve tam olarak $k$ noktanın 4'e ulaştığı fonksiyonları sayar.
3. $e^{aT}$ ve $e^{bT}$ serilerinin katsayıları $a(a + k)^{k-1}$ ve $b(b + m)^{m-1}$'dir, $e^{(a+b)T}$ serisinin katsayısı ise $(a + b)(a + b + n)^{n-1}$'dir. Binom evrişimi, $ab$'ye bölündükten sonra özdeşliği verir.
:::

::: solution exr:lgi-degree-counts
1. $\frac{1}{10} \cdot \frac{10!}{4! \, 3! \, 3!} = 420$.
2. $\frac{6!}{2! \, 2! \, 1! \, 1!} = 180$.
3. Bir yolun derecesi 1 olan iki ucu vardır ve diğer köşelerin derecesi 2'dir. Her uç çifti için @eq:lgi-labelled-degrees $(n - 2)!$ verir, bu yüzden $n \ge 2$ için $\binom{n}{2}(n - 2)! = n!/2$ yol vardır.
:::

::: solution exr:lgi-schroeder
1. Łukasiewicz kelimelerinde $j$ tane 0 harfi ve toplamı $i + j - 1$ olan $i$ tane $c \ge 2$ harfi vardır. $i$ harfin yerlerini $\binom{i + j}{i}$ yolla seçin. $c - 2$ sayılarının toplamı $j - 1 - i$'dir, bu da $\binom{j - 2}{i - 1}$ seçenek verir. Bir kelimenin döndürmeleri aynı türden kelimelerdir ve @thm:lgi-plane-trees-degrees ispatındaki gibi @prop:lgi-lukasiewicz gereğince her $i + j$ tanesinden biri bir ağaç kelimesidir.
2. $j = 5$ için $i = 1, 2, 3, 4$ terimleri $1, 9, 21, 14$ olur ve toplam 45'tir. $j = 6$ için $1, 14, 56, 84, 42$ olur ve toplam 197'dir.
:::

::: hint exr:lgi-cycle-lemma-proof
Bir kelimenin ağırlığı $\phi_{c_i}$ değerlerinin çarpımıdır ve döndürmelerin ağırlığı aynıdır. Toplamı $n - k$ olan bir kelimenin her döndürme sınıfı, sınıfın katlılığıyla sayılarak, her $n$ döndürme için $k$ orman kelimesi içerir. Kelimelerin toplam ağırlığı $[w^{n-k}] \, \phi(w)^n$'dir.
:::

::: hint exr:lgi-residue-powers
1. $H'(w) \, \psi(w)^{-n}$ ifadesinin rezidüsünü alın ve $H'(T(\psi(w)))$'yi $\psi$ cinsinden bir seri olarak yazın.
2. Bu, @sec:lgi-burmann kısmındaki ispattır; her adımı kontrol edin.
3. $\phi = (1 + w)^2$ ve $H = 1$ ile sol taraf $1/(1 - 2x(1 + T))$ olur ve $1 + T = (1 - \sqrt{1 - 4x})/(2x)$.
:::

::: hint exr:lgi-labelled-proof
$n$ köşesi $j$ komşulu bir yaprak ise, $n$ olmadan ağacın dereceleri $d_i$'dir, yalnızca $j$'nin derecesi $d_j - 1$ olur. Tümevarımla sayı, $d_j - 1$ yerine $d_j - 2$ konmuş multinomdur. $j$ üzerinden toplayın ve $\binom{m}{a_1, \dots, a_r} = \sum_j \binom{m - 1}{a_1, \dots, a_j - 1, \dots, a_r}$ eşitliğini kullanın.
:::

::: hint exr:lgi-dwass-proof
1. $n$ düğümlü soy ağacı, çocuk sayılarından oluşan kelimesiyle belirlenir. Olasılığı $p_{c_i}$ değerlerinin çarpımıdır ve döndürmelerin olasılığı aynıdır.
2. $\mathbb{P}(N = 2m + 1) = C_m \, p^m (1 - p)^{m+1}$. Catalan serisiyle toplayın ve $\sqrt{1 - 4p(1 - p)} = \lvert 1 - 2p \rvert$ eşitliğini kullanın.
3. $e^{-n\lambda}(n\lambda)^{n-1}/n!$ üzerinde Stirling formülünü kullanın.
:::

::: hint exr:lgi-lagrange-paper
Lagrange'ın serisi $\psi(x) = \psi(\alpha) + \varphi(\alpha)\psi'(\alpha) + \frac{1}{2} \frac{d}{d\alpha}\bigl(\varphi(\alpha)^2 \psi'(\alpha)\bigr) + \dots$ biçimindedir. $x = \alpha + T$ koyun ve @eq:lgi-burmann ile karşılaştırın. Kepler denklemi için sonuç $u = M + e \sin M + \frac{e^2}{2} \sin 2M + \dots$ olur.
:::

::: hint exr:lgi-raney
$B_m^r$ içindeki $x^n$ katsayısı, $r$ ağaçtan oluşan dizileri sayar. @ex:lgi-raney-numbers örneğindeki gibi $H(w) = (1 + w)^r$ ile @eq:lgi-burmann eşitliğini kullanın.
:::

::: hint exr:lgi-gessel
$R$ ve $B$, kökü kırmızı ve kökü mavi olan ağaçların serileri olsun. O zaman $R = x_r/(1 - B)$ ve $B = x_b/(1 - R - B)$. İki değişkenli formülü bu sisteme uygulayın.
:::

::: hint exr:lgi-lambert-branches
Serinin terimleri $(-n)^{n-1} x^n/n!$'dir ve Stirling formülü yarıçapı verir. Dal noktasının yakınında $w e^w = x$ denkleminde $w = -1 + v$ koyun, $-1/e + \frac{1}{2e}v^2 + \dots$ biçiminde açın ve tersini alın. Sonuç $W = -1 + p - \frac13 p^2 + \frac{11}{72} p^3 + \dots$ olur.
:::

::: hint exr:lgi-progeny
İkinci madde için $\phi(qw)/q$ yazın ve bunun ortalaması $\phi'(q) < 1$ olan bir olasılık üreten fonksiyon olduğunu kontrol edin. Koşullandırılmış süreçte sonlu bir $t$ ağacının olasılığı $\prod_v p_{c(v)} / q$ olur ve $q^{\lvert t \rvert - 1} = \prod_v q^{c(v)}$.
:::

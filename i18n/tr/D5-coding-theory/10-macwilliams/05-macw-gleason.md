---
title: "Öz-dual kodlar ve Gleason teoremi"
source: content/D5-coding-theory/10-macwilliams/05-macw-gleason.md
source_hash: "b4344384"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $C$, uzunluğu $n$ olan ikili bir öz-dual koddur ve bütün ağırlıkları 4'e bölünür. Örnekler $\mathcal{G}_{24}$, ağırlık sayacı $x^8 + 14x^4y^4 + y^8$ olan $[8, 4, 4]$ genişletilmiş Hamming kodu ve $p \equiv 7 \pmod 8$ olan bir $p$ asalı için uzunluğu $p + 1$ olan genişletilmiş karesel kalan kodlarıdır (@exr:cycc-qr-self-dual). @thm:lcod-dual-dimension gereğince $n$ çift sayıdır ve $|C| = 2^{n/2}$'dir.

::: proposition prop:macw-invariant (İki değişken değişimi) {lean="none: the order 192 of the group of substitutions needs a list of its elements over the complex numbers; the proof is long"}
$W_C(x, y)$ ağırlık sayacı şu değişken değişimleri altında değişmez:
$$ \sigma \colon (x, y) \mapsto \Bigl( \frac{x + y}{\sqrt 2}, \frac{x - y}{\sqrt 2} \Bigr) , \qquad \tau \colon (x, y) \mapsto (x, iy) , $$ {#eq:macw-substitutions}
burada $i^2 = -1$'dir. Bunlar 192 doğrusal değişken değişiminden oluşan bir $G$ grubu üretir.
:::

::: proof
Özdeşlik $W_C(x, y) = 2^{-n/2} W_C(x + y, x - y)$ verir. $W_C$, $n$ dereceli homojen bir polinom olduğu için bu, $\sigma$ için olan iddiadır. $\tau$ için $i^4 = 1$'i kullanın.

$G$'yi saymak için $z = x/y$ üzerindeki etkiye bakın. Bu etki $z$'yi $(z + 1)/(z - 1)$'e ve $-iz$'ye gönderir. İki dönüşüm de $0, \infty, 1, -1, i, -i$ altı değerine bir permütasyon uygular ve $\{0, \infty\}$, $\{1, -1\}$, $\{i, -i\}$ üç ikilisine bir permütasyon uygular. Bir $z \mapsto (az + b)/(cz + d)$ dönüşümü $\infty$, 0 ve 1'in görüntüleriyle belirlenir. $\infty$ için 6 seçim vardır, o zaman 0 onun eşine gider ve 1 için 4 seçim kalır. Demek ki en çok 24 dönüşüm ortaya çıkar. Dönüşümler altı değerin hepsini bir tek yörüngede birleştirir ve $z \mapsto -iz$'nin dört kuvveti $\infty$'u sabit bırakır. @thm:pol-orbit-stabilizer gereğince en az $6 \cdot 4 = 24$ dönüşüm vardır.

$G$'nin iki elemanı, ancak ve ancak aralarındaki fark bir $c$ skaler çarpanıysa aynı dönüşümü verir. $\sigma$ ve $\tau$'nun determinantları $-1$ ve $i$'dir. Demek ki $G$'deki bir skaler için $(c^2)^4 = 1$, yani $c^8 = 1$'dir. $\sigma, \tau, \sigma, \tau, \sigma, \tau$ matrislerinin çarpımı şudur:
$$ \left( \frac{1}{\sqrt 2} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & i \end{pmatrix} \right)^{3} = \zeta I , \qquad \zeta = \frac{1 + i}{\sqrt 2} = e^{2\pi i/8} . $$ {#eq:macw-zeta}
Demek ki 8 skalerin hepsi ortaya çıkar ve $|G| = 24 \cdot 8 = 192$'dir.
:::

::: proposition prop:macw-doubly-even-length (Uzunluk 8'e bölünür) {lean="none: rests on prop:macw-invariant"}
Bütün ağırlıkları 4'e bölünen ikili bir öz-dual kodun uzunluğu 8'e bölünür.
:::

::: proof
@prop:macw-invariant ve @eq:macw-zeta gereğince $W_C(x, y) = W_C(\zeta x, \zeta y) = \zeta^n W_C(x, y)$'dir. $W_C \ne 0$ olduğu için $\zeta^n = 1$'dir ve 8, $n$'yi böler.
:::

Sıradaki teorem, $G$ altında değişmez olan polinomları betimler. Onu ispatsız ifade ediyoruz.

::: theorem thm:macw-gleason (Gleason teoremi) {lean="none: the ring of the invariants of this group is not in Mathlib; the proof is long"}
$\varphi = x^8 + 14x^4y^4 + y^8$ ve $\xi = x^4y^4(x^4 - y^4)^4$ olsun. $C$, uzunluğu $n$ olan ve bütün ağırlıkları 4'e bölünen ikili bir öz-dual kod olsun. O zaman $m = \lfloor n/24 \rfloor$ olmak üzere, $c_0 = 1$ olan ve şu eşitliği sağlayan $c_0, \dots, c_m$ tam sayıları vardır ve bunlar tek türlü belirlidir:
$$ W_C(x, y) = \sum_{j=0}^{m} c_j \, \varphi^{n/8 - 3j} \, \xi^j . $$ {#eq:macw-gleason}
:::

Buna **ağırlık sayaçları üzerine Gleason teoremi** (Gleason's theorem on weight enumerators) denir [@gleason1971]. Zor kısım $c_j$ sayılarının var olmasıdır. Bir ispat, her derecedeki değişmez polinomları Molien formülüyle sayar ve $\varphi$ ile $\xi$'nin kuvvetlerinin çarpımlarının yettiğini bulur [@rainssloane2002]. Geri kalanı kısadır: $\varphi^{n/8-3j} \xi^j$'de $y$'nin en düşük kuvveti, katsayısı 1 olan $y^{4j}$'dir. Demek ki $A_0, A_4, \dots, A_{4m}$, $c_0, \dots, c_m$'yi birbiri ardına, tam sayı olarak belirler.

::: example ex:macw-golay (Genişletilmiş Golay kodu)
$n = 24$ için teorem $W = \varphi^3 + c_1 \xi$ verir. $x^{20}y^4$'ün katsayısı $42 + c_1$'dir ve $\mathcal{G}_{24}$'ün ağırlığı 4 olan kelimesi yoktur. Demek ki $W = \varphi^3 - 42\xi$ (@fig:macw-golay). $y^8$ için bu $591 + 168 = 759$, $y^{12}$ için $2828 - 252 = 2576$ verir; @prop:macw-golay-weights önermesindeki sayılar da bunlardır.
:::

::: figure fig:macw-golay {fig=d5-macw-golay width=1}
$\varphi^3$'ün, $-42\xi$'nin ve bunların toplamının, yani $\mathcal{G}_{24}$'ün ağırlık sayacının katsayıları. 4 ve 20 ağırlıklarında birbirlerini götürürler. Üç grafiğin ölçekleri farklıdır.
:::

## En küçük uzaklık

::: theorem thm:macw-mallows-sloane (Mallows ve Sloane sınırı) {lean="none: rests on thm:macw-gleason"}
$C$, uzunluğu $n$ olan ve bütün ağırlıkları 4'e bölünen ikili bir öz-dual kod olsun. En küçük uzaklığı şu eşitsizliği sağlar:
$$ d \le 4 \Bigl\lfloor \frac{n}{24} \Bigr\rfloor + 4 . $$ {#eq:macw-mallows}
:::

::: proof
$v \in \{0, 1, 2\}$ ile $N = n/8 = 3m + v$ olsun; böylece $m = \lfloor n/24 \rfloor$ olur. $d > 4m + 4$ olduğunu varsayın. O zaman $d \ge 4m + 8$'dir. $x = 1$ ve $y^4 = z$ koyun ve $f = 1 + 14z + z^2$ ve $h = z(1 - z)^4/f^3$ olsun. @thm:macw-gleason gereğince $W_C = f^N \sum_{j \le m} c_j h^j$, varsayımımız gereğince de $W_C = 1 + O(z^{m+2})$'dir. Burada $O(z^r)$, $z^r$'nin altında terimi olmayan bir kuvvet serisidir. Demek ki $f^{-N} = \sum_{j \le m} c_j h^j + O(z^{m+2})$. $h$ serisi $z$ ile başlar, dolayısıyla $z$'nin her kuvvet serisi $h$'nin bir kuvvet serisidir ve $O(z^{m+2})$, $O(h^{m+2})$ olur. Demek ki $f^{-N}$'de $h^{m+1}$'in katsayısı 0'dır.

Bu katsayıyı hesaplıyoruz. $\phi(z) = f^3 (1 - z)^{-4}$ ile $z = h \, \phi(z)$'dir. Bir $F(z)$ kuvvet serisindeki $z$'nin her kuvvetine uygulanan @thm:lgi-lagrange-powers gereğince, $F$'de $h^r$'nin katsayısı $r \ge 1$ için $\frac{1}{r} [z^{r-1}] F'(z) \phi(z)^r$'dir. $F = f^{-N}$ ve $r = m + 1$ alın. $f' = 14 + 2z$ ve $-N - 1 + 3(m + 1) = 2 - v$ olduğu için katsayı şudur:
$$ -\frac{N}{m + 1} \, [z^m] \, (14 + 2z) \, f^{2-v} \, (1 - z)^{-4m-4} . $$ {#eq:macw-extremal-count}
$2 - v \ge 0$ olduğu için üç çarpanın hiçbir katsayısı negatif değildir. İlk ikisinin sabit terimlerinin, üçüncüdeki $z^m$ katsayısıyla çarpımı pozitiftir. Demek ki sayı negatiftir, bu da bir çelişkidir.
:::

$d = 4m + 4$ ise koda ekstremal denir. $W_C$'deki $A_{4m+4} z^{m+1}$ terimiyle yapılan aynı hesap, o zaman $A_{4m+4}$'ün, @eq:macw-extremal-count sayısının işaretsiz hâli olduğunu gösterir. $n = 24$ için bu $\frac{3}{2} \cdot 506 = 759$'dur. Uzunluğu 48 olan genişletilmiş karesel kalan kodu için $d = 12$'dir, dolayısıyla bu kod ekstremaldir ve ağırlığı 12 olan 17 296 kelimesi vardır.

8'e bölünen, 64'e kadar olan bütün uzunluklar için ekstremal kodlar vardır [@rainssloane2002]. $n = 72$ için sınır 16'dır (@fig:macw-mallows). $d = 16$ olan bir kodun var olup olmadığı bilinmiyor ve Aralık 2026 tarihli bir ön baskı bu soruya hâlâ açık diyor [@baekkim2026].

::: figure fig:macw-mallows {fig=d5-macw-mallows width=0.9}
$8, 16, \dots, 72$ uzunlukları için @eq:macw-mallows sınırı ve bilinen en büyük en küçük uzaklık. $n = 64$'e kadar aynıdırlar.
:::

::: check chk:macw-gleason
1. $[8, 4, 4]$ kodu için $W = \varphi$'dir. Uzunluğu 16 olan ve bütün ağırlıkları 4'e bölünen bir öz-dual kodun ağırlık sayacı nedir?
2. Uzunluğu 32 olan ikili bir öz-dual kodun bütün ağırlıkları 4'e bölünür. @thm:macw-mallows-sloane gereğince $d$ ne kadar büyük olabilir?
3. $\{00, 11\}$ kodu öz-dualdir. İki değişken değişiminden hangisi ağırlık sayacını değiştirir?
:::

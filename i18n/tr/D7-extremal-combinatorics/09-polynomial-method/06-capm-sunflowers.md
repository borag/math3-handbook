---
title: Küpte ayçiçekleri
source: content/D7-extremal-combinatorics/09-polynomial-method/06-capm-sunflowers.md
source_hash: "1cd98e6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç kümeden tam olarak ikisi

@sec:sunf-cube kısmında, üç taç yapraklı bir [[sunflower|ayçiçeği]] oluşmadan $[n]$ kümesinin kaç alt kümesini seçebileceğimizi sorduk. Oradaki sınır $2^n$'den yalnızca biraz küçüktü. Dilim rankı ile tabanı daha küçük olan bir sınır elde ederiz.

Üç farklı $X, Y, Z$ kümesi, $X \cap Y = X \cap Z = Y \cap Z$ ise bir ayçiçeği oluşturur (@def:kkc-sunflower). Başka bir deyişle, hiçbir nokta üç kümenin tam olarak ikisinde bulunmaz. Gerçekten, bir nokta $X \cap Y$ içinde bulunuyor ama $Z$ içinde bulunmuyorsa $X \cap Y \ne X \cap Z$ olur. Tersine, hiçbir nokta bunların tam olarak ikisinde bulunmuyorsa, kümelerin ikisinde bulunan her nokta üçünde de bulunur ve böylece üç kesişimin hepsi $X \cap Y \cap Z$ kümesine eşittir. Bu koşul, her $i \in [n]$ noktası üzerine bir koşuldur ve bir polinom onu kontrol edebilir.

Bir $X \subseteq [n]$ kümesini, $x_i = 1$ ancak ve ancak $i \in X$ ise sağlanacak biçimde $x \in \{0, 1\}^n$ vektörü olarak yazarız. $x_i + y_i + z_i$ sayısı, $i$'yi içeren kümeleri sayar. Buna göre gerçek katsayılı
$$ T(x, y, z) = \prod_{i=1}^{n} \big( 2 - x_i - y_i - z_i \big) $$ {#eq:capm-sunflower-polynomial}
polinomu ancak ve ancak en az bir nokta üç kümenin tam olarak ikisinde bulunuyorsa 0'dır.

::: theorem thm:capm-naslund-sawin (Naslund ve Sawin)
$n \ge 1$ olsun ve $\mathcal{F}$, $[n]$ kümesinin alt kümelerinden oluşan, üç taç yapraklı ayçiçeği içermeyen bir aile olsun. O zaman şu sağlanır:
$$ \lvert \mathcal{F} \rvert \le 3(n+1) \sum_{0 \le k \le n/3} \binom nk \le 3(n+1) \Big( \frac{3}{2^{2/3}} \Big)^n . $$
Burada $\frac{3}{2^{2/3}} = 1.88988\ldots$ olduğundan $n \to \infty$ iken $\lvert \mathcal{F} \rvert \le (1.89 + o(1))^n$ olur.
:::

Plan, $\mathcal{F}$ ailesini üyelerinin büyüklüğüne göre ayırmaktır. Aynı büyüklükteki kümeler arasında $T$ köşegen bir fonksiyondur.

::: proof
*Tek büyüklük.* $0 \le a \le n$ için $\mathcal{F}_a$, $\mathcal{F}$ ailesinin $a$ noktalı üyelerinden oluşan aile olsun. $X, Y, Z \in \mathcal{F}_a$ için $T(x, y, z) \ne 0$ olmasının ancak ve ancak $X = Y = Z$ ise gerçekleştiğini gösteririz.

$X = Y = Z$ ise @eq:capm-sunflower-polynomial eşitliğindeki her çarpan 2 ya da $-1$'dir. Bu yüzden çarpım 0 değildir. Şimdi $T(x, y, z) \ne 0$ olsun. O zaman hiçbir nokta üç kümenin tam olarak ikisinde bulunmaz. Üçü de birbirinden farklı olsaydı bir ayçiçeği oluştururlardı. Demek ki ikisi eşittir, diyelim ki $X = Y$. $X \setminus Z$ kümesinin bir noktası, kümelerin tam olarak ikisinde, yani $X$ ve $Y$ içinde bulunurdu. Bu yüzden $X \subseteq Z$ olur ve her iki kümenin de $a$ noktası olduğundan $X = Z$ olur.

$\mathbb{R}$ cismi üzerinde @lem:capm-diagonal gereğince, $\mathcal{F}_a \times \mathcal{F}_a \times \mathcal{F}_a$ üzerindeki $T$ fonksiyonunun dilim rankı $\lvert \mathcal{F}_a \rvert$ olur. $T$ polinomunun toplam derecesi $n$'dir ve her değişken yalnızca bir çarpanda, 1 üssüyle bulunur. $d = 1$ ve $D = n$ alınırsa @lem:capm-low-degree gereğince dilim rankı en çok $3N$ olur. Burada $N$, en çok $\frac n3$ tane 1 içeren $\alpha \in \{0, 1\}^n$ vektörlerini sayar. Buna göre şu sağlanır:
$$ \lvert \mathcal{F}_a \rvert \le 3 \sum_{0 \le k \le n/3} \binom nk . $$ {#eq:capm-one-level}

*Bütün büyüklükler.* $n + 1$ büyüklük vardır: $a = 0, 1, \dots, n$. @eq:capm-one-level eşitsizliğinin $a$ üzerinden toplamı birinci eşitsizliktir.

*Taban.* $0 < u \le 1$ ve $k \le \frac n3$ için $u^k \ge u^{n/3}$ olur. Buna göre şu sağlanır:
$$ u^{n/3} \sum_{0 \le k \le n/3} \binom nk \le \sum_{k=0}^{n} \binom nk u^k = (1 + u)^n . $$
$u^{n/3}$ ile böleriz ve $u = \frac 12$ alırız. Toplam en çok $\big( 2^{1/3} \cdot \frac 32 \big)^n = \big( \frac{3}{2^{2/3}} \big)^n$ olur. $3(n+1)$ çarpanının $n$. dereceden kökü $1 + o(1)$'dir ve bu, son iddiayı verir.
:::

$u = \frac 12$ seçimi en iyisidir: $\log(1 + u) - \frac 13 \log u$ fonksiyonunun türevi $\frac{1}{1 + u} - \frac{1}{3u}$ olur ve bu türev $u < \frac 12$ için negatif, $u > \frac 12$ için pozitiftir. Teorem E. Naslund ve W. Sawin'e aittir [@naslundsawin2017]. Teorem, Erdős ve Szemerédi'nin @sec:sunf-cube kısmındaki sanısını üç taç yaprağı için ispatlar.

::: pitfall pit:capm-one-size (Neden büyüklüğe göre ayırıyoruz)
$[n]$ kümesinin bütün alt kümeleri üzerinde $T$ fonksiyonu köşegen değildir. $X = Y = \emptyset$ ve $Z = \{1\}$ alın. Hiçbir nokta bunların tam olarak ikisinde bulunmaz ve $T(x, y, z) = 1 \cdot 2^{n-1} \ne 0$ olur. Ama üç küme eşit değildir ve bir ayçiçeği de değildir, çünkü yalnızca ikisi birbirinden farklıdır. Bu, bütün $X = Y \subsetneq Z$ kümeleri için olur. Aynı büyüklükte iki farklı küme ile bu olamaz. Bu yüzden lemmayı her büyüklük için ayrı ayrı kullanırız ve bunun bedelini $n + 1$ çarpanıyla öderiz.
:::

::: example ex:capm-cube-numbers (Sınır hangi $n$'den itibaren $2^n$'den iyidir?)
$n = 10$ için sınır $3 \cdot 11 \cdot (1 + 10 + 45 + 120) = 5808$ olur ve bu, $2^{10} = 1024$ sayısından büyüktür. $n = 60$ için sınır hâlâ $1.23 \cdot 2^{60}$'tır. Sınırın $2^n$'den küçük olduğu ilk $n$, $n = 56$'dır. Sınır $n = 59$, $61$, $62$ için ve bütün $n \ge 64$ için de küçüktür. Program, $n \le 110$ için $n = 63$ değerinin son istisna olduğunu kontrol eder. $n \ge 102$ için bu, kapalı biçimden çıkar: $3(n+1) \big( \frac{3}{2^{5/3}} \big)^n < 1$ eşitsizliği $n = 102$ için sağlanır ve sol taraf oradan itibaren azalır. $n = 100$ için sınır $0.132 \cdot 2^{100}$'dür, $n = 200$ için ise $0.0006 \cdot 2^{200}$'den küçüktür.

@cor:sunf-cube-log ile verilen sınır, $r = 3$ için $n \le 16128$ olduğunda hiçbir şey söylemez. Alttan, @ex:sunf-cube-lower içindeki yaklaşık $1.442^n$ üyeli aileler elimizdedir. Demek ki üç taç yaprağı için de geniş bir boşluk vardır.
:::

## Üçten fazla taç yaprağı

Neden dört taç yaprağı olmasın? Dört farklı küme, bir nokta bunların tam olarak ikisinde ya da tam olarak üçünde bulunuyorsa ayçiçeği değildir. Polinom her iki durumda da 0 olmalıdır, bu yüzden her $i$ noktası için derecesi 2 olan bir çarpana ihtiyaç duyar; örneğin $(2 - s_i)(3 - s_i)$, burada $s_i = w_i + x_i + y_i + z_i$. Toplam derece $2n$'dir. O zaman bir tek terimlinin dört parçasından birinin derecesi en çok $\frac{2n}{4} = \frac n2$ olur. Ama kare içermeyen $2^n$ tek terimlinin en az yarısının derecesi en çok $\frac n2$'dir. Böylece sınır en az $4 \cdot 2^{n-1}$ olur ve bu hiçbir şey söylemez. $r \ge 5$ taç yaprağı için çarpanların derecesinin $r - 2$ olması gerekir, bir parçaya düşen derece payı $\frac{r-2}{r} n$ olur ve bu daha da büyüktür. Orada başka fikirler gerekir. @sec:sunf-cube kısmı, bu fikirlere sahip olduğunu iddia eden 2026 tarihli bir ön baskıyı anar.

::: check chk:capm-sunflowers
1. $T(x, y, z)$ değerini $n = 3$ ve $\{1\}$, $\{2\}$, $\{3\}$ kümeleri için, sonra da $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$ için hesaplayın. Hangi üçlü bir ayçiçeğidir?
2. $\mathcal{F}$ ailesinin bütün üyeleri aynı büyüklükte olsun. Sınırdaki hangi çarpanı atabiliriz?
3. İspatta $\mathbb{F}_2$ ya da $\mathbb{F}_3$ cismini $\mathbb{R}$ yerine kullanabilir miydik?
:::

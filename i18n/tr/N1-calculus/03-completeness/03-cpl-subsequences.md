---
title: Alt diziler ve Bolzano-Weierstrass teoremi
source: content/N1-calculus/03-completeness/03-cpl-subsequences.md
source_hash: "b334b9b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a_n = (-1)^n (1 + 1/n)$ dizisi ıraksar, ama yakınsayan iki parçadan oluşur. Çift indisli terimler $\tfrac32, \tfrac54, \tfrac76, \dots$ olur ve 1'e yakınsar. Tek indisli terimler $-2, -\tfrac43, -\tfrac65, \dots$ olur ve $-1$'e yakınsar. Bir dizinin terimlerinin sırasını koruyan bir parçasına alt dizi denir.

::: definition def:subsequence (Alt dizi)
$(a_n)$ bir dizi olsun ve $n_1 < n_2 < n_3 < \dots$ pozitif tam sayılardan oluşan kesin artan bir dizi olsun. $b_k = a_{n_k}$ ile verilen $(b_k)$ dizisine $(a_n)$ dizisinin **alt dizi**si (subsequence) denir.
:::

::: lean def:subsequence
:::

Bir alt dizinin indisi $n$ değil, $k$'dir. $b_k$ terimi, tuttuğumuz $k$'inci terimdir ve $n_k$ onun asıl dizide nerede durduğunu söyler. Yukarıdaki çift terimler için $n_k = 2k$ ve $b_k = a_{2k} = 1 + 1/(2k)$ olur. $n_k$ sayıları artan sırada birbirinden farklı pozitif tam sayılar olduğu için tümevarım şunu verir:
$$ n_k \ge k \quad \text{şu değerlerin her biri için: } k . $$ {#eq:cpl-nk-ge-k}
$a_1, a_1, a_2, a_2, \dots$ dizisi $(a_n)$ dizisinin alt dizisi değildir, çünkü bir terimi iki kez kullanır. $a_2, a_1, a_3, a_4, \dots$ dizisi de alt dizi değildir, çünkü sırayı değiştirir.

## Yakınsak bir dizinin alt dizileri

::: proposition prop:cpl-subsequence-limit (Alt diziler limiti korur)
$a_n \to L$ ise $(a_n)$ dizisinin her alt dizisi de $L$'ye yakınsar.
:::

::: proof
$\varepsilon > 0$ olsun ve her $n \ge N$ için $\lvert a_n - L \rvert < \varepsilon$ olacak biçimde bir $N$ alalım. $k \ge N$ için @eq:cpl-nk-ge-k eşitsizliğinden $n_k \ge k \ge N$ çıkar, dolayısıyla $\lvert a_{n_k} - L \rvert < \varepsilon$ olur.
:::

::: lean prop:cpl-subsequence-limit
:::

Bu önerme, ıraksaklık için hızlı bir testtir. İki alt dizinin limitleri farklıysa dizinin limiti yoktur, çünkü aksi hâlde ikisi de o limite yakınsardı. @fig:cpl-subsequence bunu baştaki örnek için gösteriyor.

::: figure fig:cpl-subsequence {fig=n1-subsequence width=1}
$a_n = (-1)^n (1 + 1/n)$ dizisi. Çift terimler $b_k = a_{2k}$ (dolu noktalar) 1'e yakınsayan bir alt dizi oluşturur, tek terimler (boş noktalar) ise $-1$'e yakınsayan bir alt dizi oluşturur. Limitleri farklı iki alt dizi, $(a_n)$ dizisinin ıraksadığını gösterir.
:::

::: example ex:cpl-two-subsequences (İki alt diziden ıraksaklık)
1. $a_n = \cos(n \pi / 3)$. $a_{6k} = 1$ alt dizisi 1'e, $a_{6k+3} = -1$ alt dizisi $-1$'e yakınsar. Bu yüzden $(a_n)$ ıraksar.
2. $a_n = n^{(-1)^n}$, yani $1, 2, \tfrac13, 4, \tfrac15, \dots$. Tek terimler 0'a yakınsar, çift terimler ise sınırlı değildir. Bu yüzden $(a_n)$ ıraksar.
:::

## Bolzano-Weierstrass teoremi

Sınırlı bir dizinin yakınsaması gerekmez. Sıradaki teorem, böyle bir dizinin her zaman yakınsayan bir parçası olduğunu söyler. Bu, tamlığın ikinci ana sonucudur ve sonraki bölümler onu, kapalı bir aralıkta sürekli bir fonksiyonun maksimumu olduğunu ispatlamak için kullanır.

::: theorem thm:bolzano-weierstrass (Bolzano-Weierstrass teoremi)
Gerçek sayılardan oluşan her sınırlı dizinin yakınsak bir alt dizisi vardır.
:::

::: lean thm:bolzano-weierstrass
:::

İlk ispat bir aralığı tekrar tekrar ikiye böler ve sonra Bölüm 1'deki iç içe aralıklar özelliğini (@prop:reals-nested-intervals) uygular. @fig:cpl-bisection-bw adımları bir dizi için gösteriyor.

::: proof
Her $n$ için $\lvert a_n \rvert \le M$ olsun ve $I_0 = [-M, M]$ alalım. O zaman $I_0$, sonsuz sayıda $n$ için $a_n$ terimini içerir, hatta bütün $n$ için içerir.

$I_k = [c_k, d_k]$ aralığının sonsuz sayıda $n$ için $a_n$ terimini içerdiğini varsayalım. Onu orta noktasından kesip iki kapalı yarıya ayıralım. Yarılardan en az biri sonsuz sayıda $n$ için $a_n$ terimini içerir, çünkü aksi hâlde $I_k$ yalnızca sonlu sayıda terim içerirdi. $I_{k+1}$, böyle bir yarı olsun; ikisi de uygunsa soldaki alınsın. Bu, şu kapalı aralıkları verir:
$$ I_0 \supseteq I_1 \supseteq I_2 \supseteq \dots , \qquad d_k - c_k = \frac{2M}{2^k} . $$
@prop:reals-nested-intervals gereğince hepsinde bulunan bir $x$ sayısı vardır.

Şimdi indisleri seçelim. $n_1$, $a_{n_1} \in I_1$ olacak biçimde bir indis olsun. $n_k$ seçildiğinde $I_{k+1}$ sonsuz sayıda $n$ için $a_n$ terimini içerir, dolayısıyla $n > n_k$ olan bir tane vardır. $n_{k+1}$ böyle bir indis olsun. O zaman $n_1 < n_2 < \dots$ olur ve $a_{n_k}$ ile $x$ ikisi de $I_k$ içinde yer aldığından şu sağlanır:
$$ \lvert a_{n_k} - x \rvert \le d_k - c_k = \frac{2M}{2^k} \le \frac{2M}{k} . $$
Sağ taraf 0'a yakınsar, dolayısıyla @thm:squeeze gereğince $a_{n_k} \to x$ olur.
:::

::: figure fig:cpl-bisection-bw {fig=n1-bisection-bw width=1}
$a_n = (-1)^n (\tfrac12 + \tfrac1n)$ için @thm:bolzano-weierstrass ispatı. Her satır sayı doğrusunun bir kopyasıdır ve terimler gri çentiklerdir. Kalın çubuk $I_k$'dir: önce $[-2, 2]$, sonra $[-2, 0]$, $[-1, 0]$, $[-1, -\tfrac12]$, $[-\tfrac34, -\tfrac12]$ ve $[-\tfrac58, -\tfrac12]$. Dolu nokta, $n_k = 1, 3, 5, 7, 9$ olan seçilmiş $a_{n_k}$ terimidir. Aralıklar $-\tfrac12$ etrafında daralır.
:::

Resimde $[-2, 2]$ aralığının iki yarısı da sonsuz sayıda terim içerir: tek terimler $-\tfrac12$ yakınında, çift terimler $\tfrac12$ yakınındadır. Kural soldaki yarıyı alır ve bundan sonra aralıklar tek terimleri izler. İspat, bir yarının sonsuz sayıda terim içerip içermediğine nasıl karar verileceğini söylemez. Bir formülle verilen dizilerde çoğu zaman karar verebilirsiniz, ama genel olarak hiçbir sonlu hesap karar veremez. Yani teorem, bir yığılma noktasının var olduğunu, onu bulacak bir yöntem vermeden ispatlar.

## Tepe terimleriyle ikinci ispat

İkinci ispat monoton bir alt dizi bulur ve sonra @thm:monotone-convergence uygulanır. Sınırlı olsun olmasın her dizi için işler.

::: definition def:cpl-peak (Tepe terimi)
Her $n > m$ için $a_m \ge a_n$ ise $a_m$ terimi $(a_n)$ dizisinin bir **tepe terimi**dir (peak).
:::

::: lean def:cpl-peak
:::

Terimleri sıra sıra dizilmiş kuleler olarak düşünün ve $m$'inci kulenin üzerinde sağa bakan birini hayal edin. Sonraki hiçbir kule daha yüksek değilse o terim bir tepe terimidir. @fig:cpl-peak-points, sonsuz sayıda tepe terimi olan bir dizi ile hiç tepe terimi olmayan bir dizi gösteriyor.

::: figure fig:cpl-peak-points {fig=n1-peak-points width=1}
Tepe terimleri. (a) $a_n = (2 + (-1)^n)/n$ için tepe terimleri, $3/n$'ye eşit olan çift terimlerdir. Her tepe teriminden sağa bakış (ince çizgi) sonraki bütün terimlerin üzerinden geçer ve tepe terimleri azalan bir alt dizi oluşturur. (b) $b_n = -a_n$ için hiç tepe terimi yoktur. Her terimin sonrasında daha büyük bir terim vardır ve $n_1 = 1$, $n_2 = 3$, $n_3 = 5$ ve böyle devam eden seçim artan bir alt dizi (dolu noktalar) verir.
:::

::: proposition prop:cpl-monotone-subsequence (Her dizinin monoton bir alt dizisi vardır)
Gerçek sayılardan oluşan her dizinin monoton bir alt dizisi vardır.
:::

::: proof
Önce $(a_n)$ dizisinin $m_1 < m_2 < \dots$ indislerinde sonsuz sayıda tepe terimi olduğunu varsayalım. Her $a_{m_k}$ bir tepe terimidir ve $m_{k+1} > m_k$ olduğundan $a_{m_k} \ge a_{m_{k+1}}$ olur. Tepe terimleri azalan bir alt dizi oluşturur.

Şimdi yalnızca sonlu sayıda tepe terimi olduğunu varsayalım. $n_1$, son tepe teriminden sonraki bir indis olsun; hiç tepe terimi yoksa $n_1 = 1$ olsun. $a_{n_1}$ terimi tepe terimi değildir, dolayısıyla $a_{n_2} > a_{n_1}$ olan bir $n_2 > n_1$ vardır. $a_{n_2}$ terimi de tepe terimi değildir, dolayısıyla $a_{n_3} > a_{n_2}$ olan bir $n_3 > n_2$ vardır. Tümevarımla bu, kesin artan bir alt dizi verir.
:::

::: lean prop:cpl-monotone-subsequence
:::

$(a_n)$ sınırlıysa @prop:cpl-monotone-subsequence içindeki monoton alt dizi de sınırlıdır ve @thm:monotone-convergence gereğince yakınsar. Böylece @thm:bolzano-weierstrass ikinci kez ispatlanmış olur. İlk ispat iç içe aralıklar özelliğini, ikincisi monoton yakınsaklığı kullandı. Bu ikisi de tamlığa dayanır.

::: check chk:cpl-subsequences
1. $a_3, a_5, a_7, \dots$ dizisi $(a_n)$ dizisinin bir alt dizisi midir? Ya $a_1, a_4, a_9, a_{16}, \dots$? Ya $a_2, a_2, a_3, a_3, \dots$?
2. $a_n = \sin(n \pi / 2)$ dizisinin ıraksadığını iki alt diziyle gösterin.
3. $a_n = 1/n$ ve $a_n = n$ dizilerinin tepe terimlerini bulun.
:::

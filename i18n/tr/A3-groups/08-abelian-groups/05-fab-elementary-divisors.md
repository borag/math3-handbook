---
title: Elemanter bölenler
source: content/A3-groups/08-abelian-groups/05-fab-elementary-divisors.md
source_hash: "c382eb51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Değişmez çarpanlar, sonlu bir değişmeli grubu mümkün olduğunca az devirli çarpanla yazar. Mümkün olduğunca çok çarpanlı ikinci bir normal biçim daha vardır. Bu biçim, @thm:sdp-crt biçimindeki Çin kalan teoreminden gelir: $\gcd(m, n) = 1$ olduğunda $\mathbb{Z}/mn \cong \mathbb{Z}/m \times \mathbb{Z}/n$. @fig:fab-crt-grid içindeki sol panel $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ için şunu gösterir: $k(1, 1)$ katları ızgaranın her hücresine uğrar. Sağ panelde $\mathbb{Z}/2 \times \mathbb{Z}/6$ içindeki aynı yürüyüş 6 adım sonra başlangıca döner, çünkü $\gcd(2, 6) = 2$ ve bu grup devirli değildir.

::: figure fig:fab-crt-grid {fig=a3-fab-crt-grid width=0.85}
$k = 0, 1, 2, \dots$ için $k(1, 1)$ katları, $(k \bmod m, k \bmod n)$ hücresine yazılmıştır. (a) $\mathbb{Z}/4 \times \mathbb{Z}/3$ içinde 12 hücrenin hepsini doldururlar, bu yüzden grup devirlidir. (b) $\mathbb{Z}/2 \times \mathbb{Z}/6$ içinde yalnızca 6 hücreyi doldururlar.
:::

## Asallara göre ayırma

$d \geq 2$ sayısının farklı asallarla çarpanlara ayrılışı $d = p_1^{a_1} \cdots p_k^{a_k}$ olsun (@thm:fundamental-theorem-arithmetic). $p_i^{a_i}$ asal kuvvetleri ikişer ikişer aralarında asaldır, bu yüzden @thm:sdp-crt teoremini $k - 1$ kez uygulamak şunu verir:
$$ \mathbb{Z}/d \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} . $$
Örneğin $\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$. Her değişmez çarpanı bu biçimde ayırırsak aşağıdaki biçimi elde ederiz.

::: corollary cor:fab-elementary (Asal kuvvet çarpanları)
Her sonlu değişmeli grup, mertebeleri asal kuvvet olan devirli grupların bir çarpımına izomorftur:
$$ G \cong \mathbb{Z}/p_1^{a_1} \times \dots \times \mathbb{Z}/p_k^{a_k} , $$
burada $p_i$ asallarının farklı olması gerekmez. $p_i^{a_i}$ asal kuvvetlerinin listesi, sıra farkıyla, $G$ tarafından belirlenir.
:::

::: proof
@thm:fab-structure içindeki her $\mathbb{Z}/d_j$ çarpanını yukarıdaki gibi ayırın. Teklik, aşağıdaki @thm:fab-uniqueness ile gösterilir.
:::

::: lean cor:fab-elementary
:::

::: definition def:fab-elementary-divisors (Elemanter bölenler)
@cor:fab-elementary içindeki $p_1^{a_1}, \dots, p_k^{a_k}$ asal kuvvetlerine, tekrarlarıyla birlikte yazıldığında, $G$'nin **elemanter bölenler**i (elementary divisors) denir.
:::

Bir $p$ asalı için, $G$'nin mertebesi $p$'nin bir kuvveti olan elemanları, $p_i = p$ olan $\mathbb{Z}/p_i^{a_i}$ çarpanlarının çarpımını oluşturur. Bu alt grubun mertebesi, $|G|$'yi bölen en büyük $p$ kuvvetidir. Dolayısıyla bu alt grup $G$'nin Sylow $p$-alt grubudur ve $G$ değişmeli olduğu için tektir. Yani sonlu bir değişmeli grup, Sylow alt gruplarının çarpımıdır ve mertebesi asal kuvvet olan değişmeli grupları incelemek yeterlidir.

## Bir biçimden ötekine

Değişmez çarpanlardan elemanter bölenlere geçmek için her değişmez çarpanı asal kuvvetlere ayırın. $2, 6, 12$ değişmez çarpanları şunu verir:
$$ \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/12 \cong \mathbb{Z}/2 \times (\mathbb{Z}/2 \times \mathbb{Z}/3) \times (\mathbb{Z}/4 \times \mathbb{Z}/3) , $$
elemanter bölenler $2, 2, 4, 3, 3$ olur.

Elemanter bölenlerden değişmez çarpanlara geçmek için her asalın kuvvetlerini en küçükten en büyüğe bir satıra yazın ve satırları sağa yaslayın. Son sütunun çarpımı $d_t$, ondan önceki sütunun çarpımı $d_{t-1}$ olur ve böyle devam eder. Boş yer $1$ sayılır. $2, 2, 4, 3, 3$ elemanter bölenleri için şunu elde ederiz:

| asal | | | |
| --- | --- | --- | --- |
| 2 | 2 | 2 | 4 |
| 3 | | 3 | 3 |
| çarpım | 2 | 6 | 12 |

ve yine $2, 6, 12$ değişmez çarpanlarını buluruz. Her satır sağa doğru büyüdüğü için her sütun bir sonrakini böler. @fig:fab-two-forms bunu mertebesi 72 olan altı değişmeli grup için yapar.

::: figure fig:fab-two-forms {fig=a3-fab-two-forms width=1.0}
Mertebesi $72 = 2^3 \cdot 3^2$ olan altı değişmeli grup. Her tabloda üst satır 2'nin kuvveti olan elemanter bölenleri, orta satır 3'ün kuvveti olan elemanter bölenleri gösterir. Alt satır sütun çarpımlarını, yani $d_i$ değişmez çarpanlarını verir.
:::

## $p^j$ ile sıfırlanan elemanlar

Şimdi elemanter bölenlerin grup tarafından belirlendiğini ispatlıyoruz. Fikir, elemanları saymaktır. Değişmeli bir $G$ grubu ve bir $m \geq 1$ tam sayısı için şunu tanımlayın:
$$ G[m] = \{ g \in G : mg = 0 \} . $$
Bu bir alt gruptur ve bir $G \to H$ izomorfizması $G[m]$'yi $H[m]$ üzerine gönderir. Dolayısıyla $|G[m]|$ yalnızca $G$'nin izomorfizma sınıfına bağlıdır.

$\mathbb{Z}/p^a$ içinde bir $x$ elemanı için ancak ve ancak $p^a$, $p^j x$'i bölüyorsa $p^j x = 0$ olur. $j \leq a$ için bu, $p^{a - j}$'nin $x$'i bölmesi anlamına gelir ve böyle $p^j$ kalan vardır. $j \geq a$ için her $x$ koşulu sağlar. Bu yüzden şu eşitlik elde edilir:
$$ |(\mathbb{Z}/p^a)[p^j]| = p^{\min(a, j)} . $$ {#eq:fab-killed}
$q \neq p$ asalı için $\mathbb{Z}/q^b$ içinde $p^j$ ile sıfırlanan yalnızca $0$'dır, çünkü $p^j$, $q^b$ modülünde tersinir bir elemandır.

::: theorem thm:fab-uniqueness (Elemanter bölenlerin tekliği)
$G$, bir $p$ asalı için $p^{a_1}, \dots, p^{a_k}$ elemanter bölenlerine ve başka asalların kuvveti olan elemanter bölenlere sahip sonlu bir değişmeli grup olsun. O zaman her $j \geq 1$ için şu eşitlik sağlanır:
$$ |G[p^j]| = p^{\min(a_1, j) + \dots + \min(a_k, j)} , $$
ve $a_i \geq j$ olan $i$ indislerinin sayısı şudur:
$$ c_j = \log_p |G[p^j]| - \log_p |G[p^{j-1}]| . $$
Dolayısıyla $a_1, \dots, a_k$ üsleri $G$ tarafından belirlenir; elemanter bölenler ve değişmez çarpanlar da öyle.
:::

::: proof
Bir çarpımda $(g_1, \dots, g_l)$ elemanı ancak ve ancak her $g_i$, $p^j$ ile sıfırlanıyorsa $p^j$ ile sıfırlanır. Yani $G[p^j]$, çarpanların $(\mathbb{Z}/q^b)[p^j]$ alt gruplarının çarpımıdır. @eq:fab-killed ve ondan sonraki not gereğince mertebesi $p^{\sum_i \min(a_i, j)}$ olur. Şimdi $\min(a_i, j) - \min(a_i, j - 1)$, $a_i \geq j$ ise $1$, değilse $0$'dır ve bu $c_j$ formülünü verir. $c_1 \geq c_2 \geq \dots$ sayıları yalnızca $G$'ye bağlıdır. $j$ üssü, $a_i$'ler arasında tam olarak $c_j - c_{j+1}$ kez bulunur. Bunu her asal için yapmak bütün elemanter bölenleri verir. @thm:fab-structure içindeki değişmez çarpanlar bu elemanter bölenlere ayrılır ve önceki alt kısımdaki kural değişmez çarpanları elemanter bölenlerden geri verir. Dolayısıyla değişmez çarpanlar da belirlenmiştir.
:::

Örneğin mertebesi 8 olan üç değişmeli grup $|G[2]|$ ile ayırt edilir:

| $G$ | $\mathbb{Z}/8$ | $\mathbb{Z}/2 \times \mathbb{Z}/4$ | $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$ |
| --- | --- | --- | --- |
| $\lvert G[2] \rvert$ | 2 | 4 | 8 |
| $\lvert G[4] \rvert$ | 4 | 8 | 8 |

## Değişmeli grupları saymak

Bir $n$ pozitif tam sayısının *bölüntüsü*, $n$'yi $a_1 \geq a_2 \geq \dots \geq a_k$ olan pozitif tam sayıların $a_1 + \dots + a_k$ toplamı olarak yazmanın bir yoludur. $n$'nin bölüntü sayısına $p(n)$ diyelim. Örneğin $p(4) = 5$: $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ ve $1 + 1 + 1 + 1$.

::: proposition prop:fab-count-p-power (Mertebesi $p^n$ olan değişmeli gruplar)
$p$ bir asal olsun. Mertebesi $p^n$ olan değişmeli gruplar, izomorfizma farkıyla, $n$'nin bölüntülerine karşılık gelir: $a_1 + \dots + a_k$ bölüntüsü $\mathbb{Z}/p^{a_1} \times \dots \times \mathbb{Z}/p^{a_k}$ grubunu verir. Dolayısıyla bu tür $p(n)$ grup vardır. $n = p_1^{e_1} \cdots p_r^{e_r}$ ve $p_i$ farklı asallar ise mertebesi $n$ olan değişmeli grupların sayısı $p(e_1) \cdots p(e_r)$ olur.
:::

::: proof
@cor:fab-elementary gereğince mertebesi $p^n$ olan bir değişmeli grup, $a_1 + \dots + a_k = n$ olan $\mathbb{Z}/p^{a_i}$ gruplarının çarpımıdır. $a_i$'leri sıralayarak bir bölüntü elde edin. @thm:fab-uniqueness gereğince farklı bölüntüler izomorf olmayan gruplar verir. Genel $n$ için grup, Sylow alt gruplarının çarpımıdır ve bunlar birbirinden bağımsız seçilebilir: her $i$ için mertebesi $p_i^{e_i}$ olan bir değişmeli grup.
:::

Burada $p$ harfinin iki anlamı var: bir asal ve bölüntü sayısı. $p(\cdot)$ içindeki argüman ikisini ayırt eder. @fig:fab-partitions, 5'in yedi bölüntüsünü ve mertebesi $p^5$ olan grupları gösterir. @fig:fab-count-orders, 100'e kadar bütün mertebeler için sayıyı gösterir. Mertebesi kare çarpansız olan her değişmeli grup devirlidir ve yüksek çubuklar, bir asalın büyük bir kuvvetini içeren mertebelere aittir.

::: figure fig:fab-partitions {fig=a3-fab-partitions width=1.0}
Mertebesi $p^5$ olan yedi değişmeli grup. $a$ kutudan oluşan bir satır, $\mathbb{Z}/p^a$ çarpanını gösterir. Her diyagramın altında çarpanların mertebeleri yazılıdır.
:::

::: figure fig:fab-count-orders {fig=a3-fab-count-orders width=1.0}
$n = 1, \dots, 100$ için mertebesi $n$ olan değişmeli grupların sayısı. Yüksekliği 1 olan gri çubuklar, mertebesi $n$ olan her değişmeli grubun devirli olduğu $n$ değerleridir. En yüksek çubuk, $p(6) = 11$ grubu olan $n = 64 = 2^6$ değeridir.
:::

::: example ex:fab-order-72 (Mertebesi 72 olan değişmeli gruplar)
$72 = 2^3 \cdot 3^2$ olduğu için mertebesi 72 olan $p(3) \, p(2) = 3 \cdot 2 = 6$ değişmeli grup vardır. $3$, $2 + 1$ ve $1 + 1 + 1$ bölüntüleri $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$ ve $(\mathbb{Z}/2)^3$ gruplarını verir. $2$ ve $1 + 1$ bölüntüleri ise $\mathbb{Z}/9$ ve $(\mathbb{Z}/3)^2$ gruplarını verir. Altı grup ve değişmez çarpanları şöyledir:

| elemanter bölenler | değişmez çarpanlar |
| --- | --- |
| $8, 9$ | $72$ |
| $8, 3, 3$ | $3, 24$ |
| $4, 2, 9$ | $2, 36$ |
| $4, 2, 3, 3$ | $6, 12$ |
| $2, 2, 2, 9$ | $2, 2, 18$ |
| $2, 2, 2, 3, 3$ | $2, 6, 6$ |

@fig:fab-two-forms aynı altı dönüşümü gösterir.
:::

::: check chk:fab-elementary-divisors
1. $\mathbb{Z}/12 \times \mathbb{Z}/18$ grubunun elemanter bölenlerini ve değişmez çarpanlarını bulun.
2. Mertebesi 32 olan kaç değişmeli grup vardır? Listeleyin.
3. $\mathbb{Z}/6 \times \mathbb{Z}/20$, $\mathbb{Z}/10 \times \mathbb{Z}/12$ ile izomorf mudur? $\mathbb{Z}/2 \times \mathbb{Z}/60$ ile izomorf mudur?
:::

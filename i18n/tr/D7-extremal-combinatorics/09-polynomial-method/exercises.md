---
title: Alıştırmalar
source: content/D7-extremal-combinatorics/09-polynomial-method/exercises.md
source_hash: "f0414d9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:capm-third-card {level=1}
Kartlar $\mathbb{F}_3^4$ uzayının 81 noktasıdır.

1. Hangi kart $(0, 1, 2, 1)$ ve $(2, 1, 0, 0)$ ile birlikte bir doğruyu tamamlar?
2. Verilen bir kartı kaç doğru içerir?
3. Bir oyunun sonunda 78 kart, 26 doğru olarak alınmıştır. Son üç kartın bir doğru oluşturduğunu gösterin. (81 noktanın hepsinin toplamı nedir?)
:::

::: exercise exr:capm-bowl {level=1}
$a, b \in \mathbb{F}_3$ olmak üzere dokuz $(a, b, a^2 + b^2)$ noktasının $\mathbb{F}_3^3$ içinde bir cap kümesi olduğunu gösterin. (Toplamı 0 olan üç eleman için karelerin toplamı nedir?)
:::

::: exercise exr:capm-m-three {level=1}
$x_1, x_2, x_3$ değişkenlerinde, üsleri en çok 2 ve toplam derecesi en çok 2 olan bütün tek terimlileri listeleyin ve $M(3) = 10$ sonucuna varın. Üsleri en çok 2 olan 27 tek terimliden kaçının derecesi tam olarak 3'tür?
:::

::: exercise exr:capm-product-rank {level=1}
$u, v, w$, sonlu $A$, $B$ ve $C$ kümeleri üzerinde, değerleri bir $F$ cisminde olan fonksiyonlar olsun ve $T(x, y, z) = u(x) \, v(y) \, w(z)$ olsun. $T$'nin dilim rankı nedir? Dilim rankı 1 olan ama bu biçimde olmayan bir fonksiyon örneği verin.
:::

::: exercise exr:capm-all-functions {level=2}
$p$ bir asal ve $n \ge 1$ olsun.

1. $a \in \mathbb{F}_p^n$ için, üsleri en çok $p - 1$ olan, $a$ noktasında 1 ve diğer bütün noktalarda 0 olan bir polinom bulun.
2. Her $\mathbb{F}_p^n \to \mathbb{F}_p$ fonksiyonunun, üsleri en çok $p - 1$ olan tek bir polinomla verildiğini gösterin.
3. $g : \mathbb{F}_p^n \to \mathbb{F}_p$ biri dışında bütün noktalarda 0 olsun. Polinomunun toplam derecesi nedir?
:::

::: exercise exr:capm-cauchy-davenport {level=2}
$p$ bir asal olsun ve $A, B \subseteq \mathbb{F}_p$ boş olmasın. $A + B$, $a \in A$ ve $b \in B$ olmak üzere bütün $a + b$ toplamlarının kümesi olsun. Şunu gösterin:
$$ \lvert A + B \rvert \ge \min(p, \; \lvert A \rvert + \lvert B \rvert - 1) . $$

1. Önce $\lvert A \rvert + \lvert B \rvert > p$ olsun. $A + B = \mathbb{F}_p$ olduğunu gösterin.
2. Şimdi $\lvert A \rvert + \lvert B \rvert \le p$ olsun. $A + B$ kümesinin, $\lvert A \rvert + \lvert B \rvert - 2$ elemanlı bir $C$ kümesinin içinde kaldığını varsayın ve $\prod_{c \in C} (x + y - c)$ çarpımına bakın.
:::

::: exercise exr:capm-double-cover {level=2}
$n \ge 1$ olsun. Bu kez $\mathbb{R}^n$ içindeki $m$ hiperdüzlem, aynı hiperdüzlem birden fazla kez geçebilmek üzere, $\{0, 1\}^n$ kümesinin 0 dışındaki her köşesini en az iki kez örtüyor ve 0'ı içermiyor. $m \ge n + 1$ olduğunu ve $m = n + 1$ değerinin mümkün olduğunu gösterin.
:::

::: exercise exr:capm-permutation {level=2}
$p$ bir asal ve $1 \le k < p$ olsun. $a_1, \dots, a_k \in \mathbb{F}_p$ herhangi elemanlar, $b_1, \dots, b_k \in \mathbb{F}_p$ ise birbirinden farklı elemanlar olsun. $\{1, \dots, k\}$ kümesinin öyle bir $\sigma$ permütasyonu olduğunu gösterin ki $a_1 + b_{\sigma(1)}, \dots, a_k + b_{\sigma(k)}$ toplamlarının hepsi birbirinden farklı olsun [@alon2000].

1. İddiayı, $f = \prod_{i < j} (x_i - x_j)(a_i + x_i - a_j - x_j)$ polinomu üzerine $\{b_1, \dots, b_k\}^k$ ızgarasında bir koşul olarak yazın.
2. $\pi$, $\{1, \dots, k\}$ kümesinden $\{0, \dots, k-1\}$ kümesine birebir örten fonksiyonları dolaşmak üzere $\prod_{i < j} (x_j - x_i) = \sum_{\pi} \operatorname{sgn}(\pi) \, x_1^{\pi(1)} \cdots x_k^{\pi(k)}$ eşitliğini kullanarak $x_1^{k-1} \cdots x_k^{k-1}$ teriminin $f$ içindeki katsayısını bulun.
:::

::: exercise exr:capm-line-counts {level=2}
$A \subseteq \mathbb{F}_3^n$, $s$ noktalı bir cap kümesi olsun.

1. $\mathbb{F}_3^n$ uzayının kaç doğrusunun $A$ içinde tam olarak iki noktası, kaçının tam olarak bir noktası vardır, kaçının hiç noktası yoktur?
2. Bu sayıları $\{0, 1\}^2 \times \{0, 1\}^2$ çarpım cap kümesi için ve boyut 4'teki 20 noktalı cap kümesi için karşılaştırın.
3. Bir cap kümesine hiçbir nokta eklenemiyorsa bu kümeye *tam* denir. İki tam cap kümesinin çarpımının tam olduğunu gösterin. Buradan, $n \ge 3$ için en büyük cap kümelerinden biri olmamasına rağmen $\{0, 1\}^n$ kümesinin her $n \ge 1$ için tam bir cap kümesi olduğu sonucuna varın.
:::

::: exercise exr:capm-matrix-rank {level=2}
$A$ ve $B$ sonlu kümeler olmak üzere $M : A \times B \to F$ bir matris olsun.

1. $M$'nin rankının, $M(x, y)$ ifadesi $r$ tane $u(x) \, g(y)$ çarpımının toplamı olacak şekildeki en küçük $r$ olduğunu gösterin. Demek ki rank, iki değişken için dilim rankıdır.
2. $C$ sonlu ve boş olmayan bir küme olsun ve $A \times B \times C$ üzerinde $T(x, y, z) = M(x, y)$ olsun. $T$'nin dilim rankı nedir?
:::

::: exercise exr:capm-diagonal-k {level=2}
$k \ge 2$ olsun. $A^k$ üzerindeki $k$ değişkenli fonksiyonlar için bir dilim, bir değişkenin bir fonksiyonu ile diğer $k - 1$ değişkenin bir fonksiyonunun çarpımıdır. $T : A^k \to F$ fonksiyonu ancak ve ancak $(x, x, \dots, x)$ noktalarında sıfırdan farklı olsun. $T$'nin dilim rankının $\lvert A \rvert$ olduğunu $k$ üzerinden tümevarımla gösterin.
:::

::: exercise exr:capm-field-five {level=2}
$A \subseteq \mathbb{F}_5^n$, $x + z = 2y$ koşulunu sağlayan birbirinden farklı üç $x, y, z$ noktası içermesin. $M_5(n)$, $\alpha_1 + \dots + \alpha_n \le \frac{4n}{3}$ koşulunu sağlayan $\alpha \in \{0, 1, 2, 3, 4\}^n$ elemanlarının sayısı olsun.

1. $\lvert A \rvert \le 3 M_5(n)$ olduğunu gösterin.
2. $M_5(4)$ sayısını elle hesaplayın ve sınırı $5^4$ ile karşılaştırın.
:::

::: exercise exr:capm-optimum {level=3}
$0 < u \le 1$ için $\varphi(u) = u^{-2/3} (1 + u + u^2)$ olsun.

1. $\varphi$ fonksiyonunun minimumunu $4u^2 + u - 2 = 0$ denkleminin pozitif kökü $u_0$ noktasında aldığını gösterin.
2. $\varphi(u_0) = \frac 38 \big( 207 + 33 \sqrt{33} \big)^{1/3}$ olduğunu gösterin. ($u_0$ için olan denklemi kullanarak $\varphi(u_0)^3$ ifadesini $u_0$'ın daha yüksek kuvvetleri olmadan yazın.)
:::

::: exercise exr:capm-other-equations {level=3}
$p$ bir asal ve $n \ge 1$ olsun.

1. $p \ge 5$ olsun. $\mathbb{F}_p^n$ içinde, farklı olsun ya da olmasın, $x + y + z = 0$ koşulunu sağlayan hiçbir $x, y, z$ noktası içermeyen $p^{n-1}$ noktalı bir küme bulun. @thm:capm-ellenberg-gijswijt için verilen ispatın hangi adımı bu denklem için geçersiz kalır?
2. $a, b, c \in \mathbb{F}_p$ sıfırdan farklı olsun ve $a + b + c = 0$ olsun. $A \subseteq \mathbb{F}_p^n$, $ax + by + cz = 0$ koşulunu sağlayan birbirinden farklı üç nokta içermesin. Yalnızca $p$'ye bağlı olan öyle bir $\theta_p < p$ sayısı olduğunu gösterin ki $\lvert A \rvert \le 3 \, \theta_p^n$ olsun.
:::

::: exercise exr:capm-more-values {level=3}
$D \ge 3$ olsun. $\{0, 1, \dots, D-1\}^n$ içindeki birbirinden farklı üç vektörün değerleri her koordinatta ya hep eşit ya da hep birbirinden farklıysa bu üç vektöre bir ayçiçeği diyoruz. $\mathcal{F} \subseteq \{0, 1, \dots, D-1\}^n$ hiçbir ayçiçeği içermesin.

1. $D = 3$ olsun. $\lvert \mathcal{F} \rvert \le 3 M(n)$ olduğunu gösterin.
2. Bütün $D \ge 3$ değerleri için $\lvert \mathcal{F} \rvert \le \big( \frac D3 \cdot 2.7552 \big)^n$ olduğunu gösterin. (Her koordinatta $D$ değerden üçünü rastgele seçin.)
3. Bu, $D = 4$ için ne verir ve neden her $D$ için aşikâr sınırdan daha iyidir?
:::

::: exercise exr:capm-olson {level=3}
$q_1, \dots, q_r$ aynı $p$ asalının $q_i \ge 2$ koşulunu sağlayan kuvvetleri, $G = \mathbb{Z}_{q_1} \times \dots \times \mathbb{Z}_{q_r}$ ve $m > \sum_{i=1}^{r} (q_i - 1)$ olsun. Bu alıştırma J. Olson'ın bir teoremini ispatlar [@olson1969]: $G$'nin, tekrarlı olsun ya da olmasın, herhangi $m$ elemanı $g_1, \dots, g_m$ arasında toplamı 0 olan bir ya da daha fazla eleman vardır.

1. $q$, $p$'nin bir kuvveti olsun. $s \ge 1$ doğal sayıları için $\binom{s-1}{q-1}$ sayısının, $q$ sayısı $s$'yi bölüyorsa modulo $p$ 1, bölmüyorsa modulo $p$ 0 olduğunu gösterin. (Modulo $p$ geçerli olan $(1 + t)^q \equiv 1 + t^q$ denkliğini kullanın.)
2. $a_1, \dots, a_m \ge 1$ doğal sayılar olsun. Toplam derecesi en çok $q - 1$ olan öyle bir $P \in \mathbb{F}_p[x_1, \dots, x_m]$ polinomu bulun ki $x \in \{0, 1\}^m$ noktalarından modulo $q$ olarak $\sum_j a_j x_j \equiv 0$ koşulunu sağlayanlarda 1, $\{0, 1\}^m$ kümesinin diğer bütün noktalarında 0 olsun. ($t^k$ teriminin $\prod_j \big( 1 + x_j ((1 + t)^{a_j} - 1) \big)$ içindeki katsayısına bakın.)
3. Teoremi @thm:capm-nullstellensatz ile ispatlayın.
4. $q$ bir asalın kuvveti olsun. Ortalama derecesi $2q - 2$'den büyük ve en büyük derecesi en çok $2q - 1$ olan, ilmeksiz sonlu bir çizgenin $q$-düzenli bir alt çizge içerdiğini gösterin.
:::

::: exercise exr:capm-dimension-four {level=4 source=davismaclagan2003}
$\mathbb{F}_3^4$ içindeki bir cap kümesinin en çok 20 noktası olduğunu gösterin. $A$'nın 21 noktalı bir cap kümesi olduğunu varsayın. Uzayda, üç paralel hiperdüzlemden oluşan 40 sınıf vardır. Her sınıf için $P$, $A$'nın sınıfın ortak bir hiperdüzleminde bulunan nokta ikililerinin sayısı, $T$ ise nokta üçlülerinin sayısı olsun.

1. $P$'nin bütün sınıflar üzerinden toplamının $13 \binom{21}{2} = 2730$, $T$'nin toplamının ise $4 \binom{21}{3} = 5320$ olduğunu gösterin.
2. Bir sınıfın üç hiperdüzlemindeki nokta sayıları neler olabilir? Bütün durumlarda $3T - 16P$ değerini hesaplayın.
3. Her sınıftaki sayıların $9, 9, 3$ ya da $7, 7, 7$ olduğu sonucuna varın ve bir çelişki bulun.
:::

::: exercise exr:capm-compute-m {level=2 compute=true}
$M(n)$ için kesin doğal sayılarla çalışan bir program yazın.

1. $M(100)$ sayısının bütün basamaklarını bulun ve kökünü @sec:capm-computing kısmındaki tabloda kontrol edin.
2. $2 \le n \le 100$ koşulunu sağlayan hangi $n$ değerleri için $M(n)^{1/n}$, $M(n-1)^{1/(n-1)}$ değerinden küçüktür? Örüntüyü açıklayın.
3. $3M(n)$ sayısının $3^n$ sayısının yüzde birinden fazla olduğu en büyük $n$ kaçtır?
:::

::: exercise exr:capm-lean {level=2 lean=true}
Şunu Lean'de Mathlib ile ifade edin ve ispatlayın: `ZMod 3` cismi üzerindeki düzlemin 5 noktalı her kümesi, toplamı 0 olan birbirinden farklı üç nokta içerir. Düzlemin yalnızca $2^9 = 512$ alt kümesi vardır ve bunların 126 tanesi 5 noktalıdır, bu yüzden çekirdeğin bütün durumları denetlemesi mümkündür.
:::

## Konuşalım

- Cap kümeleri için verilen ispat, bir cap kümesinin şekline hiç bakmaz. Yalnızca bir olguyu kullanır: $x + y + z = 0$ denkleminin bu kümede aşikâr olanlar dışında çözümü yoktur. Bu, yöntemin güçlü bir yanı mı, yoksa zayıf bir yanı mı?
- *Öğretin.* Bir gruba aynı dolguya sahip 27 kartı verin. Doğru içermeyen, bulabildikleri en büyük kümeyi bulsunlar. Sonra @prop:capm-small-caps içindeki, düzlemlerdeki ikililerin sayımını onların en iyi kümesiyle gösterin ve 10 kartın nerede başarısız olacağını onlar bulsun.
- Proje: Boyut 5'te büyük cap kümeleri için bir simetri grubu kullanan bir arama yazın. Doğrusal dönüşümlerden oluşan bir grup seçin ve cap kümelerini yalnızca tam yörüngelerden kurun. 45'e ne kadar yaklaşıyorsunuz ve arama ne kadar hızlanıyor?

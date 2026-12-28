---
title: Oyunlar, ulaştırma ve karmaşıklık
source: content/C4-optimization/05-linear-programming/07-lpsx-applications.md
source_hash: "e4cf8750"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım dualite teoremini iki klasik probleme uygular: matris oyunlarına ve ulaştırmaya. Sonra simpleks yönteminin kaç pivota ihtiyaç duyduğunu sorar ve Dantzig kuralının her köşeyi gezdiği bir problem gösterir.

## Matris oyunları

::: definition def:lpsx-matrix-game (Matris oyunu)
$m \times n$ boyutlu bir $P$ matrisi bir **matris oyunu** (matrix game) tanımlar. Satır oyuncusu bir $i$ satırını, sütun oyuncusu bir $j$ sütununu aynı anda seçer ve sütun oyuncusu satır oyuncusuna $P_{ij}$ öder. Satırların olasılıklarından oluşan bir $y \in \Delta_m$ vektörüne satır oyuncusunun bir **karma strateji**si (mixed strategy) denir. Sütun oyuncusunun karma stratejisi ise bir $x \in \Delta_n$ vektörüdür. İki oyuncu da bağımsız olarak karma strateji oynarsa beklenen ödeme $\langle y, Px \rangle$ olur.
:::

::: lean def:lpsx-matrix-game
:::

Burada $\Delta_m = \{ y \in \mathbb{R}^m : y \ge 0 , \ \sum_i y_i = 1 \}$, Bölüm 4'teki gibi olasılık vektörlerinin simpleksidir. Sabit bir $y$ için $x \mapsto \langle y, Px \rangle = \langle P^{\mathsf T} y, x \rangle$ fonksiyonu $\Delta_n$ üzerinde doğrusaldır, bu yüzden minimumu bir köşededir: $\min_{x \in \Delta_n} \langle y, Px \rangle = \min_j (P^{\mathsf T} y)_j$. Sütun oyuncusunun bilinen bir $y$'ye en iyi karşılığı saf bir stratejidir. Aynı biçimde $\max_{y \in \Delta_m} \langle y, Px \rangle = \max_i (Px)_i$.

::: theorem thm:lpsx-minimax (Minimaks teoremi)
Her gerçek $m \times n$ boyutlu $P$ matrisi için şu koşulu sağlayan $y^* \in \Delta_m$, $x^* \in \Delta_n$ ve $v$ sayısı vardır:
$$ \min_j \, (P^{\mathsf T} y^*)_j = v = \max_i \, (P x^*)_i . $$ {#eq:lpsx-minimax}
Dolayısıyla $\max_{y \in \Delta_m} \min_{x \in \Delta_n} \langle y, Px \rangle = v = \min_{x \in \Delta_n} \max_{y \in \Delta_m} \langle y, Px \rangle$.
:::

::: proof
Sütun oyuncusu, bir $x \in \Delta_n$ için $Px \le s \mathbf 1$ olacak en küçük $s$'yi, satır oyuncusu ise bir $y \in \Delta_m$ için $P^{\mathsf T} y \ge t \mathbf 1$ olacak en büyük $t$'yi ister:
$$ \begin{aligned} & \text{minimize edin: } s \quad \text{kısıtlar:} \quad s \mathbf 1 - Px \ge 0 , \quad \textstyle\sum_j x_j = 1 , \quad x \ge 0 , \quad s \text{ serbest} ; \\ & \text{maksimize edin: } t \quad \text{kısıtlar:} \quad t \mathbf 1 - P^{\mathsf T} y \le 0 , \quad \textstyle\sum_i y_i = 1 , \quad y \ge 0 , \quad t \text{ serbest} . \end{aligned} $$
@sec:lpsx-duality kısmındaki tabloya göre ikinci problem birincinin dualidir. Birincinin $m$ tane $\ge$ kısıtına $y_i \ge 0$ dual değişkenleri, eşitliğine de serbest $t$ değişkeni karşılık gelir. $x_j \ge 0$ sütunu $t - (P^{\mathsf T} y)_j \le 0$ kısıtını, serbest $s$ değişkeni ise $\sum_i y_i = 1$ eşitliğini verir. İki problem de olurludur: herhangi bir $x \in \Delta_n$ ve $s = \max_i (Px)_i$ alın, herhangi bir $y \in \Delta_m$ ve $t = \min_j (P^{\mathsf T} y)_j$ alın. Bu yüzden birincinin değeri sonludur ve olurlu her $t$'nin değeriyle alttan sınırlıdır. @thm:lpsx-duality gereğince ikisinin de $s^* = t^* =: v$ olan optimal çözümleri $(x^*, s^*)$ ve $(y^*, t^*)$ vardır ve optimumda $s^* = \max_i (Px^*)_i$ ile $t^* = \min_j (P^{\mathsf T} y^*)_j$ olur. Bu, @eq:lpsx-minimax eşitliğidir. O zaman
$$ \max_y \min_x \langle y, Px \rangle \ge \min_j (P^{\mathsf T} y^*)_j = v = \max_i (P x^*)_i \ge \min_x \max_y \langle y, Px \rangle , $$
ve @prop:ldual-minimax-inequality öbür eşitsizliği verir.
:::

::: lean thm:lpsx-minimax
:::

@thm:ldual-von-neumann teoremi, yani **minimaks teoremi** (minimax theorem), burada doğrusal programlamayla ispatlanmış olur. $(y^*, x^*)$ ikilisi, @def:ldual-saddle-point tanımındaki gibi $\langle y, Px \rangle$ fonksiyonunun bir eyer noktasıdır. $v$ sayısı oyunun değeridir. Satır oyuncusu $y^*$ oynayarak $v$'yi garanti edebilir, sütun oyuncusu da $x^*$ oynayarak ödemeyi $v$ ile sınırlayabilir.

Bir oyunu simpleks yöntemiyle çözmek için önce bütün kazançlara bir $k$ sabiti ekleyin, öyle ki $P + k$ matrisinin elemanları $\ge 1$ olsun. Bu, değere $k$ ekler ve değer $\ge 1$ olur. Sonra $u = x / s$ dönüşümünü yapın: sütun oyuncusunun problemi “$\sum_j u_j$ ifadesini maksimize edin; kısıtlar: $(P + k) u \le \mathbf 1$, $u \ge 0$” olur ve $u = 0$ noktasındaki aylak taban olurludur. Optimumda $\sum_j u_j = 1 / s^*$, $x^* = s^* u$ ve $P$'nin değeri $s^* - k$ olur. Satır oyuncusunun stratejisi çarpanlardan gelir.

::: algorithm alg:lpsx-game (Bir matris oyununu çözmek) {lean="none: the routine runs the simplex method, which has no Lean version in Mathlib"}
Girdi: tam sayılardan oluşan $m \times n$ boyutlu bir $P$ matrisi.
1. $P_{ij} + k \ge 1$ eşitsizliğini her $i, j$ için sağlayan bir $k$ seçin
2. “$-\sum_j u_j$ ifadesini minimize edin; kısıtlar: $(P + k) u + w = \mathbf 1$, $u, w \ge 0$” problemini, $w$ tabanından başlayarak Bland kuralıyla @alg:lpsx-tableau ile çözün
3. optimumda $\sigma = \sum_j u_j$ olsun ve $\pi$ son tabanın çarpanları olsun
4. $1 / \sigma - k$ değerini, sütun oyuncusunun $x = u / \sigma$ stratejisini ve satır oyuncusunun $y = -\pi / \sigma$ stratejisini döndürün
:::

Program:

```go file=examples/C4/simplex/simplex.go region=game
k := int64(1)
for _, row := range P {
    for _, p := range row {
        if 1-p > k {
            k = 1 - p // now every payoff p + k is at least 1
        }
    }
}
A := make([][]*big.Rat, m) // [P + k | I]
b := make([]*big.Rat, m)
for i := range A {
    A[i] = make([]*big.Rat, n+m)
    for j := 0; j < n; j++ {
        A[i][j] = big.NewRat(P[i][j]+k, 1)
    }
    for l := 0; l < m; l++ {
        A[i][n+l] = new(big.Rat)
    }
    A[i][n+i].SetInt64(1)
    b[i] = big.NewRat(1, 1)
}
c := make([]*big.Rat, n+m) // minimize −Σu
basis := make([]int, m)
for j := range c {
    c[j] = new(big.Rat)
    if j < n {
        c[j].SetInt64(-1)
    }
}
for i := range basis {
    basis[i] = n + i
}
t, _ := NewTableau(A, b, c, basis)
t.Solve(Bland, 1<<20)
total := new(big.Rat).Neg(t.Value()) // Σu, which is positive
```

Adım 3'teki $\pi$ çarpanları $\le 0$'dır, çünkü aylak sütunların indirgenmiş maliyetleri $-\pi_i \ge 0$'dır ve adım 2'deki problemin duali $\sum_i (-\pi_i) = \sigma$ der. Böylece $y = -\pi / \sigma$ vektörü $\Delta_m$ içinde yer alır.

Satırları $(3, -1, 2)$ ve $(-2, 2, 0)$ olan oyunu alın. Satır oyuncusu birinci satırı $q$ olasılığıyla oynarsa üç sütun $5q - 2$, $2 - 3q$ ve $2q$ öder. Sütun oyuncusu üçünün en küçüğünü alır, satır oyuncusu da bu alt zarfı maksimize eder. Zarfın en yüksek noktası $q = \frac12$ değerindedir ve orada $5q - 2 = 2 - 3q = \frac12$ olur. Bu yüzden değer $\frac12$ ve $y^* = (\frac12, \frac12)$ olur. Sütun oyuncusu ilk iki sütunu $x^* = (\frac38, \frac58, 0)$ olarak karıştırır ve $Px^* = (\frac12, \frac12)$ elde eder. Üçüncü sütun $y^*$'a karşı $1$ öder, bu da oyunun değerinden fazladır; bu yüzden tamamlayıcı gevşeklik gereğince $x^*_3 = 0$ olur. @fig:lpsx-game zarfı gösteriyor.

::: figure fig:lpsx-game {fig=c4-lpsx-game width=0.75}
Satırları $(3, -1, 2)$ ve $(-2, 2, 0)$ olan oyun. Üç doğru, satır oyuncusu birinci satırı $q$ olasılığıyla oynadığında sütunların ödemeleridir: $5q - 2$, $2 - 3q$ ve $2q$. Kalın vurgulu eğri bunların alt zarfıdır. En yüksek noktası $q = \frac12$ değerindedir, değer $\frac12$ olur ve ilk iki sütunun doğruları orada kesişir. Üçüncü sütunun doğrusu bu noktanın üstünden geçer.
:::

Taş-kâğıt-makas oyununda her oyuncu taş, kâğıt ya da makas gösterir. Kâğıt taşı, makas kâğıdı, taş makası yener ve kaybeden $1$ öder. Taş, kâğıt, makas sırasıyla matris şudur:
$$ P = \begin{pmatrix} 0 & -1 & 1 \\ 1 & 0 & -1 \\ -1 & 1 & 0 \end{pmatrix} . $$
Matris çarpık simetriktir, $P^{\mathsf T} = -P$, bu yüzden her $y$ için $\langle y, Py \rangle = 0$ olur. Satır oyuncusu $y^*$ oynarsa sütun oyuncusu $x = y^*$ ile karşılık verip $0$ ödeyebilir, yani $v \le 0$. Aynı biçimde $v \ge 0$. Bu yüzden çarpık simetrik matrisli her oyunda olduğu gibi değer $0$'dır. $(\frac13, \frac13, \frac13)$ stratejisi iki oyuncu için de optimaldir, çünkü $P \mathbf 1 = 0$ ve $P^{\mathsf T} \mathbf 1 = 0$: her karşılığa karşı ödemeyi $0$'da tutar. `TestGames` testi iki oyunu da kontrol eder.

## Ulaştırma

::: proposition prop:lpsx-transport-dual (Ulaştırma probleminin duali) {lean="none: the optimality test needs the duality theorem, which Mathlib does not have"}
@eq:lpsx-transport ulaştırma probleminin duali şudur:
$$ \text{maksimize edin: } \ \sum_j d_j v_j - \sum_i s_i w_i \quad \text{kısıtlar:} \quad v_j - w_i \le c_{ij} \ \text{şu değerlerin her biri için: } i, j . $$ {#eq:lpsx-transport-dual}
İkisi de olurlu olan bir $x$ planı ve $(v, w)$ fiyatları ancak ve ancak $x_{ij} > 0$ olan her güzergâhta $v_j - w_i = c_{ij}$ ise optimaldir.
:::

::: proof
$x_{ij}$ değişkeni, $i$ fabrikasının arz denkleminde ve $j$ pazarının talep denkleminde, ikisinde de $1$ katsayısıyla görünür. Arz denklemlerine $-w_i$, talep denklemlerine $v_j$ dual değişkenlerini verin. O zaman @def:lpsx-dual tanımı $\sum_j d_j v_j - \sum_i s_i w_i$ amaç fonksiyonunu ve $x_{ij}$ sütunu için $-w_i + v_j \le c_{ij}$ kısıtını verir. İkinci ifade @prop:lpsx-complementary-slackness önermesidir.
:::

Dualin bir pazar yorumu vardır. Bir tüccar malları $i$ fabrikasından $w_i$ fiyatıyla alır ve $j$ pazarında $v_j$ fiyatıyla satar. Kısıt, tüccarın kâr marjının hiçbir güzergâhta taşıma maliyetini aşmadığını söyler. Bu yüzden şirketin kendi başına sevkiyat yapmak için bir nedeni kalmaz. Tüccar geliri maksimize eder ve dualite teoremi gereğince en iyi gelir, en küçük taşıma maliyetine eşittir. Denklemlerin bir gereksiz satırı olduğu için fiyatlar yalnızca ortak bir sabit farkıyla belirlidir; bu yüzden $w_1 = 0$ alabiliriz.

@sec:lpsx-programs örneği için iki aşamalı yöntem $x_{11} = 20$, $x_{13} = 10$, $x_{22} = 25$ ve $x_{23} = 15$ planını bulur. Maliyet $4 \cdot 20 + 9 \cdot 10 + 3 \cdot 25 + 7 \cdot 15 = 350$ olur. Birinci aşama gereksiz satırı siler. Şu fiyatlar
$$ w = (0, 2) , \qquad v = (4, 5, 9) $$
kullanılan dört güzergâhta $v_j - w_i = c_{ij}$ eşitliğini, diğer ikisinde de $v_2 - w_1 = 5 \le 6$ ve $v_1 - w_2 = 2 \le 5$ eşitsizliklerini sağlar. Dual değer $20 \cdot 4 + 25 \cdot 5 + 25 \cdot 9 - 40 \cdot 2 = 350$ olur. `TestTransport` testi planı kontrol eder.

Ulaştırma probleminin yararlı bir özelliği vardır: arzlar ve talepler tam sayıysa her temel olurlu çözüm bir tam sayı vektörüdür. Nedeni, matrisinin her kare alt matrisinin determinantının $0$ ya da $\pm 1$ olmasıdır. Aynısı bir ağdaki en büyük akış problemi için de geçerlidir. Onun duali en küçük kesim problemidir ve tam sayı optimal çözümlerle dualite teoremi, L. Ford ve D. Fulkerson'ın [@ford1956] en büyük akış en küçük kesim teoremini verir: bir kaynaktan bir hedefe giden en büyük akış, çıkarılınca ikisini ayıran ayrıt kümelerinin en küçük kapasitesine eşittir. Bunu ve algoritmalarını C7 ispatlar.

## Kaç pivot gerekir?

@thm:lpsx-bland pivot sayısını, üstel büyüyen taban sayısıyla, yani $\binom{n}{m}$ ile sınırlar. V. Klee ve G. Minty, Dantzig kuralının bu sınıra yaklaşabildiğini gösterdi [@klee1972]. V. Chvátal'ın [@chvatal1983, Bölüm 4] biçiminde problemleri şudur:
$$ \text{maksimize edin: } \sum_{j=1}^n 10^{n-j} x_j \quad \text{kısıtlar:} \quad 2 \sum_{j < i} 10^{i-j} x_j + x_i \le 100^{i-1} \ (i = 1, \dots, n) , \quad x \ge 0 . $$ {#eq:lpsx-klee-minty}
$i$. kısıt $x_i \le 100^{i-1}$ verir. Bu yüzden $x_i = 0$ olan bir noktada $i$. kısıtın sol tarafı en çok $2 \sum_{j < i} 10^{i-j} \, 100^{j-1} < \frac29 \, 100^{i-1}$ olur ve $i$. kısıt ile $x_i \ge 0$ kısıtı hiçbir zaman birlikte aktif olmaz. Bir köşede $n$ aktif kısıt vardır, dolayısıyla her çiftten tek birini içerir. Tersine, her çiftten bir kısıt seçmenin $2^n$ yolunun her biri, ileri yerine koymayla bulunan bir köşe verir. Olurlu küme sıkıştırılmış bir küptür; ona **Klee-Minty küpü** (Klee-Minty cube) denir. Optimumu $x = (0, \dots, 0, 100^{n-1})$ noktasıdır ve değeri $100^{n-1}$'dir.

::: proposition prop:lpsx-klee-minty (Klee-Minty küpü) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
@eq:lpsx-klee-minty üzerinde, $x = 0$ köşesinden başlayarak Dantzig kuralıyla simpleks yöntemi $2^n - 1$ pivot yapar ve $2^n$ köşenin hepsini gezer.
:::

::: proof
[@chvatal1983, Bölüm 4] içindeki tümevarımı özetleyelim. $1, \dots, n - 1$ kısıtları $x_n$'i içermez. $x_n = 0$ iken yöntem önce $n - 1$ büyüklüğündeki problemdeki gibi çalışır ve $x_n = 0$ yüzünün en iyi köşesine $2^{n-1} - 1$ pivotla ulaşır. Sonra $x_n$ girer. $n$. kısıtın aktif olduğu yüzde ilk $n - 1$ değişkenin maliyeti ters işaretlidir ve sonraki $2^{n-1} - 1$ pivot, $n - 1$ büyüklüğündeki yolu tersine gezer. Toplamda $2 (2^{n-1} - 1) + 1 = 2^n - 1$ pivot olur. $10^{n-j}$ maliyet katsayıları, Dantzig kuralı tam olarak bu seçimleri yapacak biçimde seçilmiştir ve anılan bölüm bunları kontrol eder. `TestKleeMinty` testi sayıyı $n = 3, \dots, 10$ için kontrol eder.
:::

$n = 3$ için yol boyunca değerler $0$, $100$, $900$, $1000$, $9000$, $9100$, $9900$ ve $10\,000$'dir. Bland kuralı bu problemlerde daha az pivot yapar: $n = 3, \dots, 10$ için $5, 9, 15, 25, 41, 67, 109$ ve $177$. Bu sayılar $a_n = a_{n-1} + a_{n-2} + 1$ bağıntısını sağlar, bu yüzden onlar da altın oranın kuvvetleri gibi üstel büyür. @fig:lpsx-klee-minty yolu ve sayıları gösteriyor. Başka sıkıştırılmış küpler başka kuralları yener ve her problemde pivot sayısı $m$ ile $n$'nin bir polinomuyla sınırlı olan bir pivot kuralı bilinmiyor.

::: figure fig:lpsx-klee-minty {fig=c4-lpsx-klee-minty width=0.95}
(a) $n = 3$ için Klee-Minty küpü, çizim için sıkıştırılmış. Dantzig kuralı orijinden $7$ ayrıt boyunca ilerler ve en üstteki köşede durmadan önce $8$ köşenin hepsini gezer. (b) $n = 3, \dots, 10$ için pivot sayıları, logaritmik ölçekte. Dantzig kuralı (vurgulu) $7$'den $1023$'e kadar $2^n - 1$ pivot yapar. Siyah gösterilen Bland kuralı $5$ ile $177$ arasında pivot yapar.
:::

Uygulamada simpleks yöntemi hızlıdır. Rastgele problemlerde @fig:lpsx-pivots içinde görüldüğü gibi az pivot yapar, sanayi problemlerinde ise pivot sayısı $m$'nin küçük bir katıdır. `TestRandomPivots` testi $20 \times 40$ boyutlu 20 rastgele problemi Bland kuralıyla çözer ve en büyük sayı $26$ olur, taban sayısı ise $\binom{40}{20} \approx 1.4 \cdot 10^{11}$ civarındadır.

::: figure fig:lpsx-pivots {fig=c4-lpsx-pivots width=0.75}
$m$ satırlı ve $2m$ sütunlu rastgele problemlerde simpleks yönteminin ortalama pivot sayıları; $m = 5, 10, \dots, 40$ için ve her $m$ için on problemle. Dantzig kuralı (vurgulu) $10$'un altında kalır, siyah gösterilen Bland kuralı yaklaşık $23$'e çıkar. İkisi de yavaş büyür, kabaca $m$ ile orantılıdır. $m = 40$ için taban sayısı ise yaklaşık $10^{23}$'tür.
:::

Üç sonuç, sınır ile uygulama arasındaki farkı açıklar. 1979'da L. Khachiyan, elipsoit yönteminin doğrusal programları verinin bit sayısının bir polinomuyla sınırlı zamanda çözdüğünü gösterdi [@khachiyan1979]. Bu, ilk polinom algoritmaydı ama uygulamada yavaştır. 1984'te N. Karmarkar, uygulamada da hızlı olan polinom bir iç nokta yöntemi buldu [@karmarkar1984]. İç nokta yöntemleri $P$'nin ayrıtları boyunca değil, içinden hareket eder ve Bölüm 9 bunları kurar. 2004'te D. Spielman ve S.-H. Teng, herhangi bir problemin verisi küçük rastgele miktarlarla pertürbe edilirse simpleks yönteminin bir sürümünün beklenen pivot sayısının bir polinomla sınırlı olduğunu ispatladı [@spielman2004]. Bu pürüzsüzleştirilmiş analiz, Klee-Minty küpü gibi kötü durumların uygulamada neden nadir olduğunu açıklamaya yardımcı olur.

::: check chk:lpsx-applications
$P = \begin{pmatrix} 2 & -1 \\ -1 & 1 \end{pmatrix}$ matrisli oyunu çözün: değeri ve iki oyuncunun optimal stratejilerini bulun.
:::

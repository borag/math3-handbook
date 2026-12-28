---
title: Doğrusal programlar
source: content/C4-optimization/05-linear-programming/01-lpsx-programs.md
source_hash: "b690523d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğrusal program, doğrusal denklemler ve eşitsizliklerle kesilmiş bir küme üzerinde doğrusal bir fonksiyonun en iyi değerini ister. Bu kısım üç örnek verir, sonra bütün doğrusal programları bölümün geri kalanında kullanılacak tek bir biçimde yazar.

::: definition def:lpsx-linear-program (Doğrusal program)
Şu biçimdeki probleme **doğrusal program** (linear program) denir:
$$ \begin{gathered} \text{minimize (ya da maksimize) edin: } \langle c, x \rangle \quad \text{kısıtlar:} \\ \langle a_i, x \rangle \le b_i \ (i \in I) , \quad \langle a_i, x \rangle \ge b_i \ (i \in J) , \quad \langle a_i, x \rangle = b_i \ (i \in E) , \end{gathered} $$
burada $x \in \mathbb{R}^n$, $c \in \mathbb{R}^n$ ise bir maliyet vektörüdür. Sonlu sayıdaki kısıtlar $a_i \in \mathbb{R}^n$ vektörleri, $b_i$ sayıları ve indislerin üç ayrık sonlu kümesi $I$, $J$, $E$ ile verilir. Bu tür problemleri ve onları çözen yöntemleri inceleyen alana **doğrusal programlama** (linear programming) denir.
:::

::: lean def:lpsx-linear-program
:::

Bir doğrusal programın olurlu kümesi, @def:cvxs-polyhedron anlamında bir çokyüzlüdür, çünkü her denklem iki eşitsizlikten oluşur. Olurlu küme boş ya da sınırsız olabilir. Optimal değer $p^*$, Bölüm 3'teki gibi tanımlanır. Olurlu küme boşsa $+\infty$ olur. Bir minimizasyonda maliyetin olurlu küme üzerinde alt sınırı yoksa $-\infty$ olur. Bu iki durumda probleme sırasıyla olurlu noktası olmayan ve sınırsız problem denir.

## Üç örnek

@eq:lpsx-diet diyet problemi, $n = 2$ değişkenli ve beş eşitsizlikli bir doğrusal programdır. Değişkenlerini bundan sonra $x_1$, $x_2$ diye yazacağız. $m$ besin ve $n$ yiyecek olsun. $a_{ij}$, $j$ yiyeceğinin bir biriminde bulunan $i$ besininin miktarı olsun. $r_i$, $i$ besininin gereksinimi, $c_j$ de $j$ yiyeceğinin fiyatı olsun. En ucuz diyet şu problemin çözümüdür:
$$ \text{minimize edin: } \langle c, x \rangle \quad \text{kısıtlar:} \quad Ax \ge r , \quad x \ge 0 . $$
Vektörler arasındaki eşitsizlikler eleman eleman geçerlidir.

*Ulaştırma.* Bir şirket bir ürünü iki fabrikada üretiyor. Fabrikaların haftalık arzları $30$ ve $40$ birimdir. Şirket ürünü, talepleri $20$, $25$ ve $25$ olan üç pazarda satıyor. $i$ fabrikasından $j$ pazarına gönderilen bir birimin maliyeti $c_{ij}$'dir ve
$$ (c_{ij}) = \begin{pmatrix} 4 & 6 & 9 \\ 5 & 3 & 7 \end{pmatrix} . $$
$x_{ij} \ge 0$, $i$ fabrikasından $j$ pazarına gönderilen miktar olsun. Her fabrika arzını gönderir ve her pazar talebini alır, çünkü ikisinin toplamı da $70$'tir.

::: definition def:lpsx-transportation (Ulaştırma problemi)
$s_1, \dots, s_p \ge 0$ arzlar, $d_1, \dots, d_q \ge 0$ talepler olsun ve $\sum_i s_i = \sum_j d_j$ olsun. $c_{ij}$ de birim maliyetler olsun. **Ulaştırma problemi** (transportation problem) şudur:
$$ \begin{gathered} \text{minimize edin: } \sum_{i, j} c_{ij} x_{ij} \quad \text{kısıtlar:} \\ \sum_j x_{ij} = s_i \ (i = 1, \dots, p) , \quad \sum_i x_{ij} = d_j \ (j = 1, \dots, q) , \quad x \ge 0 . \end{gathered} $$ {#eq:lpsx-transport}
:::

::: lean def:lpsx-transportation
:::

Örnekte $6$ değişken ve $5$ denklem vardır. Denklemler bağımsız değildir: iki arz denkleminin toplamı, üç talep denkleminin toplamına eşittir. @sec:lpsx-applications bu problemi çözer. En iyi plan $350$'ye mal olur ve @fig:lpsx-transport onu gösterir.

::: figure fig:lpsx-transport {fig=c4-lpsx-transport width=0.75}
Arzları $30$ ve $40$ olan iki fabrika ve talepleri $20$, $25$ ve $25$ olan üç pazar. Her güzergâhın birim maliyeti fabrikanın yanına yazılmıştır. Optimal planın dört güzergâhı kalın çizilmiştir ve $20$, $10$, $25$ ile $15$ miktarları pazarların yanındadır. Diğer iki güzergâh hiçbir şey taşımaz. Toplam maliyet $350$'dir.
:::

*Bir ağdaki akışlar.* @sec:networks kısmında, dört tek yönlü sokaktan oluşan bir blok çevresindeki trafik (@fig:traffic-network) dört denklem verdi ve genel çözümü şuydu:
$$ (x_1, x_2, x_3, x_4) = (200 + t, \ t - 200, \ t - 100, \ t) . $$
Akışlar negatif olamaz, bu yüzden $t \ge 200$ olur. Şehrin blokta en az toplam trafiği istediğini varsayalım: $x_1 + x_2 + x_3 + x_4 = 4t - 100$. Bu, $x$ cinsinden bir doğrusal programdır: dört denge denklemi ve $x \ge 0$ altında toplamı minimize edin. Çözümü $t = 200$, akışlar $(400, 0, 100, 200)$ ve toplam $700$'dür. Genel olarak bir ağın düğümlerindeki denge, $Ex = b$ sistemidir. Burada $E$ yönlü çizgenin [[incidence-matrix|geliş matrisi]]dir ve $b$ her düğümde girenleri ya da çıkanları verir. En düşük maliyetli akış, $Ex = b$ ve $x \ge 0$ altında $\langle c, x \rangle$ ifadesini minimize eder. Ulaştırma problemi, her fabrikadan her pazara bir yayın bulunduğu ağın durumudur.

## Standart biçim

Bu bölümün algoritmaları yalnızca tek bir biçimi kabul eder.

::: definition def:lpsx-standard-form (Standart biçim)
**Doğrusal programın standart biçimi** (standard form of a linear program) şu problemdir:
$$ \text{minimize edin: } \langle c, x \rangle \quad \text{kısıtlar:} \quad Ax = b , \quad x \ge 0 , $$ {#eq:lpsx-standard}
burada $A$ bir $m \times n$ matrisi, $b \in \mathbb{R}^m$ ve $c \in \mathbb{R}^n$'dir. Olurlu kümesi $P = \{ x \in \mathbb{R}^n : Ax = b , \ x \ge 0 \}$'dir.
:::

::: lean def:lpsx-standard-form
:::

Her doğrusal program, çözümleri esaslı biçimde değiştirmeyen dört değişiklikle bu biçime getirilebilir.

1. $\langle c, x \rangle$ ifadesinin maksimizasyonu, $\langle -c, x \rangle$ ifadesinin minimizasyonudur.
2. $\langle a_i, x \rangle \le b_i$ eşitsizliği, yeni bir $s_i \ge 0$ değişkeniyle $\langle a_i, x \rangle + s_i = b_i$ denklemine dönüşür.
3. $\langle a_i, x \rangle \ge b_i$ eşitsizliği, $s_i \ge 0$ ile $\langle a_i, x \rangle - s_i = b_i$ denklemine dönüşür.
4. İşaret kısıtı olmayan bir $x_j$ değişkeni, $x_j^+, x_j^- \ge 0$ olmak üzere $x_j = x_j^+ - x_j^-$ diye yazılır.

Adım 2 ve 3'teki yeni $s_i$ değişkenine **aylak değişken** (slack variable) denir. Kısıtın aktif olmaktan ne kadar uzak olduğunu ölçer ve maliyeti $0$'dır. Eski problemin bir olurlu noktası, yeni problemin aynı maliyetli bir olurlu noktasını verir ve tersi de geçerlidir. Adım 4'te yeni problemin bir noktası $x_j = x_j^+ - x_j^-$ verir, eski problemin bir noktası ise $x_j^+ = \max(x_j, 0)$ ve $x_j^- = \max(-x_j, 0)$ verir.

Diyet probleminde üç gereksinim $s_1, s_2, s_3$ aylak değişkenlerini alır ve standart biçimde $(x_1, x_2, s_1, s_2, s_3)$ olmak üzere $n = 5$ değişken vardır:
$$ A = \begin{pmatrix} 2 & 1 & -1 & 0 & 0 \\ 1 & 1 & 0 & -1 & 0 \\ 1 & 3 & 0 & 0 & -1 \end{pmatrix} , \qquad b = \begin{pmatrix} 4 \\ 3 \\ 6 \end{pmatrix} , \qquad c = (3, 2, 0, 0, 0) . $$ {#eq:lpsx-diet-standard}
Optimal diyet $(1, 2)$, $(1, 2, 0, 0, 1)$ olur: ilk iki gereksinim tam karşılanır, üçüncüsü ise $1$ birim fazlasıyla karşılanır.

Bundan sonra $A$'nın satırlarının doğrusal bağımsız olduğunu, dolayısıyla $A$'nın rankı $m$ ve $m \le n$ olduğunu varsayacağız. Bu bir kayıp değildir. $Ax = b$'nin bir çözümü varsa, diğer satırların bir bileşimi olan bir satır silinebilir ve çözüm kümesi değişmez. $Ax = b$'nin çözümü yoksa problemin olurlu noktası yoktur. @sec:lpsx-start, ulaştırma probleminde olduğu gibi, böyle satırları bulur ve siler.

## Dışbükey bir problem

Bir doğrusal program, @def:kkt-convex-problem anlamında dışbükey bir problemdir, çünkü doğrusal bir fonksiyon dışbükeydir ve olurlu küme bir çokyüzlüdür. Bu yüzden her yerel minimum noktası globaldir (@prop:kkt-local-global). Kısıtlar doğrusaldır, bu yüzden @sec:kkt-worked kısmındaki argümana göre KKT koşulları, hiçbir kısıt nitelemesi gerekmeden her minimum noktasında geçerlidir. Standart biçimde bu koşullar, şu özelliği taşıyan bir $y \in \mathbb{R}^m$ bulunduğunu söyler:
$$ c - A^{\mathsf T} y \ge 0 \quad \text{ve} \quad x_j (c - A^{\mathsf T} y)_j = 0 \ \text{şu değerlerin her biri için: } j . $$
Burada $y = -\nu$ olup $\nu$, $Ax - b = 0$ denklemlerinin çarpanlarıdır. $c - A^{\mathsf T} y$ ise $x \ge 0$ kısıtının çarpanlarından oluşan $\lambda$ vektörüdür. $y$ vektörü, Bölüm 4'teki @eq:ldual-lp-dual dualinin bir olurlu noktasıdır. @sec:lpsx-duality bu gerçekleri doğrusal programların diliyle yeniden ispatlar ve simpleks yöntemi $x$ ile $y$'yi birlikte hesaplar.

Doğrusal programlarda iki şey özeldir. Birincisi, optimal değer sonlu olduğunda ona her zaman ulaşılır (@thm:lpsx-fundamental), oysa $\inf_{x > 0} 1/x = 0$ değerine ulaşılmaz. İkincisi, bir optimal nokta her zaman sonlu sayıda nokta arasında, yani $P$'nin köşeleri arasında bulunabilir. Sonraki kısım ikisini de ispatlar.

::: check chk:lpsx-programs
“$x_1 + x_2 \le 2$ ve $x_1 - x_2 \ge -1$ altında, $x_2 \ge 0$ ve $x_1$ serbest olmak üzere $x_1 - x_2$'yi maksimize edin” problemini standart biçimde yazın. $A$, $b$ ve $c$ nelerdir?
:::

---
title: Çarpık küme ikilileri
source: content/D7-extremal-combinatorics/08-linear-algebra-method/08-ldim-skew-pairs.md
source_hash: "dc22181c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha zayıf bir koşul

$A_1, \dots, A_m$ büyüklüğü $a$ olan kümeler, $B_1, \dots, B_m$ de büyüklüğü $b$ olan kümeler olsun. D4, $A_i \cap B_j = \emptyset$ eşitliği ancak ve ancak $i = j$ ise sağlanıyorsa $m \le \binom{a+b}{a}$ olduğunu rastgele bir sıralamayla ispatlar (@thm:fmm-set-pairs). O ispat, bütün $i \ne j$ için $A_i \cap B_j \ne \emptyset$ olmasını gerektirir. Birçok kullanımda ikililer bir sıra içinde gelir ve bunu yalnızca $i < j$ için biliriz. Sınır yine de geçerli kalır mı?

Rastgele sıralama burada yardımcı olmaz ama doğrusal cebir olur. Sıradaki teoreme **çarpık küme ikilileri teoremi** (skew set-pairs theorem) denir. Bu teorem Lovász'ın çalışmasından çıkar [@lovasz1977] ve Frankl onu bu biçimde ispatlamıştır [@frankl1982].

::: theorem thm:ldim-skew-bollobas (Çarpık küme ikilileri)
$a, b \ge 0$ olsun ve $A_1, \dots, A_m$ ile $B_1, \dots, B_m$, bütün $i$ için $\lvert A_i \rvert = a$ ve $\lvert B_i \rvert = b$ olan sonlu kümeler olsun. Bütün $i$ için $A_i \cap B_i = \emptyset$ olduğunu ve bütün $i < j$ için $A_i \cap B_j \ne \emptyset$ olduğunu varsayalım. O zaman $m \le \binom{a+b}{a}$ olur.
:::

$i > j$ için $A_i \cap B_j$ hakkında hiçbir şey varsayılmaz. Sınıra ulaşılır: $[a + b]$ kümesinin bütün $a$ elemanlı alt kümelerini $A_i$ olarak, bunların tümleyenlerini de $B_i$ olarak alın.

İspat, her $x$ elemanına bir $w_x \in \mathbb{R}^{a+b}$ vektörü verir ve $A_i$ ile $B_j$ kümelerinin vektörlerini bir kare matriste bir araya koyar. $A_i$ ile $B_j$ kümelerinin ortak bir elemanı varsa iki satır eşittir ve determinant 0'dır. Bu kümeler ayrıksa sıfırdan farklı bir determinant isteriz. Bu yüzden, her $a + b$ tanesi bağımsız olan vektörlere ihtiyacımız var.

::: lemma lem:ldim-general-position (Genel konumdaki vektörler)
$r \ge 1$ olsun ve $t_1, \dots, t_N$ birbirinden farklı gerçek sayılar olsun. $w_i = (1, t_i, t_i^2, \dots, t_i^{r-1}) \in \mathbb{R}^r$ vektörleri şu özelliği taşır: bunların farklı indisli her $r$ tanesi doğrusal bağımsızdır.
:::

::: proof
Vektörlerin $r$ tanesini bir kare matrisin satırları olarak yazın. Matrisin sütunları bağımlıysa, hepsi birden 0 olmayan öyle $c_0, \dots, c_{r-1}$ sayıları vardır ki $t$'nin $r$ farklı değeri için $c_0 + c_1 t + \dots + c_{r-1} t^{r-1} = 0$ olur. Ama derecesi en çok $r - 1$ olan sıfırdan farklı bir polinomun en çok $r - 1$ kökü vardır. Demek ki sütunlar bağımsızdır, matrisin rankı $r$'dir ve @thm:row-rank-column-rank gereğince satırlar da bağımsızdır.
:::

::: proof {of=thm:ldim-skew-bollobas}
$a = 0$ ise bütün $A_i$ kümeleri boştur ve $A_i \cap B_j \ne \emptyset$ hiçbir zaman sağlanmaz. Bu yüzden $m \le 1 = \binom{b}{0}$ olur. $b = 0$ durumu da aynıdır. $a, b \ge 1$ ve $r = a + b$ olsun.

*Matrisler.* Bütün kümelerin birleşiminin elemanlarına birbirinden farklı gerçek sayılar verin. @lem:ldim-general-position gereğince bu, her $x$ elemanı için bir $w_x \in \mathbb{R}^r$ vektörü verir; öyle ki farklı elemanlara ait her $r$ vektör bağımsızdır. Elemanların bir sıralamasını sabit tutalım. $P_i$, satırları $x \in A_i$ için $w_x$ olan $a \times r$ matrisi, $Q_j$ de satırları $x \in B_j$ için $w_x$ olan $b \times r$ matrisi olsun. $D_{ij}$, üstte $P_i$, altta $Q_j$ bulunan $r \times r$ matrisin determinantı olsun.

$A_i \cap B_j \ne \emptyset$ ise iki satır eşittir ve $D_{ij} = 0$ olur. $A_i \cap B_j = \emptyset$ ise satırlar $r$ farklı elemana aittir, bu yüzden bağımsızdırlar ve $D_{ij} \ne 0$ olur. Demek ki bütün $i$ için $D_{ii} \ne 0$, $i < j$ için de $D_{ij} = 0$ olur. $m \times m$ türündeki $D = (D_{ij})$ matrisi üçgenseldir ve köşegeninde sıfır yoktur. @prop:triangular-det gereğince determinantı 0 değildir ve rankı $m$'dir.

*Rank küçüktür.* @thm:det-formula gereğince $D_{ij}$, $[r]$ kümesinin bütün $\sigma$ permütasyonları üzerinden bir toplamdır. Terimleri, ilk $a$ satırın kullandığı sütunların $I = \{ \sigma(1), \dots, \sigma(a) \}$ kümesine göre gruplayın. $I$'yi sabit tutalım. Bir $\sigma$ permütasyonu, ilk $a$ satırdan $I$ kümesine birebir örten bir fonksiyon ile son $b$ satırdan $[r] \setminus I$ kümesine birebir örten bir fonksiyondan oluşur. İşareti, yalnızca $I$'ye bağlı olan bir $\varepsilon_I$ işareti ile bu iki birebir örten fonksiyonun işaretlerinin çarpımıdır; burada sütunlar artan sırada alınır. Böylece kümesi $I$ olan terimlerin toplamı, $\varepsilon_I$ ile daha küçük iki determinantın çarpımının çarpımıdır:

$$ D_{ij} = \sum_{I} \varepsilon_I \, \det P_i[I] \, \det Q_j\bigl[ [r] \setminus I \bigr] . $$ {#eq:ldim-laplace}

Burada $I$, $[r]$ kümesinin $a$ elemanlı alt kümelerini dolaşır ve $P_i[I]$, $P_i$ matrisinin indisi $I$ içinde olan sütunlarından oluşan kare matristir. Şimdi, $[r]$ kümesinin her $a$ elemanlı $I$ alt kümesi için bir koordinatı olan iki vektör tanımlayalım: $u_i$ vektörünün elemanları $\varepsilon_I \det P_i[I]$, $z_j$ vektörünün elemanları $\det Q_j[[r] \setminus I]$ olsun. O zaman $D_{ij} = u_i \cdot z_j$ olur. Demek ki $D$, $m \times \binom{r}{a}$ türünde bir matris ile $\binom{r}{a} \times m$ türünde bir matrisin çarpımıdır ve rankı en çok $\binom{r}{a}$ olur. Buradan $m \le \binom{a+b}{a}$ elde ederiz.
:::

@eq:ldim-laplace formülü, bir determinantın ilk $a$ satırına göre Laplace açılımıdır. $a = 1$ için bu, ilk satıra göre bilinen açılımdır. İşareti $\varepsilon_I = (-1)^{\sum_{i \in I} i - a(a+1)/2}$ ile verilir ama ispatın buna ihtiyacı yoktur.

::: example ex:ldim-skew-small ($a = b = 1$ durumu)
$A_i = \{x_i\}$ ve $B_i = \{y_i\}$ olsun. Kural, $x_i \ne y_i$ olduğunu ve $i < j$ için $x_i = y_j$ olduğunu söyler. Sınır 2'dir ve $A_1 = \{1\}, B_1 = \{2\}, A_2 = \{2\}, B_2 = \{1\}$ bu sınıra ulaşır. Üç ikili için $x_1 = y_2 = y_3$ ve $x_2 = y_3$ olması gerekirdi, bu yüzden $x_2 = y_2$ olurdu; bu bir çelişkidir. İspatta $w_x = (1, t_x)$ ve $D_{ij} = t_{y_j} - t_{x_i}$ olur. Bu, düzlemdeki $u_i = (1, -t_{x_i})$ ve $z_j = (t_{y_j}, 1)$ vektörlerinin bir çarpımıdır.
:::

::: pitfall pit:ldim-skew-sizes (Sabit büyüklükler)
D4 içindeki teoremin, herhangi büyüklükteki kümeler için $1 / \binom{\lvert A_i \rvert + \lvert B_i \rvert}{\lvert A_i \rvert}$ terimlerinin toplamını içeren daha güçlü bir biçimi vardır (@eq:fmm-lym). Çarpık ikililer için bu toplam 1'den büyük olabilir. $A_1 = \{1\}$, $B_1 = \emptyset$, $A_2 = \emptyset$, $B_2 = \{1\}$ alın. İki ayrık ikili koşula uyar ve $A_1 \cap B_2 \ne \emptyset$ olur, ama toplam $1 + 1 = 2$'dir. Bu yüzden burada büyüklükler sabit olmalıdır.
:::

## Zayıf doygun çizgeler

$r \ge 3$ olsun ve $n$ köşeli bir $G$ çizgesiyle başlayın. İzin verilen bir adım, eksik bir ayrıtı, bu ayrıt $K_r$'nin bir kopyasını tamamlıyorsa ekler; yani yeni çizgede bu ayrıtı içeren ve daha önce orada olmayan bir $K_r$ bulunur. İzin verilen adımların bir sıralaması $K_n$'ye götürüyorsa $G$'ye *zayıf $K_r$-doygun* denir. Bu özelliği taşıyan bir çizgeye **zayıf doygun çizge** (weakly saturated graph) denir. Böyle bir çizgenin ayrıt sayısı ne kadar az olabilir? Ad ve soru Bollobás'tan gelir [@bollobas1968].

$r = 3$ için bir adım, ortak bir komşusu olan iki köşeyi birleştirir. O zaman $G$ bağlantılı olmalıdır ve her bağlantılı çizge işe yarar (@exr:ldim-weak-triangles). Demek ki en küçük ayrıt sayısı $n - 1$'dir ve ağaçlar bu sayıya ulaşır.

::: corollary cor:ldim-weak-saturation (Zayıf doygunluk)
$n \ge r \ge 3$ olsun. $n$ köşeli zayıf $K_r$-doygun bir çizgenin en küçük ayrıt sayısı $\binom{n}{2} - \binom{n-r+2}{2}$'dir.
:::

::: proof
*Alt sınır.* $G$, köşe kümesi $V$ olan zayıf $K_r$-doygun bir çizge olsun. $e_1, \dots, e_m$, eklendikleri sırayla eksik ayrıtlar olsun. $e_i$ eklendiğinde $K_r$'nin bir kopyasını tamamlar. $K^i \subseteq V$ bu kopyanın köşe kümesi olsun; böylece $\lvert K^i \rvert = r$ ve $e_i \subseteq K^i$ olur. Şunları tanımlayalım:

$$ A_i = e_i, \qquad B_i = V \setminus K^i . $$

O zaman $\lvert A_i \rvert = 2$, $\lvert B_i \rvert = n - r$ ve $A_i \cap B_i = \emptyset$ olur. $j > i$ için $e_i$ eklendiğinde $e_j$ ayrıtı henüz orada değildir. Bu yüzden $e_j$, $K^i$ üzerindeki kopyanın bir ayrıtı değildir ve $e_j \not\subseteq K^i$ olur. Demek ki bütün $j > i$ için $A_j \cap B_i \ne \emptyset$ olur.

Bu, ters çevrilmiş $m, m - 1, \dots, 1$ sırasındaki ikililer için @thm:ldim-skew-bollobas içindeki koşuldur. Bu yüzden $m \le \binom{2 + n - r}{2}$ olur ve $G$'nin en az $\binom n2 - \binom{n-r+2}{2}$ ayrıtı vardır.

*Bu sayıda ayrıtı olan bir çizge.* $r - 2$ köşeli bir $C$ kümesi seçin ve $G$'nin ayrıtları, en az bir ucu $C$ içinde olan bütün ayrıtlar olsun. Eksik ayrıtlar $V \setminus C$ içindeki ikililerdir ve bunların sayısı $\binom{n-r+2}{2}$'dir. Her eksik $xy$ ayrıtı, $C \cup \{x, y\}$ üzerinde bir $K_r$'yi hemen tamamlar. Demek ki $G$ zayıf $K_r$-doygundur.
:::

En küçük ayrıt sayısına sahip çizge yalnızca bu ispattaki çizge değildir. @fig:ldim-weak-saturation, $r = 4$ ve $n = 6$ için bir başkasını gösterir.

::: figure fig:ldim-weak-saturation {fig=d7-ldim-weak-saturation width=1}
6 köşeli, ispattakinden farklı, en küçük bir zayıf $K_4$-doygun çizge. Solda: $\lvert i - j \rvert \le 2$ ise $i$ ve $j$ köşeleri birleştirilir. 9 ayrıt ve 6 eksik ikili vardır. Sağda: izin verilen adımların bir sıralamasında eksik ayrıtlar, her adım için bir sayıyla birlikte. Örneğin adım 1, $14$ ayrıtını ekler ve $K_4$'ün $1, 2, 3, 4$ üzerindeki kopyasını tamamlar.
:::

::: example ex:ldim-weak-k4 ($K_4$ kopyaları)
$r = 4$ için en küçük ayrıt sayısı $\binom n2 - \binom{n-2}{2} = 2n - 3$'tür. $n = 4, 5, 6, 7$ için bu sayı $5, 7, 9, 11$'dir. $n = 4$ için çizge, bir ayrıtı çıkarılmış $K_4$'tür. @fig:ldim-weak-saturation içinde sıra önce $14, 25, 36$, sonra $15, 26$, sonra da $16$'dır. $15$ adımı, yeni $14$ ayrıtını içeren $1, 3, 4, 5$ üzerindeki kopyayı kullanır. $2n - 3$ sayısı aynı zamanda, düzlemde $n$ eklemli bir çerçeveyi rijit yapan çubukların sayısıdır. Bu bir rastlantı değildir: Kalai bu sonucu rijit çerçevelerle ispatlamıştır [@kalai1984].
:::

Alt sınırı teorem olmadan nasıl ispatlardınız? $r = 3$ için bir değişmez işe yarar: bileşenlerin sayısı bir adımda değişmez. Daha büyük $r$ için aynı ölçüde kısa bir değişmez bilmiyoruz. Determinantlar bütün adımları aynı anda izler.

::: check chk:ldim-skew-pairs
1. @cor:ldim-weak-saturation içinde $r = 5$ ve $n = 8$ için hangi $a$ ve $b$ değerlerini ve hangi sınırı elde ederiz?
2. @thm:ldim-skew-bollobas ispatında $A_i \cap B_i = \emptyset$ koşulunu nerede kullanırız?
3. 5 köşeli döngü zayıf $K_3$-doygun mudur? En küçük müdür?
:::

---
title: Olasılık uzaylarına bir bakış
source: content/P3-probability-theory/01-measure-foundations/02-pspace-recall.md
source_hash: "d4e47fe3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, @thm:rv-uniqueness şunu söylüyordu: doğru üzerindeki bir dağılım, dağılım fonksiyonuyla belirlenir. Fonksiyon yalnızca $(-\infty, x]$ yarı doğrularının olasılıklarını verir, dağılım ise bütün Borel kümelerinin olasılıklarını verir. Yarı doğrular neden yeterlidir? Küçük bir örnek, bunun bir gerekçeye ihtiyacı olduğunu gösterir.

::: example ex:pspace-two-sets (Bir olasılığı belirlemeyen iki küme)
$\Omega = \{1, 2, 3, 4\}$ olsun ve bütün alt kümeler olay olsun. $\mathbb{P}$ düzgün olasılık olsun. $\mathbb{Q}$ ise $1$ ve $4$ noktalarının her birine $\frac12$ kütle versin, $2$ ve $3$'e hiç kütle vermesin. $\{1, 2\}$ ve $\{1, 3\}$ kümeleri $\Omega$'nın bütün alt kümelerini üretir: kesişimleri $\{1\}$'dir ve tümleyenler ve birleşimlerle her noktayı elde ederiz. Yine de
$$ \mathbb{P}(\{1, 2\}) = \mathbb{Q}(\{1, 2\}) = \tfrac12 , \qquad \mathbb{P}(\{1, 3\}) = \mathbb{Q}(\{1, 3\}) = \tfrac12 , $$
iken $\mathbb{P}(\{1\}) = \frac14$ ve $\mathbb{Q}(\{1\}) = \frac12$'dir. İki olasılık, σ-cebiri üreten bir ailede aynıdır ve yine de farklıdır.
:::

$\{ \{1, 2\}, \{1, 3\} \}$ ailesi kesişim altında kapalı değildir ve yanlış giden şey budur. Yarı doğrular kesişim altında kapalıdır, çünkü $(-\infty, x] \cap (-\infty, y] = (-\infty, \min(x, y)]$. Bu kısım, N6'nın bu gözlemi bir ispata çeviren olgularını hatırlatır. Önce olasılık uzayının kendisini, sıfır olasılıklı olaylarıyla birlikte hatırlatır.

## Olasılık uzayları ve sıfır olasılıklı olaylar

Bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayı; bir $\Omega$ kümesinden, $\Omega$'nın alt kümelerinden oluşan bir $\mathcal{F}$ [[sigma-algebra|σ-cebirinden]] ve $\mathbb{P}(\Omega) = 1$ koşulunu sağlayan, sayılabilir toplamsal bir $\mathbb{P} \colon \mathcal{F} \to [0, 1]$ fonksiyonundan oluşur (P1, @def:probability-space). N6'nın diliyle bu, toplam kütlesi $1$ olan bir ölçü uzayıdır. N6'nın ölçü uzayları üzerindeki bütün sonuçları ona uygulanır ve cilt bu sonuçları adlarıyla kullanır.

$\mathbb{P}(N) = 0$ olan bir $N$ olayına *sıfır olasılıklı olay* denir. Sonuçların bir özelliğinin sağlanmadığı sonuçların kümesi bir sıfır olasılıklı olayın içinde kalıyorsa, bu özellik *hemen hemen kesin olarak* sağlanır; kısaca h.h.k. yazılır. Bu, N6'daki ve Lebesgue ölçüsü için N3'teki ([[almost-everywhere]]) “hemen hemen her yerde” kavramının olasılık diliyle söylenişidir. @ex:pspace-first-head-even örneğinde hemen hemen kesin olarak bir tura gelir: turasız tek sonuç hep sıfırlardan oluşan dizidir ve bu bir sıfır olasılıklı olaydır.

Tanım “bir sıfır olasılıklı olayın içinde kalır” der, “bir sıfır olasılıklı olaydır” demez. Bir özelliğin sağlanmadığı küme bir olay olmayabilir. Örneğin h.h.k. $X = Y$ olan iki rastgele değişken $X$ ve $Y$ alın ve $Y$'yi, bir sıfır olasılıklı olayın, kendisi olay olmayan bir alt kümesi üzerinde değiştirin. Yeni $Y$ ölçülebilir olmaktan çıkabilir. Tamlama bu sıkıntıyı giderir. $\mathcal{F}$'ye sıfır olasılıklı olayların bütün alt kümelerini ekler.

::: proposition prop:pspace-complete (Bir olasılık uzayının tamlaması)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı olsun ve $\mathcal{N}$ sıfır olasılıklı olayların alt kümelerinden oluşan aile olsun. $\bar{\mathcal{F}}$, $A \in \mathcal{F}$ ve $M \in \mathcal{N}$ olmak üzere $A \cup M$ kümelerinden oluşan aile olsun ve $\bar{\mathbb{P}}(A \cup M) = \mathbb{P}(A)$ alın. O zaman:

1. $\bar{\mathcal{F}}$, $\mathcal{F}$'yi ve $\mathcal{N}$'yi içeren bir σ-cebirdir;
2. $\bar{\mathbb{P}}$ iyi tanımlıdır ve $\bar{\mathcal{F}}$ üzerinde $\mathbb{P}$'yi genişleten bir olasılıktır;
3. her $\bar{\mathbb{P}}$-sıfır kümenin her alt kümesi $\bar{\mathcal{F}}$ içindedir ve $\bar{\mathbb{P}}$, $\bar{\mathcal{F}}$ üzerinde $\mathbb{P}$'yi genişleten tek olasılıktır.
:::

::: proof
Her $M \in \mathcal{N}$ sıfır olasılıklı bir $N$ olayının içinde yer alır. $A_k \cup M_k$ kümelerinin sayılabilir birleşimi $(\bigcup A_k) \cup (\bigcup M_k)$'dir ve $\bigcup M_k$, sıfır olasılıklı $\bigcup N_k$ olayının içinde kalır. $M \subseteq N$ iken tümleyen için şu eşitlik geçerlidir:
$$ (A \cup M)^c = (A^c \cap N^c) \cup (A^c \cap N \cap M^c) , $$
Burada $A^c \cap N^c \in \mathcal{F}$ ve $A^c \cap N \cap M^c \subseteq N$'dir. Bu, madde 1'i ispatlar.

$M \subseteq N$ ve $M' \subseteq N'$ olmak üzere $A \cup M = A' \cup M'$ ise $A$ ve $A'$ yalnızca $N \cup N'$ içinde farklıdır. Bu yüzden $|\mathbb{P}(A) - \mathbb{P}(A')| \le \mathbb{P}(N \cup N') = 0$ olur ve $\bar{\mathbb{P}}$ iyi tanımlıdır. $A_k \cup M_k$ kümeleri ayrıksa $A_k$ kümeleri de ayrıktır ve $\bar{\mathbb{P}}(\bigcup (A_k \cup M_k)) = \mathbb{P}(\bigcup A_k) = \sum \mathbb{P}(A_k)$ olur. Bu, madde 2'yi ispatlar.

$\bar{\mathbb{P}}$-sıfır bir $A \cup M$ kümesi için $\mathbb{P}(A) = 0$'dır, bu yüzden küme sıfır olasılıklı $A \cup N$ olayının içinde kalır ve alt kümeleri $\mathcal{N}$ içindedir. $\mathbb{P}$'nin her $\mathbb{Q}$ genişlemesi için $\mathbb{P}(A) \le \mathbb{Q}(A \cup M) \le \mathbb{P}(A \cup N) = \mathbb{P}(A)$ olur. Bu, madde 3'ü ispatlar.
:::

$[0, 1]$ aralığının Borel kümelerinin $\lambda$ altındaki tamlaması, Lebesgue ölçülebilir kümelerin σ-cebiridir. Bu σ-cebir çok daha büyüktür. [[cantor-set]] $K$ kümesinin ölçüsü $0$'dır ve $[0, 1]$ kadar noktası vardır, dolayısıyla $2^{\mathfrak{c}}$ alt kümesi vardır ve hepsi Lebesgue ölçülebilirdir. Borel kümelerinin sayısı yalnızca $\mathfrak{c}$'dir, bu yüzden $K$'nin alt kümelerinin çoğu Borel değildir. Cildin büyük bölümü tam olabilen ya da olmayabilen bir uzayda çalışır. Bir olay ile tamlamadaki karşılığı bir sıfır kümeyle farklı olduğundan sonuçlar değişmez. Bölüm 13 bir kez tam bir uzaya ihtiyaç duyar ve bunu orada belirtir.

## π-λ teoremi

$\Omega$'nın alt kümelerinden oluşan bir $\mathcal{P}$ ailesi, sonlu kesişimler altında kapalıysa ona *π-sistemi* denir. Bir $\mathcal{L}$ ailesi $\Omega$'yı içeriyorsa, $A \subseteq B$ olan iki kümesini içerdiğinde $B \setminus A$'yı da içeriyorsa ve kümelerinden oluşan her artan dizinin birleşimini içeriyorsa ona *λ-sistemi* ya da Dynkin sistemi denir. Bu iki sözcük N6, Kısım 2.5'teki sözcüklerdir ve N6'nın π-λ teoremi (@thm:salg-pi-lambda) onları birleştirir: bir λ-sistemi bir $\mathcal{P}$ π-sistemini içeriyorsa, $\mathcal{P}$'nin ürettiği $\sigma(\mathcal{P})$ σ-cebirini de içerir.

İki olasılık hemen bir λ-sistemi verir: üzerinde aynı değeri aldıkları olaylar. $B \setminus A$ ve artan birleşimler için kurallar, $\mathbb{P}(B \setminus A) = \mathbb{P}(B) - \mathbb{P}(A)$ kuralı ve olasılığın sürekliliğidir (P1, @thm:continuity-of-probability). Sonraki teoremin bütün ispatı budur. Bu teorem, N6, @thm:salg-uniqueness teoreminin cildin kullandığı biçimidir.

::: theorem thm:pspace-law-unique (Bir olasılık bir π-sistemi üzerinde belirlenir)
$\mu$ ve $\nu$, $(E, \mathcal{E})$ ölçülebilir uzayı üzerinde olasılıklar olsun ve $\mathcal{P}$, $\sigma(\mathcal{P}) = \mathcal{E}$ olan bir π-sistemi olsun. Her $A \in \mathcal{P}$ için $\mu(A) = \nu(A)$ ise $\mathcal{E}$ üzerinde $\mu = \nu$ olur. Özel olarak:

1. $\mathbb{R}$'nin Borel kümeleri üzerinde aynı dağılım fonksiyonuna sahip iki olasılık eşittir;
2. $\mathbb{R}^n$'nin Borel kümeleri üzerinde aynı ortak dağılım fonksiyonuna sahip iki olasılık eşittir;
3. $\{0, 1\}^{\mathbb{N}}$'nin çarpım σ-cebiri üzerinde silindir kümelerinde aynı değeri alan iki olasılık eşittir.
:::

::: proof
$\mathcal{L} = \{ A \in \mathcal{E} : \mu(A) = \nu(A) \}$ olsun. $\mathcal{L}$, $E$'yi içerir, çünkü ikisinin de kütlesi $1$'dir. $A \subseteq B$ kümeleri $\mathcal{L}$ içindeyse $\mu(B \setminus A) = \mu(B) - \mu(A) = \nu(B) - \nu(A) = \nu(B \setminus A)$ olur. $A_1 \subseteq A_2 \subseteq \cdots$ kümeleri $\mathcal{L}$ içindeyse süreklilikten $\mu(\bigcup A_k) = \lim \mu(A_k) = \lim \nu(A_k) = \nu(\bigcup A_k)$ olur. Böylece $\mathcal{L}$, $\mathcal{P}$'yi içeren bir λ-sistemidir ve π-λ teoremine göre $\sigma(\mathcal{P}) = \mathcal{E}$'yi içerir.

Madde 1 için, $(-\infty, x]$ yarı doğruları ve $\emptyset$ bir π-sistemi oluşturur. Bunlar $\mathbb{R}$'nin Borel kümelerini üretir: $(a, b] = (-\infty, b] \setminus (-\infty, a]$ elde edilir, $(a, b)$ açık aralığı $(a, b - \frac1k]$ kümelerinin birleşimidir ve her açık küme, uçları rasyonel olan açık aralıkların sayılabilir birleşimidir. Madde 2, $(-\infty, x_1] \times \cdots \times (-\infty, x_n]$ kümeleriyle aynıdır; bu kümeler her koordinatta daha küçük $x_i$ alınarak kesişim altında kapalıdır. Madde 3 için, @eq:pspace-cylinder içindeki silindirler ve $\emptyset$ bir π-sistemi oluşturur, çünkü iki silindir ayrıktır ya da biri ötekinin içindedir, ve tanım gereği çarpım σ-cebirini üretirler.
:::

İspat ölçülerin kütlesinin $1$ olduğunu kullanmaz, yalnızca ölçülerin sonlu olduğunu ve $E$ üzerinde aynı değeri aldığını kullanır. @exr:pspace-intervals, $(a, b]$ aralıklarıyla yazılan biçimi ister. Teorem, bir olasılığın çoğu zaman yalnızca küçük bir küme ailesi üzerinde verilmesinin nedenidir. Dağılım fonksiyonu, ortak dağılım fonksiyonu ve silindirlerin olasılıkları bu tür ailelerdir.

::: example ex:pspace-law-from-halflines (Yarı doğrularından bir dağılım)
$U$, $(0, 1)$ üzerinde düzgün olsun ve $X = -\ln U$ olsun. O zaman $x \ge 0$ için $\mathbb{P}(X \le x) = \mathbb{P}(U \ge e^{-x}) = 1 - e^{-x}$, $x < 0$ için $0$ olur. Bu, hızı $1$ olan üstel dağılımın dağılım fonksiyonudur. @thm:pspace-law-unique gereğince $X$'in dağılımı yalnızca yarı doğrular üzerinde değil, her Borel kümesi üzerinde üstel dağılımdır. Örneğin $\mathbb{P}(X \in \mathbb{Q}) = 0$'dır ve Cantor kümesi $K$ için $\mathbb{P}(X \in K) = \int_K e^{-x} \, dx$ olur, bu da $0$'dır. Bu kümelerin hiçbiri yarı doğru ya da sonlu sayıda aralığın birleşimi değildir ve teorem yine de olasılıklarını verir.
:::

::: pitfall pit:pspace-pi-system (Üreteç kesişim altında kapalı olmalıdır)
“$\mu$ ve $\nu$, σ-cebiri üreten bir ailede aynıdır” demek yeterli değildir; @ex:pspace-two-sets bunu gösterir. Ailenin bir π-sistemi olduğunu kontrol edin ya da ona sonlu kesişimlerini ekleyin. $\{1, 2\}$ ve $\{1, 3\}$ kümeleri için $\{1\}$'i eklemeliyiz. $\{1, 2\}$, $\{1, 3\}$ ve $\{1\}$ üzerinde $\mathbb{P}$ ile aynı olan olasılık $\mathbb{P}$'nin kendisidir.
:::

::: check chk:pspace-recall
1. $0 \le a \le b \le 1$ olmak üzere $[0, 1)$ içindeki $[a, b)$ aralıklarından oluşan ailenin bir π-sistemi olduğunu gösterin.
2. h.h.k. $X = Y$ ve h.h.k. $Y = Z$ olsun. h.h.k. $X = Z$ olduğunu gösterin.
3. $\{1, 2, 3, 4\}$ üzerinde, $\{1, 2\}$ ve $\{2, 3\}$ kümelerinde düzgün olasılıkla aynı olan, düzgün olasılıktan farklı bir olasılık bulun. Bu iki kümeyi bir π-sistemi yapmak için hangi küme eklenmelidir?
:::

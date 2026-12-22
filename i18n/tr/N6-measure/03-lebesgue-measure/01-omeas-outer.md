---
title: Dış ölçü
source: content/N6-measure/03-lebesgue-measure/01-omeas-outer.md
source_hash: "1d283852"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uçları $a \le b$ olan bir aralığın uzunluğu $\ell = b - a$'dır. Aralık açık, kapalı ya da yarı açık olabilir. Başka kümeler büyüklüklerini örtülerden alır, @fig:omeas-opening bunu gösteriyor. Kısım 3.1 ile 3.6 arası $\mathbb{R}$ içinde çalışır, @sec:omeas-rn ise $\mathbb{R}^n$'ye geçer.

## Aralıklarla örtüler

$E \subseteq \mathbb{R}$ kümesinin açık aralıklarla bir örtüsü, $E \subseteq \bigcup_k I_k$ olacak biçimde açık aralıklardan oluşan bir $I_1, I_2, \dots$ dizisidir. Uzunluğu $0$ olan boş $(a, a)$ aralığına izin veririz, bu yüzden sonlu bir liste de bir örtüdür.

::: definition def:omeas-lebesgue-outer (Lebesgue dış ölçüsü)
$E \subseteq \mathbb{R}$ kümesinin **Lebesgue dış ölçüsü** (Lebesgue outer measure) şu sayıdır:
$$ m^*(E) = \inf \Big\{ \sum_{k=1}^{\infty} \ell(I_k) : I_1, I_2, \dots \text{ açık aralıklar ve } E \subseteq \bigcup_{k=1}^{\infty} I_k \Big\}. $$ {#eq:omeas-outer}
Bu sayı $[0, \infty]$ içindedir ve $\mathbb{R}$'nin her alt kümesi için tanımlıdır.
:::

::: example ex:omeas-opening-set
@fig:omeas-opening içindeki $E$ kümesini alın: $[0.2, 0.5]$ aralığı, $n \ge 0$ için $p_n = 0.9 - 0.3 \cdot 2^{-n}$ noktaları ve bunların limiti $0.9$. $\delta > 0$ seçin. $[0.2, 0.5]$ aralığını $(0.2 - \delta, 0.5 + \delta)$ ile, $p_n$ noktasını uzunluğu $\delta 2^{-n}$ olan bir açık aralıkla, $0.9$ noktasını da uzunluğu $\delta$ olan bir açık aralıkla örtün. Toplam uzunluk şudur:
$$ 0.3 + 2\delta + \sum_{n=0}^{\infty} \delta 2^{-n} + \delta = 0.3 + 5\delta. $$
Yani her $\delta > 0$ için $m^*(E) \le 0.3 + 5\delta$ ve dolayısıyla $m^*(E) \le 0.3$. Aşağıdaki @thm:omeas-interval, $m^*([0.2, 0.5]) = 0.3$ olduğunu gösterir. $E$'nin her örtüsü $[0.2, 0.5]$'i de örttüğü için $m^*(E) = 0.3$ bulunur. Noktalar hiçbir şey eklemez.
:::

Aynı hile her nokta dizisi için işe yarar. @fig:omeas-rationals, Bölüm 1'deki gibi $[0, 1]$ aralığının rasyonel sayılarını paydalarına göre sıralar ve $n$-inci sayının çevresine uzunluğu $\varepsilon 2^{-n}$ olan bir aralık koyar.

::: figure fig:omeas-rationals {fig=n6-omeas-rationals width=0.85}
$[0, 1]$ aralığının ilk sekiz rasyonel sayısının çevresindeki açık aralıklar. $n$-inci satır, $r_n$ merkezli ve uzunluğu $\varepsilon/2^n$ olan aralıktır ve $\varepsilon = 1$ için çizilmiştir. Uzunluklar satırdan satıra yarıya iner, bu yüzden rasyonel sayılar ne kadar çok olursa olsun bütün aralıkların toplam uzunluğu $\varepsilon$'dur.
:::

::: proposition prop:omeas-countable-null
Her sayılabilir $E \subseteq \mathbb{R}$ kümesi için $m^*(E) = 0$'dır. Bir $E$ kümesi ancak ve ancak $m^*(E) = 0$ ise N3 anlamında (@def:leb-measure-zero) sıfır ölçülüdür.
:::

::: proof
$E$'yi $x_1, x_2, \dots$ olarak sıralayın ($E$ sonluysa liste sonludur). $\varepsilon > 0$ için $I_n = (x_n - \varepsilon 2^{-n-1}, x_n + \varepsilon 2^{-n-1})$ olsun. Bu aralıklar $E$'yi örter ve uzunlukları toplamı $\sum_n \varepsilon 2^{-n} = \varepsilon$ eder. Yani her $\varepsilon > 0$ için $m^*(E) \le \varepsilon$ ve $m^*(E) = 0$ olur.

N3, her $\varepsilon > 0$ için $E$'nin toplam uzunluğu $\varepsilon$'dan küçük olan açık aralıklarla bir örtüsü varsa $E$'nin sıfır ölçülü olduğunu söyler. Bu, @eq:omeas-outer içindeki infimumun $0$ olduğunu söylemekle tamamen aynıdır.
:::

Demek ki $\mathbb{Q}$, $\mathbb{R}$ içinde yoğun olduğu hâlde $m^*(\mathbb{Q}) = 0$'dır. Dış ölçü yoğunluğu görmez.

## Üç özellik

::: proposition prop:omeas-outer-properties
Lebesgue dış ölçüsü şu özelliklere sahiptir.

1. $m^*(\varnothing) = 0$.
2. $A \subseteq B$ ise $m^*(A) \le m^*(B)$.
3. Her $E_1, E_2, \dots$ küme dizisi için
$$ m^*\Big(\bigcup_{j=1}^{\infty} E_j\Big) \le \sum_{j=1}^{\infty} m^*(E_j). $$ {#eq:omeas-subadditive}
:::

::: proof
1. Boş aralık $\varnothing$'yi örter.
2. $B$'nin her örtüsü $A$'nın da örtüsüdür, bu yüzden $A$ için infimum daha geniş bir aile üzerinden alınır.
3. Bir $m^*(E_j) = \infty$ ise ispatlanacak bir şey yoktur. Değilse $\varepsilon > 0$ seçin. Her $j$ için $E_j$'nin, $\sum_k \ell(I_{j,k}) \le m^*(E_j) + \varepsilon 2^{-j}$ olan bir $I_{j,1}, I_{j,2}, \dots$ örtüsünü seçin. Bütün $I_{j,k}$ aralıkları birlikte $\bigcup_j E_j$'yi örten sayılabilir bir aile oluşturur. Onları tek bir dizi olarak sıralayın. Negatif olmayan terimlerin toplamı sıraya bağlı değildir, bu yüzden şunu buluruz:
$$ m^*\Big(\bigcup_j E_j\Big) \le \sum_j \sum_k \ell(I_{j,k}) \le \sum_j \big(m^*(E_j) + \varepsilon 2^{-j}\big) = \sum_j m^*(E_j) + \varepsilon. $$
$\varepsilon \to 0$ alın.
:::

Özelliklerin üçüncüsü sayılabilir alt toplamsallıktır. İspat, $\varepsilon$ hatasını her küme için bir tane olmak üzere $\varepsilon 2^{-j}$ parçalarına bölerek harcar ve bu kalıp sık sık geri gelir.

Örtüler kümeyle birlikte hareket eder. $I_k$, $E$'yi örtüyorsa $I_k + x$ aynı uzunluklarla $E + x = \{e + x : e \in E\}$ kümesini örter. $r \ne 0$ için $r I_k$ da $r E$'yi örter ve uzunluklar $|r|$ ile çarpılır. İki dönüşüm de geri alınabilir, dolayısıyla şu eşitlikler geçerlidir:
$$ m^*(E + x) = m^*(E), \qquad m^*(rE) = |r| \, m^*(E). $$ {#eq:omeas-translate}

## Bir aralığın dış ölçüsü

Dış ölçünün bir aralığa uzunluğunu verdiğini hâlâ kontrol etmemiz gerekir. Zor sınır, çok sayıda aralıktan oluşan hiçbir örtünün tek bir aralığı geçemeyeceğini söyler ve bunun için kompaktlığa ihtiyacımız vardır.

::: theorem thm:omeas-interval (Bir aralığın dış ölçüsü uzunluğudur)
Uçları $a \le b$ olan her $I$ aralığı için, açık, kapalı ya da yarı açık olsun, $m^*(I) = b - a$'dır. Her sınırsız aralığın dış ölçüsü $\infty$'dur.
:::

::: proof
Önce $I = [a, b]$ olsun. $(a - \varepsilon, b + \varepsilon)$ örtüsü her $\varepsilon > 0$ için $m^*([a, b]) \le b - a + 2\varepsilon$ verir.

Öbür sınır için $[a, b]$'yi örten açık aralıklar $I_1, I_2, \dots$ olsun. $\sum_k \ell(I_k) \ge b - a$ olduğunu gösteriyoruz. $[a, b]$ kompakttır, bu yüzden Heine ve Borel teoremine (@thm:heine-borel) göre $I_k$ aralıklarının sonlu tanesi onu zaten örter. Bu sonlu sayıdaki aralığın toplam uzunluğunun en az $b - a$ olduğunu göstermek yeter.

Bunlar arasından $a$'yı içeren bir $(a_1, b_1)$ aralığı seçin. $b_1 > b$ ise durun. Değilse $b_1 \in [a, b]$ olur, yani sonlu ailenin bir $(a_2, b_2)$ aralığı $b_1$'i içerir. O zaman $a_2 < b_1 < b_2$. $b_2 > b$ ise durun. Değilse $b_2$'yi içeren $(a_3, b_3)$ aralığını seçin ve böyle sürdürün. Sağ uçlar artar, $b_1 < b_2 < \cdots$, bu yüzden hiçbir aralık iki kez seçilmez ve süreç, ailedeki aralık sayısından fazla olmayan sayıda adımdan sonra, $b_N > b$ olan bir $(a_N, b_N)$ aralığında durur. Her $i$ için $a_{i+1} < b_i$ olduğundan şunu buluruz:
$$ \sum_{i=1}^{N} (b_i - a_i) = b_N - a_1 + \sum_{i=1}^{N-1} (b_i - a_{i+1}) > b_N - a_1 > b - a. $$
Seçilen aralıklar $I_k$ aralıklarından bazılarıdır, bu yüzden $\sum_k \ell(I_k) \ge b - a$. Bu, $m^*([a, b]) \ge b - a$ verir.

$I$, uçları $a < b$ olan herhangi bir sınırlı aralıksa, küçük $\varepsilon > 0$ için $[a + \varepsilon, b - \varepsilon] \subseteq I \subseteq [a, b]$ olur ve monotonluktan $b - a - 2\varepsilon \le m^*(I) \le b - a$ çıkar. Sınırsız bir aralık her $n$ için $[c, c + n]$ aralıklarını içerir, bu yüzden dış ölçüsü her $n$ için en az $n$'dir.
:::

N3 aynı sınırı @thm:leb-interval-not-null ile ispatladı. @eq:omeas-subadditive ile birlikte bu, $[0, 1]$ aralığındaki irrasyonel sayıların hiçbir aralık içermemesine karşın dış ölçüsünün $1$ olduğunu gösterir (@exr:omeas-rationals-cover).

## Dış ölçü toplamsal değildir

Bölüm 1, $V \subseteq [0, 1)$ olan bir Vitali kümesi kurdu. $q \in [-1, 1]$ rasyonel sayıları için $V + q$ ötelemeleri ikişer ikişer ayrıktır ve $[0, 1)$ ile $[-1, 2)$ arasında yer alır. $m^*$ bu kümeler üzerinde sayılabilir toplamsal olsaydı, @eq:omeas-translate eşitliğinden şu çıkardı:
$$ 1 \le \sum_{q} m^*(V + q) = \sum_q m^*(V) \le 3, $$
Bu imkânsızdır: bir sayının sayılabilir çoklukta kopyasının toplamı $0$ ya da $\infty$'dur. Bir sonraki kısım, $m^*$'ın toplamsal olduğu büyük bir küme ailesi bulur.

## Genel olarak dış ölçüler

Bir sonraki kısım yalnızca @prop:omeas-outer-properties içindeki üç özelliği kullanır. Bu yüzden onlara bir ad veriyoruz.

::: definition def:omeas-outer-measure (Dış ölçü)
Bir $X$ kümesi üzerinde **dış ölçü** (outer measure), $X$'in bütün alt kümelerinden $[0, \infty]$'a giden ve şu koşulları sağlayan bir $\mu^*$ fonksiyonudur: $\mu^*(\varnothing) = 0$, $A \subseteq B$ olduğunda $\mu^*(A) \le \mu^*(B)$ ve her $E_j$ alt küme dizisi için $\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j)$.
:::

::: example ex:omeas-outer-examples
1. Lebesgue dış ölçüsü $m^*$, $\mathbb{R}$ üzerinde bir dış ölçüdür.
2. $E$'ye nokta sayısını (ya da $\infty$) veren $\mu^*$ sayma fonksiyonu, her küme üzerinde bir dış ölçüdür.
3. En az iki noktalı bir $X$ kümesinde $\mu^*(\varnothing) = 0$ ve her boş olmayan $E$ için $\mu^*(E) = 1$ olsun. Bu bir dış ölçüdür: kümelerin birleşimi yalnızca hepsi boşsa boştur.
4. $\mathbb{R}$ üzerinde $E$ sayılabilirse $\mu^*(E) = 0$, değilse $\mu^*(E) = 1$ olsun. Sayılabilir kümelerin sayılabilir birleşimi sayılabilirdir, bu yüzden alt toplamsallık geçerlidir.
:::

$m^*$'ın inşası her örtü kümesi ailesi için işe yarar. $\mathcal{C}$, $X$'in alt kümelerinden oluşan ve $\varnothing$'yi içeren bir aile olsun ve $\rho(\varnothing) = 0$ olan bir $\rho : \mathcal{C} \to [0, \infty]$ verilsin. Her $E \subseteq X$ kümesinin $\mathcal{C}$ içindeki bir diziyle örtüldüğünü varsayın. Şunu tanımlayın:
$$ \mu^*(E) = \inf \Big\{ \sum_{k} \rho(C_k) : C_k \in \mathcal{C}, \ E \subseteq \bigcup_k C_k \Big\}. $$ {#eq:omeas-outer-from-cover}

::: proposition prop:omeas-outer-from-cover
@eq:omeas-outer-from-cover içindeki $\mu^*$ fonksiyonu $X$ üzerinde bir dış ölçüdür ve her $C \in \mathcal{C}$ için $\mu^*(C) \le \rho(C)$'dir.
:::

::: proof
@prop:omeas-outer-properties önermesinin ispatı yalnızca örtülerin birleştirilebildiğini ve her kümenin bir örtüsü olduğunu kullanır; $\ell$ yerine $\rho$ yazın. $C$ kümesi kendini örter, bu yüzden $\mu^*(C) \le \rho(C)$.
:::

Eşitsizlik kesin olabilir, çünkü daha küçük kümelerle yapılan örtüler kazanabilir. Uzunluk için @thm:omeas-interval eşitliği verir ve @sec:omeas-extension, $\rho$ üzerinde genel olarak eşitliği veren bir koşul bulur.

::: check chk:omeas-outer
1. Örtüleri kullanarak $m^*(\{1/n : n \ge 1\} \cup [2, 5]) = 3$ olduğunu gösterin.
2. @thm:omeas-interval teoreminin ispatı neden sonlu alt örtüye ihtiyaç duyar? Aralıklar zinciri sonsuz bir ailede nerede kopardı?
3. Sonlu $E \subseteq \mathbb{N}$ için $\mu^*(E) = 0$, sonsuz $E$ için $\mu^*(E) = 1$ olsun. $\mu^*$, $\mathbb{N}$ üzerinde bir dış ölçü müdür?
:::

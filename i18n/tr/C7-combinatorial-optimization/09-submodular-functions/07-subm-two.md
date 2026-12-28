---
title: "İki fonksiyon"
source: content/C7-combinatorial-optimization/09-submodular-functions/07-subm-two.md
source_hash: "77eecfa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki işçi $x_1$ ve $x_2$ kazanıyor. İki büro ücretleri denetliyor ve her birinin kendi sınırları var. Birinci büro 1 numaralı işçi için en çok 3'e, 2 numaralı işçi için en çok 2'ye ve ikisi için birlikte en çok 4'e izin veriyor. İkincisi en çok 1, 4 ve 4'e izin veriyor. İki büronun da kabul ettiği en büyük toplam ücret nedir?

1 numaralı işçi ikinci büro yüzünden en çok 1, 2 numaralı işçi birinci büro yüzünden en çok 2 alır. Demek ki toplam en çok 3'tür ve $x = (1, 2)$ buna ulaşır. İspat işçileri iki gruba böler ve her grup için bir büro kullanır. Alt modüler olan sınırların her zaman böyle bir ispatı vardır.

::: theorem thm:subm-polymatroid-intersection (Edmonds: iki alt modüler fonksiyon) {lean="none: Mathlib has no polymatroids; checked by the Go tests"}
$f_1$ ve $f_2$, sonlu bir $E$ kümesinin alt kümeleri üzerinde, $f_1(\emptyset) = f_2(\emptyset) = 0$ olan alt modüler fonksiyonlar olsun. O zaman
$$ \max \{x(E) : x \in P(f_1) \cap P(f_2)\} = \min_{S \subseteq E} \bigl( f_1(S) + f_2(E \setminus S) \bigr) . $$ {#eq:subm-two}
$f_1$ ve $f_2$'nin değerleri tam sayıysa bir $x$ tam sayı vektörü maksimuma ulaşır. $f_1$ ve $f_2$ monotonsa maksimuma bir $x \ge 0$, tam sayılı durumda ise tam sayılı bir $x \ge 0$ ulaşır.
:::

::: proof
$x \in P(f_1) \cap P(f_2)$ ve her $S$ için $x(E) = x(S) + x(E \setminus S) \le f_1(S) + f_2(E \setminus S)$'dir. Demek ki maksimum en çok minimum kadardır.

*Dual program.* $w$'nin elemanları $w_e \ge 0$ tam sayıları olsun. $P(f_1) \cap P(f_2)$ üzerinde, $x$'in elemanlarının işareti serbest olan $\max wx$ programını düşünün. Çözümleri vardır, çünkü elemanları yeterince küçük olan bir vektör bütün eşitsizlikleri sağlar. $\sum_e w_e f_1(\{e\})$ ile sınırlıdır. Dual programda, boş olmayan $S$ kümeleri için $y^1_S \ge 0$ ve $y^2_S \ge 0$ sayıları vardır. Her $e$ için, $e \in S$ olan bütün $y^1_S$ ve $y^2_S$'lerin toplamı $w_e$ olacak biçimde $\sum_S y^1_S f_1(S) + \sum_S y^2_S f_2(S)$'yi minimize eder.

*İki zincir.* $(y^1, y^2)$ optimal bir dual çözüm olsun ve $w^1_e = \sum_{S \ni e} y^1_S \ge 0$ koyun. $y^1_S$ sayıları, $P(f_1)$ üzerindeki $\max w^1 x$'in bir dual çözümüdür. Kısım 9.3 gereğince bu programın, yalnızca bir zincirin kümelerini kullanan optimal bir dual çözümü vardır. Her $e$'ye aynı $w^1_e$ toplamını verir ve değeri daha büyük değildir. Demek ki $y^1$'in yerine onu koyabiliriz. Aynısını $y^2$ ile yapın. Şimdi $y^1$ yalnızca bir $\mathcal{C}_1$ zincirinin kümelerini, $y^2$ de yalnızca bir $\mathcal{C}_2$ zincirinin kümelerini kullanır.

*Tam sayılar.* Yalnızca $\mathcal{C}_1$'deki kümeler ve $f_1$ için olan eşitsizlikler ile $\mathcal{C}_2$'deki kümeler ve $f_2$ için olanları tutun. Bu küçük programın dual programının optimal değeri aynıdır. Küçük programın satırları iki zincirin geliş vektörleridir, dolayısıyla matrisi tümüyle unimodülerdir (@ex:tuni-star-path, @thm:tuni-network). @cor:tuni-both-integer gereğince küçük dual programın tam sayılı bir optimal çözümü vardır. Öbür bütün kümeler için sıfırlarla birlikte, bütün dual program için optimaldir.

*$S$ kümesi.* $w = (1, \dots, 1)$ alın ve $(y^1, y^2)$, iki zincir üzerinde tam sayılı bir optimal çözüm olsun. Her $e$, sayısı pozitif olan tam olarak bir kümededir ve bu sayı 1'dir. Bir zincirin boş olmayan herhangi iki kümesinin ortak bir elemanı vardır. Demek ki her zincirde, sayısı 1 olan en çok bir küme vardır. $S$, $\mathcal{C}_1$'deki bu küme olsun; yoksa $S = \emptyset$ olsun. O zaman $\mathcal{C}_2$'deki küme $E \setminus S$'dir ya da böyle bir küme yoktur ve $S = E$'dir. Dual değer $f_1(S) + f_2(E \setminus S)$'dir. Dualite gereğince maksimum budur ve @eq:subm-two çıkar.

*Tam sayılı $x$.* $\max wx$'in sonlu olduğu her tam sayılı $w$ için tam sayılı bir optimal dual çözüm olduğunu ispatladık. (Bir $w_e < 0$ ise maksimum sonsuzdur.) Demek ki tam sayılı $f_1$ ve $f_2$ için bütün eşitsizliklerin sistemi tümüyle dual tam sayılıdır ve çokyüzlüsü @thm:pldy-tdi gereğince tam sayılıdır. O hâlde bir tam sayı noktası maksimuma ulaşır.

*Monoton fonksiyonlar.* $x$ maksimuma ulaşsın ve $x^+$'nın elemanları $\max(x_e, 0)$ olsun. Bir $S$ kümesi için $S'$, $x_e > 0$ olan $e \in S$'lerin kümesi olsun. O zaman $i = 1, 2$ için $x^+(S) = x(S') \le f_i(S') \le f_i(S)$'dir. Demek ki $x^+$'ya da izin verilir ve $x^+(E) \ge x(E)$'dir.
:::

$f_1$ ve $f_2$, $E$ üzerindeki iki matroidin rank fonksiyonları olsun. Tam sayılı ve monotondurlar. Demek ki tam sayılı bir $x \ge 0$ maksimuma ulaşır ve $x_e \le r_1(\{e\}) \le 1$'dir. O hâlde bir $I$ kümesi için $x = \chi^I$'dır. $S = I$ için eşitsizlik $\lvert I \rvert \le r_i(I)$ der, dolayısıyla $I$ iki matroidde de bağımsızdır. Tersine, her ortak bağımsız $I$ kümesi için $\chi^I$ iki çokyüzlüdedir, dolayısıyla yine @thm:mati-intersection elde ederiz. Üç fonksiyon için teorem yanlıştır, çünkü üç matroid için yanlıştır (@ex:mati-three-polytopes).

@eq:subm-two eşitliğinin sağ yanı bildiğimiz bir problemdir. $S \mapsto f_1(S) + f_2(E \setminus S)$ fonksiyonu alt modülerdir. Demek ki en küçük değer için bir yöntem, en iyi bölmeyi de bulur.

## İki fonksiyonun arasında bir doğru

C4'te bir hiperdüzlem iki dışbükey kümeyi ayırır. Demek ki dışbükey bir fonksiyon ile daha küçük olan içbükey bir fonksiyonun arasında afin bir fonksiyon vardır. Bunun kümeler üzerindeki fonksiyonlar için bir biçimi var mıdır?

::: theorem thm:subm-discrete-separation (Frank: ayrık ayırma) {lean="none: not in Mathlib; checked by the Go tests"}
Sonlu bir $E$ kümesinin alt kümeleri üzerinde $f$ alt modüler, $g$ süpermodüler bir fonksiyon olsun ve bütün $S$'ler için $g(S) \le f(S)$ olsun. O zaman şunu sağlayan bir $c$ sayısı ve bir $x \in \mathbb{R}^E$ vektörü vardır:
$$ g(S) \le c + x(S) \le f(S) \qquad \text{her küme için: } S \subseteq E . $$ {#eq:subm-separation}
$f$ ve $g$'nin değerleri tam sayıysa $c$ ve $x$ tam sayılı seçilebilir.
:::

Buna **ayrık ayırma teoremi** (discrete separation theorem) denir. “Ayrık” sözcüğü son cümleye işaret eder: ayıran fonksiyonun değerleri de tam sayıdır.

::: proof
$c = g(\emptyset)$ koyun ve $f(\emptyset)$ değerini $c$ olarak değiştirin. $f$'nin değeri büyümez ve $f$ alt modüler kalır. Gerçekten, @eq:subm-submodular eşitsizliğinin sol yanı büyümez. Sağ yanı yalnızca $S$ ya da $T$ boşsa değişir ve o zaman eşitlik vardır. Yeni $f$ için bir çözüm eskisi için de bir çözümdür. Şimdi iki fonksiyondan da $c$'yi çıkarın. Demek ki $f(\emptyset) = g(\emptyset) = 0$ olduğunu varsayabiliriz ve $g(S) \le x(S) \le f(S)$ olan bir $x$ ararız.

$h(S) = g(E) - g(E \setminus S)$ olsun. $h$ fonksiyonu alt modülerdir, çünkü $-g$ öyledir ve tümleyen birleşim ile kesişimin yerini değiştirir. Ayrıca $h(\emptyset) = 0$ ve $h(E) = g(E)$'dir. @thm:subm-polymatroid-intersection teoremini $f$ ve $h$'ye uygulayın. Her $S$ için
$$ f(S) + h(E \setminus S) = f(S) + g(E) - g(S) \ge g(E) , $$
ve $S = \emptyset$ için eşitlik vardır. Demek ki minimum $g(E)$'dir ve $x(E) = g(E)$ olan, bütün $S$'ler için $x(S) \le f(S)$ ve $x(S) \le h(S)$ koşullarını sağlayan bir $x$ vektörü vardır. $f$ ve $g$ tam sayılıysa o da tam sayılıdır. Son olarak
$$ x(S) = g(E) - x(E \setminus S) \ge g(E) - h(E \setminus S) = g(S) . $$
:::

::: example ex:subm-line (Tam sayılı bir doğru)
$E = \{1, 2\}$ olsun ve $\emptyset$, 1, 2, 12 için değerler $f$'de $0, 3, 2, 4$, $g$'de $0, 1, 0, 3$ olsun. O zaman $3 + 2 \ge 4 + 0$ olduğundan $f$ alt modülerdir ve $1 + 0 \le 3 + 0$ olduğundan $g$ süpermodülerdir. $c = 0$ ve şunlar gerekir:
$$ 1 \le x_1 \le 3, \qquad 0 \le x_2 \le 2, \qquad 3 \le x_1 + x_2 \le 4 . $$
Bu vektörler @fig:subm-separation içindeki dörtgeni oluşturur. Dörtgenin beş tam sayı noktası vardır: $(1, 2)$, $(2, 1)$, $(2, 2)$, $(3, 0)$ ve $(3, 1)$. $x = (2, 1)$ için $0, 2, 1, 3$ değerleri iki fonksiyonun arasındadır.
:::

::: figure fig:subm-separation {fig=c7-subm-separation}
(a) $f$'nin (kareler) ve $g$'nin (üçgenler) değerleriyle dört küme. Çizgi, $x = (2, 1)$ modüler fonksiyonunun değerlerini birleştirir. (b) Araya sığan bütün $x$ vektörleri. Büyük noktalar tam sayılıdır, işaretli olan $(2, 1)$'dir.
:::

::: pitfall pit:subm-separation-roles (Üstte alt modüler fonksiyon olmalıdır)
Bir alt modüler ve bir süpermodüler fonksiyondan oluşan her ikilinin arasına modüler bir fonksiyonun sığdığı doğru değildir. Üstte olan *süpermodüler* fonksiyonsa bu olmayabilir. $\emptyset$, 1, 2, 12, 3, 13, 23, 123 kümeleri için değerleri $0, 1, 0, 0, 1, 1, 1, 0$ olan alt modüler $f$'yi ve değerleri $1, 1, 0, 0, 1, 1, 1, 1$ olan süpermodüler $g$'yi alın. O zaman $f \le g$'dir. Modüler bir $m$ fonksiyonu için $m(\{1\}) + m(\{2, 3\})$ ve $m(\{2\}) + m(\{1, 3\})$ toplamları eşittir. Ama $f$ ilk toplamı en az 2, $g$ ise ikincisini en çok 1 yapar.
:::

Ayrık ayırma teoremi gereğince alt modüler fonksiyonları, kümeler üzerindeki fonksiyonlar arasında dışbükey fonksiyonlar gibi düşünebiliriz. Aynısını, alt modüler bir fonksiyonun dışbükey bir genişlemesinin olduğu Kısım 9.4'te gördük. Ama benzerliğin bir sınırı vardır. Dışbükey bir fonksiyonun bir küp üzerindeki en büyük değeri bir köşededir ve sonraki kısım onu bulmanın ne kadar zor olduğunu gösterir.

::: check chk:subm-two
1. $\emptyset$, 1, 2, 12 için $f_1$'in değerleri $0, 2, 2, 3$, $f_2$'ninkiler $0, 3, 1, 3$ olsun. $P(f_1) \cap P(f_2)$ üzerinde $x_1 + x_2$'nin maksimumunu bir ispatla birlikte bulun.
2. $f_1 = f_2 = f$ ise @eq:subm-two ne söyler?
3. @ex:subm-line içindeki $f$ ve $g$ için $x_1 = x_2$ olan bir ayıran fonksiyon bulun. Tam sayılı bir tane var mıdır?
4. @thm:subm-discrete-separation teoreminin ispatı, $f$'nin alt modüler olduğunu nerede, $g$'nin süpermodüler olduğunu nerede kullanır?
:::

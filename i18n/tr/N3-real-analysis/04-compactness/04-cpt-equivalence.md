---
title: Kompaktlığın üç biçimi aynıdır
source: content/N3-real-analysis/04-compactness/04-cpt-equivalence.md
source_hash: "e88d48a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık bir metrik uzayın $K$ kümesi için üç özelliğimiz var: kompakt olmak, dizisel kompakt olmak ve tam ve tümüyle sınırlı olmak. Bu kısım bunların aynı olduğunu ispatlar. Bir araç daha örtülerle dizileri birbirine bağlar: bir açık örtünün ne kadar yer bıraktığını ölçen bir sayı.

::: definition def:cpt-lebesgue-number (Lebesgue sayısı)
$\mathcal{U}$, bir metrik uzayın $K$ kümesinin bir açık örtüsü olsun. Her $x \in K$ için $B(x, \delta)$ yuvarı $\mathcal{U}$'nun bir üyesinin içinde kalıyorsa, $\delta > 0$ sayısına $\mathcal{U}$'nun bir **Lebesgue sayısı** (Lebesgue number) denir.
:::

::: lean def:cpt-lebesgue-number
:::

Her daha küçük pozitif sayı da bir Lebesgue sayısıdır. Bir örtünün Lebesgue sayısı olmak zorunda değildir. $(0, 1]$ aralığının $(1/n, 2)$ aralıklarıyla örtüsünün Lebesgue sayısı yoktur: $x < \delta$ olan bir $x$ noktası çevresindeki $B(x, \delta)$ yuvarı $0$'a yakın noktalar içerir ve hiçbir $U_n$ içinde kalmaz.

::: theorem thm:cpt-lebesgue-number (Lebesgue sayısı lemması)
$K$, bir $X$ metrik uzayının dizisel kompakt bir kümesi olsun. O zaman $K$'nin her açık örtüsünün bir Lebesgue sayısı vardır.
:::

::: proof
$\mathcal{U}$, $K$'nin Lebesgue sayısı olmayan bir açık örtüsü olsun. O zaman her $n$ için $1/n$ sayısı bir Lebesgue sayısı değildir, yani $B(x_n, 1/n)$ yuvarı $\mathcal{U}$'nun hiçbir üyesinin içinde kalmayan bir $x_n \in K$ noktası vardır. Bir $(x_{n_k})$ alt dizisi $K$'nin bir $x$ noktasına yakınsar. $\mathcal{U}$'nun $x \in U$ olan bir $U$ üyesini ve $B(x, r) \subseteq U$ olan bir $r > 0$ seçin.

$d(x_{n_k}, x) < r/2$ ve $1/n_k < r/2$ olacak biçimde $k$ seçin. $y \in B(x_{n_k}, 1/n_k)$ için üçgen eşitsizliği $d(y, x) < 1/n_k + r/2 < r$ verir. Yani $B(x_{n_k}, 1/n_k) \subseteq B(x, r) \subseteq U$ olur. Bu, $x_{n_k}$ seçimiyle çelişir.
:::

::: lean thm:cpt-lebesgue-number
:::

@fig:cpt-lebesgue-number, bir dikdörtgenin örtüsünün bir Lebesgue sayısını gösterir. Resmi çizen program, $K$'nin ince bir ızgarasındaki her $x$ noktası için $\max_i (r_i - |x - c_i|)$ sayısını hesaplar. Burada $U_i$, $c_i$ merkezli ve $r_i$ yarıçaplı disktir. $x$ çevresindeki bu yarıçaplı yuvar, en uygun diskin içinde kalır. Bu sayıların $K$ üzerindeki en küçüğü en büyük Lebesgue sayısıdır ve yaklaşık $0.14$'tür.

::: figure fig:cpt-lebesgue-number {fig=n3-cpt-lebesgue-number width=0.75}
Dört açık disk $U_1, \dots, U_4$ ile örtülmüş bir $K$ dikdörtgeni. Bu örtünün en büyük Lebesgue sayısı $\delta$, bir noktanın onu en iyi içeren diskin içindeki derinliğinin $K$ üzerindeki en küçük değeridir. Küçük çember, bu derinliğin en az olduğu $x$ noktası çevresindeki $B(x, \delta)$ yuvarıdır. Bu yuvar, renkli çizilen $U_2$'nin içinde kalır ve sınırına değer.
:::

## Ana teorem

::: theorem thm:cpt-sequential-equivalence (Kompaktlığın üç biçimi)
Bir $X$ metrik uzayının $K$ alt kümesi için aşağıdakiler denktir.

1. $K$ kompakttır.
2. $K$ dizisel kompakttır.
3. $K$, alt uzay metriğiyle tamdır ve tümüyle sınırlıdır.
:::

::: proof
*(1)'den (2) çıkar.* $(x_n)$, $K$'de bir dizi olsun ve hiçbir alt dizisinin $K$'nin bir noktasına yakınsamadığını varsayın. @lem:cpt-cluster gereğince her $y \in K$ noktasının, yalnızca sonlu sayıda $n$ için $x_n$'yi içeren bir $B(y, r_y)$ yuvarı vardır. Bu yuvarlar $K$'nin bir açık örtüsünü oluşturur. $B(y_1, r_1), \dots, B(y_m, r_m)$ yuvarlarından oluşan sonlu bir alt örtü toplamda yalnızca sonlu sayıda $n$ için $x_n$'yi içerir. Oysa her $x_n$ noktası $K$'dedir, yani bu yuvarlardan birindedir ve sonsuz sayıda $n$ indisi vardır. Bu bir çelişkidir.

*(2)'den (3) çıkar.* @prop:cpt-sequential-complete gereğince $K$ tamdır. $K$'nin tümüyle sınırlı olmadığını varsayın. @prop:cpt-net-inside gereğince, bir $\varepsilon > 0$ için $K$'nin noktalarından oluşan hiçbir sonlu küme $K$'nin $\varepsilon$-ağı değildir. O zaman @sec:cpt-totally-bounded kısmının sonundaki açgözlü seçim, $K$ içinde, terimlerinin ikişer ikişer uzaklıkları en az $\varepsilon$ olan bir dizi verir. Bu dizinin hiçbir alt dizisi Cauchy dizisi değildir, dolayısıyla hiçbiri yakınsamaz. Bu, (2) ile çelişir.

*(3)'ten (2) çıkar.* $(x_n)$, $K$'de bir dizi olsun. Yarıçapı $1$ olan sonlu sayıda yuvar $K$'yi örter. Bunlardan biri olan $B_1$, sonsuz bir $N_1$ indis kümesindeki her $n$ için $x_n$'yi içerir. Yarıçapı $\tfrac12$ olan sonlu sayıda yuvar $K$'yi örter. Bunlardan biri olan $B_2$, sonsuz bir $N_2 \subseteq N_1$ kümesindeki her $n$ için $x_n$'yi içerir. Böyle sürdürerek, $n \in N_k$ için $x_n \in B_k$ olacak biçimde, yarıçapı $1/k$ olan $B_k$ yuvarları ve $N_1 \supseteq N_2 \supseteq \cdots$ sonsuz kümeleri buluruz. $n_k \in N_k$ olacak biçimde $n_1 < n_2 < \cdots$ seçin. $j, k \ge m$ için $n_j$ ve $n_k$ ikisi de $N_m$'dedir, yani $x_{n_j}$ ve $x_{n_k}$ noktaları $B_m$'dedir ve $d(x_{n_j}, x_{n_k}) < 2/m$ olur. Böylece $(x_{n_k})$, $K$'de bir Cauchy dizisidir ve $K$ tam olduğu için $K$'de yakınsar.

*(2)'den (1) çıkar.* $\mathcal{U}$, $K$'nin bir açık örtüsü olsun. @thm:cpt-lebesgue-number gereğince örtünün bir $\delta$ Lebesgue sayısı vardır. Şimdiye kadar ispatladıklarımız ve @prop:cpt-net-inside gereğince, $K$'nin noktalarından oluşan sonlu bir $\{ s_1, \dots, s_m \}$ $\delta$-ağı vardır. Her $B(s_j, \delta)$ yuvarı, $\mathcal{U}$'nun bir $U_j$ üyesinin içinde kalır. Yuvarlar $K$'yi örttüğü için $U_1, \dots, U_m$ de örter.
:::

::: lean thm:cpt-sequential-equivalence
:::

(3)'ten (2)'nin çıktığının ispatı, N1'deki ikiye bölme yönteminin yeni bir biçimidir. Orada bir aralık yarıya bölünüyor ve sonsuz sayıda terim içeren yarısı tutuluyordu. Burada sonsuz sayıda terim içeren, yarıçapı $1/k$ olan bir yuvar tutulur. $\mathbb{R}$'nin tamlığının yerini $K$'nin tamlığı alır.

Tam bir $X$ uzayında bir alt küme, @thm:cmpl-closed-subspace gereğince ancak ve ancak kapalıysa tamdır. Bu, teoremin çoğu zaman kontrol edilmesi en kolay olan bir biçimini verir.

::: corollary cor:cpt-closed-totally-bounded (Tam bir uzayın kompakt kümeleri)
Tam bir metrik uzayda bir küme, ancak ve ancak kapalı ve tümüyle sınırlıysa kompakttır.
:::

::: lean cor:cpt-closed-totally-bounded
:::

Demek ki tam bir uzayda kompakt kümeler ile kapalı sınırlı kümeler arasındaki fark, yalnızca sınırlı ile tümüyle sınırlı arasındaki farktır. @sec:cpt-heine-borel bunu $\mathbb{R}^m$ ve $\ell^2$ içinde kullanır.

## Sonuçlar

Bu denklik, örtüler ile diziler arasında serbestçe geçmemizi sağlar. İşte üç sonuç. Her biri biçimlerden biriyle kolay, ötekilerle daha zordur.

::: proposition prop:cpt-separable (Kompakt uzaylar ayrılabilirdir)
Her kompakt metrik uzay $K$ ayrılabilirdir.
:::

::: proof
Teoreme göre $K$ tümüyle sınırlıdır. @prop:cpt-net-inside gereğince, her $n \ge 1$ için $K$'nin noktalarından oluşan sonlu bir $S_n$ $(1/n)$-ağı seçin. $D = \bigcup_n S_n$ birleşimi sayılabilirdir. $K$'nin her $B(x, r)$ yuvarı, $1/n < r$ için $S_n$'nin bir noktasını içerir, dolayısıyla $D$, $K$'de yoğundur.
:::

::: lean prop:cpt-separable
:::

Demek ki ayrılabilir olmayan bir uzay, örneğin @thm:mtop-linf-not-separable gereğince $\ell^\infty$, kompakt değildir. İkinci sonuç, Cantor kesişim teoreminin çaplara gerek duymayan bir biçimidir ve @sec:cpt-products kısmında ispatlanır.

Üçüncü sonuç uzaklıklarla ilgilidir. Boş olmayan kompakt bir $K$ kümesinde aralarındaki uzaklık $\operatorname{diam} K$ olan iki nokta vardır. $d(x_n, y_n) \to \operatorname{diam} K$ olacak biçimde $x_n, y_n \in K$ seçin; $K$ sınırlı olduğundan $\operatorname{diam} K$ sonludur. $x_n \to x$ olan bir alt diziye, sonra bunun $y_n \to y$ olan bir alt dizisine geçin. Üçgen eşitsizliğine göre $|d(x_n, y_n) - d(x, y)| \le d(x_n, x) + d(y_n, y)$ olur, dolayısıyla $d(x, y) = \operatorname{diam} K$ bulunur. Aynı biçimde, boş olmayan kompakt bir $K$ kümesi ve bir $p$ noktası için $K$'de $p$'ye en yakın bir nokta vardır. Bölüm 5, bu iki olguyu kompakt kümeler üzerindeki sürekli fonksiyonlarla ilgili bir teoremden çıkarır.

::: check chk:cpt-equivalence
1. $\mathbb{R}$'de $x_n = n$ dizisi için, (1)'den (2)'nin çıktığının ispatındaki hangi adım bozulur? İspatın kurduğu açık örtüyü bulun.
2. $[0, 1]$ içinde açık olan $[0, \tfrac23)$ ve $(\tfrac13, 1]$ aralıklarıyla $[0, 1]$ aralığının örtüsü için bir Lebesgue sayısı bulun.
3. Tam ve sınırlı ama kompakt olmayan bir metrik uzay ile tümüyle sınırlı ama kompakt olmayan bir metrik uzay verin.
:::

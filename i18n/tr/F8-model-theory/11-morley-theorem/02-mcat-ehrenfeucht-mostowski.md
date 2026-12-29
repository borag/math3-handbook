---
title: "Dizilerden modeller"
source: content/F8-model-theory/11-morley-theorem/02-mcat-ehrenfeucht-mostowski.md
source_hash: "d1fcae7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, her $I$ doğrusal sıralaması için, bir elemanter genişlemede bir ayırt edilemez dizi buldu (@thm:cpct-indiscernibles). Dizinin çevresindeki genişleme büyük olabilir ve bilinen bir biçimi olmayabilir. Bu kısımda onu, dizinin ürettiği parçaya indiririz. Bu parça ancak dilde yeterince fonksiyon varsa bir modeldir, bu yüzden önce fonksiyonlar ekleriz.

## Tanıklar için fonksiyonlar

Bir $\varphi(x, y)$ formülü için bir Skolem fonksiyonu, tanığı olan her $x$ için bir $y$ tanığı seçer (@def:lsk-skolem-function). $\mathcal{L}$'nin bütün formülleri için böyle fonksiyonlar eklersek yeni formüller ortaya çıkar ve bunlar da fonksiyonlara ihtiyaç duyar. Bu yüzden adımı $\omega$ kez yineleriz.

::: definition def:mcat-skolem-expansion (Skolem zenginleştirmesi)
$\mathcal{L}$ bir dil olsun. $\mathcal{L}_0 = \mathcal{L}$ olsun. $\mathcal{L}_{n+1}$ dili, her $\varphi(x_1, \dots, x_k, y)$ $\mathcal{L}_n$-formülü için $k$ değişkenli yeni bir $f_\varphi$ fonksiyon sembolüyle birlikte $\mathcal{L}_n$'dir. $k = 0$ için bu yeni bir sabittir. $\mathcal{L}^{\mathrm{Sk}}$, $\mathcal{L}_n$ dillerinin birleşimi olsun.

Bir $\mathcal{L}$-yapısı olan $\mathfrak{M}$'nin bir **Skolem zenginleştirmesi** (Skolem expansion), $\mathfrak{M}$'nin $\mathcal{L}^{\mathrm{Sk}}$ diline,
$$ \forall x \, \bigl( \exists y \, \varphi(x, y) \to \varphi(x, f_\varphi(x)) \bigr) $$
*Skolem aksiyomunu* her $\varphi(x, y)$ $\mathcal{L}^{\mathrm{Sk}}$-formülü için sağlayan bir $\mathfrak{M}^*$ zenginleştirmesidir.
:::

$\mathcal{L}^{\mathrm{Sk}}$'nin her formülünde sonlu sayıda sembol vardır, dolayısıyla formül bir $\mathcal{L}_n$'nin formülüdür ve fonksiyonu $\mathcal{L}_{n+1}$ içindedir. Bir $\mathcal{L}^{\mathrm{Sk}}$-yapısının bir $X$ alt kümesi için $\langle X \rangle$, $X$'in ürettiği alt yapıdır. Elemanları, $\mathcal{L}^{\mathrm{Sk}}$'nin $t$ terimlerinin $X$ içindeki $a$ sıralılarındaki $t(a)$ değerleridir. Hiçbir zaman boş değildir, çünkü $\mathcal{L}^{\mathrm{Sk}}$'de sabitler vardır.

::: lemma lem:mcat-skolem-hull (Üretilen alt yapılar elemanterdir)

1. $\lvert \mathcal{L}^{\mathrm{Sk}} \rvert = \lvert \mathcal{L} \rvert$ olur ve her $\mathcal{L}$-yapısının bir Skolem zenginleştirmesi vardır.
2. $\mathfrak{M}^*$ Skolem aksiyomlarını sağlasın ve $X \subseteq M$ olsun. O zaman $\langle X \rangle \preccurlyeq \mathfrak{M}^*$ ve $\lvert \langle X \rangle \rvert \leq \lvert X \rvert + \lvert \mathcal{L} \rvert$ olur.
:::

::: proof
1. $\mathcal{L}_{n+1}$'de her $\mathcal{L}_n$-formülü için bir yeni sembol vardır, dolayısıyla $\lvert \mathcal{L}_{n+1} \rvert = \lvert \mathcal{L}_n \rvert$ olur. Büyüklüğü $\lvert \mathcal{L} \rvert \geq \aleph_0$ olan sayılabilir sayıda dilin birleşiminin büyüklüğü $\lvert \mathcal{L} \rvert$'dir. $\mathfrak{M}$ verilmiş olsun. $\mathcal{L}_n$'nin sembolleri yorumlanmışsa, her $\varphi(x, y)$ $\mathcal{L}_n$-formülü ve her $a$ için, varsa bir $f_\varphi(a)$ tanığı, yoksa $M$'nin herhangi bir elemanını seçin. Bu, $\mathcal{L}_{n+1}$'in sembollerini yorumlar.
2. Tarski ile Vaught'un testini (@thm:lsk-tarski-vaught) kullanırız. $a$, $\langle X \rangle$ içinde $\mathfrak{M}^* \models \exists y \, \varphi(a, y)$ olan bir sıralı olsun. O zaman Skolem aksiyomu gereğince $f_\varphi(a)$ bir tanıktır ve $\langle X \rangle$ içindedir. Büyüklük için: $\lvert \mathcal{L} \rvert$ terim ve $X$ içinde en çok $\lvert X \rvert + \aleph_0$ sonlu sıralı vardır.
:::

Yeni fonksiyonlar seçilir, tanımlanmaz. Yeni kümeleri tanımlanabilir yapabilirler (@exr:mcat-skolem-rationals), dolayısıyla bir Skolem zenginleştirmesi $\mathfrak{M}$'nin iyi özelliklerini yitirebilir. Onu yalnızca bir araç olarak kullanırız. İki sıralının bir küme üzerindeki $\mathcal{L}^{\mathrm{Sk}}$-tipleri aynıysa o küme üzerindeki $\mathcal{L}$-tipleri de aynıdır. Demek ki $\mathcal{L}^{\mathrm{Sk}}$-tiplerinin sayısı için bir üst sınır, $\mathcal{L}$-tiplerinin sayısı için de bir üst sınırdır.

## Bir sıralama üzerindeki model

::: definition def:mcat-em-model (Ehrenfeucht-Mostowski modeli)
$I$ bir doğrusal sıralama, $\mathfrak{N}^*$ da Skolem aksiyomlarını sağlayan bir $\mathcal{L}^{\mathrm{Sk}}$-yapısı olsun. $\mathfrak{N}^*$ içinde $\mathcal{L}^{\mathrm{Sk}}$ dili için ayırt edilemez olan, birbirinden farklı elemanlardan oluşan bir $(a_i)_{i \in I}$ dizisi için $N = \langle a_i : i \in I \rangle$ ise $\mathfrak{N}^*$'ye *$I$ üzerinde* bir **Ehrenfeucht-Mostowski modeli** (Ehrenfeucht-Mostowski model) deriz. Aynı adı $\mathcal{L}$'ye olan $\mathfrak{N}$ indirgemesi için de kullanırız.
:::

::: theorem thm:mcat-ehrenfeucht-mostowski (Ehrenfeucht ve Mostowski)
$T$, sonsuz bir modeli olan bir $\mathcal{L}$-cümleleri kümesi ve $I$ bir doğrusal sıralama olsun.

1. $\mathfrak{N}^* \models T$ olan, $I$ üzerinde bir $\mathfrak{N}^*$ Ehrenfeucht-Mostowski modeli vardır.
2. $\lvert N \rvert \leq \lvert I \rvert + \lvert \mathcal{L} \rvert$. $\lvert I \rvert \geq \lvert \mathcal{L} \rvert$ ise $\lvert N \rvert = \lvert I \rvert$ olur.
3. $I$ sıralamasının her $\sigma$ otomorfizması, $\mathfrak{N}^*$'nin her $i \in I$ için $a_i$'yi $a_{\sigma(i)}$'ye götüren tam olarak bir otomorfizmasına genişler.
:::

::: proof
1. $\mathfrak{M}$, $T$'nin $\mathfrak{M}^*$ Skolem zenginleştirmesi olan sonsuz bir modeli olsun ve $b_0, b_1, b_2, \dots$, $M$'nin birbirinden farklı elemanları olsun. $\mathcal{L}^{\mathrm{Sk}}$ dili ve boş parametre kümesi için @thm:cpct-indiscernibles gereğince $\mathfrak{M}^*$'nin bir $\mathfrak{N}_1^*$ elemanter genişlemesi ve onun içinde bir $(a_i)_{i \in I}$ ayırt edilemez dizisi vardır. $x_1 \neq x_2$ formülü bütün $m < n$ için $(b_m, b_n)$ hakkında doğrudur, dolayısıyla bütün $i < j$ için $(a_i, a_j)$ hakkında doğrudur. Dolayısıyla $a_i$'ler birbirinden farklıdır. $N = \langle a_i : i \in I \rangle$ olsun. @lem:mcat-skolem-hull gereğince $\mathfrak{N}^* \preccurlyeq \mathfrak{N}_1^*$ olur. Demek ki $\mathfrak{N}^*$, $T$'yi ve Skolem aksiyomlarını sağlar ve dizi $\mathfrak{N}^*$ içinde ayırt edilemezdir.
2. Birinci sınır lemmanın 2. maddesidir. $a_i$'ler birbirinden farklıdır, dolayısıyla $\lvert N \rvert \geq \lvert I \rvert$ olur.
3. $N$'nin her elemanı, $i_1 < \dots < i_n$ olmak üzere $t(a_{i_1}, \dots, a_{i_n})$ biçimindedir. Onu $t(a_{\sigma(i_1)}, \dots, a_{\sigma(i_n)})$'ye götürün. $\psi$ bir formül olsun ve sonlu sayıda indis üzerinde terimler alın. Etkisiz değişkenler ekledikten sonra bütün terimler aynı $i_1 < \dots < i_n$ artan sıralısını kullanır. O zaman $\sigma(i_1) < \dots < \sigma(i_n)$ olur ve ayırt edilemezlik, $\psi$'nin $a_{i_k}$'lerdeki değerler hakkında ancak ve ancak $a_{\sigma(i_k)}$'lerdeki değerler hakkında doğruysa doğru olduğunu söyler. Bu, $y_1 = y_2$ formülü için dönüşümün iyi tanımlı ve birebir olduğunu gösterir. Öbür formüller için, dönüşümün bütün formüllerin doğruluğunu koruduğunu gösterir. $\sigma$ örten olduğundan dönüşüm örtendir. $a_i$'lerdeki değerleri verilmiş olan bir otomorfizma, terimlerin bütün değerlerinde belirlenmiştir.
:::

::: example ex:mcat-dense-terms (Yoğun bir sıralamadaki bir dizi üzerinde terimler)
$(\mathbb{Q}, <)$ içinde $\varphi(x_1, x_2, y) = (x_1 < y \wedge y < x_2)$ formülünü alın. $x_1 < x_2$ için Skolem fonksiyonu $f(x_1, x_2) = (x_1 + x_2)/2$ orta noktası olsun. Öbür bütün seçimler serbesttir. $b_n = 3^n$ dizisiyle başlayın. $m < k < n$ için şunlar geçerlidir:
$$ 3^k \leq 3^{n-1} < \tfrac{1}{2} \cdot 3^n < \tfrac{1}{2} (3^m + 3^n) < 3^n \quad\text{ve}\quad \tfrac{1}{2} (3^m + 3^n) < \tfrac{1}{2} (3^k + 3^n) . $$
Demek ki $x_2 < f(x_1, x_3) < x_3$ ve $f(x_1, x_3) < f(x_2, x_3)$ formülleri bütün $m < k < n$ için $(b_m, b_k, b_n)$ hakkında doğrudur. @thm:cpct-indiscernibles gereğince $I$ içindeki bütün $i < k < j$ için $(a_i, a_k, a_j)$ hakkında doğrudurlar. Demek ki $i < j$ olan yeni $f(a_i, a_j)$ noktaları $a_j$'nin hemen önünde, $k < j$ olan bütün $a_k$'lerin üstünde ve $i$ sayılarının sırasında bulunur. @fig:mcat-skolem dizinin dört üyesini gösterir. $I = \mathbb{Z}$ için $i \mapsto i + 1$ kaydırması bir otomorfizmaya genişler ve bu otomorfizma $f(a_i, a_j)$'yi $f(a_{i+1}, a_{j+1})$'e götürür.
:::

::: figure fig:mcat-skolem {fig=f8-mcat-skolem width=0.95}
Örnekteki dizinin dört üyesi ve $f$'nin bunların ikililerindeki altı değeri. Doğru üzerindeki yerler, on noktanın uzaklıklarını değil sırasını gösterir. Her terim iki argümanına bağlanmıştır. $\mathcal{L}^{\mathrm{Sk}}$'nin öbür terimleri gösterilmemiştir.
:::

## Bir iyi sıralama üzerinde az tip

Şimdi sıralama bir iyi sıralama olsun. O zaman sayılabilir bir parçasının yalnızca sayılabilir sayıda kesimi vardır ve bu, tiplerin sayısını sınırlar.

::: theorem thm:mcat-few-types (Az tip)
$\mathcal{L}$ sayılabilir, $W$ bir iyi sıralama ve $\mathfrak{N}$, $W$ üzerinde bir Ehrenfeucht-Mostowski modeli olsun. $A \subseteq N$ sayılabilir ve $n \geq 1$ olsun. O zaman $N^n$ içindeki sıralıların $A$ üzerinde, $\mathcal{L}^{\mathrm{Sk}}$ dilinde ve dolayısıyla $\mathcal{L}$ dilinde de, yalnızca sayılabilir sayıda farklı tipi vardır.
:::

::: proof
$A$'nın her elemanı, bir terimin sonlu sayıda $a_w$'deki değeridir. Demek ki $A \subseteq B = \langle a_x : x \in X \rangle$ olan sayılabilir bir $X \subseteq W$ kümesi vardır. $B$ üzerindeki tipleri saymak yeter.

Her $c \in N^n$; $t_1, \dots, t_n$ terimler ve $W$ içindeki bir $j_1 < \dots < j_m$ için $a_j = (a_{j_1}, \dots, a_{j_m})$ olmak üzere $c = (t_1(a_j), \dots, t_n(a_j))$ biçimindedir. $j_k$'nin $X$'e göre yerini şu verilerle betimleriz. En az bir $x \in X$ için $x \geq j_k$ ise böyle en küçük $x$'i verir ve $x = j_k$ mi yoksa $x > j_k$ mi olduğunu söyleriz. Böyle bir $x$ yoksa $\infty$ yazarız. $W$ bir iyi sıralama olduğundan en küçük eleman vardır.

*Veriler tipi belirler.* $j' = (j'_1 < \dots < j'_m)$'nün verileri $j$'ninkilerle aynı olsun. $x \in X$ olsun. $j_k < x$, $j_k = x$ ya da $j_k > x$ olduğuna veriler karar verir. Demek ki $j'_k$ ile $x$ arasında aynı bağıntı geçerlidir. $e$, $B$ içinde sonlu bir sıralı olsun. $x_1, \dots, x_r \in X$ olmak üzere, terimlerin $a_{x_1}, \dots, a_{x_r}$'deki değerlerinden oluşur. $j, x_1, \dots, x_r$ indisleri ile $j', x_1, \dots, x_r$ indislerinin sıra örüntüsü aynıdır. Ayırt edilemezlik gereğince bir formül, ancak ve ancak $(a_{j'}, a_{x_1}, \dots, a_{x_r})$ hakkında doğruysa $(a_j, a_{x_1}, \dots, a_{x_r})$ hakkında doğrudur. Demek ki $c$ ve $c' = (t_1(a_{j'}), \dots, t_n(a_{j'}))$, $e$ parametreli aynı formülleri sağlar. Dolayısıyla $B$ üzerindeki tipleri aynıdır.

*Sayılabilir sayıda veri vardır.* $\mathcal{L}^{\mathrm{Sk}}$ dili sayılabilirdir, dolayısıyla sayılabilir sayıda sonlu terim listesi ve sayılabilir sayıda $m$ vardır. Her $j_k$'nin olabilecek en çok $2 \lvert X \rvert + 1$ yeri vardır ve bu sayılabilirdir. Demek ki $B$ üzerindeki tiplerin sayısı sayılabilirdir.
:::

@fig:mcat-few-types verileri aynı olan iki sıralı gösterir.

::: figure fig:mcat-few-types {fig=f8-mcat-few-types width=0.95}
Bir iyi sıralamanın art arda gelen on dört elemanı ve bunların arasında $X$'in üç elemanı. $j$ ve $j'$ sıralılarının $X$'e göre yerleri aynıdır: birinci bileşen $x_1$'in altında ve $x_0$'ın üstündedir, ikincisi $x_1$'e eşittir, üçüncüsü de $X$'in bütün elemanlarının üstündedir. Resim sıralamanın geri kalanını göstermez.
:::

$x_1$ elemanı, altındaki boşluğa adını verir. İyi sıralama olmayan bir sıralamada bir boşluğun bu türden bir adı olmayabilir. Sayılabilir $\mathbb{Q}$ kümesinin $\mathbb{R}$ içinde $2^{\aleph_0}$ kesimi vardır ve o zaman $2^{\aleph_0}$ tip olabilir (@exr:mcat-continuum-types).

::: check chk:mcat-ehrenfeucht-mostowski

1. Skolem fonksiyonlarını yalnızca $\mathcal{L}$'nin formülleri için eklediğimizi ve bu adımdan sonra durduğumuzu varsayalım. $\langle X \rangle$ hangi formüller için hâlâ bir elemanter alt yapıdır ve bu nerede bozulabilir?
2. $\mathcal{L}$ sayılabilirse $\omega_1$ ordinali üzerinde bir Ehrenfeucht-Mostowski modeli ne kadar büyüktür?
3. $W = \omega_1$ ve $X = \{0, 1, 2, \dots\}$, yani sonlu ordinallerin kümesi, olsun. $W$'nin bir elemanının $X$'e göre kaç yeri olabilir?
4. @thm:mcat-few-types ispatı $W$'nin bir iyi sıralama olduğunu nerede kullanır?
:::

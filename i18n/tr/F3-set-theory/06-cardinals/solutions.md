---
title: Çözümler
source: content/F3-set-theory/06-cardinals/solutions.md
source_hash: "ec5175a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:crd-cardinals
1. Kardinaller $7$ ve $\omega$'dır. $\omega + 7$, $\omega \cdot 2$ ve $\omega^\omega$ ordinalleri sayılabilirdir ve $\omega$'dan büyüktür, bu yüzden her biri daha küçük olan $\omega$ ordinaliyle eşgüçlüdür.
2. $|\omega^2 + 3| = \aleph_0$, çünkü $\omega^2 + 3$ sayılabilir ve sonsuzdur. $|\{0, 2, 4, 6\}| = 4$.
3. $\omega \cdot 2$'nin elemanları, $n < \omega$ için $n$ ve $\omega + n$ sayılarıdır. $n$'yi $2n$'ye, $\omega + n$'yi $2n + 1$'e gönderin.
:::

::: answer chk:crd-hartogs
1. $h(\{a, b, c\}) = 4$, çünkü $0, 1, 2, 3$ içine bire bir gider, $4$ gitmez. $\omega + 5$ kümesi sayılabilirdir, bu yüzden içine bire bir giden ordinaller sayılabilir olanlardır ve $h(\omega + 5) = \omega_1$.
2. Bu bir ordinaller kümesidir ve aşağı doğru kapalıdır, bu yüzden geçişkendir. Ordinallerden oluşan geçişken bir küme, @def:wo-ordinal gereğince bir ordinaldir.
3. Hayır: $\omega_\omega$, $\omega_n$ ordinallerinin supremumudur ve her $\omega_n$'nin $\omega_\omega$'dan küçük bir ardıl kardinali $\omega_{n + 1}$ vardır. Evet: bu sonsuz bir kardinaldir, dolayısıyla @prop:crd-initial-limit gereğince bir limit ordinaldir.
:::

::: answer chk:crd-arithmetic
1. $3 + 4 = 7$ ve $3 \cdot \aleph_0 = \aleph_0$, çünkü $\aleph_0 \le 3 \cdot \aleph_0 \le \aleph_0 \cdot \aleph_0 = \aleph_0$. Aynı biçimde $\aleph_0 + \aleph_1 = \aleph_1$ eşitliği, sonraki kısımdaki @prop:crd-max önermesinden çıkar.
2. $(2, 3)$ için $d = 5$ ve yeri $15 + 3 = 18$'dir. $z = 12$ için $d(d + 1)/2 \le 12$ koşulunu sağlayan en büyük $d$, $10$ veren $d = 4$'tür, bu yüzden $y = 2$, $x = 2$ ve ikili $(2, 2)$'dir.
3. $\alpha = \omega$. Ordinal toplam $\omega + 1 \ne \omega$'dır, kardinal toplam ise $\aleph_0 + 1 = \aleph_0 = \omega$'dır.
:::

::: answer chk:crd-hessenberg
1. $(0, 0)$, $(0, 1)$, $(1, 0)$, $(1, 1)$, $(0, 2)$, $(1, 2)$, $(2, 0)$, $(2, 1)$, $(2, 2)$, $(0, 3)$.
2. $m = \lfloor \sqrt{30} \rfloor = 5$ ve $r = 30 - 25 = 5$. $r \ge m$ olduğundan ikili $(5, r - m) = (5, 0)$'dır.
3. $\aleph_0 \cdot \aleph_1 = \aleph_1$, bu yüzden ilk toplam $\aleph_2 + \aleph_1 = \aleph_2$'dir. Ayrıca $\aleph_\omega \cdot 5 = \aleph_\omega$.
:::

::: answer chk:crd-exponentiation
1. $3^2 = 9$, $2^3 = 8$, $1^{\aleph_0} = 1$ (tek elemanlı bir kümeye giden tek bir fonksiyon vardır) ve $\aleph_0^2 = \aleph_0 \cdot \aleph_0 = \aleph_0$.
2. @prop:crd-power-laws içindeki madde 2 gereğince $(2^{\aleph_0})^{\aleph_1} = 2^{\aleph_0 \cdot \aleph_1} = 2^{\aleph_1}$.
3. Kardinal. $2^\omega$ ordinali $\omega$'dır, yani sayılabilir bir kümedir. $2^{\aleph_0}$ ise sayılamazdır.
:::

::: answer chk:crd-sums-products
1. $n = 0$ terimi hiçbir şey eklemez, diğerleri sıfırdan farklıdır, bu yüzden @prop:crd-sum-sup, $\sum_{n < \omega} n = \aleph_0 \cdot \aleph_0 = \aleph_0$ verir. Ayrıca $\sum_{n < \omega} \aleph_1 = \aleph_0 \cdot \aleph_1 = \aleph_1$.
2. Her $i$ için $\kappa$'dan $A_i$ üzerine bir $f_i$ dönüşümünü aynı anda seçer. Burada ayrıca, seçimin verdiği $I \times \kappa$ üzerindeki bir iyi sıralamayı da kullanır.
3. $\prod_{n < \omega} 2$ çarpımı, $f(n) \in 2$ olan ve $\omega$ üzerinde tanımlı $f$ fonksiyonlarının kümesidir, yani ${}^{\omega}2$'dir ve büyüklüğü $2^{\aleph_0}$'dır.
:::

::: answer chk:crd-beth
1. $|\mathcal{P}(\mathcal{P}(\mathbb{N}))| = 2^{2^{\aleph_0}} = \beth_2$.
2. Eşit. $\mathbb{Q} \cap [0, 1]$ kümesine kısıtlama, büyüklüğü $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$ olan bir kümeye bire bir bir dönüşümdür ve sabit fonksiyonlar $\mathfrak{c}$ tane verir.
3. Hipotez altında her $\alpha$ için $\beth_\alpha = \aleph_\alpha$'dır, bu yüzden $\beth_3 = \aleph_3$.
:::

## Alıştırmalar

::: solution exr:crd-compute
1. $12$, $35$, $32$ ve $25$.
2. @prop:crd-max gereğince $\aleph_0 + 5 = \aleph_0$ ve $\aleph_0 \cdot 5 = \aleph_0$. @ex:crd-finite-powers gereğince $5^{\aleph_0} = 2^{\aleph_0} = \mathfrak{c}$. @thm:crd-hessenberg gereğince $\aleph_0^5 = \aleph_0$.
3. @prop:crd-max gereğince $\aleph_3$, $\aleph_3$ ve $\aleph_\omega$.
4. $0^0 = 1$, çünkü boş fonksiyon $\emptyset$'den $\emptyset$'ye giden tek fonksiyondur. $0^{\aleph_0} = 0$, çünkü boş olmayan bir kümeden $\emptyset$'ye fonksiyon yoktur. $1^{\aleph_1} = 1$.
:::

::: solution exr:crd-familiar-sizes
- $|\mathbb{Z}| = \aleph_0$, çünkü F1, $\mathbb{Z}$'yi $0, 1, -1, 2, -2, \dots$ diye sıraladı.
- @ex:crd-rationals gereğince $|\mathbb{Q} \times \mathbb{Q}| = \aleph_0 \cdot \aleph_0 = \aleph_0$.
- $\omega$'nın sonlu alt kümeleri: $S$'yi $\sum_{n \in S} 2^n$'ye gönderin. İkilik gösterim gereğince bu, $\omega$ üzerine bire bir örten bir dönüşümdür, yani bunlardan $\aleph_0$ tane vardır.
- $\kappa = |\mathbb{R} \setminus \mathbb{Q}|$ olsun. O zaman $\mathfrak{c} = \aleph_0 + \kappa$. $\kappa$ en çok $\aleph_0$ olsaydı toplam $\aleph_0$ olurdu. Bu yüzden $\kappa$ sonsuzdur ve $\mathfrak{c} = \max(\aleph_0, \kappa) = \kappa$.
- $|[0, 1]| = \mathfrak{c}$. Küme $\mathbb{R}$ içindedir ve F1'in $\mathbb{R}$ ile eşgüçlü olduğunu gösterdiği $(0, 1)$ aralığını içerir.
- @prop:crd-continuum gereğince $|{}^{\omega}\omega| = \aleph_0^{\aleph_0} = \mathfrak{c}$.
- $|\mathcal{P}(\mathbb{Q})| = 2^{\aleph_0} = \mathfrak{c}$.
:::

::: solution exr:crd-which-cardinals
Kardinaller $0$, $1$, $100$, $\omega$, $\omega_1$, $\omega_2$ ve $\omega_\omega$'dır. $\omega + 1$, $\omega \cdot \omega$, $\omega^\omega$ ve $\varepsilon_0$ ordinalleri sayılabilir ve sonsuzdur, kardinalleri $\aleph_0$'dır. $\omega_1 + \omega$ ve $\omega_1 \cdot 2$ ordinallerinin kardinali $\aleph_1$'dir, çünkü $\omega_1$ ile $\omega_2$ arasında yer alırlar. $\omega_1 + \omega$ ordinali, $\omega_1$'in bir kopyası ile $\omega$'nın bir kopyasının ayrık birleşimidir ve büyüklüğü $\aleph_1 + \aleph_0 = \aleph_1$'dir.
:::

::: solution exr:crd-ordinal-or-cardinal
1. Ordinal $\omega \cdot 2$, kardinal $\aleph_0$'dır.
2. Ordinal olarak $1 + \omega = \omega$ ve $\omega + 1 > \omega$. Kardinal olarak iki toplam da $\aleph_0$'dır.
3. Ordinal olarak $\omega \cdot 2 = \omega + \omega$ ve $2 \cdot \omega = \omega$. Kardinal olarak iki çarpım da $\aleph_0$'dır.
4. Ordinal olarak $2^\omega = \omega$. Kardinal olarak $2^{\aleph_0} = \mathfrak{c} > \aleph_0$.
:::

::: solution exr:crd-double
$2 \le \kappa$ olduğundan @prop:crd-laws içindeki madde 5 $\kappa \le \kappa + \kappa = 2 \cdot \kappa \le \kappa \cdot \kappa = \kappa$ verir. Burada $\kappa + \kappa = 2 \cdot \kappa$, çünkü ikisi de $\kappa \times 2$'nin büyüklüğüdür. İkinci iddia için $|A| = \kappa$ olsun. O zaman $2 \cdot \kappa = \kappa$ olduğundan $A \approx \kappa \approx \kappa \times 2$. $g \colon \kappa \times 2 \to A$ bire bir örten bir dönüşüm olsun. $g[\kappa \times \{0\}]$ ve $g[\kappa \times \{1\}]$ kümeleri ayrıktır, her birinin büyüklüğü $\kappa$'dır ve birleşimleri $A$'dır.
:::

::: solution exr:crd-aleph-zero-n
$n = 1$ için ispatlanacak bir şey yoktur. $\aleph_0^n = \aleph_0$ ise, @prop:crd-power-laws içindeki madde 1 ve Cantor'un eşleme fonksiyonu gereğince $\aleph_0^{n + 1} = \aleph_0^n \cdot \aleph_0 = \aleph_0 \cdot \aleph_0 = \aleph_0$. Burada $\aleph_0^{n + 1}$, ${}^{n + 1}\omega$ kümesinin büyüklüğüdür ve $n$'ye kısıtlama ile son değer sayesinde ${}^{n + 1}\omega \approx {}^{n}\omega \times \omega$. Cantor'un eşleme fonksiyonuna $C$ dersek, $(x, y, z) \mapsto C(C(x, y), z)$, $\omega \times \omega \times \omega$ kümesinden $\omega$'ya bire bir örten bir dönüşümdür. Bu, $((x, y), z) \mapsto (C(x, y), z)$ bire bir örten dönüşümü ile $C$'nin bileşkesidir.
:::

::: solution exr:crd-plane
1. @prop:crd-power-laws içindeki madde 1 gereğince $|\mathbb{R} \times \mathbb{R}| = \mathfrak{c} \cdot \mathfrak{c} = 2^{\aleph_0} \cdot 2^{\aleph_0} = 2^{\aleph_0 + \aleph_0} = 2^{\aleph_0} = \mathfrak{c}$.
2. $(S, T)$'yi $\{2n : n \in S\} \cup \{2n + 1 : n \in T\}$ kümesine gönderin. Ters dönüşüm $U$'yu $(\{n : 2n \in U\}, \{n : 2n + 1 \in U\})$ ikilisine gönderir. Böylece $\mathcal{P}(\omega)^2 \approx \mathcal{P}(\omega)$ ve @prop:crd-continuum içindeki $\mathbb{R} \approx \mathcal{P}(\omega)$ ile birlikte $\mathbb{R}^2 \approx \mathbb{R}$.
:::

::: solution exr:crd-power-laws
1. $A$, $A'$ ve $C$ kümeleri için $f \colon C \to A \times A'$ fonksiyonunu $(p \circ f, p' \circ f)$ ikilisine gönderin; burada $p$ ve $p'$ iki izdüşümdür. Ters dönüşüm $(g, g')$'yi $c \mapsto (g(c), g'(c))$ fonksiyonuna gönderir. İki dönüşüm birbirini geri alır, bu yüzden ilk dönüşüm ${}^{C}(A \times A')$ kümesinden ${}^{C}A \times {}^{C}A'$ kümesine bire bir örtendir.
2. Burada $\kappa^\lambda = 0^0 = 1$ ve $\kappa'^{\lambda'} = 0^1 = 0$ ve $1 \le 0$ yanlıştır.
3. $(2^2)^3 = 4^3 = 64$, oysa $2^{(2^3)} = 2^8 = 256$.
:::

::: solution exr:crd-pairings
1. Cantor'un listesinde iki ikili de $d = 10$ köşegenindedir ve daha önce $d(d + 1)/2 = 55$ ikili gelmiştir. Böylece $(7, 3)$'ün yeri $55 + 3 = 58$, $(3, 7)$'nin yeri $55 + 7 = 62$'dir. Kanonik sıralamada $(7, 3)$ için $m = 7$ ve $x = m$ olduğundan yeri $49 + 7 + 3 = 59$'dur. $(3, 7)$ ikilisinde $x < m = 7$ olduğundan yeri $49 + 3 = 52$'dir.
2. Cantor'un listesinde $100$. yer için $d = 13$'tür, çünkü $91 \le 100 < 105$; dolayısıyla $y = 9$ ve ikili $(4, 9)$'dur. $1000$. yer için $d = 44$'tür, çünkü $990 \le 1000 < 1035$; dolayısıyla $y = 10$ ve ikili $(34, 10)$'dur. Kanonik sıralamada $100$. yer için $m = 10$ ve $r = 0 < m$ olduğundan ikili $(0, 10)$'dur. $1000$. yer için $m = 31$ ve $r = 39 \ge 31$ olduğundan ikili $(31, 8)$'dir.
3. $(0, 0)$, $(0, 3)$ ve $(2, 1)$ ikilileri; yerleri $0$, $9$ ve $7$.
:::

::: solution exr:crd-hartogs-bound
$\alpha < h(A)$ için $F(\alpha)$, $R \subseteq A \times A$ bağıntılarından, $A$'nın bir $B$ alt kümesi olan alanında $\alpha$ tipinde bir iyi sıralama olanların kümesi olsun. Her $R$, $\mathcal{P}(A \times A)$ içindedir, bu yüzden $F(\alpha) \in \mathcal{P}(\mathcal{P}(A \times A))$. $\alpha < h(A)$ olduğundan $\alpha$'dan $A$'ya bire bir bir dönüşüm vardır ve bu, $\alpha$'nın sıralamasını böyle bir $R$'ye taşır, dolayısıyla $F(\alpha) \ne \emptyset$. Bir iyi sıralamanın tek bir sıra tipi vardır, bu yüzden $F(\alpha)$ kümeleri ikişer ikişer ayrıktır. Ayrık iki boş olmayan küme birbirinden farklıdır, bu yüzden $F$ bire birdir. Hiçbir adımda bir şey seçilmedi: $F(\alpha)$, $\alpha$'dan ayırma ile tanımlanır.
:::

::: solution exr:crd-omega-one-square
1. $(\beta, \gamma) \in \omega_1 \times \omega_1$ ve $\delta = \max(\beta, \gamma)$ olsun. Öncülleri, @prop:crd-canonical-order gereğince $(\delta + 1) \times (\delta + 1)$ içindedir. $\delta + 1$ kümesi sayılabilirdir, bu yüzden karesi de sayılabilirdir, çünkü $\aleph_0 \cdot \aleph_0 = \aleph_0$. $\theta$ sıralamanın tipi olsun. Her $\xi < \theta$, bir ikilinin öncüllerinin tipidir, dolayısıyla sayılabilirdir ve $\xi < \omega_1$. Böylece $\theta \le \omega_1$. $\beta \mapsto (\beta, \beta)$ dönüşümü sıralamayı korur, bu yüzden $\theta \ge \omega_1$.
2. Bölüm 5 gereğince $\omega_1 \cdot \omega_1 \ge \omega_1 \cdot 2 = \omega_1 + \omega_1 > \omega_1$. Bir küme olarak $\omega_1 \cdot \omega_1$, $\omega_1 \times \omega_1$ üzerindeki bir sıralamanın tipidir, bu yüzden kardinali $\aleph_1 \cdot \aleph_1 = \aleph_1$'dir.
:::

::: solution exr:crd-monotone
$f$ azalmayan bir fonksiyon olsun. Her $x$ noktasında bir $f(x^-)$ sol limiti ve bir $f(x^+)$ sağ limiti vardır ve $f(x^-) \le f(x) \le f(x^+)$. Bir süreksizlik noktasında $f(x^-) < f(x^+)$. Bu türden farklı $x$'ler için $(f(x^-), f(x^+))$ açık aralıkları ayrıktır ve her biri bir rasyonel sayı içerir, bu yüzden bu noktaların $D_f$ kümesi sayılabilirdir. $x \notin D_f$ olan her $x$'te $f(x)$, $q \to x$ olan rasyonel $q$'ler için $f(q)$'nun limitidir. Böylece $f$, $f \restriction \mathbb{Q}$ ve $f \restriction D_f$ ile belirlenir. $f \restriction D_f$ fonksiyonu $\mathbb{R}^2$'nin sayılabilir bir alt kümesidir ve bunlardan $\mathfrak{c}$ tane vardır; bu, @exr:crd-countable-subsets alıştırmasından ve $\mathbb{R}^2 \approx \mathbb{R}$ eşgüçlülüğünden çıkar. Dolayısıyla böyle fonksiyonlar en çok $\mathfrak{c}^{\aleph_0} \cdot \mathfrak{c} = \mathfrak{c}$ tanedir. Sabit fonksiyonlar bunlardan $\mathfrak{c}$ tane verir.
:::

::: solution exr:crd-countable-subsets
1. $\mathbb{R}$'nin boş olmayan her sayılabilir alt kümesi, bir $\omega \to \mathbb{R}$ dizisinin görüntü kümesidir. $\mathfrak{c}^{\aleph_0} = \mathfrak{c}$ dizi vardır, dolayısıyla en çok $\mathfrak{c}$ sayılabilir alt küme vardır. Tek elemanlı kümeler bunlardan $\mathfrak{c}$ tane verir.
2. Aynı biçimde $\omega_1$'in en çok $\aleph_1^{\aleph_0}$ sayılabilir alt kümesi vardır ve $\aleph_1 \le 2^{\aleph_0}$ olduğundan $\aleph_1^{\aleph_0} \le (2^{\aleph_0})^{\aleph_0} = 2^{\aleph_0}$. $\omega$'nın her alt kümesi $\omega_1$'in sayılabilir bir alt kümesidir ve bu, $2^{\aleph_0}$ tane verir.
:::

::: solution exr:crd-aleph-omega-power
$\omega$'dan $\omega_\omega$'ya giden fonksiyonların $\xi < \omega_\omega$ için $g_\xi$ olduğunu varsayalım. Her $n$ için $\{g_\xi(n) : \xi < \omega_n\}$ kümesinin en çok $\aleph_n$ elemanı vardır ve bu sayı $\aleph_\omega$'dan küçüktür. Bu yüzden küme $\omega_\omega$'nın tamamı değildir ve $h(n)$ değerini, kümenin dışındaki $\omega_\omega$'nın en küçük elemanı olarak alırız. Her $\xi < \omega_\omega$ bir $\omega_n$'in altındadır ve o zaman $h(n) \ne g_\xi(n)$, dolayısıyla $h \ne g_\xi$. Böylece $h$ listede yoktur, bu da yanlıştır. Demek ki $\aleph_\omega^{\aleph_0} \ne \aleph_\omega$. $\aleph_\omega \le \aleph_\omega^{\aleph_0}$ olduğundan kuvvet daha büyüktür. Bölüm 8 bu ispatı König teoremine dönüştürür.
:::

::: solution exr:crd-aleph-fixed-point
1. Tümevarımla $\kappa_n < \kappa_{n + 1}$: $\kappa_0 = \omega < \omega_\omega = \kappa_1$ ve $\kappa_n < \kappa_{n + 1}$ ise $\omega_{\kappa_n} < \omega_{\kappa_{n + 1}}$. Böylece $\kappa$ bir limit ordinaldir ve $\kappa_n$'ler onda kofinaldir. @def:crd-aleph içindeki 3. durum gereğince $\omega_\kappa = \sup_{\alpha < \kappa} \omega_\alpha = \sup_n \omega_{\kappa_n} = \sup_n \kappa_{n + 1} = \kappa$.
2. $\aleph_\mu = \mu$ olsun. O zaman $\mu = \aleph_\mu \ge \omega = \kappa_0$. $\mu \ge \kappa_n$ ise $\mu = \omega_\mu \ge \omega_{\kappa_n} = \kappa_{n + 1}$. Böylece her $n$ için $\mu \ge \kappa_n$ ve $\mu \ge \kappa$.
3. Bir küme olarak $\kappa = \bigcup_n \kappa_n$ ve her $\kappa_n$ daha küçük bir kardinaldir.
:::

::: solution exr:crd-hessenberg-paper
Bu bir okuma alıştırmasıdır. Hessenberg'in ikililer üzerine koyduğu sıralamaya ve verilen bir ikilinin altındaki ikililer kümesinin $\aleph_\alpha$'dan küçük olduğunun gösterildiği adıma bakın. @thm:crd-hessenberg içinde bu adım, @prop:crd-canonical-order içindeki $(\delta + 1) \times (\delta + 1)$ karesi ile daha küçük alef üzerindeki tümevarım hipotezinden oluşur.
:::

::: solution exr:crd-hartogs-paper
Bu bir okuma alıştırmasıdır. Hartogs, bir ordinal yerine, verilen kümenin iyi sıralı alt kümelerinden iyi sıralı bir küme kurar ve bu kümenin, o alt kümelerin her birinden büyük olduğunu gösterir. İkinci sonuç için $A$ bir küme olsun. Hipoteze göre $A \preceq h(A)$ ya da $h(A) \preceq A$. İkincisi, @thm:crd-hartogs gereğince yanlıştır. Bu yüzden $f \colon A \to h(A)$ bire bir bir dönüşümü vardır. $A$ içinde $a < b$ bağıntısını $f(a) < f(b)$ olduğunda tanımlayın. O zaman $f$, $h(A)$ ordinalinin bir alt kümesi üzerine bir izomorfizmadır ve $A$ bir iyi sıralamaya sahiptir.
:::

::: solution exr:crd-cantor-1878
Bu bir okuma alıştırmasıdır. Makale, bir karenin noktalarının bir doğru parçasının noktalarıyla bire bir eşlenebileceğini gösterir. Zorluk şudur: $0.1000\dots$ gibi bir gerçek sayı aynı zamanda $0.0999\dots$ sayısıdır, bu yüzden rakamları iç içe dizmek hemen bir bire bir örten dönüşüm vermez. Makalenin bunu nasıl ele aldığını, gerçek sayıların hiçbir rakamını kullanmayan @prop:crd-continuum ve @exr:crd-plane ile karşılaştırın.
:::

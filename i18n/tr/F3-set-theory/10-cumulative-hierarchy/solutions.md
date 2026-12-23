---
title: Çözümler
source: content/F3-set-theory/10-cumulative-hierarchy/solutions.md
source_hash: "b82aa0ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cum-stages
1. $\{\{\emptyset\}\}$ kümesinin kodu $2^1 = 2$'dir, bu yüzden $\{\{\{\emptyset\}\}\}$ kümesinin kodu $2^2 = 4$'tür. $V_3$'ün elemanlarının kodları $0$'dan $3$'e kadardır, bu yüzden bu küme $V_3$'te değildir. Kodları $0$'dan $15$'e kadar olan $V_4$'tedir.
2. Kodları $2$ ve $3$ olan $\{\{\emptyset\}\}$ ve $\{\emptyset, \{\emptyset\}\}$ kümeleri.
3. $V_\omega$'nın her elemanı bir $V_n$'dedir ve $V_n$'nin elemanları sonlu kümelerdir. $V_\omega$ kümesi sonsuzdur. Ayrıca hiçbir küme kendisinin elemanı değildir.
:::

::: answer chk:cum-rank
1. Rankları $2$, $3$ ve $\omega$'dır. İkinci küme için $\operatorname{rank}(\{\{\emptyset\}\}) = 2$ olduğundan kümenin rankı $\max(0 + 1, 2 + 1) = 3$'tür.
2. $\{\{\{\emptyset\}\}, \{\emptyset\}, \emptyset\}$.
3. Ancak ve ancak $\alpha > 5$ ise $x \in V_\alpha$ olur, bu yüzden $x$, $V_6, V_7, \dots$ içindedir ve $\alpha \ge 6$ olan her $V_\alpha$ içindedir.
:::

::: answer chk:cum-epsilon-induction
1. Her $y \in x$ elemanının bir aşamada olduğunu varsayın ve $\alpha_y$ böyle bir aşamanın en küçük indisi olsun. Değiştirme aksiyom şeması, $\{\alpha_y : y \in x\}$ kümesini verir ve bu kümenin bir en küçük üst sınırı $\alpha$ vardır. O zaman $x \subseteq V_\alpha$ olur, yani $x \in V_{\alpha + 1}$. Bu adım değiştirme aksiyom şemasını kullanır. ∈-tümevarımıyla birlikte bu, @thm:cum-foundation-hierarchy için ikinci bir ispat verir.
2. Hayır. Tümevarımla $n \in \omega$ için $F(n) = n$ olur, ama $F(\omega) = \omega + 1$ iken $\operatorname{rank}(\omega) = \omega$'dır. İkisi, elemanlarının en büyük rankı olan kümelerde ve $\emptyset$ üzerinde aynı değeri verir.
:::

::: answer chk:cum-where
1. $\omega + 2$.
2. Hayır. Bir gerçek sayı ikilisinin rankı $\omega + 6$'dır, bu yüzden $\mathbb{R} \times \mathbb{R}$ kümesinin rankı $\omega + 7$'dir. Bu küme $V_{\omega + 7}$'nin bir alt kümesi ve $V_{\omega + 8}$'in bir elemanıdır.
3. Hayır. $\mathcal{P}(\omega)$ kümesinin rankı $\omega + 1$'dir, bu yüzden $V_{\omega + 2}$ içindedir, ama onun kuvvet kümesinin rankı $\omega + 2$'dir. İspat $\operatorname{rank}(x) + 1 < \lambda$ olmasını kullanır ve bunun için $\lambda$'nın bir limit olması gerekir.
:::

::: answer chk:cum-inaccessible
1. $\aleph_\omega$ tekil bir kardinaldir, çünkü kofinalitesi $\omega$'dır. $\aleph_1$ güçlü limit kardinal değildir, çünkü $2^{\aleph_0} \ge \aleph_1$.
2. İkisi için de evet. $\mathbb{R} \in V_{\omega + 6}$ ve $V_{\omega + \omega} \in V_{\omega + \omega + 1}$ olur ve iki aşama da $\kappa$'nın altındadır.
3. Düzenlilik, $F$'nin değerlerinin ranklarını $\kappa$'nın altında sınırlar ve limit aşamaların büyüklüklerini sınırlar. Güçlü limit özelliği $|V_{\alpha + 1}| = 2^{|V_\alpha|} < \kappa$ verir ve bununla her $x \in V_\kappa$ için $|x| < \kappa$ olur.
:::

::: answer chk:cum-reflection
1. İlki için evet: $V_\omega$ geçişkendir, bu yüzden $x \in V_\omega$ elemanının bir elemanı $V_\omega$ içindedir. İkincisi için hayır: cümle $V$'de doğru, $V_\omega$'da yanlıştır. $V_\omega$'nın her $x$ elemanı sonludur ve bir $n \in \omega$'dan $x$'in üzerine giden bir birebir örten fonksiyon $V_\omega$'nın kendi elemanıdır, bu yüzden $x$, $V_\omega$ içinde de sonludur.
2. @prop:cum-zermelo-model gereğince $V_{\omega + \omega}$'da doğrudur ve $V$'de doğrudur. Parametresi yoktur, bu yüzden $V_{\omega + \omega}$ onu yansıtır.
3. İspat, ZFC'nin tamamını ispatlayan tek bir $\sigma$ cümlesine ihtiyaç duyar. ZFC, ZFC'nin her sonlu parçasının bir $V_\alpha$ modeli olduğunu, her seferinde bir sonlu parça için ispatlar. Tek bir $V_\alpha$'nın bütün aksiyomların modeli olduğunu ispatlamaz.
:::

## Alıştırmalar

::: solution exr:cum-list-stages
$V_2 = \{\emptyset, \{\emptyset\}\}$ ve kodları $0$ ile $1$'dir. $V_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$ ve kodları $0$, $1$, $2$ ve $3$'tür. Ağaçlar şunlardır: tek bir düğüm; bir çocuklu bir kök; bir çocuğu olan bir çocuklu bir kök; iki çocuklu ve çocuklarından birinin bir çocuğu olan bir kök. @fig:cum-small-stages içindeki resim bunları gösterir.
:::

::: solution exr:cum-small-ranks
1. $3$. 2. $\{\emptyset, \{\emptyset\}\}$ kümesinin rankı $2$'dir, bu yüzden kümenin rankı $3$'tür. 3. $\max(5 + 1, 4 + 1) = 6$, çünkü $\{3\}$ kümesinin rankı $4$'tür. 4. $\{\omega\}$ ve $\omega + 1 = \omega \cup \{\omega\}$ kümelerinin ikisinin de rankı $\omega + 1$'dir. 5. Her $(m, n)$ ikilisinin sonlu rankı $\max(m, n) + 2$'dir ve bu rankların üstten sınırı yoktur, bu yüzden $\omega \times \omega$ kümesinin rankı $\omega$'dır.
:::

::: solution exr:cum-v4-size
$|V_4| = 2^4 = 16$. Rankı tam olarak $3$ olan elemanlar, $V_4$'te olup $V_3$'te olmayanlardır, yani bunlardan $16 - 4 = 12$ tane vardır. $V_5$'in iki elemanlı bir elemanı, $V_4$'ün iki farklı elemanından oluşan bir ikilidir, yani bunlardan $\binom{16}{2} = 120$ tane vardır.
:::

::: solution exr:cum-stage-transitive
$x$ geçişken olsun ve $z \in y \in \mathcal{P}(x)$ olsun. O zaman $y \subseteq x$, yani $z \in x$, yani $z \subseteq x$ ve $z \in \mathcal{P}(x)$. Tersine, $\mathcal{P}(x)$ geçişken olsun ve $z \in y \in x$ olsun. O zaman $y \in \{y\} \in \mathcal{P}(x)$, yani $y \in \mathcal{P}(x)$, yani $y \subseteq x$ ve $z \in x$. İkinci ispat için $\alpha$ üzerinde tümevarım kullanın: $V_0$ geçişkendir, $V_\alpha$ geçişkense $V_{\alpha + 1} = \mathcal{P}(V_\alpha)$ geçişkendir ve geçişken kümelerin birleşimi geçişkendir.
:::

::: solution exr:cum-rank-powerset
@exr:cum-subset-rank gereğince $y \subseteq x$ ise $\operatorname{rank}(y) \le \operatorname{rank}(x)$ olur. Her $y \in \mathcal{P}(x)$ elemanının rankı en çok $\operatorname{rank}(x)$'tir ve $x$'in kendisi $\mathcal{P}(x)$ içindedir. Bu yüzden @prop:cum-rank-properties önermesinin madde 3'ü gereğince $\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1$ olur. Aynı madde $\operatorname{rank}(\{x\}) = \operatorname{rank}(x) + 1$ verir. $\bigcup x$ kümesinin her elemanı bir $y \in x$ elemanının elemanıdır, bu yüzden rankı $\operatorname{rank}(y)$'den küçüktür ve $\operatorname{rank}(y) < \operatorname{rank}(x)$ olur; böylece $\operatorname{rank}(\bigcup x) \le \operatorname{rank}(x)$. $x = \omega$ için $\bigcup \omega = \omega$ olur ve ranklar eşittir.
:::

::: solution exr:cum-subset-rank
@def:cum-rank gereğince $\operatorname{rank}(x) \le \alpha$ ise $x \subseteq V_{\operatorname{rank}(x)} \subseteq V_\alpha$ olur. Tersine, $x \subseteq V_\alpha$ ise $\alpha$ tanımdaki ordinallerden biridir, bu yüzden en küçüğü en çok $\alpha$'dır. $x \subseteq y$ ise $x \subseteq y \subseteq V_{\operatorname{rank}(y)}$ olur, yani $\operatorname{rank}(x) \le \operatorname{rank}(y)$. Son olarak, $V_\alpha \subseteq V_\alpha$ olduğundan $\operatorname{rank}(V_\alpha) \le \alpha$ olur ve @prop:cum-rank-properties önermesinin madde 1'i gereğince $\alpha \subseteq V_\alpha$ olduğundan $\alpha = \operatorname{rank}(\alpha) \le \operatorname{rank}(V_\alpha)$ olur.
:::

::: solution exr:cum-v-omega-countable
@thm:zfc-ackermann içindeki Ackermann kodlaması $V_\omega$'dan $\omega$'nın üzerine birebir örten bir fonksiyondur, bu yüzden $V_\omega$ sayılabilirdir ve ispat bu fonksiyonu seçim kullanmadan tanımlar. İkinci iddia için $\alpha$ üzerinde tümevarım kullanın. $\alpha = 0$ için $|V_\omega| = \aleph_0 = \beth_0$. Bir ardıl için $|V_{\omega + \alpha + 1}| = 2^{|V_{\omega + \alpha}|} = 2^{\beth_\alpha} = \beth_{\alpha + 1}$. Bir limit $\lambda$ için $V_{\omega + \lambda}$, $\alpha < \lambda$ olan $V_{\omega + \alpha}$ kümelerinin birleşimidir. Büyüklüğü her $\beth_\alpha$'ya eşit ya da ondan büyüktür ve @thm:crd-union-bound gereğince en çok $|\lambda| \cdot \sup_{\alpha < \lambda} \beth_\alpha = \beth_\lambda$'dır. Birleşim sınırı, birleşimin her kümesi için birebir örten bir fonksiyon seçmek amacıyla seçim ister; iyi sıralı olmayan kümeler için kardinallerin kullanılması da seçim ister.
:::

::: solution exr:cum-compute-sizes
Program $|V_n| = 0, 1, 2, 4, 16, 65536$ verir. $V_5$'te $0, 1, 2, 3, 4$ ranklarındaki elemanların sayıları $1, 1, 2, 12, 65520$'dir. Bunlar $r = 0, \dots, 4$ için $|V_{r+1}| - |V_r|$ farklarıdır, çünkü rankı $r$ olan elemanlar, $V_{r+1}$'in $V_r$'de olmayan elemanlarıdır.
:::

::: solution exr:cum-compute-rank
$0$'dan $20$'ye kadar olan kodların rankları $0, 1, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 4, 4, 4, 4, 4$'tür. $1000$ ve $65535$ kodlarının rankı $4$'tür ve $2^{40}$ kodunun rankı $5$'tir, çünkü $40$'ın elemanları $3$ ve $5$'tir ve bunların rankları $2$ ve $3$'tür. Rank, bit uzunluğuna tam olarak $0$'dan $7$'ye kadar olan kodlar için eşittir. $8$'den itibaren rank, $t(r)$'den $t(r + 1) - 1$'e kadar olan kodlar için $r$'dir ve bu, bit uzunluğundan çok daha yavaş büyür.
:::

::: solution exr:cum-compute-closure
$\operatorname{TC}(4) = 7$ ve elemanları $0, 1, 2$'dir. $\operatorname{TC}(16) = 23$ ve elemanları $0, 1, 2, 4$'tür. $\operatorname{TC}(100) = 103$ ve elemanları $0, 1, 2, 5, 6$'dır. $\operatorname{TC}(1000) = 1007$ ve elemanları $0, 1, 2, 3, 5, 6, 7, 8, 9$'dur. $64$'ün altındaki geçişken kodlar $0, 1, 3, 7, 11, 15, 23, 31, 39, 47, 55, 63$'tür. von Neumann sayıları $0, 1, 2, 3, 4$'ün kodları $0, 1, 3, 11, 2059$'dur, yani ilk dördü bu listededir. Diğerleri ordinal olmayan geçişken kümelerdir; kodlarla $7 = \{0, 1, \{1\}\}$, yani $\{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}\}$ gibi.
:::

::: solution exr:cum-foundation-converse
Her kümenin $\mathrm{WF}$ içinde olduğunu varsayın ve $x$ boş olmayan bir küme olsun. $x$'in her elemanının bir rankı vardır, bu yüzden bir $y \in x$ elemanının rankı en küçüktür. $z \in x \cap y$ ise @prop:cum-rank-properties önermesinin madde 2'si gereğince $\operatorname{rank}(z) < \operatorname{rank}(y)$ olur ve bu $y$'nin seçimine aykırıdır. Demek ki $x \cap y = \emptyset$ ve temel aksiyomu geçerlidir. @prop:cum-rank-properties önermesinin maddelerinin ispatları yalnızca aşamaları kullanır, temel aksiyomunu kullanmaz, bu yüzden onsuz da $\mathrm{WF}$ içinde geçerlidir.
:::

::: solution exr:cum-omega-one
$R \subseteq \omega \times \omega$ olan her $R$ bağıntısının rankı en çok $\omega$'dır, bu yüzden $R \in V_{\omega + 1}$ olur ve $\omega$'nın iyi sıralamalarının $W$ kümesi $V_{\omega + 2}$ içindedir. Her sonsuz sayılabilir $\beta$ ordinali, bir $R \in W$ elemanının sıra tipidir ve $R \in W$ olan her $R$'nin sıra tipi sonsuz ve sayılabilirdir. $R$'nin Mostowski çöküşü $\beta$'nın üzerine bir izomorfizmadır; rankı $\omega_1$'in altında olan ikililerden oluşan bir kümedir, bu yüzden $V_{\omega_1}$ içindedir. Böylece “$\beta$, $R$'nin sıra tipidir” formülü $V_{\omega_1}$'de $V$'dekiyle aynı anlama gelir. $V_{\omega_1}$'de değiştirme aksiyom şeması, bu dönüşümün görüntü kümesi olan $\omega_1 \setminus \omega$'yı $V_{\omega_1}$'in bir elemanı yapardı, ama bu görüntü kümesinin rankı $\omega_1$'dir.
:::

::: solution exr:cum-inaccessible-model
1. Kuvvet kümesi: $x \in V_\kappa$ ise, $\kappa$ bir limit olduğundan $\operatorname{rank}(\mathcal{P}(x)) = \operatorname{rank}(x) + 1 < \kappa$ olur. $x$'in $V_\kappa$ içindeki alt kümeleri $x$'in bütün alt kümeleridir, bu yüzden $\mathcal{P}(x)$ $V_\kappa$'de aynı anlama gelir. Bu yalnızca $\kappa$'nın bir limit ordinal olmasını kullanır. Değiştirme aksiyom şeması @thm:cum-inaccessible-model ispatıdır. $|x| < \kappa$ elde etmek için güçlü limit özelliğini, değerlerin rankını sınırlamak için düzenliliği kullanır.
2. $\mu < \kappa$ bir kardinal olsun. O zaman $\mu \in V_\kappa$ olur ve $V_\kappa$ içindeki kuvvet kümesi aksiyomu gereğince $\mathcal{P}(\mu) \in V_\kappa$ olur, anlamı da $V$'dekiyle aynıdır. $V_\kappa$ içindeki seçim aksiyomu gereğince, $\mathcal{P}(\mu)$'dan $\beta \in V_\kappa$ ordinalinin üzerine $V_\kappa$ içinde birebir örten bir fonksiyon vardır. O zaman $2^\mu = |\beta| \le \beta < \kappa$.
:::

::: solution exr:cum-reflection-one
$\exists y\, \psi(x, y)$ olan her $x$ için $f(x)$, $V_\gamma$ içinde bir tanık $y$ bulunan en küçük $\gamma$ olsun ve diğer $x$'ler için $f(x) = 0$ olsun. Bir $\delta$ ordinali için $g(\delta) = \sup\{f(x) + 1 : x \in V_\delta\} + \delta + 1$ olsun; bu, değiştirme aksiyom şeması gereğince vardır. $\beta_0 = \beta$, $\beta_{m+1} = g(\beta_m)$ ve $\alpha = \sup_m \beta_m$ olsun. $x \in V_\alpha$ için $\varphi(x)$ doğruysa bir tanık $V_\alpha$ içindedir ve $\psi$ sınırlı, $V_\alpha$ geçişken olduğundan $\psi^{V_\alpha}(x, y)$ geçerlidir. Tersine, $\varphi^{V_\alpha}(x)$ bize $\psi(x, y)$ olan bir $y \in V_\alpha$ verir. Kapalı sınıf için, $\alpha$ bu özelliğe sahip $\alpha_i$ ordinallerinin limiti olsun. Her $x \in V_\alpha$ bir $V_{\alpha_i}$ içindedir, bu yüzden bir tanık $V_{\alpha_i} \subseteq V_\alpha$ içindedir.
:::

::: solution exr:cum-zermelo-paper
Zermelo'nun sınır sayıları, aksiyomlarının modellerinin yükseklikleridir; burada değiştirme aksiyom şeması yalnızca tanımlanabilir alt sınıflar için değil, modelin bütün alt sınıfları için okunur. Ur-elemanlar olmadığında böyle bir model bir $V_\kappa$ aşamasıdır. ZFC'de bir $\kappa$ kardinali, ancak ve ancak $V_\kappa$ bu ikinci mertebe anlamında ZFC'nin bir modeliyse erişilemezdir; bu Zermelo'nun kategorik olma teoremidir. @thm:cum-inaccessible-model, birinci mertebeden aksiyomlar için $\kappa$'dan modele giden yöndür. Ur-elemanlar yalnızca en alt aşamayı değiştirir: bir $U$ ur-eleman kümesi üzerindeki hiyerarşi $\emptyset$ yerine $U$ ile başlar.
:::

::: solution exr:cum-levy-paper
Makaledeki ilkeler @thm:cum-reflection teoreminden daha fazlasını ister. Bizimki, $\alpha$ bir limit ordinal olan bir $V_\alpha$ aşaması verir ve bu ZF'nin bir teoremidir. Fazladan bir özelliği olan, örneğin $\alpha$'nın erişilemez olduğu, yansıtan bir $V_\alpha$ aşaması isteyen bir ilke, bu özelliğe sahip ordinallerin var olduğunu ispatlar. Bir erişilemez kardinalin varlığını ispatlıyorsa, ZFC tutarlıysa, Kısım 10.5 gereğince ZFC'nin bir teoremi değildir. Böyle ilkeler yeni aksiyomlardır; makalenin başlığının dediği gibi, güçlü sonsuzluk aksiyomlarıdır.
:::

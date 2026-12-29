---
title: "Bir sıralaması olan cisimler"
source: content/F8-model-theory/06-real-closed-fields/02-rcfm-formally-real.md
source_hash: "b1fe3568"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayıların bir sıralaması vardır. Başka cisimlerin hiç sıralaması olmayabilir, bir ya da birçok sıralaması olabilir. Bu kısım, sıralamadan söz etmeyen bir test bulur: bir cismin ancak ve ancak $-1$ bir kareler toplamı değilse bir sıralaması vardır. İspat, her sıralamada hangi elemanların pozitif olduğunu da söyler.

## Sıralamalar ve koniler

Bir $K$ cisminin bir *sıralaması*, $K$ üzerinde, N1'deki bir [[ordered-field|sıralı cismin]] aksiyomlarını (@def:reals-ordered-field) sağlayan bir $<$ doğrusal sıralamasıdır: $x < y$ ise $x + z < y + z$ olur, $0 < x$ ve $0 < y$ ise $0 < xy$ olur. @prop:reals-order-rules önermesinin kuralları yalnızca bu aksiyomları kullanır, dolayısıyla her sıralı cisimde geçerlidir. Özel olarak her $x$ için $x^2 \geq 0$'dır, dolayısıyla bir kareler toplamı $\geq 0$'dır. $-1 < 0$ olduğundan $-1$ elemanı bir kareler toplamı değildir. Ayrıca $1 + 1 + \dots + 1 > 0$'dır, dolayısıyla sıralı bir cismin karakteristiği $0$'dır.

::: definition def:rcfm-formally-real (Biçimsel olarak gerçek cisim)
$K$ cisminde $-1$ bir kareler toplamı değilse $K$'ye **biçimsel olarak gerçek cisim** (formally real field) denir.
:::

Demek ki bir sıralaması olan bir cisim biçimsel olarak gerçektir. $\mathbb{Q}$ ve $\mathbb{R}$ cisimleri biçimsel olarak gerçektir. $\mathbb{C}$ cismi değildir, çünkü $-1 = i^2$'dir. Sonlu bir cisim de değildir, çünkü karakteristiği bir asaldır ve $-1 = 1 + \dots + 1$, $1^2$ karelerinin bir toplamıdır.

Karşıtını ispatlamak için hiçten bir sıralama kurmalıyız. Önce $\geq 0$ olan elemanların kümesini adım adım kurarız. Bir $K$ cisminin bir *konisi*, şu özellikleri olan bir $P \subseteq K$ alt kümesidir.

1. $P + P \subseteq P$ ve $P P \subseteq P$.
2. Her $x \in K$ için $x^2 \in P$.
3. $-1 \notin P$.

$K$ biçimsel olarak gerçek ise bütün kareler toplamlarının kümesi bir konidir ve her koninin içindedir. $<$, $K$'nin bir sıralaması ise $\{x : x \geq 0\}$ kümesi bir konidir.

::: lemma lem:rcfm-cone-step (Bir eleman daha)
$P$, bir $K$ cisminin bir konisi ve $a \in K$, $a \notin P$ olsun. O zaman $P - aP = \{x - ay : x, y \in P\}$ bir konidir. $P$'yi ve $-a$'yı içerir.
:::

::: proof
$P \subseteq P - aP$ olduğunu görmek için $y = 0$, $-a \in P - aP$ olduğunu görmek için $x = 0$, $y = 1$ alın. Burada $1 = 1^2 \in P$'dir. Kareler $P$ içindedir, dolayısıyla $P - aP$ içindedir. $x - ay$ ile $x' - ay'$'nün toplamı $(x + x') - a(y + y')$'dür. Çarpım şudur:
$$ (x - ay)(x' - ay') = (x x' + a^2 y y') - a (x y' + x' y) , $$
ve $a^2 \in P$ olduğundan $a^2 y y' \in P$'dir. Demek ki $P - aP$ toplama ve çarpma altında kapalıdır.

Geriye $-1 \notin P - aP$ olduğunu göstermek kalır. $x, y \in P$ ile $-1 = x - ay$ olduğunu varsayalım. $y = 0$ ise $-1 = x \in P$ olur ve bu yanlıştır. $y \neq 0$ ise $ay = x + 1$, dolayısıyla şu olur:
$$ a = (x + 1) \, y \, \left(\frac{1}{y}\right)^2 . $$
Her çarpan $P$ içindedir, dolayısıyla $a \in P$ olur ve bu varsayımla çelişir. Bu adım $y$'ye böler, yani $K$'nin bir cisim olduğunu kullanır.
:::

::: lemma lem:rcfm-maximal-cone (Maksimal koniler sıralamalardır)
$P_0$, bir $K$ cisminin bir konisi olsun. O zaman $K$'nin, her $x \in P_0$ için $x \geq 0$ olan bir $<$ sıralaması vardır.
:::

::: proof
$\mathcal{C}$, $P_0$'ı içeren konilerin kapsamayla sıralanmış kümesi olsun. $\mathcal{C}$ içindeki boş olmayan bir zincirin birleşimi yine bir konidir, çünkü üç özelliğin her biri bir seferde en çok iki elemanla ilgilidir. Demek ki her zincirin bir üst sınırı vardır ve Zorn lemması (@thm:cho-zorn) gereğince maksimal bir $P \in \mathcal{C}$ vardır.

$a \in K$ olsun. $a \notin P$ ise @lem:rcfm-cone-step gereğince $P - aP$, $\mathcal{C}$ içinde bir konidir, dolayısıyla maksimallik gereğince $P$'ye eşittir ve $-a \in P$ olur. Böylece $a \in P$ ya da $-a \in P$'dir. İkisi de geçerli ve $a \neq 0$ ise $-1 = (-a) \cdot a \cdot (1/a)^2 \in P$ olur ve bu yanlıştır. Demek ki $P \cap (-P) = \{0\}$'dır.

$y - x \in P$ ve $y \neq x$ ise $x < y$ diye tanımlayın. Bir önceki paragraf gereğince bu bir doğrusal sıralamadır ve $x < y \Rightarrow x + z < y + z$ koşulunu sağlar. $0 < x$ ve $0 < y$ ise $xy \in P$'dir ve bir cisimde $xy \neq 0$'dır. Demek ki $<$ bir sıralamadır ve $\geq 0$ olan elemanları $P \supseteq P_0$ kümesini oluşturur.
:::

## Artin ile Schreier'in teoremi

::: theorem thm:rcfm-orderable (Artin ve Schreier)
Bir cismin ancak ve ancak biçimsel olarak gerçek ise bir sıralaması vardır.
:::

::: proof
Başta gösterildiği gibi sıralı bir cisim biçimsel olarak gerçektir. Tersine, $K$ biçimsel olarak gerçek ise kareler toplamları bir koni oluşturur ve @lem:rcfm-maximal-cone bir sıralama verir.
:::

Aynı lemmalar, her sıralamada $\geq 0$ olan elemanların hangileri olduğunu söyler.

::: corollary cor:rcfm-positive (Kareler toplamları tümüyle pozitif elemanlardır)
$K$, karakteristiği $2$'den farklı bir cisim ve $a \in K$ olsun. O zaman $a$, ancak ve ancak $K$'nin her sıralamasında $a \geq 0$ ise $K$ içinde bir kareler toplamıdır.
:::

::: proof
Bir kareler toplamı her sıralamada $\geq 0$'dır. Karşıtı için iki durumu ele alırız.

Önce $K$'nin biçimsel olarak gerçek olmadığını varsayalım. O zaman $K$'nin sıralaması yoktur ve $a$'nın bir kareler toplamı olduğunu göstermeliyiz. $-1 = s_1^2 + \dots + s_k^2$ yazın. $K$ içinde $2 \neq 0$ olduğundan
$$ a = \left(\frac{a + 1}{2}\right)^2 - \left(\frac{a - 1}{2}\right)^2 = \left(\frac{a + 1}{2}\right)^2 + \sum_{j=1}^{k} \left(\frac{s_j (a - 1)}{2}\right)^2 . $$

Şimdi $K$'nin biçimsel olarak gerçek olduğunu ve $a$'nın bir kareler toplamı olmadığını varsayalım. $S$, kareler toplamlarının konisi olsun. O zaman $a \notin S$'dir, dolayısıyla @lem:rcfm-cone-step gereğince $S - aS$, $-a$'yı içeren bir konidir. @lem:rcfm-maximal-cone gereğince $-a \geq 0$ olan bir sıralama vardır. $0 = 0^2$ bir kareler toplamı olduğundan $a \neq 0$'dır, dolayısıyla bu sıralamada $a < 0$ olur.
:::

Karakteristik hakkındaki varsayım atılamaz. İki elemanlı cisim üzerindeki rasyonel fonksiyonların $\mathbb{F}_2(t)$ cisminde $-1 = 1 = 1^2$'dir, dolayısıyla sıralama yoktur ve $a$ hakkındaki koşul bütün $a$'lar için sağlanır. Ama $2$ karakteristiğinde $u^2 + v^2 = (u + v)^2$ olduğundan bir kareler toplamı bir karedir. $t$ elemanı bir kare değildir, dolayısıyla bir kareler toplamı da değildir.

## İki örnek

::: example ex:rcfm-two-orders (2'nin karekökünü içeren cismin iki sıralaması)
$K = \mathbb{Q}(\sqrt{2}) = \{u + v \sqrt{2} : u, v \in \mathbb{Q}\}$ olsun. $\mathbb{Q}$ cisminin tam olarak bir sıralaması vardır (@exr:rcfm-orders-q), dolayısıyla $K$'nin her sıralaması $\mathbb{Q}$'nun olağan sıralamasını genişletir.

$K$ cismi $\mathbb{R}$'nin içindedir ve $\mathbb{R}$'nin sıralaması, $\sqrt{2} >_1 0$ olan bir $<_1$ sıralaması verir. $\sigma(u + v \sqrt{2}) = u - v \sqrt{2}$ dönüşümü $K$'nin bir otomorfizmasıdır. Demek ki $\mathbb{R}$ içinde $\sigma(x) < \sigma(y)$ iken $x <_2 y$ diye tanımlanan bağıntı ikinci bir sıralamadır ve onda $\sqrt{2} <_2 0$'dır.

Başka sıralama yoktur. $<$, $K$'nin $\sqrt{2} > 0$ olan bir sıralaması olsun. Rasyonel bir $r \geq 0$ için ancak ve ancak $r^2 < 2$ ise $r < \sqrt{2}$ olur, çünkü $x \mapsto x^2$, $\geq 0$ olan elemanlar üzerinde artandır. Demek ki $\sqrt{2}$'nin altındaki rasyonel sayılar $<$ için ve $<_1$ için aynıdır. Şimdi $v > 0$ olsun. O zaman ancak ve ancak $\sqrt{2} > -u / v$ ise $u + v \sqrt{2} > 0$ olur ve bu yalnızca $\sqrt{2}$'nin altındaki rasyonel sayılara bağlıdır. $v < 0$ durumu $-\sqrt{2}$ ile aynıdır. Demek ki $<$ ile $<_1$'in pozitif elemanları aynıdır. Aynı biçimde $\sqrt{2} < 0$ olan her sıralama $<_2$'dir.
:::

@fig:rcfm-orders iki sıralamayı iki doğru olarak gösterir.

::: figure fig:rcfm-orders {fig=f8-rcfm-orders width=0.9}
$\mathbb{Q}(\sqrt{2})$'nin altı elemanı iki doğru üzerinde. Üstteki doğruda her $u + v \sqrt{2}$ elemanı $u + 1.414 v$ gerçek sayısında, alttaki doğruda ise $u - 1.414 v$'de durur. $1 - \sqrt{2}$ elemanı birinci sıralamada negatif, ikincisinde pozitiftir. Resim her doğrunun yalnızca sınırlı bir parçasını gösterir.
:::

İkinci örnek, bazı elemanların bütün gerçek sayılardan büyük olduğu bir sıralamadır.

::: example ex:rcfm-infinite (Sonsuz büyük bir eleman)
$K = \mathbb{R}(t)$, tek değişkenli rasyonel fonksiyonların cismi olsun. Bir $f \neq 0$ polinomuna, baş katsayısı $> 0$ ise *pozitif* diyelim. İki pozitif polinomun çarpımı pozitiftir. Toplamları da öyledir: dereceler farklıysa toplamın baş katsayısı, derecesi büyük olanınkidir; aksi hâlde iki baş katsayının toplamıdır.

Bir $f / g$ rasyonel fonksiyonuna, $fg$ pozitif ise pozitif diyelim. Bu, $f$ ile $g$'nin seçimine bağlı değildir. $f/g = f_1/g_1$ ise $f_1 g = f g_1$, dolayısıyla $f_1 g_1 \cdot g^2 = f g \cdot g_1^2$ olur. $g^2$ ve $g_1^2$ kareleri pozitiftir ve bir çarpımın baş katsayısı baş katsayıların çarpımıdır. Demek ki ancak ve ancak $f g$ pozitif ise $f_1 g_1$ pozitiftir. Toplamlar için, $fg$ ile $hk$ pozitif ise $(f/g + h/k) \cdot (gk)^2 = fg \, k^2 + hk \, g^2$ pozitiftir. Çarpımlar için $fh \cdot gk = fg \cdot hk$'dir. Her $\neq 0$ elemanı için ya kendisi ya da ters işaretlisi pozitiftir, ikisi birden pozitif değildir. Demek ki pozitif elemanlar bir sıralama tanımlar.

Her gerçek $r$ için $t - r$ polinomunun baş katsayısı $1$'dir, dolayısıyla $t > r$ olur. Böylece $t$ bütün gerçek sayıların üstündedir; $1/t$ ise pozitiftir ama her pozitif gerçek sayıdan küçüktür.
:::

@fig:rcfm-infinite bu sıralamayı bir doğru üzerinde gösterir.

::: figure fig:rcfm-infinite {fig=f8-rcfm-infinite width=0.9}
$\mathbb{R}(t)$'nin @ex:rcfm-infinite örneğindeki sıralaması. Gerçek sayılar doğrunun sol parçasını oluşturur; $1/t$, $0$'ın üstünde ve her pozitif gerçek sayının altındadır. $t$, $t + 1$, $2t$ ve $t^2$ elemanları bütün gerçek sayıların sağındadır. İki parça arasındaki boşlukta gerçek sayı yoktur ve resim bu boşluğu olduğundan kısa gösterir.
:::

Demek ki $\mathbb{R}(t)$, $\mathbb{R}$'yi içeren ve Arşimetçi olmayan bir sıralı cisimdir: tam sayılar $t$ ile sınırlıdır. N1'in tamlık aksiyomu onda geçerli değildir. $\mathbb{N}$ kümesi $t$ ile sınırlıdır, ama $s$ bir üst sınır ise her $n$ için $n + 1 \leq s$ olduğundan $s - 1$ de bir üst sınırdır. Demek ki en küçük üst sınır yoktur. Onun gerçek kapanışı (Kısım 6.5), Tarski teoreminin kapsadığı bir cisimdir.

::: check chk:rcfm-formally-real

1. Bir sıralaması olan bir cismin karakteristiğinin $0$ olduğunu ve $\mathbb{Q}(i)$'nin sıralaması olmadığını gösterin.
2. $\mathbb{F}_7$ içinde $-1$'i ve $\mathbb{Q}$ içinde $3$'ü bir kareler toplamı olarak yazın.
3. $\mathbb{R}(t)$ içinde @ex:rcfm-infinite örneğindeki sıralamayla $t^2$'yi $1000 t$ ile ve $t - 1/t$'yi $t$ ile karşılaştırın. Bütün gerçek sayıların üstünde ve $t$'nin altında olan bir eleman bulun.
:::

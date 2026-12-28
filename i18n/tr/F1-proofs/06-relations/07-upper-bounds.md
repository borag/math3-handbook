---
title: Üst sınırlar ve en küçük üst sınırlar
source: content/F1-proofs/06-relations/07-upper-bounds.md
source_hash: "31c7bf7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1)$ aralığının en büyük elemanı hangi sayıdır? Yoktur: her $x < 1$ için $\frac{x + 1}{2}$ sayısı daha büyüktür ve yine 1'den küçüktür. Ama 1 sayısı, kümenin içinde olmasa da, yukarıdan en iyi sınırdır. Bu kısım, bu fikirlere herhangi bir kısmi sıralamada ad verir. Analiz cildi bu fikirlerden başlar: gerçek sayıları, boş olmayan ve üstten sınırlı her kümenin bir en küçük üst sınırı olması özelliğiyle tanımlar. Bu kısımda $(A, \preceq)$ bir kısmi sıralı kümedir.

## En büyük ve maksimal elemanlar

::: definition def:maximal-element (En büyük ve maksimal elemanlar)
$S \subseteq A$ olsun.

1. Her $x \in S$ için $x \preceq g$ ise $g \in S$ elemanına $S$'nin **en büyük eleman**ı (greatest element) denir.
2. Hiçbir $x \in S$ için $m \prec x$ sağlanmıyorsa $m \in S$ elemanına $S$'nin bir **maksimal eleman**ı (maximal element) denir.

En küçük eleman ve minimal elemanlar, sıralama ters çevrilerek aynı biçimde tanımlanır.
:::

::: lean def:maximal-element
:::

Bu iki fikir birbirine benzer görünür ama farklıdır. En büyük eleman, $S$ içindeki her şeyin üstündedir. Maksimal elemanın üstünde hiçbir şey yoktur, ama onunla karşılaştırılamayan elemanlar olabilir.

::: example ex:rel-maximal-not-greatest (Maksimal ama en büyük değil)
$S = \{2, 3, 4, 6\}$ olsun ve bölünebilmeye göre sıralansın. $S$ içinde 4 ve 6'nın kendileri dışında 4'ün ya da 6'nın katı olan bir eleman yoktur, bu yüzden 4 ve 6 maksimal elemandır. Hiçbiri en büyük eleman değildir, çünkü 4, 6'yı bölmez ve 6, 4'ü bölmez. Yani $S$'nin iki maksimal elemanı vardır ve en büyük elemanı yoktur. Minimal elemanları 2 ve 3'tür. 12'yi ekleyin: $\{2, 3, 4, 6, 12\}$ kümesinde 12 en büyük elemandır ve tek maksimal elemandır.
:::

::: proposition prop:rel-greatest-unique (En büyük elemanlar üzerine bilgiler)
$S \subseteq A$ olsun.

1. $S$'nin en çok bir en büyük elemanı vardır.
2. $S$'nin en büyük elemanı, $S$'nin bir maksimal elemanıdır ve tek maksimal elemanıdır.
3. $\preceq$ bir tam sıralama ise $S$'nin bir maksimal elemanı $S$'nin en büyük elemanıdır.
:::

::: proof
1. $g$ ve $g'$ en büyük elemanlar olsun. $g'$ en büyük olduğu için $g \preceq g'$, $g$ en büyük olduğu için $g' \preceq g$ olur. Ters simetri gereğince $g = g'$.

2. $g$ en büyük eleman ve $m$, $S$'nin bir maksimal elemanı olsun. O zaman $m \preceq g$. $m$ maksimal olduğundan $m \prec g$ olamaz, yani $m = g$. Ayrıca $g$ kendisi de maksimaldir: $x \in S$ için $g \prec x$ olsaydı $x \preceq g$ de olurdu, bu yüzden ters simetri gereğince $x = g$ çıkardı ve bu $g \neq x$ ile çelişirdi.

3. $m$ maksimal ve $x \in S$ olsun. Sıralama tam olduğundan $x \preceq m$ ya da $m \preceq x$ olur. İkinci durumda $m \prec x$ olamayacağından $m = x$ olur. Her iki durumda da $x \preceq m$.
:::

::: lean prop:rel-greatest-unique
:::

## Üst sınırlar

::: definition def:upper-bound (Üst ve alt sınırlar)
$S \subseteq A$ olsun. Her $s \in S$ için $s \preceq u$ ise $u \in A$ elemanına $S$'nin bir **üst sınır**ı (upper bound) denir. Her $s \in S$ için $\ell \preceq s$ ise $\ell \in A$ elemanına $S$'nin bir **alt sınır**ı (lower bound) denir. Bir üst sınırı varsa $S$ kümesi üstten sınırlıdır, bir alt sınırı varsa alttan sınırlıdır.
:::

::: lean def:upper-bound
:::

Bir üst sınırın $S$ içinde olması gerekmez. $S$'nin en büyük elemanı, varsa, $S$ içinde bulunan bir üst sınırdır.

::: example ex:rel-upper-bounds-reals (Gerçek sayılarda üst sınırlar)
$(\mathbb{R}, \leq)$ içinde:

1. $S = [0, 1)$ kümesinin üst sınırları $u \geq 1$ olan sayılardır. Her $u \geq 1$ bir üst sınırdır, çünkü $s \in S$ için $s < 1 \leq u$. $u < 1$ olan bir sayı üst sınır değildir: $u < 0$ ise $0 \in S$ daha büyüktür, $0 \leq u < 1$ ise $\frac{u + 1}{2} \in S$ sayısı $u$'dan büyüktür.
2. $\mathbb{N}$ kümesinin $\mathbb{R}$ içinde üst sınırı yoktur. Alt sınırları $\ell \leq 0$ olan sayılardır.
3. Her gerçek sayı boş kümenin bir üst sınırıdır, çünkü kontrol edilecek bir $s \in \varnothing$ yoktur.
:::

## En küçük üst sınır

$[0, 1)$ kümesinin birçok üst sınırı vardır ve bunların arasında bir en küçüğü bulunur: 1 sayısı. @fig:upper-bounds içindeki resim bunu gösterir.

::: figure fig:upper-bounds {fig=f1-upper-bounds width=0.55}
Gerçek doğru üzerinde $S = [0, 1)$ kümesi. Üst sınırları, 1'den sağa uzanan renkli ışını oluşturur. Bunların en küçüğü 1'dir ve 1, $S$ içinde değildir.
:::

::: definition def:least-upper-bound (En küçük üst sınır)
$S \subseteq A$ olsun. Şu iki koşul sağlanıyorsa $b \in A$ elemanına $S$'nin bir **en küçük üst sınır**ı (least upper bound) denir:

1. $b$, $S$'nin bir üst sınırıdır ve
2. $S$'nin her $u$ üst sınırı için $b \preceq u$.

Başka bir deyişle $b$, $S$'nin üst sınırlarından oluşan kümenin en küçük elemanıdır. Bir **en büyük alt sınır** (greatest lower bound) da aynı biçimde tanımlanır: her alt sınırın üstünde olan bir alt sınır.
:::

::: lean def:least-upper-bound
:::

En küçük üst sınıra supremum da denir ve $\sup S$ diye yazılır. En büyük alt sınıra infimum denir ve $\inf S$ diye yazılır. Belirli tek bir nesneden söz eder gibi “en küçük üst sınır” demek (İngilizcede “the” ile) ve bir sembol kullanmak, sonraki önermeyle haklı çıkar.

::: proposition prop:lub-unique (En küçük üst sınır tektir)
$S \subseteq A$ kümesinin en çok bir en küçük üst sınırı vardır.
:::

::: proof
$b$ ve $b'$, $S$'nin en küçük üst sınırları olsun. O zaman $b'$ bir üst sınırdır ve $b$ en küçüktür, yani $b \preceq b'$. Aynı biçimde $b' \preceq b$. Ters simetri gereğince $b = b'$.
:::

::: lean prop:lub-unique
:::

Bu ispat, @prop:rel-greatest-unique önermesinin 1. maddesinin ispatının üst sınırlar kümesine uygulanmış hâlidir. $S$'nin bir en büyük elemanı $g$ varsa $g$, $S$'nin en küçük üst sınırıdır: $g$ bir üst sınırdır ve $g \in S$ olduğundan her $u$ üst sınırı için $g \preceq u$ olur.

::: example ex:rel-lub-examples (Üç sıralamada en küçük üst sınırlar)
1. $(\mathbb{R}, \leq)$ içinde, @ex:rel-upper-bounds-reals örneği gereğince $\sup [0, 1) = 1$. $\mathbb{N}$ kümesinin hiç üst sınırı olmadığından en küçük üst sınırı da yoktur.
2. $(\mathcal{P}(X), \subseteq)$ içinde $S$ ve $T$ gibi iki kümenin en küçük üst sınırı $S \cup T$'dir. Bu küme ikisini de içerir ve $S$ ile $T$'yi içeren her küme $S \cup T$'yi de içerir. En büyük alt sınır $S \cap T$'dir.
3. Pozitif tam sayıları bölünebilmeye göre sıralayın. $\{4, 6\}$ kümesinin üst sınırları 4 ve 6'nın ortak katlarıdır: 12, 24, 36 gibi. En küçük üst sınır 12'dir, yani en küçük ortak kattır. En büyük alt sınır 2'dir, yani en büyük ortak bölendir. @fig:hasse-divisors-12 içindeki Hasse diyagramında 12'yi, hem 4'ün hem 6'nın üstündeki en alttaki eleman olarak bulursunuz.
:::

## Rasyonel sayılarda bir boşluk

$(\mathbb{Q}, \leq)$ içinde üstten sınırlı bir kümenin en küçük üst sınırı olmayabilir. Şu kümeyi alın:
$$ S = \{x \in \mathbb{Q} : x \leq 0 \text{ veya } x^2 < 2\} . $$
2 rasyonel sayısı $S$'nin bir üst sınırıdır, $1.5$ da öyledir, $1.42$ de öyledir. Ama en küçük bir rasyonel üst sınır yoktur. Bir en küçük üst sınır $b$, $b^2 = 2$ eşitliğini sağlardı ve Bölüm 3 hiçbir rasyonel sayının bu özelliğe sahip olmadığını ispatlar. Ayrıntıları analiz cildi ispatlar. Analiz cildi bu boşlukla başlar ve gerçek sayıları, üstten sınırlı her boş olmayan kümenin bir en küçük üst sınırı olduğu sıralı bir cisim olarak tanımlar.

::: check chk:rel-bounds
1. $(\mathbb{R}, \leq)$ içinde $\{1 - \frac{1}{n} : n = 1, 2, 3, \dots\}$ kümesinin üst sınırlarını ve en küçük üst sınırını bulun. Kümenin en büyük elemanı var mı?
2. 12'nin bölenlerini bölünebilmeye göre sıraladığınızda $\{2, 3\}$ kümesinin en küçük üst sınırını ve en büyük alt sınırını bulun.
3. En küçük üst sınırı kümenin içinde olan bir gerçek sayı kümesi ve en küçük üst sınırı kümenin içinde olmayan bir gerçek sayı kümesi bulun.
:::

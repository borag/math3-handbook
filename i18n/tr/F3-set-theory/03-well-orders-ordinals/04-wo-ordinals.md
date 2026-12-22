---
title: Von Neumann ordinalleri
source: content/F3-set-theory/03-well-orders-ordinals/04-wo-ordinals.md
source_hash: "a48ee2be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karşılaştırma teoremi, bütün iyi sıralamaları izomorfizma farkıyla tek bir doğru üzerine dizer. Tıpkı 3 doğal sayısının üç elemanlı her kümenin yerine geçmesi gibi, bu doğrunun her yerinin yerine geçecek bir küme istiyoruz. Bölüm 2 doğal sayıları küme olarak kurdu: $0 = \varnothing$ ve $n + 1 = n \cup \{n\}$. Böylece her doğal sayı, kendinden küçüklerin kümesidir. Bu kısım bu fikri $\omega$'nın ötesine taşır.

## Geçişken kümeler

Bölüm 2'den hatırlayın: $x$'in bir elemanının her elemanı $x$'in elemanıysa, yani $z \in y$ ve $y \in x$ iken $z \in x$ oluyorsa $x$ kümesine *geçişken* denir. Başka bir deyişle, $y \in x$ olması $y \subseteq x$ olmasını gerektirir. Doğal sayılar geçişken kümelerdir, $\omega$ da öyledir. $\{\{\varnothing\}\}$ kümesi geçişken değildir: $\varnothing$, elemanı olan $\{\varnothing\}$'in elemanıdır ama kümenin kendisinin elemanı değildir.

“Geçişken” sözcüğünün bu bölümde ikinci bir anlamı vardır: $x \mathrel{R} y$ ve $y \mathrel{R} z$ olması $x \mathrel{R} z$ olmasını gerektiriyorsa bir $R$ bağıntısına geçişken denir (@def:transitive). İki anlam birbirine kavuşur. $x$, elemanları geçişken küme olan geçişken bir küme ise $x$ üzerindeki $\in$ bağıntısı geçişkendir: $w \in x$ olmak üzere $u \in v$ ve $v \in w$ ise $u \in w$ olur, çünkü $w$ geçişken bir kümedir.

## Ordinaller

::: definition def:wo-ordinal (Ordinal)
$\in$ bağıntısıyla kesin anlamda iyi sıralanan geçişken bir $\alpha$ kümesine **ordinal** (ordinal) denir: $\{(x, y) \in \alpha \times \alpha : x \in y\}$ bağıntısı $\alpha$'nın bir iyi sıralamasıdır. Ordinaller için $\alpha, \beta, \gamma, \dots$ küçük Yunan harflerini kullanırız ve $\alpha \in \beta$ yerine $\alpha < \beta$ yazarız.
:::

::: lean def:wo-ordinal
:::

Bu, von Neumann'ın tanımıdır ve sonraki kitaplardaki biçimiyle verilmiştir. Von Neumann'ın 1923 tarihli makalesi, her ordinalin kendinden önceki ordinallerin kümesi olduğu ilkesinden yola çıkar. Sonraki önerme iki biçimin uyuştuğunu gösterir.

::: example ex:wo-ordinal-examples (Ordinaller)
1. Boş küme $0 = \varnothing$ bir ordinaldir: geçişkendir ve boş bağıntı onu iyi sıralar.
2. Her doğal sayı bir ordinaldir. Örneğin $3 = \{0, 1, 2\}$ geçişkendir ve üzerindeki $\in$ bağıntısı $0 \in 1 \in 2$ ve $0 \in 2$ ile verilir. Sıralama $0 < 1 < 2$'dir.
3. Doğal sayıların $\omega$ kümesi bir ordinaldir. Geçişkendir ve Bölüm 2'deki çalışma gereğince $\omega$ üzerinde $m \in n$ ancak ve ancak $\mathbb{N}$ sıralamasında $m < n$ ise doğrudur. Dolayısıyla iyi sıralama ilkesi (@thm:well-ordering) gereğince $\in$, $\omega$'yı iyi sıralar.
4. $\omega + 1 = \omega \cup \{\omega\} = \{0, 1, 2, \dots, \omega\}$ kümesi bir ordinaldir. Sıralaması, $\mathbb{N}$'nin bütününden sonra bir nokta, yani $\omega$, eklenmiş bir kopyasıdır: $\mathbb{N} \cup \{\infty\}$ sıralaması.
5. $\{1\} = \{\{0\}\}$ kümesi geçişken olmadığı için ordinal değildir. $\{0, 2\}$ kümesi de geçişken değildir: $1 \in 2$ ve $1 \notin \{0, 2\}$.
:::

@fig:wo-von-neumann bunların ilkini, $\in$ bağıntısını yaylarla göstererek çizer.

::: figure fig:wo-von-neumann {fig=f3-wo-von-neumann width=0.95}
$0$'dan $4$'e kadar olan ordinaller ve $\omega$. Bir noktadan solundaki bir noktaya giden yay “elemanıdır” demektir. Her ordinal, kendinden önceki bütün ordinallere bağlanır ve başka hiçbir şeye bağlanmaz: o, kendinden küçük ordinallerin kümesidir.
:::

Tanımda “$\alpha$'nın $x \in x$ olan bir $x$ elemanı yoktur” diyen bir koşul yoktur. Buna gerek de yoktur. $\alpha$ üzerindeki $\in$ bağıntısı kesin bir sıralamadır, dolayısıyla $\alpha$ üzerinde yansımasızdır: hiçbir $x \in \alpha$ için $x \in x$ değildir. Ayrıca $\alpha \notin \alpha$, çünkü $\alpha \in \alpha$ olsaydı $\alpha$, $\alpha$'nın $x \in x$ olan bir $x$ elemanı olurdu. Böylece tanım, temel aksiyomunun bu kısmını kendiliğinden verir.

## Bir ordinalin elemanları

::: proposition prop:wo-ordinal-elements (Ordinallerin elemanları)
$\alpha$ bir ordinal olsun.

1. $\alpha$'nın her $\beta$ elemanı bir ordinaldir ve $\beta = \alpha_\beta$'dır; yani $\alpha$'nın $\beta$'nın altındaki dilimidir.
2. $\beta$ bir ordinal ve $\beta \cong \alpha$ ise $\beta = \alpha$'dır.
:::

::: proof
1. $\beta \in \alpha$ olsun. $\alpha$ geçişken olduğundan $\beta \subseteq \alpha$. $\beta$'nın altındaki dilim $\alpha_\beta = \{x \in \alpha : x \in \beta\} = \beta \cap \alpha = \beta$'dır. Dolayısıyla $\beta$, $\alpha$'nın bir alt kümesi olarak $\in$ ile iyi sıralanır. Geriye $\beta$'nın geçişken olduğunu görmek kalır. $z \in y$ ve $y \in \beta$ olsun. O zaman $y \in \alpha$ ve $\alpha$ geçişken olduğundan $z \in \alpha$. Şimdi $z \in y$ ve $y \in \beta$, $\alpha$'nın elemanları arasındaki bağıntılardır ve $\in$, $\alpha$ üzerinde geçişken bir bağıntıdır. Dolayısıyla $z \in \beta$.
2. $f : \alpha \to \beta$ bir izomorfizma olsun. $S = \{x \in \alpha : f(x) \ne x\}$ kümesi $\alpha$'nın bir alt kümesidir. Boş değilse, en küçük elemanı $x$ olsun. O zaman her $y \in x$ için $f(y) = y$. $f$ bir izomorfizma olduğundan, $\beta$'nın $f(x)$'in altındaki elemanları, $\alpha$'nın $x$'in altındaki elemanlarının görüntüleridir. Madde 1, $\alpha$ ve $\beta$'ya uygulanırsa şunu verir:
$$ f(x) = \beta_{f(x)} = \{f(y) : y \in x\} = \{y : y \in x\} = x , $$
ve bu yanlıştır. Dolayısıyla $S$ boştur, $f$ özdeşlik fonksiyonudur ve $\alpha = \beta$.
:::

::: lean prop:wo-ordinal-elements
:::

Madde 1, tanımın von Neumann biçimidir: bir ordinal, altındaki ordinallerin kümesidir, $\alpha = \{\beta : \beta \in \alpha\}$ ve bunların her biri işaret ettiği dilimdir. Madde 2, iyi sıralamaların bir izomorfizma tipinde en çok bir ordinal bulunduğunu söyler. @sec:wo-order-types tek bir ordinal bulunduğunu gösterir.

## Herhangi iki ordinal karşılaştırılabilir

::: proposition prop:wo-ordinal-trichotomy (Ordinaller doğrusal sıralıdır)
$\alpha$ ve $\beta$ ordinalleri için $\alpha \in \beta$, $\alpha = \beta$ ve $\beta \in \alpha$ durumlarından tek biri geçerlidir. Ayrıca $\alpha \in \beta$ ancak ve ancak $\alpha \subsetneq \beta$ ise doğrudur.
:::

::: proof
@thm:wo-comparison gereğince $\alpha \cong \beta$ ya da bir $\gamma \in \beta$ için $\alpha \cong \beta_\gamma$ ya da bir $\delta \in \alpha$ için $\alpha_\delta \cong \beta$. @prop:wo-ordinal-elements gereğince $\beta_\gamma = \gamma$ bir ordinaldir, dolayısıyla ikinci durumda aynı önermenin madde 2'si gereğince $\alpha = \gamma \in \beta$ olur. Aynı biçimde birinci durum $\alpha = \beta$, üçüncü durum $\beta \in \alpha$ verir. En çok biri geçerlidir: $\alpha \in \alpha$ yanlıştır ve $\alpha \in \beta \in \alpha$, $\alpha$'nın geçişkenliğiyle $\alpha \in \alpha$ verir.

$\alpha \in \beta$ ise $\beta$ geçişken olduğundan $\alpha \subseteq \beta$ ve $\alpha \ne \beta$. Tersine, $\alpha \subsetneq \beta$ ise $\alpha = \beta$ yanlıştır ve $\beta \in \alpha$ olsaydı $\alpha \subseteq \beta$ olduğundan $\beta \in \beta$ olurdu. Dolayısıyla $\alpha \in \beta$.
:::

::: lean prop:wo-ordinal-trichotomy
:::

Demek ki ordinaller üzerindeki $<$ sıralaması $\in$'dir ve $\le$ sıralaması $\subseteq$'dir. $\alpha \le \beta$ ifadesini üç biçimde okuyabilirsiniz: $\alpha$, $\beta$'dan önce gelir ya da $\beta$'dır; $\alpha$, $\beta$'nın bir parçasıdır; $\alpha$ iyi sıralaması, $\beta$'nın bir başlangıç dilimine ya da $\beta$'ya izomorftur.

## Ordinal kümeleri

::: proposition prop:wo-sup (Ordinal kümeleri)
1. Ordinallerden oluşan her boş olmayan $S$ kümesinin bir en küçük elemanı vardır, bu da $\bigcap S$'dir.
2. Ordinallerden oluşan geçişken bir küme bir ordinaldir.
3. Ordinallerden oluşan her $S$ kümesi için $\bigcup S$ bir ordinaldir ve $S$'nin en küçük üst sınırıdır: her $\alpha \in S$ için $\alpha \le \gamma$ olan en küçük $\gamma$ ordinalidir.
:::

::: proof
1. $\alpha \in S$ alın. $\alpha \cap S$ boşsa $S$'nin hiçbir elemanı $\alpha$'nın altında değildir ve @prop:wo-ordinal-trichotomy gereğince $\alpha$, $S$'nin en küçük elemanıdır. Değilse $\alpha \cap S$, $\alpha$'nın boş olmayan bir alt kümesidir ve $\alpha$ sıralamasında bir en küçük $\beta$ elemanı vardır. O zaman $\beta$, $S$'nin en küçük elemanıdır: $\gamma \in \beta$ olan bir $\gamma \in S$ elemanı, $\alpha$ geçişken olduğundan $\alpha$'dadır, yani $\beta$'nın altında $\alpha \cap S$ içindedir. En küçük eleman $\mu$, $S$'nin her elemanının alt kümesidir, dolayısıyla $\mu \subseteq \bigcap S$ ve $\mu \in S$ olduğundan $\bigcap S \subseteq \mu$.
2. $T$, ordinallerden oluşan geçişken bir küme olsun. @prop:wo-ordinal-trichotomy gereğince $\in$ bağıntısı $T$ üzerinde kesin bir doğrusal sıralamadır: yansımasızdır, $T$'nin elemanları geçişken küme olduğundan geçişkendir ve herhangi iki eleman karşılaştırılabilir. Madde 1 gereğince $T$'nin boş olmayan her alt kümesinin bir en küçük elemanı vardır. Dolayısıyla $T$ bir ordinaldir.
3. @prop:wo-ordinal-elements gereğince $\bigcup S$ ordinallerden oluşan bir kümedir. Geçişkendir: $y \in x \in \bigcup S$ ise bir $\alpha \in S$ için $x \in \alpha$ ve $\alpha$ geçişken olduğundan $y \in \alpha$. Madde 2 gereğince bir ordinaldir. Her $\alpha \in S$ için $\alpha \subseteq \bigcup S$, yani $\alpha \le \bigcup S$. Her $\alpha \in S$ için $\alpha \le \gamma$ ise her $\alpha$ için $\alpha \subseteq \gamma$, dolayısıyla $\bigcup S \subseteq \gamma$, yani $\bigcup S \le \gamma$.
:::

::: lean prop:wo-sup
:::

$S$'nin supremumu olan $\bigcup S$ için $\sup S$ yazarız. $S$'nin bir en büyük elemanı varsa $\sup S$ odur. Örneğin $\sup \{2, 5, 3\} = 2 \cup 5 \cup 3 = 5$. Yoksa $\sup S$ yeni bir ordinaldir: $\sup \{0, 2, 4, 6, \dots\} = \omega$ ve bu, kümenin elemanı değildir.

Birleşim aksiyomu (@def:zfc-union) $\bigcup S$'yi bir küme yapar. Madde 3, $S$'nin bir küme olmasını gerektirir. Sonraki kısımlar bunun atlanamayacağını gösterir: ordinaller bir küme oluşturmaz ve “bütün ordinallerin supremumu” yoktur.

::: check chk:wo-ordinals
1. Bu kümelerden hangileri ordinaldir: $\{0, 1, 3\}$, $\{0, 1, 2, 3\}$, $\{0, \{0\}, \{\{0\}\}\}$, $\omega \setminus \{0\}$?
2. $\sup \{1, 4\}$, $\sup \omega$ ve $\sup (\omega + 1)$ nedir?
3. Herhangi $\alpha$ ve $\beta$ ordinalleri için $\alpha \cap \beta$'nın bir ordinal olduğunu gösterin ve hangisi olduğunu söyleyin.
:::

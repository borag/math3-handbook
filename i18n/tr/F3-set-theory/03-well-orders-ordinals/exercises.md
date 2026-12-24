---
title: Alıştırmalar
source: content/F3-set-theory/03-well-orders-ordinals/exercises.md
source_hash: "762b63b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:wo-which-orders {level=1}
Bunlardan hangileri iyi sıralamadır? İyi sıralama olmayan her biri için en küçük elemanı olmayan, boş olmayan bir alt küme verin.

1. $\{n^2 : n \in \mathbb{N}\}$ kümesi, olağan sıralamayla.
2. $\{-\tfrac{1}{n} : n \ge 1\}$ kümesi, $\mathbb{Q}$'nun olağan sıralamasıyla.
3. $\mathbb{N}$ kümesi, önce çift sayılar olağan sıralamalarıyla, sonra tek sayılar olağan sıralamalarıyla gelecek biçimde sıralanmış olarak.
4. $\mathbb{N} \times \mathbb{N}$ kümesi, $m + n < m' + n'$ olduğunda ya da $m + n = m' + n'$ ve $m < m'$ olduğunda $(m, n) < (m', n')$ sıralamasıyla.
5. $\mathbb{Z}$ kümesi, $0, -1, 1, -2, 2, -3, 3, \dots$ biçiminde sıralanmış olarak.
6. a ve b harflerinden oluşan sonlu dizgilerin kümesi, sözlük sıralamasıyla. Burada bir dizgi, kendisiyle başlayan her daha uzun dizgiden önce gelir.
:::

::: exercise exr:wo-finite-types {level=1}
1. Her sonlu iyi sıralamanın sıra tipini verin: olağan sıralamalı $\{3, 7, 11\}$; $\{1, 2\}$ kümesinin alt kümelerinin, önce büyüklüğe göre, sonra sözlük sıralamasına göre sıralanmış kümesi; boş sıralama.
2. $\mathbb{N}$ kümesinin $1 < 2 < 3 < \dots < 0$ sıralamasıyla $\omega + 1$ tipinde olduğunu gösterin. $\omega + 1 = \omega \cup \{\omega\}$ ile arasındaki izomorfizmayı verin.
3. İki küme aynı olsa da madde 2'deki sıralamanın, olağan sıralamalı $\mathbb{N}$ ile izomorf olmadığını gösterin.
:::

::: exercise exr:wo-successor-limit {level=1}
Her ordinal için $0$ mı, ardıl mı, yoksa limit mi olduğunu söyleyin. Her ardıl $\beta + 1$ için $\beta$'yı verin.

1. $5$
2. $\omega$
3. $\omega + 1$
4. $\omega \cdot 2$, yani $\{0, 1\} \times \mathbb{N}$ kümesinin tipi
5. $\{0, 1\} \times \mathbb{N}$ kümesinin, hepsinden sonra bir nokta daha eklenmiş hâlinin tipi
6. $\omega^2$, yani $\mathbb{N} \times \mathbb{N}$ kümesinin sözlük sıralamasındaki tipi
7. $\sup \{2, 4, 6\}$ ve $\sup \{2n : n \in \omega\}$
:::

::: exercise exr:wo-segments-small {level=1}
1. $\omega + 1$ sıralamasının başlangıç dilimlerini listeleyin. Bunlardan hangileri öz dilimdir, hangileri $(\omega + 1)_a$ biçimindedir?
2. $\{0, 1\} \times \mathbb{N}$ kümesinde $\{0\} \times \mathbb{N}$ kümesinin bir başlangıç dilimi olduğunu gösterin ve onu bir noktanın altındaki dilim olarak yazın.
3. Bir doğrusal sıralamanın başlangıç dilimlerinin birleşiminin bir başlangıç dilimi olduğunu, kesişiminin de öyle olduğunu gösterin.
:::

::: exercise exr:wo-increasing {level=2}
@lem:wo-increasing ifadesini ikinci bir yolla ispatlayın. $f : W \to W$ artan olsun ve bir $x$ için $f(x) < x$ olsun. $x > f(x) > f(f(x)) > \dots$ olduğunu gösterin ve @prop:wo-basic-facts içindeki madde 4'ten bir çelişki çıkarın. Sonra lemmanın, en küçük elemanı olan bir sıralama olan $[0, 1]$ aralığındaki rasyonel sayılar için geçerli olmadığını bir örnekle gösterin.
:::

::: exercise exr:wo-iso-unique {level=2}
@prop:wo-iso-unique önermesini @lem:wo-increasing kullanmadan ispatlayın. $f, g : A \to B$ izomorfizmalar olsun ve birbirinden farklı olsunlar. $a$, $A$'nın $f(a) \ne g(a)$ olan en küçük elemanı olsun ve $f(a) < g(a)$ diyelim. $f(a)$'nın $g$'nin görüntü kümesinde olmadığını gösterin ve sonucu çıkarın.
:::

::: exercise exr:wo-lex-not-iso {level=2}
$2 = \{0, 1\}$ kümesi $0 < 1$ ile sıralansın. $\omega \times 2$ ve $2 \times \omega$ üzerindeki sözlük sıralamalarını düşünün.

1. $\omega \times 2$ sıralamasının $\omega$ ile izomorf olduğunu gösterin ve izomorfizmayı verin.
2. $2 \times \omega$ sıralamasının $\omega$ ile izomorf olmadığını gösterin.
3. İki sıralamayı da @fig:wo-opening içindeki gibi nokta dizileri olarak çizin.
:::

::: exercise exr:wo-transitive-ordinals {level=2}
1. Şu kümelerden hangileri ordinallerden oluşan geçişken kümelerdir ve dolayısıyla @prop:wo-sup gereğince ordinaldir: $\{0, 1, 2, \omega\}$, $\omega \cup \{\omega, \omega + 1\}$, $\{\alpha \in \omega + 1 : \alpha \ne 3\}$?
2. $\alpha$ ve $\beta$ ordinal iken $\alpha \cap \beta$ kümesinin bir ordinal olduğunu ve $\alpha \cup \beta$ kümesinin de öyle olduğunu gösterin.
3. Ordinal olmayan bir geçişken küme verin.
:::

::: exercise exr:wo-descending {level=2}
$(L, <)$, sonsuz azalan bir $x_0 > x_1 > x_2 > \dots$ dizisi olmayan bir doğrusal sıralama olsun. $L$'nin bir iyi sıralama olduğunu gösterin. Seçimin şu biçimini kullanın: $S \subseteq L$ boş değilse ve $S$'nin her elemanının altında $S$'den bir eleman varsa, her $x \in S$ için $g(x) < x$ olan bir $g : S \to S$ fonksiyonu vardır. Bölüm 7 bu ilkeyi, yani bağımlı seçimi ifade eder ve bunun seçim aksiyomundan nasıl çıktığını gösterir.
:::

::: exercise exr:wo-compute-type {level=2 compute=true}
`examples/F3/wellorder` paketini ya da kendi programınızı kullanın.

1. @alg:wo-check algoritmasını $\{0, 1, 2, 3, 4\}$ kümesi üzerinde, $(3x \bmod 5) < (3y \bmod 5)$ olduğunda $x \mathrel{R} y$ olan bağıntıya uygulayın. Döndürdüğü listeyi ve her dilimin sıra tipini verin.
2. Madde 1'deki bağıntıya $(4, 0)$ ikilisini ekleyerek bağıntıyı iyi sıralama olmaktan çıkarın. Algoritmanın hangi turu en küçük eleman bulamaz?
3. @alg:wo-compare ile madde 1'deki sıralamayı, $\{0, 1, 2\}$ üzerindeki $2 < 0 < 1$ sıralamasıyla karşılaştırın. Hangi durum geçerlidir ve eşleştirme nedir?
:::

::: exercise exr:wo-comparison {level=3}
Bu alıştırma, ordinaller üzerinden @thm:wo-comparison için ikinci bir ispat verir.

1. @prop:wo-ordinal-trichotomy önermesini doğrudan ispatlayın. $\gamma = \alpha \cap \beta$ kümesinin bir ordinal olduğunu gösterin. $\gamma \ne \alpha$ ise $\gamma$'nın $\alpha \setminus \gamma$ kümesinin en küçük elemanı olduğunu, dolayısıyla $\gamma \in \alpha$ olduğunu gösterin. $\gamma = \alpha$ ya da $\gamma = \beta$ olduğu sonucuna varın, çünkü aksi hâlde $\gamma \in \alpha \cap \beta = \gamma$ olurdu.
2. @prop:wo-ordinal-elements, @prop:wo-sup ve @thm:wo-ordinal-type ispatlarının @thm:wo-comparison sonucunu yalnızca @prop:wo-ordinal-trichotomy aracılığıyla kullandığını kontrol edin.
3. @thm:wo-comparison sonucunu @thm:wo-ordinal-type ve madde 1'den çıkarın.
:::

::: exercise exr:wo-embed-in-q {level=3}
Bir doğrusal sıralamada iki eleman arasında üçüncü bir eleman varsa sıralamaya *yoğun*, en küçük ve en büyük elemanı yoksa sıralamanın *uç noktası yok* denir. $A$ ve $B$, boş olmayan ve uç noktası bulunmayan sayılabilir yoğun doğrusal sıralamalar olsun. $A \cong B$ olduğunu ispatlayın. $A$'yı $a_0, a_1, \dots$ ve $B$'yi $b_0, b_1, \dots$ olarak listeleyin ve @thm:wo-countable-in-q ispatındaki gibi adım adım bir izomorfizma kurun. Çift numaralı adımlarda henüz eşleşmemiş ilk $a_i$'ye $B$'de bir eş verin. Tek numaralı adımlarda henüz eşleşmemiş ilk $b_j$'ye $A$'da bir eş verin. $\mathbb{Q} \cong \mathbb{Q} \cap (0, 1)$ olduğu sonucuna varın.
:::

::: exercise exr:wo-bounded {level=3}
1. $S$ bir ordinaller kümesi olsun. $S$'de bulunmayan en küçük bir ordinalin olduğunu gösterin.
2. $\beta < \alpha \in S$ iken $\beta \in S$ olması anlamında aşağıya doğru kapalı olan bir $S$ ordinaller kümesinin bir ordinal olduğunu gösterin.
3. Bütün limit ordinallerin sınıfının bir küme olmadığını gösterin. İpucu: her $\alpha$ ordinali için, $\alpha + 1$ sıralamasının ardından bir $\mathbb{N}$ kopyası gelen sıralamanın @thm:wo-ordinal-type gereğince bir sıra tipi vardır. Bu tipin $\alpha$'nın üstünde bir limit ordinal olduğunu gösterin.
4. Bütün ardıl ordinallerin sınıfının bir küme olmadığını gösterin.
:::

::: exercise exr:wo-real-countable {level=3}
$W \subseteq \mathbb{R}$, $\mathbb{R}$'nin olağan sıralamasıyla iyi sıralanmış olsun. $W$'nin en büyük eleman olmayan her $x$ elemanı için $x'$, onun $W$ içindeki hemen sonraki elemanı olsun (@prop:wo-basic-facts). Seçim gerektirmeyen bir kuralla $x < q_x < x'$ olan bir $q_x$ rasyonel sayısı seçin. $x \mapsto q_x$ dönüşümünün birebir olduğunu gösterin ve $W$'nin sayılabilir olduğu sonucuna varın. $\omega_1$'in $\mathbb{R}$'nin hiçbir alt kümesinin tipi olmadığını çıkarın.
:::

::: exercise exr:wo-order-preserving-type {level=3}
$A$ ve $B$ iyi sıralı olsun ve $f : A \to B$ artan olsun, ama bir başlangıç dilimi üzerine olması gerekmesin. $\operatorname{type}(A) \le \operatorname{type}(B)$ olduğunu gösterin. İpucu: değilse, bir $a$ için $B \cong A_a$ olur ve $A$'dan $A_a$'ya artan bir dönüşüm elde edersiniz. Bir $\alpha$ ordinalinin her alt kümesinin sıra tipinin en çok $\alpha$ olduğu sonucuna varın.
:::

::: exercise exr:wo-burali-forti-paper {level=4 source=buraliforti1897}
Burali-Forti'nin 1897 tarihli makalesini, van Heijenoort'un kaynak kitabının İngilizce çevirisinde, girişiyle birlikte okuyun [@vanheijenoort1967]. Burali-Forti hangi sıralamaya mükemmel sıralı sınıf dedi ve bu, Cantor'un iyi sıralamasından nasıl ayrılır? Kendi akıl yürütmesinden ne sonuç çıkardı? Sonucunu @thm:wo-burali-forti ile karşılaştırın ve bu akıl yürütmenin nasıl bir paradoks olarak tanındığını söylemek için Moore ve Garciadiego'nun makalesini [@moore1981] kullanın.
:::

::: exercise exr:wo-von-neumann-paper {level=4 source=vonneumann1923}
Von Neumann'ın sonlu ötesi sayılar üzerine 1923 tarihli makalesini, Almancasından ya da van Heijenoort'un kaynak kitabının İngilizce çevirisinden okuyun [@vanheijenoort1967]. Onun ordinal tanımını yazın ve @def:wo-ordinal ile ve @prop:wo-ordinal-elements içindeki madde 1 ile karşılaştırın. Bu bölümün hangi teoremi her iyi sıralı kümenin bir ordinali olduğunu söyler ve ispatı neden değiştirme aksiyomuna ihtiyaç duyar?
:::

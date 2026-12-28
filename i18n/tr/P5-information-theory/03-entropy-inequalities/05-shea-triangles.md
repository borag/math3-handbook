---
title: Bir çizgenin kopyalarını sayma
source: content/P5-information-theory/03-entropy-inequalities/05-shea-triangles.md
source_hash: "a4ac68ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çizgenin $m$ ayrıtı vardır. Kaç üçgeni olabilir? $K_5$ tam çizgesinin 10 ayrıtı ve 10 üçgeni vardır. $K_{10}$'un 45 ayrıtı ve 120 üçgeni vardır.

Bir üçgen üç köşesiyle belirlenir ve köşelerinin üç çifti birer ayrıttır. Demek ki üçgenler üç koordinatlı noktalardır, gölgeler de @fig:shea-triangle içindeki gibi ayrıt kümeleridir.

::: figure fig:shea-triangle {fig=p5-shea-triangle width=0.85}
Köşelerinin bir sırasıyla birlikte bir üçgen, bir $(x, y, z)$ noktasıdır. Üç gölgesi $(x, y)$, $(x, z)$ ve $(y, z)$, her biri bir yönle birlikte alınan üç ayrıttır. $m$ ayrıtlı bir çizgenin böyle $2m$ çifti vardır, bu yüzden her gölgenin en çok $2m$ noktası vardır.
:::

::: proposition prop:shea-triangles (Üçgenler ve ayrıtlar) {lean="none: not in Mathlib"}
$m$ ayrıtlı bir çizgenin en çok $\frac{\sqrt2}3 m^{3/2}$ üçgeni vardır.
:::

::: proof
$T$ üçgenlerin sayısı ve $T \ge 1$ olsun. $A$, $xy$, $xz$ ve $yz$ birer ayrıt olacak biçimdeki bütün $(x, y, z)$ köşe üçlülerinin kümesi olsun. Bir üçgenin üç köşesinin 6 sıralaması vardır, bu yüzden $|A| = 6T$ olur. $A$'nın üç izdüşümünün her biri, $xy$'nin ayrıt olduğu $(x, y)$ çiftlerinin kümesinde bulunur. Bu kümenin, her ayrıt için iki tane olmak üzere, $2m$ elemanı vardır. @cor:shea-projections bize $(6T)^2 \le (2m)^3$ verir. Dolayısıyla $T \le \frac{\sqrt8}6 m^{3/2} = \frac{\sqrt2}3 m^{3/2}$.
:::

$K_5$ için sınır $14.9$, sayı $10$'dur; $K_{10}$ için sınır $142.3$, sayı $120$'dir. $K_n$ için üçgen sayısının sınıra oranı şudur:
$$ \frac{n (n - 1)(n - 2)}{(n (n - 1))^{3/2}} = \frac{n - 2}{\sqrt{n (n - 1)}} , $$
Bu oran 1'e yakınsar. Demek ki ne $\frac32$ üssü ne de $\frac{\sqrt2}3$ çarpanı daha küçük olabilir.

## Saymanın üç yolu

Üçgenin yerine başka bir $F$ çizgesi alınca neyi saydığımızı söylememiz gerekir. $F$ ve $G$ çizgeler olsun.

::: definition def:shea-homomorphism (Homomorfizmalar ve kopyalar) {lean="none: Mathlib has homomorphisms as SimpleGraph.Hom and labeled copies as SimpleGraph.Copy"}
$F$'den $G$'ye bir *homomorfizma*, $F$'nin her $uv$ ayrıtı için $\varphi(u) \varphi(v)$, $G$'nin bir ayrıtı olacak biçimde bir $\varphi : V(F) \to V(G)$ dönüşümüdür. Homomorfizmaların sayısı $\hom(F, G)$'dir. $F$'nin $G$'deki bir *etiketli kopyası*, birebir bir homomorfizmadır. $F$'nin $G$'deki bir *kopyası*, $G$'nin $F$'ye izomorf olan bir alt çizgesidir.
:::

$F$'nin iki köşesi, komşu değillerse, bir homomorfizma altında aynı görüntüye sahip olabilir. Her etiketli kopyanın görüntüsü bir kopyadır. Her kopya tam $\operatorname{aut}(F)$ tane etiketli kopyanın görüntüsüdür; burada $\operatorname{aut}(F)$, $F$'den kendisine giden izomorfizmaların sayısıdır. Buradan
$$ \operatorname{aut}(F) \cdot (\text{kopya sayısı}) = (\text{etiketli kopya sayısı}) \le \hom(F, G) . $$ {#eq:shea-copies}
Üçgenin bütün köşeleri komşudur, bu yüzden üç sayım yalnızca 6 çarpanıyla ayrılır. $C_4$ döngüsü için çarpan 8'dir ve seyrek bir çizgeye giden homomorfizmaların çoğu birebir değildir. $x, y, x, z, x$ kapalı yürüyüşü bunlardan biridir.

## Ağırlıklı örtüler

Üçgen için, Shearer eşitsizliğinde her ayrıtın ağırlığı $\frac12$ idi. $F$ için ayrıtlar üzerinde öyle ağırlıklara ihtiyacımız vardır ki her köşe en az 1 alsın.

::: definition def:shea-cover (Kesirli ayrıt örtüsü) {lean="none: not in Mathlib"}
$F$, her köşesi bir ayrıt üzerinde bulunan bir çizge olsun. Her ayrıta bir $w(e) \ge 0$ sayısı veren ve her $v$ köşesi için $\sum_{e \ni v} w(e) \ge 1$ koşulunu sağlayan bir $w$ fonksiyonuna $F$'nin bir **kesirli ayrıt örtüsü** (fractional edge cover) denir. Bir kesirli ayrıt örtüsünün $\sum_e w(e)$ toplam ağırlığının en küçük değerini $\rho(F)$ ile gösteririz.
:::

En küçük toplam ağırlığa ulaşılır. Bir $w$ örtüsünün 1'den büyük bir ağırlığı varsa onu 1'e indirebiliriz: bu ayrıtın uçlarındaki toplamlar hâlâ en az 1'dir ve toplam ağırlık azalır. Bu yüzden yalnızca $[0, 1]^{E(F)}$ içindeki örtülere bakabiliriz. Bunlar kapalı ve sınırlı bir küme oluşturur, çünkü her koşul sürekli fonksiyonlar arasında, eşitliğe izin veren bir eşitsizliktir. Küme boş değildir: her köşe bir ayrıt üzerinde bulunduğundan her ayrıtta 1 ağırlığı bir örtüdür. Toplam ağırlık süreklidir, bu yüzden bu kümede bir en küçük değeri vardır (@thm:cpt-heine-borel, @thm:mcont-extreme-value).

::: example ex:shea-covers (Bazı değerler)
Bir örtünün koşullarını bütün köşeler için toplayın. Her ayrıt iki kez sayılır, bu yüzden $2 \sum_e w(e) \ge |V(F)|$ ve $\rho(F) \ge \frac12 |V(F)|$ olur. $F$'nin her köşesinin derecesi aynı $r \ge 1$ sayısıysa $\frac1r$ ağırlıkları eşitlik verir. Demek ki döngüler için $\rho(C_k) = \frac k2$, $k \ge 2$ olan tam çizgeler için $\rho(K_k) = \frac k2$ olur.

$r$ ışınlı bir yıldızın değeri farklıdır. Dıştaki her köşe yalnız bir ayrıt üzerinde bulunur, bu yüzden her ayrıtın ağırlığı en az 1'dir ve $\rho = r$ olur. Üç ayrıtlı yol için, dıştaki iki ayrıtın 1 ağırlığına ihtiyacı vardır, ortadaki ayrıtın ağırlığı ise 0 olabilir. Dolayısıyla $\rho = 2$.
:::

::: theorem thm:shea-friedgut-kahn (Homomorfizmalar ve ayrıtlar) {lean="none: not in Mathlib"}
$F$, her köşesi bir ayrıt üzerinde bulunan bir çizge ve $G$, $m \ge 1$ ayrıtlı bir çizge olsun. O zaman
$$ \hom(F, G) \le (2m)^{\rho(F)} . $$
Demek ki $G$'de $F$'nin en çok $(2m)^{\rho(F)}/\operatorname{aut}(F)$ kopyası vardır.
:::

::: proof
$V(F) = [n]$ olsun ve bir $\varphi$ homomorfizmasını $(\varphi(1), \ldots, \varphi(n))$ vektörü olarak yazın. $A$ bu vektörlerin kümesi olsun, yani $|A| = \hom(F, G)$. $A$ boşsa ispatlanacak bir şey yoktur. $w$, $F$'nin toplam ağırlığı $\rho(F)$ olan bir kesirli ayrıt örtüsü olsun.

$S_e$ kümeleri olarak $F$'nin $e = \{i, j\}$ ayrıtlarını alın. $A_{S_e}$ izdüşümü yalnızca $G$'nin komşu köşelerinden oluşan $(\varphi(i), \varphi(j))$ çiftlerini içerir, bu yüzden en çok $2m$ elemanı vardır. Örtü koşulu, @cor:shea-projections içindeki madde 2'nin koşuludur. Bu nedenle
$$ \hom(F, G) \le \prod_{e} |A_{S_e}|^{w(e)} \le (2m)^{\sum_e w(e)} = (2m)^{\rho(F)} . $$
Son iddia @eq:shea-copies bağıntısından çıkar.
:::

::: example ex:shea-five-cycle (Tam çizgede döngüler)
$C_5$'ten $K_5$'e bir homomorfizma, 5-döngünün, komşuların renkleri farklı olacak biçimde, 5 renkle boyanmasıdır. Bunlardan $4^5 - 4 = 1020$ tane vardır ve sınır $20^{5/2} = 1789$'dur. Program, $5^5$ dönüşümün hepsini deneyerek 1020'yi bulur. 4-döngü için sınır $\hom(C_4, G) \le (2m)^2$ olur.
:::

$\rho(F)$ her $F$ için en iyi üs müdür? Friedgut ve Kahn öyle olduğunu ispatladı [@friedgutkahn1998]. Her $F$ için öyle $c > 0$ ve $m_0$ vardır ki her $m \ge m_0$ için, en çok $m$ ayrıtlı bir çizgede $F$'nin en az $c \, m^{\rho(F)}$ kopyası bulunur. Bir ispat Galvin'in ders notlarındadır [@galvin2014, Kısım 4]. Düzenli $F$ için bunu $K_n$ tam çizgeleri gösterir: bunların $m \approx \frac{n^2}2$ ayrıtı ve yaklaşık $n^k = n^{2 \rho(F)}$ etiketli kopyası vardır; burada $k = |V(F)|$'dir. $r$ ışınlı bir yıldız için tek bir büyük yıldız alın: onda yaklaşık $m^r$ etiketli kopya vardır.

::: check chk:shea-triangles
1. Köşelerinden birinde bir ayrıtı daha olan bir üçgen için $\rho$'yu ve @thm:shea-friedgut-kahn sınırını bulun.
2. Teorem neden $F$'nin her köşesinin bir ayrıt üzerinde bulunmasını gerektirir?
3. $C_4$'ten bir ayrıtlı bir çizgeye kaç homomorfizma vardır? Sınırla karşılaştırın.
:::

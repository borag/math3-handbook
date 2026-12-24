---
title: Teoremin ifadesi
source: content/G9-differential-topology/09-h-cobordism-theorem/02-hcob-statement.md
source_hash: "04479804"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:hcob-h-cobordism (h-kobordizm) {lean="none: Mathlib has no cobordism relation"}
$W$, $V$'den $V'$'ye bir [[cobordism|kobordizm]] olsun: $\partial W = V \sqcup V'$ olan kompakt bir manifold. $V \to W$ ve $V' \to W$ içermeleri homotopi denklikleri ise $W$'ye **h-kobordizm** (h-cobordism) denir. Böyle bir h-kobordizm varsa $V$ ile $V'$ *h-kobordanttır*.
:::

h harfi homotopinin yerine geçer. Daha önce olduğu gibi $n$, $W$'nin boyutudur, dolayısıyla $V$ ve $V'$ $n - 1$ boyutludur. Bir silindir bir h-kobordizmdir. $V = \emptyset$ ise bir $W$ h-kobordizmi boştur, $V'$ de boştur. Bu durumu dışarıda bırakıyoruz. *Basit bağlantılı* bir uzay, tanım gereği, boş değildir ve yol bağlantılıdır.

Bir h-kobordizm için, çiftin tam dizisi gereğince (@prop:exc-pair-sequence), $H_*(W, V) = 0$ ve $H_*(W, V') = 0$ olur. Hesaplayabildiğimiz koşul budur. Temel gruplar aşikâr olduğunda bu koşul tanıma denktir.

::: proposition prop:hcob-homology-form (Homoloji yeterlidir) {lean="none: Mathlib has no relative homology of a pair of manifolds"}
$W$, $\partial W = V \sqcup V'$ olan kompakt bir manifold olsun ve $W$, $V$ ve $V'$ basit bağlantılı olsun. O zaman aşağıdakiler denktir.

1. $W$ bir h-kobordizmdir.
2. $H_*(W, V) = 0$.
3. $H_*(W, V') = 0$.
:::

1'in 2 ve 3'ü gerektirdiği yukarıda söylendi. 2 ile 3'ün denk olduğu @exr:hcob-other-side alıştırmasıdır. 2 ve 3'ten 1'e dönüş adımı, Whitehead'in ispatlamadığımız bir teoremidir. CW komplekslerine homotopi denk olan basit bağlantılı uzaylar arasındaki bir dönüşüm, bütün homoloji gruplarında izomorfizmalar doğuruyorsa bir homotopi denkliğidir [@hatcher2002, Kısım 4.2; @whitehead1949]. Bunu yalnızca “h-kobordizm” sözcüğü için kullanıyoruz. Sonraki teoremin varsayımı homoloji üzerinedir ve ispatı Whitehead'in teoremine ihtiyaç duymaz.

::: theorem thm:hcob-h-cobordism (Smale) {lean="none: Mathlib has no handle decompositions"}
$W$, boyutu $n \geq 6$ ve sınırı $\partial W = V \sqcup V'$ olan kompakt bir manifold olsun. $W$, $V$ ve $V'$ basit bağlantılı olsun ve $H_*(W, V; \mathbb{Z}) = 0$ olsun. O zaman öyle bir
$$ W \to V \times [0, 1] $$ {#eq:hcob-cylinder}
difeomorfizması vardır ki her $x \in V$ noktasını $(x, 0)$ noktasına gönderir. Özel olarak $V'$, $V$'ye difeomorftur.
:::

Bu, Smale'in **h-kobordizm teoremi**dir (h-cobordism theorem) [@smale1962]. İspat sonraki dört kısmı kaplar ve @sec:hcob-matrix kısmında biter. Aşağıdaki tablo her varsayımın nerede kullanıldığını söyler. İspatı okuduğunuzda tabloya geri dönün.

| Varsayım | Kullanıldığı yer | Verdiği şey |
| --- | --- | --- |
| $W$ kompakttır | @cor:hndl-existence | sonlu sayıda kulp |
| $W$, $V$ ve $V'$ bağlantılıdır | @prop:hndl-one-zero-handle | $0$ ve $n$ indeksli kulp yoktur |
| $\pi_1(W) = 1$ | @prop:hcob-index-0-1 | 1-kulplar 3-kulplarla takas edilir |
| $\pi_1(V) = 1$ | @lem:hcob-levels | bir kuşak küresinin tümleyeni basit bağlantılıdır, dolayısıyla Whitney diskleri vardır |
| $\pi_1(V') = 1$ | yukarıdan bakınca aynısı | son iki indeks |
| $H_*(W, V) = 0$ | @thm:hcob-basis | matrisler birim matrislere dönüşür |
| $n \geq 6$ | @thm:hcob-second-cancellation | boyutu en az $5$ olan bir düzey ve $2$ ile $3$ indeksleri için yer |

Bir varsayım eksikse ne olur? $H_*(W, V) \neq 0$ için sonuç yanlıştır, çünkü bir silindirin bağıl homolojisi $0$'dır. Temel gruplar için @sec:hcob-spheres ve @sec:hcob-limits kısımlarında karşı örnekler vardır. $5$ boyutunda teorem pürüzsüz manifoldlar için yanlıştır.

::: pitfall pit:hcob-only-ends (Uçların eşit olması yetmez)
$V$ ile $V'$'nün difeomorf olması yeterli değildir. $S^5 \times [0, 1]$ manifoldunu alın ve $S^3 \times S^3$ ile bağlantılı toplamını oluşturun. Bu, $S^5$'ten $S^5$'e bir kobordizmdir; basit bağlantılıdır ve uçları da basit bağlantılıdır. Ama $H_3(W, V) = \mathbb{Z}^2$ olur ve $W$ bir silindir değildir.
:::

::: check chk:hcob-statement
1. $V$ basit bağlantılı ve $W = V \times [0, 1]$ olsun. @thm:hcob-h-cobordism teoreminin her varsayımını kontrol edin.
2. İçinden bir açık yuvar çıkarılmış $D^n$ bir h-kobordizm midir? Neyden neye?
3. $V$ ve $V'$ uçlarının her biri iki bileşenli olan bir kobordizm için tablonun hangi satırına ihtiyacınız olurdu?
:::

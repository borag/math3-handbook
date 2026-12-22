---
title: Faktör-kritik çizgeler
source: content/D3-graph-theory/02-general-matchings/04-gmat-factor-critical.md
source_hash: "178c6715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:gmat-opening içinde tek sayıda köşesi olan her bileşen, hangi köşesinden vazgeçerse vazgeçsin, mükemmel eşlemeden bir köşe eksik kalır. Bu tür çizgeler, @sec:gmat-gallai-edmonds içindeki yapı teoreminin parçalarıdır.

## Faktör-kritik çizgeler ve ayrıt sayısı tek sayı olan kulaklar

::: definition def:gmat-factor-critical (Faktör-kritik çizge)
$G$ çizgesinin her $v$ köşesi için $G - v$ çizgesinin bir mükemmel eşlemesi varsa $G$ çizgesine **faktör-kritik** (factor-critical) denir.
:::

::: lean def:gmat-factor-critical
:::

$K_1$ çizgesi, uzunluğu tek sayı olan döngüler ve $K_{2k+1}$ tam çizgeleri faktör-kritiktir. Faktör-kritik bir çizgenin köşe sayısı tek sayıdır. Çizge aynı zamanda bağlantılıdır. $G$ çizgesinin $K$ ve $L$ gibi iki bileşeni olsaydı, $v \in K$ için $G - v$ çizgesinde $\lvert L \rvert$ çift olurdu, $u \in L$ için $G - u$ çizgesinde ise $\lvert L \rvert$ tek sayı olurdu. En az iki köşesi olan bir iki parçalı çizge faktör-kritik değildir: küçük parçadan bir köşe çıkarılınca büyüklükleri farklı iki parça kalır.

Kulaklar, Bölüm 1'de 2-bağlantılı çizgeleri betimledikleri gibi bu çizgeleri de betimler. @def:kcon-ear-decomposition içindeki tanımı hatırlayın: bir $H$ alt çizgesinin kulağı, iki ucu $H$ içinde, iç köşeleri $H$ dışında olan bir yoldur. $H$ için kapalı kulak, $H$ içinde tek bir köşesi olan bir döngüdür.

::: definition def:gmat-odd-ear (Tek kulak ayrışımı)
$G$ çizgesinin **tek kulak ayrışımı** (odd ear decomposition), birleşimi $G$ olan $P_0, P_1, \dots, P_k$ alt çizge dizisidir. Burada $P_0$ tek bir köşedir ve $i \ge 1$ olan her $P_i$, $P_0 \cup \dots \cup P_{i-1}$ için ayrıt sayısı tek sayı olan bir kulak ya da kapalı kulaktır.
:::

::: lean def:gmat-odd-ear
:::

$\ell$ ayrıtlı bir kulak $\ell - 1$ yeni köşe getirir, bu sayı çifttir. Bu yüzden tek kulak ayrışımı olan bir çizgenin köşe sayısı tek sayıdır ve ayrışımda $P_0$'dan sonra $m - n + 1$ kulak vardır. @fig:gmat-odd-ears dört kulaklı tek kulak ayrışımını gösteriyor.

::: figure fig:gmat-odd-ears {fig=d3-gmat-odd-ears width=0.45}
Tek kulak ayrışımı örneği: $P_0 = w$, kapalı kulak $P_1 = w\,x\,y\,w$, kulak $P_2 = x\,p\,q\,y$, kapalı kulak $P_3 = w\,s\,t\,w$ ve kulak $P_4 = qs$. Her birinin ayrıt sayısı tek sayıdır.
:::

::: theorem thm:gmat-factor-critical-ears (Lovász kulak teoremi) {lean="none: Mathlib has no odd ear decompositions; the proof is long"}
Bir çizge ancak ve ancak tek kulak ayrışımı varsa faktör-kritiktir. O zaman her $w$ köşesi için $P_0 = w$ olan tek kulak ayrışımı da vardır.
:::

::: proof
Faktör-kritik bir çizgeye ayrıt sayısı tek sayı olan bir kulak ya da kapalı kulak eklemek faktör-kritik bir çizge verir (@exr:gmat-factor-critical-ears). Kulak sayısı üzerinden tümevarımla, $K_1$ faktör-kritik olduğundan, tek kulak ayrışımı olan bir çizge faktör-kritiktir.

Karşıtı için $G$ faktör-kritik olsun, $w$ bir köşe olsun ve $M$, $G - w$ çizgesinin bir mükemmel eşlemesi olsun. Bir $H$ alt çizgesine, $P_0 = w$ olan tek kulak ayrışımı varsa ve $M$'nin $H$ içinde bir ucu olan her ayrıtı $H$'nin ayrıtıysa iyi diyelim. $\{w\}$ alt çizgesi iyidir, çünkü $w$ serbesttir. $H$, ayrıt sayısı en büyük olan iyi bir alt çizge olsun. $H = G$ olduğunu göstereceğiz.

$G$'nin $u, v \in H$ olan bir $uv$ ayrıtı $H$ içinde değilse, bu ayrıt $H$ için tek ayrıtlı, yani ayrıt sayısı tek sayı olan bir kulaktır. Ayrıt $M$ içinde değildir, bu yüzden $H + uv$ iyidir ve bu bir çelişkidir. O hâlde $H \ne G$ ise $G$'nin $H$ dışında bir köşesi vardır ve $G$ bağlantılı olduğundan, $u \in H$ ve $v \notin H$ olan bir $uv$ ayrıtı vardır. $v$ köşesi $w$ değildir, bu yüzden $M$ onu örter. $M'$, $G - v$ çizgesinin bir mükemmel eşlemesi olsun.

$M \triangle M'$ simetrik farkında $v$ köşesinin derecesi 1'dir, çünkü onu yalnızca $M$ örter. $w$ köşesinin derecesi de 1'dir. Diğer her köşenin derecesi 0 ya da 2'dir. Bu yüzden $v$'nin bileşeni, $v$'den $w$'ye giden ve ayrıtları dönüşümlü olarak $M$ ve $M'$ içinde bulunan bir $Q$ yoludur. $z$, $Q$'nun $H$ içindeki ilk köşesi olsun. $Q$'nun $z$'ye giren ayrıtı $M$ içinde değildir, çünkü $H$ iyidir, bu yüzden $M'$ içindedir. $Q$'nun $v$'den $z$'ye kadar olan kısmı bir $M$ ayrıtıyla başlar ve bir $M'$ ayrıtıyla biter, bu yüzden ayrıt sayısı çifttir.

O zaman $P = u\,v\,Q[v, z]$ yolunun ayrıt sayısı tek sayıdır, iç köşeleri $H$ dışındadır ve uçları $u$ ile $z$, $H$ içindedir. Bu yol $H$ için bir kulaktır, $u = z$ ise kapalı kulaktır. Her yeni köşenin $M$ ayrıtı $P$ üzerindedir, bu yüzden $H \cup P$ iyidir ve bu bir çelişkidir.
:::

@fig:gmat-odd-ears içindeki çizge teorem gereğince faktör-kritiktir. Örneğin $G - q$ çizgesinin $\{xp, wy, st\}$ mükemmel eşlemesi vardır.

## Gallai lemması

$G$'nin $v$ köşesini örtmeyen bir en büyük eşlemesi ancak ve ancak $\nu(G - v) = \nu(G)$ ise vardır. Faktör-kritik bir çizgede her köşe bu özelliğe sahiptir. Bağlantılı çizgeler için karşıtı da doğrudur. Gallai'nin bu lemması, tek tek köşelerden @sec:gmat-gallai-edmonds içindeki yapıya geçişin adımıdır.

::: lemma lem:gmat-gallai (Gallai lemması) {lean="none: Mathlib has no matching number; the proof is long"}
$G$ bağlantılı olsun ve $G$'nin her köşesi için o köşeyi örtmeyen bir en büyük eşleme bulunsun. O zaman $G$ faktör-kritiktir.
:::

::: proof
Bir en büyük eşleme yalnızca bir köşeyi örtmüyorsa $\nu(G) = (n - 1)/2$ olur. Her $v$ için $v$'yi örtmeyen bir en büyük eşleme $v$ dışındaki bütün köşeleri örter, yani $G - v$ çizgesinin bir mükemmel eşlemesidir. O hâlde her en büyük eşlemenin en az iki köşeyi örtmediğini varsayalım.

Bütün en büyük $M$ eşlemeleri ve $M$'nin örtmediği $u, v$ köşe çiftleri arasından, $u$ ile $v$ arasındaki uzaklığı en küçük olan birini seçin. $u$ ile $v$ komşu olsaydı $M + uv$ daha büyük bir eşleme olurdu, bu yüzden uzaklık en az 2'dir. $w$, $u$'dan $v$'ye giden en kısa bir yolda $u$'nun komşusu olsun. O zaman $w$, $v$'ye $u$'dan daha yakındır. $M$ eşlemesi $w$'yi örter, yoksa $u$ ve $w$ daha yakın bir çift olurdu.

$N$, $w$'yi örtmeyen ve $M$ ile ortak ayrıt sayısı olabildiğince büyük olan bir en büyük eşleme olsun. $N$, $u$'yu ya da $v$'yi örtmeseydi, $w$ ile o köşe daha yakın bir çift olurdu. Bu yüzden $N$, $u$ ve $v$'yi örter. $M$'nin örtmediği köşelerin sayısı ile $N$'nin örtmediği köşelerin sayısı eşittir. $M$'nin örtmediği iki köşe $N$ tarafından örtülür, bu yüzden $w$ dışında bir $x$ köşesi $N$ tarafından örtülmez ve $M$ tarafından örtülür.

$M \triangle N$ içinde $x$ köşesinin derecesi 1'dir. Bu yüzden $x$, ayrıtları dönüşümlü olarak $M$ ve $N$ içinde bulunan ve $x$'teki $M$ ayrıtıyla başlayan bir $P$ yolunun ucudur. $P$ bir $M$ ayrıtıyla bitiyorsa, $N$ için artırıcı bir yoldur ve bu imkânsızdır. Bu yüzden $P$, $M$'nin örtmediği bir köşede bir $N$ ayrıtıyla biter. O zaman $P$'nin $M$ ayrıtı sayısı $N$ ayrıtı sayısına eşittir ve $N' = N \triangle P$ bir en büyük eşlemedir. $w$ köşesi $P$ üzerinde değildir: derecesi 1'dir, $x$ değildir ve $P$'nin $M$'nin örtmediği ucu da değildir. Bu yüzden $N'$, $w$'yi örtmez ve $M$ ile ortak ayrıt sayısı $N$'ninkinden fazladır; bu bir çelişkidir.
:::

::: check chk:gmat-factor-critical
1. $C_5$ ve $K_5$ için tek kulak ayrışımları verin.
2. @fig:gmat-odd-ears içindeki çizge için $G - w$ ve $G - t$ çizgelerinin birer mükemmel eşlemesini bulun.
3. Bir çizgenin derecesi 1 olan bir köşesi ve en az üç köşesi var. Çizgenin faktör-kritik olmadığını gösterin.
:::

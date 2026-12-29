---
title: Zincirler
source: content/F8-model-theory/01-structures-theories/05-mstr-chains.md
source_hash: "2eff1511"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok yapı adım adım kurulur ve son adım bir birleşimdir. Bu kısım, her adım elemanter ise birleşimin bütün formüllerin doğruluğunu koruduğunu gösterir. Bir örnek, adımlar yalnızca birbirine izomorf olduğunda ne olduğunu gösterir.

## Bir zincirin birleşimi

$(I, <)$ boş olmayan bir doğrusal sıralama olsun. $\mathcal{L}$-yapılarının bir *zinciri*, $i < j$ için $\mathfrak{M}_i \subseteq \mathfrak{M}_j$ olan bir $(\mathfrak{M}_i)_{i \in I}$ ailesidir. $i < j$ için $\mathfrak{M}_i \preccurlyeq \mathfrak{M}_j$ ise bu aileye **elemanter zincir** (elementary chain) denir. En sık kullanılan indis kümeleri $\mathbb{N}$ ve ordinallerdir, ama aşağıdaki teoremin bir iyi sıralamaya ihtiyacı yoktur.

Bir zincirin $\mathfrak{M} = \bigcup_{i \in I} \mathfrak{M}_i$ *birleşiminin* evreni $M = \bigcup_{i \in I} M_i$'dir. $M$ içindeki sonlu bir $a$ sıralısı bir $M_i$ içinde yer alır, çünkü elemanları zincirin sonlu sayıda üyesinde bulunur ve bu üyelerden biri en büyüktür. $f(a)$'nın değeri ve $R(a)$'nın doğruluğu $\mathfrak{M}$ içinde, $\mathfrak{M}_i$ içindekilerdir. Bunlar $i$'ye bağlı değildir, çünkü iki üyeden biri öbürünün bir alt yapısıdır. Bir sabitin değeri bütün üyelerde aynıdır. Demek ki $\mathfrak{M}$ bir $\mathcal{L}$-yapısıdır ve her $i$ için $\mathfrak{M}_i \subseteq \mathfrak{M}$ olur.

::: theorem thm:mstr-elementary-chain (Bir elemanter zincirin birleşimi)
$\mathfrak{M}$, bir $(\mathfrak{M}_i)_{i \in I}$ elemanter zincirinin birleşimi olsun.

1. Her $i \in I$ için $\mathfrak{M}_i \preccurlyeq \mathfrak{M}$ olur.
2. $\mathfrak{N}$, her $i \in I$ için $\mathfrak{M}_i \preccurlyeq \mathfrak{N}$ olan bir yapıysa $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur.
:::

Doğal bir deneme $i$'yi sabitler ve formül üzerinde tümevarım yapar. Bu deneme bir niceleyicide başarısız olur: $M$ içindeki tanık $M_i$'nin dışında olabilir ve o zaman $\mathfrak{M}_i$ hakkındaki hipotez hiçbir şey söylemez. Bu yüzden tümevarım bütün üyeleri aynı anda ele alır.

::: proof
1. $\varphi(x)$ üzerinde tümevarımla şunu gösteririz: bütün $i \in I$ ve $M_i$ içindeki bütün $a$ sıralıları için ancak ve ancak $\mathfrak{M} \models \varphi(a)$ ise $\mathfrak{M}_i \models \varphi(a)$ olur. Niceleyicisiz bir formül için bu, $\mathfrak{M}_i \subseteq \mathfrak{M}$ olduğundan @prop:fol-substructure-qf önermesidir. Bağlaçlarla ilgili adımlar doğruluğun tanımından çıkar. Bir evrensel niceleyici $\neg \exists \neg$ olarak yazılır. Dolayısıyla $\varphi(x)$, $\exists y \, \psi(x, y)$ olsun ve iddia $\psi$ için, zincirin bütün üyelerinde geçerli olsun.

   $\mathfrak{M}_i \models \exists y \, \psi(a, y)$ olsun. O zaman bir $b \in M_i$ için $\mathfrak{M}_i \models \psi(a, b)$, dolayısıyla $\mathfrak{M}_i$ için olan hipotez gereğince $\mathfrak{M} \models \psi(a, b)$ olur. Tersine, $b \in M$ ile $\mathfrak{M} \models \psi(a, b)$ olsun. $b \in M_j$ olan bir $j \geq i$ seçin. $\mathfrak{M}_j$ için olan hipotez gereğince $\mathfrak{M}_j \models \psi(a, b)$, dolayısıyla $\mathfrak{M}_j \models \exists y \, \psi(a, y)$ olur. Zincir elemanterdir, bu yüzden $\mathfrak{M}_i \models \exists y \, \psi(a, y)$ olur.

2. $a$, $M$ içinde bir sıralı olsun ve $a$ $M_i$ içinde yer alacak biçimde bir $i$ seçin. Madde 1 ve $\mathfrak{N}$ hakkındaki varsayım gereğince $\varphi(a)$ formülünün doğruluk değeri $\mathfrak{M}$, $\mathfrak{M}_i$ ve $\mathfrak{N}$ içinde aynıdır.
:::

İspat, doğrusal sıralamayı yalnızca verilen sonlu sayıda elemanı içeren bir üye bulmak için kullanır. Demek ki teorem, herhangi iki üyesi her zaman bir üçüncü üyenin içinde, onun elemanter alt yapıları olarak yer alan, boş olmayan her yapı ailesi için geçerlidir. @exr:mstr-lean-chain, bir yapının içindeki böyle bir aileyi Lean'de ele alır.

## Yarıya bölünen adımlar

::: example ex:mstr-halved-steps (Adımları $2^{-n}$ uzunluğunda olan sıralamalar)
$n \geq 0$ için $2^{-n}\mathbb{Z}$, $k \in \mathbb{Z}$ olmak üzere $k / 2^n$ sayılarının kümesi olsun ve $\mathfrak{M}_n = (2^{-n}\mathbb{Z}, <)$ olsun. O zaman $\mathfrak{M}_0 \subseteq \mathfrak{M}_1 \subseteq \mathfrak{M}_2 \subseteq \cdots$ olur; @fig:mstr-chain ilk üyelerin bir parçasını gösterir. $x \mapsto 2^n x$ dönüşümü $\mathfrak{M}_n$'den $(\mathbb{Z}, <)$'ye bir izomorfizmadır. Demek ki bütün üyeler birbirine izomorftur ve aynı cümleleri sağlar.

Hiçbir adım elemanter değildir. $0$ ve $2^{-n}$ noktaları $\mathfrak{M}_n$ içinde komşudur, dolayısıyla @ex:mstr-even-integers örneğindeki $\nu$ formülüyle $\mathfrak{M}_n \models \nu(0, 2^{-n})$ olur. $\mathfrak{M}_{n + 1}$ içinde ise aralarında $2^{-n-1}$ noktası vardır.

$\mathfrak{M}$ birleşimi *dyadik* rasyonel sayıların, yani paydası 2'nin bir kuvveti olan kesirlerin sıralamasıdır. Bu sıralama yoğundur, çünkü $p$ ve $q$ dyadik ise $(p + q)/2$ de dyadiktir. Uç noktası yoktur ve sayılabilirdir. Demek ki Cantor teoremi gereğince (@thm:dfn-cantor) $(\mathbb{Q}, <)$ ile izomorftur. $\exists x \, \exists y \, \nu(x, y)$ cümlesi her üyede doğru, birleşimde yanlıştır.
:::

::: figure fig:mstr-chain {fig=f8-mstr-chain width=0.95}
$\mathbb{Z}$, $\frac{1}{2}\mathbb{Z}$, $\frac{1}{4}\mathbb{Z}$ ve $\frac{1}{8}\mathbb{Z}$'nin 0 ile 2 arasındaki noktaları ve altlarında bütün $2^{-n}\mathbb{Z}$'lerin birleşimi. Dört satırın her birinde her noktanın bir sonraki noktası vardır. Birleşimde hiçbir noktanın bir sonraki noktası yoktur ve en alttaki satır bunu ancak sezdirebilir.
:::

Demek ki teoremde “elemanter” yerine “birbirine izomorf” konamaz. @fig:mstr-opening içindeki iki sıralama, ölçeği iki katına çıkarılmış olarak bu zincirin ilk adımıdır: 2'ye bölersek $2\mathbb{Z} \subseteq \mathbb{Z}$, $\mathbb{Z} \subseteq \frac{1}{2}\mathbb{Z}$ olur.

Elemanter olmayan bir zincirin birleşimi yine de bazı cümleleri korur. Örneğin yoğun sıralamalardan oluşan bir zincirin birleşimi yoğundur ve gruplardan oluşan bir zincirin birleşimi bir gruptur (@exr:mstr-union-groups). Bölüm 2, her zaman korunan cümlelerin kesin biçimini bulur.

::: check chk:mstr-chains
1. $I$'nın bir en büyük $m$ elemanı olsun. $(\mathfrak{M}_i)_{i \in I}$ zincirinin birleşimi nedir?
2. $(\mathbb{Q}, <) \subseteq (\mathbb{Q} \cup \{\sqrt{2}\}, <) \subseteq (\mathbb{R}, <)$ zinciri elemanter midir?
3. Teorem neden $\mathfrak{M}$'nin büyüklüğünün üyelerinkiyle aynı olduğunu söylemez?
:::

---
title: Çarpımlar ve koçarpımlar
source: content/F6-category-theory/05-limits/01-lim-products.md
source_hash: "997f87fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En basit evrensel özellikler tek bir nesneyle ya da yan yana duran iki nesneyle ilgilidir. Bu kısım onları genel bir kategoride adlandırır ve kümelerde, gruplarda, halkalarda, vektör uzaylarında, uzaylarda ve kısmi sıralı kümelerde bulur. Her durumda nesne, tek bir izomorfizma farkıyla tektir ve ispat bütün durumlar için aynıdır.

## Son ve başlangıç nesneleri

Bölüm 3 bu nesnelerle kısaca karşılaşmıştı (@sec:eqv-invariance). İşte tanımları.

::: definition def:lim-terminal (Son ve başlangıç nesneleri)
$\mathcal{C}$ bir kategori olsun. Her $X$ nesnesi için $X \to T$ biçiminde tek bir morfizma varsa, $\mathcal{C}$'nin $T$ nesnesine **son nesne** (terminal object) denir. Her $X$ nesnesi için $I \to X$ biçiminde tek bir morfizma varsa, $I$ nesnesine **başlangıç nesnesi** (initial object) denir.
:::

::: lean def:lim-terminal
:::

$\mathcal{C}$'nin bir başlangıç nesnesi, $\mathcal{C}^{\mathrm{op}}$'nin bir son nesnesidir. Bu yüzden son nesneler hakkındaki her ifade, dualite ilkesi (@thm:cat-duality) gereğince başlangıç nesneleri hakkında da bir ifade verir.

::: example ex:lim-terminal (Son ve başlangıç nesneleri)
1. *Kümeler.* Tek elemanlı her $\{\ast\}$ kümesi $\mathsf{Set}$'te sondur, çünkü $X \to \{\ast\}$ biçimindeki tek fonksiyon sabittir. Boş küme başlangıçtır, çünkü boş fonksiyon $\varnothing \to X$ biçimindeki tek fonksiyondur.
2. *Gruplar.* Aşikâr grup $\{1\}$, $\mathsf{Grp}$'de hem son hem başlangıçtır. $\{1\} \to G$ biçimindeki bir homomorfizma $1$'i $1$'e götürmek zorundadır. $\{0\}$ uzayı da $\mathsf{Vect}_K$'de aynı biçimde hem son hem başlangıçtır.
3. *Halkalar.* Sıfır halkası $\{0\}$, $\mathsf{Ring}$'de sondur. $\mathbb{Z}$ halkası başlangıçtır: $\mathbb{Z} \to R$ biçimindeki bir homomorfizma $1$'i $1$'e götürür, dolayısıyla $n$'yi $n \cdot 1$'e götürür.
4. *Uzaylar.* Bir nokta $\mathsf{Top}$'ta sondur ve boş uzay başlangıçtır.
5. *Kısmi sıralı kümeler.* Bir kısmi sıralı kümenin kategorisinde iki nesne arasında en çok bir morfizma vardır. Bu yüzden $x$, ancak ve ancak her $y$ için $y \le x$ ise son nesnedir, yani $x$ en büyük elemandır. Başlangıç nesnesi en küçük elemandır. $\mathbb{Z}$ kısmi sıralı kümesinde ikisi de yoktur.
:::

::: proposition prop:lim-terminal-unique (Son nesneler tektir)
$T$ ve $T'$ bir kategorinin iki son nesnesi olsun. $T \to T'$ biçiminde tek bir morfizma vardır ve bu bir izomorfizmadır. Aynısı iki başlangıç nesnesi için de geçerlidir.
:::

::: proof
$f \colon T \to T'$ ve $g \colon T' \to T$ bu yönlerdeki tek morfizmalar olsun. O zaman $g \circ f$ ve $1_T$ ikisi de $T \to T$ morfizmalarıdır. $T$ son nesne olduğundan böyle yalnızca bir morfizma vardır, yani $g \circ f = 1_T$. Aynı biçimde $f \circ g = 1_{T'}$ olur. Demek ki $f$ bir izomorfizmadır ve $T \to T'$ biçimindeki tek morfizmadır. Başlangıç nesneleri durumu dual önermedir.
:::

::: lean prop:lim-terminal-unique
:::

## Çarpımlar

İki kümenin çarpımı iki izdüşümüyle birlikte gelir ve ona giden bir fonksiyon bir fonksiyon çiftidir. Tanım bu özelliği korur ve elemanları bırakır.

::: definition def:lim-product (Çarpım ve koçarpım)
$\mathcal{C}$ bir kategori olsun ve $(X_i)_{i \in I}$, bir $I$ kümesiyle indekslenmiş bir nesne ailesi olsun. Ailenin bir **kategorik çarpım**ı (categorical product), $p_i \colon P \to X_i$ morfizmalarıyla, yani izdüşümlerle birlikte bir $P$ nesnesidir ve şu özelliği taşır. Her $T$ nesnesi ve her $f_i \colon T \to X_i$ morfizma ailesi için, bütün $i$ değerlerinde $p_i \circ u = f_i$ olacak biçimde tek bir $u \colon T \to P$ morfizması vardır.

Ailenin bir **koçarpım**ı (coproduct), $\iota_i \colon X_i \to S$ morfizmalarıyla, yani içermelerle birlikte bir $S$ nesnesidir ve şu özelliği taşır. Her $f_i \colon X_i \to T$ ailesi için, bütün $i$ değerlerinde $v \circ \iota_i = f_i$ olacak biçimde tek bir $v \colon S \to T$ vardır.
:::

::: lean def:lim-product
:::

Bir çarpım için $\prod_i X_i$, bir koçarpım için $\coprod_i X_i$ yazarız. İki nesne için $X \times Y$ ve $X \sqcup Y$ yazarız. $f$, $g$ çifti için $u$ morfizması $\langle f, g \rangle \colon T \to X \times Y$, $v$ morfizması ise $[f, g] \colon X \sqcup Y \to T$ olur. $\mathcal{C}$'deki bir koçarpım, $\mathcal{C}^{\mathrm{op}}$'te bir çarpımdır.

Boş ailenin çarpımı, her $T$'den tek bir morfizma alan bir $P$ nesnesidir, çünkü $f_i$ ailesi boştur. Yani bir son nesnedir. Aynı biçimde boş ailenin koçarpımı bir başlangıç nesnesidir. Bir ailenin herhangi iki çarpımı, izdüşümleri koruyan tek bir izomorfizmayla izomorftur. İspat @prop:lim-terminal-unique ispatıdır ve @sec:lim-general kısmı bunu bütün limitler için bir kerede ispatlar.

@fig:lim-product içindeki resim bu özelliği iki küme için çizer.

::: figure fig:lim-product {fig=f6-lim-product width=0.85}
İki kümenin çarpımı. Solda: $f \colon T \to X$ ve $g \colon T \to Y$ fonksiyonları, kesikli çizilen tek bir $\langle f, g \rangle$ fonksiyonuyla $p_1$ ve $p_2$ izdüşümlerinden geçer. Sağda: $X = \{a, b\}$, $Y = \{1, 2, 3\}$ ve $X \times Y$, altı noktalık bir ızgara olarak gösterilir. $p_1$ ve $p_2$ sütunlardan ve satırlardan okunur. Program özelliği bu iki küme ve en çok üç elemanlı her $T$ kümesi için kontrol eder. Ayrıca $X$ ve $Y$'ye başka fonksiyonlar taşıyan altı elemanlı bir kümenin testi geçemediğini de kontrol eder.
:::

::: example ex:lim-products (Altı kategoride çarpımlar)
1. *Kümeler.* İki izdüşümüyle birlikte Kartezyen çarpım $X \times Y$, $\mathsf{Set}$'te bir çarpımdır. $f \colon T \to X$ ve $g \colon T \to Y$ için $u(t) = (f(t), g(t))$ fonksiyonu $p_1 \circ u = f$ ve $p_2 \circ u = g$ eşitliklerini sağlar. Tek olan da odur, çünkü bu eşitlikler $u(t)$'nin iki koordinatını da belirler. Aynı ispat bir aile için de işler: $\prod_i X_i$, $(x_i)_{i \in I}$ ailelerinin kümesidir.
2. *Gruplar.* [[direct-product|Direkt çarpım]] $G \times H$ (A3, @def:sdp-direct-product), $\mathsf{Grp}$'de bir çarpımdır. İzdüşümler homomorfizmadır. $f$ ve $g$ homomorfizma ise kümeler arası $\langle f, g \rangle$ fonksiyonu da homomorfizmadır, çünkü $(f(st), g(st)) = (f(s), g(s)) (f(t), g(t))$. Tek olan da odur, çünkü kümeler arasındaki tek fonksiyondur.
3. *Halkalar.* [[product-ring|Çarpım halkası]] $R \times S$ (A4, @def:rcrt-product-ring), aynı ispatla $\mathsf{Ring}$'de bir çarpımdır. Birimi $(1, 1)$'dir ve $\langle f, g \rangle$, $1$'i ona götürür.
4. *Vektör uzayları.* İşlemleri koordinatlarla tanımlı $V \times W$ çiftler uzayı, $\mathsf{Vect}_K$'de bir çarpımdır, yine $\langle f, g \rangle (t) = (f(t), g(t))$ ile.
5. *Uzaylar.* [[product-topology|Çarpım topolojisi]] ile $X \times Y$ kümesi $\mathsf{Top}$'ta bir çarpımdır. İzdüşümler süreklidir ve $X \times Y$'ye giden bir fonksiyon, ancak ve ancak iki koordinatı da sürekli ise süreklidir (G1, @thm:spq-product-universal). Sonsuz bir çarpım üzerindeki kutu topolojisi (G1, @def:spq-box) izdüşümleri de sürekli yapar ama özelliği sağlamaz: $\mathbb{R} \to \mathbb{R}^{\mathbb{N}}$ köşegen fonksiyonunun koordinatları süreklidir ama kendisi bu topoloji için sürekli değildir.
6. *Kısmi sıralı kümeler.* Bir kısmi sıralı kümede $t \to x$ ve $t \to y$ morfizma çifti, $t$'nin $x$ ve $y$'nin bir alt sınırı olduğunu söyler. Bu yüzden $x$ ve $y$'nin çarpımı, her $t$ alt sınırı için $t \le p$ olan bir $p$ alt sınırıdır. Yani bu, $x \wedge y$ en büyük alt sınırıdır. $12$'nin bölünebilirlik altındaki bölenlerinde (@ex:cat-divisors) $4$ ve $6$'nın çarpımı $\gcd(4, 6) = 2$'dir.
:::

İlk beş durumda çarpımın altta yatan kümesi, altta yatan kümelerin çarpımıdır. @sec:lim-preservation kısmı bu örüntüyü açıklar. Bir çarpım var olmak zorunda değildir. $0$ ve $1$ arasında sıralama olmayan $\{0, 1\}$ kısmi sıralı kümesinde $0$ ve $1$'in çarpımı yoktur, çünkü ortak alt sınırları yoktur. @sec:lim-construction kısmı, cisimler kategorisinde $\mathbb{F}_2$ ve $\mathbb{F}_3$'ün çarpımının olmadığını gösterir.

## Koçarpımlar

Koçarpımlar dual kavramdır ve bir kategoriden ötekine daha çok farklılık gösterir.

::: example ex:lim-coproducts (Beş kategoride koçarpımlar)
1. *Kümeler.* $\iota_1(x) = (x, 1)$ ve $\iota_2(y) = (y, 2)$ ile $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$ ayrık birleşimi, $\mathsf{Set}$'te bir koçarpımdır. $f \colon X \to T$ ve $g \colon Y \to T$ için $[f, g]$ fonksiyonu ilk kopyada $f$, ikinci kopyada $g$'dir ve $v \circ \iota_1 = f$ ile $v \circ \iota_2 = g$ eşitlikleri $v$'yi her kopyada belirler. $2$ elemanlı bir kümenin ve $3$ elemanlı bir kümenin koçarpımı $5$ elemanlı, çarpımı $6$ elemanlıdır.
2. *Değişmeli gruplar.* $\iota_1(a) = (a, 0)$ ve $\iota_2(b) = (0, b)$ ile $A \times B$ grubu olan $A \oplus B$ direkt toplamı, $\mathsf{Ab}$'de bir koçarpımdır. $f \colon A \to C$ ve $g \colon B \to C$ homomorfizma ise $[f, g](a, b) = f(a) + g(b)$ bir homomorfizmadır, çünkü $C$ değişmelidir. Tek olan da odur, çünkü $(a, b) = \iota_1(a) + \iota_2(b)$. Vektör uzaylarının direkt toplamı da aynı biçimde $\mathsf{Vect}_K$'de bir koçarpımdır.
3. *Gruplar.* $G$ ve $H$ grup olsun. Bunların $G \ast H$ serbest çarpımı, üreteçleri $G \sqcup H$'nin elemanları olan ve bağıntıları $G$ ile $H$'nin çarpımlarından gelen bir sunumla (A3, @def:pres-presentation) tanımlı gruptur. Bağıntılar, $g, g' \in G$ için $[g][g'] = [g g']$ ve $H$ için aynısıdır. $\iota_1(g) = [g]$ ve $\iota_2(h) = [h]$ fonksiyonları bu bağıntılar gereğince homomorfizmadır. $\varphi \colon G \to K$ ve $\psi \colon H \to K$ homomorfizma olsun. $x \in G$ için $[x]$'i $\varphi(x)$'e, $y \in H$ için $[y]$'yi $\psi(y)$'ye götürün. Üreteçler üzerindeki bu fonksiyon bağıntıları korur, çünkü $\varphi$ ve $\psi$ homomorfizmadır. Böylece von Dyck teoremi (A3, @thm:pres-dyck) onu genişleten tek bir $[\varphi, \psi]$ homomorfizması verir. Demek ki $G \ast H$, $\mathsf{Grp}$'de bir koçarpımdır.
4. *Uzaylar.* İki içermenin [[final-topology|varış topolojisi]] ile $X \sqcup Y$ ayrık birleşimi, $\mathsf{Top}$'ta bir koçarpımdır. Ondan çıkan bir fonksiyon, ancak ve ancak iki kısıtlaması sürekli ise süreklidir (G1, @thm:tmap-final-universal).
5. *Kısmi sıralı kümeler.* Çarpımlara dual olarak, bir kısmi sıralı kümede $x$ ve $y$'nin bir koçarpımı, $x \vee y$ [[least-upper-bound|en küçük üst sınırı]]dır. $12$'nin bölenlerinde bu, en küçük ortak kattır.
:::

$\mathsf{Grp}$'de çarpım ve koçarpım birbirinden çok uzaktır. $\mathbb{Z} \times \mathbb{Z}$ grubu değişmelidir. $\mathbb{Z} \ast \mathbb{Z}$ grubu, $a$ ve $b$ üreteçleri üzerindeki serbest gruptur. Nedeni şudur: $\mathbb{Z} \ast \mathbb{Z}$'den $K$'ya giden bir homomorfizma $K$'nın bir eleman çiftidir, $a$ ve $b$ üzerindeki serbest gruptan $K$'ya giden bir homomorfizma da öyledir. O zaman @thm:yon-unique iki grubu izomorf yapar. Bu yüzden $\mathbb{Z} \ast \mathbb{Z}$'de $ab \ne ba$. $\mathbb{Z}/2 \ast \mathbb{Z}/2$ grubu, iki çarpanı da sonlu olduğu hâlde sonsuzdur. $\mathbb{Z}$ üzerinde $s(x) = -x$ ve $t(x) = 1 - x$ etki etsin. İkisinin de mertebesi $2$'dir, dolayısıyla her biri $\mathbb{Z}/2$'den $\mathbb{Z}$'nin birebir örten fonksiyonları grubuna bir homomorfizma verir ve $[s, t]$, $\mathbb{Z}/2 \ast \mathbb{Z}/2$'den o gruba bir homomorfizmadır. İki üretecin çarpımının görüntüsü $s \circ t \colon x \mapsto x - 1$'dir ve mertebesi sonsuzdur. Demek ki iki üretecin çarpımının mertebesi $\mathbb{Z}/2 \ast \mathbb{Z}/2$'de de sonsuzdur.

## Bir nesne, iki rol

$\mathsf{Ab}$'de direkt toplam, aynı $A \times B$ nesnesiyle hem çarpım hem koçarpımdır. @fig:lim-coproduct içindeki resim onu kümelerin ayrık birleşimiyle yan yana çizer.

::: figure fig:lim-coproduct {fig=f6-lim-coproduct width=0.9}
Solda: $\mathsf{Set}$'te koçarpım. $X$ ve $Y$ kümeleri $\iota_1$ ve $\iota_2$ ile $X \sqcup Y$'ye girer ve $f \colon X \to T$ ile $g \colon Y \to T$ fonksiyonları, kesikli çizilen tek bir $[f, g]$ fonksiyonunu verir. Sağda: $\mathsf{Ab}$'de $A \oplus B$ direkt toplamının $\iota_1$, $\iota_2$ içermeleri ve $p_1$, $p_2$ izdüşümleri vardır, dolayısıyla hem çarpım hem koçarpımdır. Program, $X \sqcup Y$'nin özelliğini $X = \{a, b\}$, $Y = \{1, 2, 3\}$ ve en çok üç elemanlı her $T$ için, $\mathbb{Z}/2 \oplus \mathbb{Z}/3$'ün özelliğini ise $n \le 6$ olan $\mathbb{Z}/n$'ye giden homomorfizmalar için kontrol eder. Ayrıca $p_1 \iota_1 = 1$, $p_2 \iota_1 = 0$, $p_1 \iota_2 = 0$, $p_2 \iota_2 = 1$ ve $\iota_1 p_1 + \iota_2 p_2 = 1$ eşitliklerini de kontrol eder.
:::

@fig:lim-coproduct içindeki eşitlikler bu durumu karakterize eder. $A$, $B$ ve $S$ değişmeli gruplar olsun ve $\iota_1 \colon A \to S$, $\iota_2 \colon B \to S$, $p_1 \colon S \to A$ ve $p_2 \colon S \to B$ homomorfizma olsun. $p_1 \iota_1 = 1_A$, $p_2 \iota_2 = 1_B$, $p_2 \iota_1 = 0$, $p_1 \iota_2 = 0$ ve $\iota_1 p_1 + \iota_2 p_2 = 1_S$ olduğunu varsayın. O zaman $(S, p_1, p_2)$ bir çarpımdır. $f \colon T \to A$ ve $g \colon T \to B$ için $u = \iota_1 f + \iota_2 g$ morfizması $p_1 u = f$ ve $p_2 u = g$ eşitliklerini sağlar. $u'$ başka bir morfizma ise $u' = (\iota_1 p_1 + \iota_2 p_2) u' = \iota_1 f + \iota_2 g = u$ olur. Dual ispat $(S, \iota_1, \iota_2)$'nin bir koçarpım olduğunu gösterir. Bölüm 9 böyle bir nesneye biçarpım der ve o, Abel kategorilerinin temelidir.

$\mathsf{Set}$, $\mathsf{Grp}$ ve $\mathsf{Top}$'ta çarpım ve koçarpım farklıdır. $\mathsf{Ab}$'de sonsuz bir çarpım ile sonsuz bir koçarpım da farklıdır. $(\mathbb{Z})_{n \in \mathbb{N}}$ ailesinin koçarpımı, yalnızca sonlu sayıda terimi sıfırdan farklı olan dizilerin alt grubudur ve $[f_n]$, $(a_n)$'yi $f_n(a_n)$ değerlerinin sonlu toplamına götürür. Bu grup sayılabilirdir, $\mathbb{Z}^{\mathbb{N}}$ çarpımı ise değildir, dolayısıyla ikisi izomorf değildir.

::: check chk:lim-products
1. En küçük elemanı olan ve en büyük elemanı olmayan bir kısmi sıralı kümenin kategorisinde son ve başlangıç nesnelerini bulun.
2. $\mathsf{Set}$'te, $\mathbb{Z}$'den $\mathbb{Z} \times \mathbb{Z}$'ye giden $f(t) = t^2$ ve $g(t) = t + 1$ için $\langle f, g \rangle$ fonksiyonunu yazın.
3. $12$'nin bölenlerinde $3$ ve $4$'ün çarpımını ve koçarpımını bulun.
:::

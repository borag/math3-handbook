---
title: Direkt çarpımlar
source: content/A3-groups/07-products/01-sdp-external.md
source_hash: "a3581867"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki eski gruptan yeni bir grup kurmanın en basit yolu, onların yan yana çalışmasına izin vermektir. 3 saatlik bir saatle 4 saatlik bir saatin konumu, $a \in \mathbb{Z}/3$ ve $b \in \mathbb{Z}/4$ olmak üzere bir $(a, b)$ ikilisidir. İkiliyi hareket ettirmek için her saati kendi kuralıyla ilerletiriz. Bu kısımda ikilileri bir grup yapacak, elemanlarının mertebelerini bulacak ve iki devirli grubun çarpımının ne zaman devirli olduğuna karar vereceğiz.

## İkililer

::: definition def:sdp-direct-product (Direkt çarpım)
$G$ ve $H$ grup olsun. $g \in G$ ve $h \in H$ olmak üzere $(g, h)$ ikililerinin kümesine, şu çarpımla birlikte $G$ ile $H$'nin **direkt çarpım**ı (direct product) denir ve bu küme $G \times H$ ile gösterilir:
$$ (g_1, h_1)(g_2, h_2) = (g_1 g_2, h_1 h_2) . $$ {#eq:sdp-direct-product}
Daha genel olarak, $G_1 \times \dots \times G_k$ direkt çarpımı, çarpımın her bileşende ayrı ayrı alındığı sıralı $k$'lıların kümesidir.
:::

::: lean def:sdp-direct-product
:::

Aksiyomlar bileşen bileşen sağlanır. Çarpım her bileşende birleşmeli olduğu için birleşmelidir. Birim eleman $(e, e)$'dir ve $(g, h)$'nin tersi $(g^{-1}, h^{-1})$'dir. $G$ ve $H$ sonluysa $|G \times H| = |G| \cdot |H|$ olur. $G \times H$ grubu, ancak ve ancak $G$ ve $H$ değişmeli ise değişmelidir. Gruplar $\mathbb{Z}/3$ ve $\mathbb{Z}/4$ gibi toplamsal yazıldığında ikililerin çarpımı bir toplam olur: $(a_1, b_1) + (a_2, b_2) = (a_1 + a_2, b_1 + b_2)$.

@fig:sdp-torus-grid içindeki sol panel, $\mathbb{Z}/3 \times \mathbb{Z}/4$ grubunu 3 sütunlu ve 4 satırlı bir ızgara olarak çiziyor. $(1, 0)$ eklemek bir adım sağa, $(0, 1)$ eklemek bir adım yukarı gitmektir. Sağ kenardan çıkan adım soldan geri girer, üst kenardan çıkan adım aşağıdan geri girer. Böylece ızgara bir simide, yani halka biçimli bir yüzeye sarılmış olur.

::: figure fig:sdp-torus-grid {fig=a3-sdp-torus-grid width=0.95}
Sol: $\mathbb{Z}/3 \times \mathbb{Z}/4$ grubu bir ızgara olarak. Düz ok $(1, 0)$ ekler, kesikli ok $(0, 1)$ ekler ve kenarlardaki kısa çizgiler karşı kenara sarılır. Sağ: $(a, b)$ hücresinde $k \cdot (1, 1) = (a, b)$ olan $k$ yazılıdır. 0'dan 11'e kadar her $k$ bir kez görünür, bu yüzden $(1, 1)$ grubu üretir.
:::

İki çarpan, çarpımın içinde şu alt gruplar olarak yer alır:
$$ G \times \{e\} = \{(g, e) : g \in G\} \quad\text{ve}\quad \{e\} \times H = \{(e, h) : h \in H\} . $$
$g \mapsto (g, e)$ ve $h \mapsto (e, h)$ dönüşümleri birebir homomorfizmalardır, bu yüzden bu alt gruplar $G$ ve $H$'nin kopyalarıdır. $(g, h) \mapsto g$ ve $(g, h) \mapsto h$ izdüşümleri örten homomorfizmalardır. İkinci izdüşümün çekirdeği $G \times \{e\}$'dir, dolayısıyla $G \times \{e\}$ normaldir ve birinci izomorfizma teoremi (@thm:hom-first-isomorphism) $(G \times H)/(G \times \{e\}) \cong H$ sonucunu verir. Aynı biçimde $\{e\} \times H$ normaldir ve bölüm grubu $G$'dir. $G \times \{e\}$'nin her elemanı $\{e\} \times H$'nin her elemanıyla değişmelidir, çünkü $(g, e)(e, h) = (g, h) = (e, h)(g, e)$.

## Mertebeler

Bir ikilinin kuvveti, kuvvetlerin ikilisidir: $(g, h)^m = (g^m, h^m)$. Dolayısıyla ancak ve ancak $g^m = e$ ve $h^m = e$ ise $(g, h)^m = (e, e)$ olur.

::: proposition prop:sdp-order-lcm (Bir ikilinin mertebesi)
$g \in G$ elemanının mertebesi $m$, $h \in H$ elemanının mertebesi $n$ olsun. O zaman $(g, h)$ elemanının $G \times H$ içindeki mertebesi $\operatorname{lcm}(m, n)$'dir.
:::

::: proof
@prop:grp-order-divides gereğince ancak ve ancak $m \mid k$ ise $g^k = e$ olur, ancak ve ancak $n \mid k$ ise $h^k = e$ olur. Yani ancak ve ancak $k$, $m$ ile $n$'nin ortak katı ise $(g, h)^k = (e, e)$ olur. Bu koşulu sağlayan en küçük $k \geq 1$, $\operatorname{lcm}(m, n)$'dir.
:::

::: lean prop:sdp-order-lcm
:::

$\mathbb{Z}/3 \times \mathbb{Z}/4$ içinde $(1, 1)$ elemanının mertebesi $\operatorname{lcm}(3, 4) = 12$'dir, yani grubun mertebesidir. Demek ki $(1, 1)$ grubu üretir ve $\mathbb{Z}/3 \times \mathbb{Z}/4$ devirlidir. @fig:sdp-torus-grid içindeki sağ panel, her hücreye $k \cdot (1, 1) = (k \bmod 3, k \bmod 4)$ katını yazıyor. $\mathbb{Z}/2 \times \mathbb{Z}/4$ içinde her elemanın mertebesi 1, 2 ya da 4'tür, çünkü 4'ün iki böleninin en küçük ortak katı 4'ü böler. Bu yüzden mertebesi 8 olan bu grup devirli değildir. @fig:sdp-crt-diagonal iki durumu yan yana gösteriyor.

::: figure fig:sdp-crt-diagonal {fig=a3-sdp-crt-diagonal width=0.9}
$(1, 1)$'in katları, her seferinde bir adım sağa ve bir adım yukarı. $\mathbb{Z}/2 \times \mathbb{Z}/3$ içinde altı hücrenin hepsini doldururlar, bu yüzden grup mertebesi 6 olan devirli bir gruptur. $\mathbb{Z}/2 \times \mathbb{Z}/4$ içinde $\operatorname{lcm}(2, 4) = 4$ adım sonra başa dönerler ve hücrelerin yarısı boş kalır.
:::

## Çin kalan teoremi

Şeklin gösterdiği örüntü, F1'deki Çin kalan teoreminin (@thm:chinese-remainder) grup diliyle söylenmiş hâlidir.

::: theorem thm:sdp-crt (Devirli grupların çarpımları)
$m, n \geq 1$ olsun. $\mathbb{Z}/m \times \mathbb{Z}/n$ grubu ancak ve ancak $\gcd(m, n) = 1$ ise devirlidir. Bu durumda
$$ \mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n, \qquad k \mapsto (k \bmod m, \ k \bmod n) $$
dönüşümü bir izomorfizmadır.
:::

::: proof
$d = \gcd(m, n)$ ve $l = \operatorname{lcm}(m, n) = mn/d$ olsun. $a$'nın mertebesi $m$'yi, $b$'nin mertebesi $n$'yi böldüğü için @prop:sdp-order-lcm gereğince her $(a, b)$ elemanının mertebesi $l$'yi böler. $d > 1$ ise $l < mn$ olur, bu yüzden hiçbir elemanın mertebesi $mn$ değildir ve grup devirli değildir.

$d = 1$ olsun. $m$ ve $n$, $mn$'yi böldüğü için $f(k) = (k \bmod m, k \bmod n)$ dönüşümü $\mathbb{Z}/mn$ üzerinde iyi tanımlıdır. Mod alma toplamlara uyduğu için bir homomorfizmadır. Çekirdeği, hem $m$'ye hem $n$'ye bölünen $k$'lerin kümesidir. $\gcd(m, n) = 1$ olduğundan bunlar $mn$'ye bölünür. Yani çekirdek $\{0\}$'dır ve $f$ birebirdir. İki grubun da $mn$ elemanı vardır, bu yüzden $f$ birebir örtendir. O zaman $\mathbb{Z}/m \times \mathbb{Z}/n$ devirlidir ve $f(1) = (1, 1)$ tarafından üretilir.
:::

::: lean thm:sdp-crt
:::

$f$'nin örtenliği, Çin kalan teoreminin varlık kısmıdır: her $a$ ve $b$ için $k \equiv a \pmod m$ ve $k \equiv b \pmod n$ olan bir $k$ vardır. Yukarıdaki ispat bunu birebirlikten sayarak elde eder. Tümevarımla şu sonuç çıkar: $n_1, \dots, n_k$ ikişer ikişer aralarında asal ise
$$ \mathbb{Z}/n_1 n_2 \cdots n_k \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2 \times \dots \times \mathbb{Z}/n_k . $$
Örneğin $60 = 2^2 \cdot 3 \cdot 5$ olduğundan $\mathbb{Z}/60 \cong \mathbb{Z}/4 \times \mathbb{Z}/3 \times \mathbb{Z}/5$ olur. Bölüm 8, her sonlu değişmeli grubun devirli grupların direkt çarpımı olduğunu ispatlar. Bu teorem, çarpanların mertebesi asal kuvvet olacak biçimde seçilebileceğini gösterir.

## Tersinir elemanlar

Aynı dönüşüm çarpımlara da uyar ve bu, @def:grp-units-mod-n içindeki $U(mn)$ tersinir elemanlar grubunu ayırır.

::: corollary cor:sdp-units-crt (Bir çarpımın tersinir elemanları)
$m, n \geq 2$ ve $\gcd(m, n) = 1$ olsun. O zaman $k \mapsto (k \bmod m, k \bmod n)$ ile $U(mn) \cong U(m) \times U(n)$ olur. Özel olarak $\varphi(mn) = \varphi(m) \varphi(n)$ olur.
:::

::: proof
@thm:sdp-crt içindeki $f$ dönüşümü $\mathbb{Z}/mn$ kümesinden $\mathbb{Z}/m \times \mathbb{Z}/n$ kümesine birebir örten bir dönüşümdür ve $f(kl) = f(k) f(l)$ olur; çarpım her bileşende ayrı alınır. Bir $k$ tam sayısı ancak ve ancak hem $m$ hem $n$ ile aralarında asal ise $mn$ ile aralarında asaldır. Dolayısıyla $f$, $U(mn)$ grubunu $U(m) \times U(n)$ grubunun üzerine taşır ve bir grup izomorfizmasıdır. Elemanları saymak Euler fonksiyonu (@def:euler-phi) için formülü verir.
:::

::: lean cor:sdp-units-crt
:::

::: example ex:sdp-units (Tersinir elemanlar grupları)
1. $U(15) \cong U(3) \times U(5)$. Burada $U(3) = \{1, 2\} \cong \mathbb{Z}/2$ ve $U(5)$, 2 tarafından üretilen mertebesi 4 olan devirli bir gruptur. Yani $U(15) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. Mertebesi 8'dir ve devirli değildir. Gerçekten de $U(15)$'in her elemanı $x^4 = 1$ sağlar: örneğin 15 modülünde $2^4 = 16 = 1$ ve $7^4 = 2401 = 1$.
2. $U(21) \cong U(3) \times U(7) \cong \mathbb{Z}/2 \times \mathbb{Z}/6$. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$ olduğundan bu grup aynı zamanda $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$ olur.
3. $U(8) = \{1, 3, 5, 7\}$, Bölüm 1'in bulduğu gibi $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ olur. 8 bir asal kuvvet olduğu için sonuç uygulanamaz.
:::

::: check chk:sdp-external
1. $\mathbb{Z}/4 \times \mathbb{Z}/6$ içinde $(2, 3)$ elemanının mertebesini, $S_3 \times S_3$ içinde $((1\ 2\ 3), (1\ 2))$ elemanının mertebesini bulun.
2. $\mathbb{Z}/6 \times \mathbb{Z}/35$ devirli midir? $\mathbb{Z}/6 \times \mathbb{Z}/15$ devirli midir?
3. @thm:sdp-crt içindeki dönüşümde $m = 3$ ve $n = 4$ için $\mathbb{Z}/12$ içinde $k \mapsto (2, 3)$ olan $k$'yi bulun.
:::

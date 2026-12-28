---
title: Homomorfizmalar
source: content/F14-monoidal-categories/10-tannaka-finite-groups/04-tnfg-homomorphisms.md
source_hash: "4df4b4f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temsiller, dönmelerin $\mathbb{Z}/3 \to S_3$ içermesi ya da $S_3 \to \mathbb{Z}/2$ işareti hakkında ne bilir?

$f \colon H \to G$ sonlu grupların bir homomorfizması olsun. $G$'nin her $V$ temsili, $H$'nin, içinde $h$'nin $f(h)$ olarak etki ettiği bir $f^* V$ temsili olur. Bu, $f$'nin tersi yönünde bir $f^* \colon \operatorname{Rep}_K(G) \to \operatorname{Rep}_K(H)$ funktörüdür. $K$-doğrusal ve katı monoidaldir, takasları korur ve iki unutkan funktör için $\omega_H \circ f^* = \omega_G$'dir.

::: example ex:tnfg-functors (Üçgen grubu için iki funktör)
$K = \mathbb{C}$ olsun ve $K$, $L$, $V$, @ex:tnfg-s3 içindeki gibi olsun.

- $\mathbb{Z}/3 \to S_3$ içermesi için $M$, üzerinde $c$ üretecinin $\zeta$ ile etki ettiği doğru olsun. O zaman $V$, $M \oplus M^*$ olur ve $L$ aşikâr doğru olur.
- $S_3 \to \mathbb{Z}/2$ işareti için $\mathbb{Z}/2$'nin aşikâr olmayan $L'$ doğrusu $L$ olur. $V$ düzlemi görüntünün içinde değildir (@fig:tnfg-functors).
:::

::: figure fig:tnfg-functors {fig=f14-tnfg-functors width=0.95}
Yukarıda: dönmelerin içermesi ve işaret. Aşağıda: funktörlerin yönü terstir. Oklar indirgenemez temsillerin görüntülerini gösterir.
:::

Tensör çarpımını ve uzayları koruyan bütün funktörler homomorfizmalardan mı gelir?

::: theorem thm:tnfg-homomorphisms (Unutkan funktörün üzerindeki funktörler)
$G$ ve $H$ sonlu gruplar, $K$ bir cisim olsun. $F \colon \operatorname{Rep}_K(G) \to \operatorname{Rep}_K(H)$ güçlü bir monoidal funktör, $\eta \colon \omega_H \circ F \Rightarrow \omega_G$ da bir monoidal doğal izomorfizma olsun.

1. Her $\eta_V \colon F(V) \to f^* V$'nin $H$'nin bir temsil dönüşümü olduğu tam olarak bir $f \colon H \to G$ homomorfizması vardır. O zaman $\eta$ bir $F \cong f^*$ monoidal doğal izomorfizmasıdır. Özel olarak $F$, $K$-doğrusaldır ve takasları korur.
2. Monoidal funktör olarak $\omega_H \circ F = \omega_G$ ve $\eta = 1$ ise $F = f^*$ olur. Demek ki $f \mapsto f^*$, $H \to G$ homomorfizmalarından, $\omega_H \circ F = \omega_G$ olan $F$ monoidal funktörlerine bir birebir eşlemedir.
3. $f$ ve $f'$, $H \to G$ homomorfizmaları olsun. $f^*$ ve $f'^*$ funktörleri, ancak ve ancak bir $g \in G$ ve bütün $h \in H$ için $f'(h) = g f(h) g^{-1}$ ise monoidal funktör olarak izomorftur.
:::

::: proof
1. $h \in H$ olsun. $h$ her $F(V)$ üzerinde etki eder ve bu aile $V$'ye göre doğaldır, çünkü her $F(j)$ bir temsil dönüşümüdür. $\omega_H \circ F$ için monoidaldir, çünkü $\varphi_{V, W} \colon F(V) \otimes F(W) \to F(V \otimes W)$ ve $\varphi_0$ temsil dönüşümleridir. Demek ki $V \mapsto \eta_V \circ h \circ \eta_V^{-1}$, $\omega_G$'nin bir tensör otomorfizmasıdır. @thm:tnfg-tannaka gereğince tam olarak bir $f(h) \in G$ elemanının etkisidir. $\eta_V \circ h = f(h) \circ \eta_V$ eşitliği, $\eta_V \colon F(V) \to f^* V$'nin bir temsil dönüşümü olduğunu söyler. $f(h)$'yi belirler, dolayısıyla $f$ tektir. $h h'$ çarpımı ailelerin bileşkesini verir, dolayısıyla $f$ bir homomorfizmadır. Son olarak $f^*$, $K$-doğrusaldır ve takasları korur; $\eta$ bunu $F$'ye taşır.
2. $\eta = 1$ için $F(V)$'nin uzayı $V$'dir ve $h$ onun üzerinde $f(h)$ olarak etki eder. Demek ki $F(V) = f^* V$ olur. Ayrıca her $j$ dönüşümü için $F(j) = j$'dir ve $F$'nin yapı dönüşümleri birim dönüşümlerdir. Tersine $f$, $f^*$'dan, $f^* K[G]$ üzerindeki etkiyle bulunur.
3. Monoidal funktörlerin bir $f^* \cong f'^*$ izomorfizması $\omega_G$'nin bir tensör otomorfizmasını verir, dolayısıyla bir $g \in G$'nin etkisidir. Bu, ancak ve ancak bütün $V$'ler üzerinde $g f(h) = f'(h) g$ ise $H$'nin bir temsil dönüşümüdür.
:::

## Birebir ve örten homomorfizmalar

::: proposition prop:tnfg-injective-surjective (Homomorfizmanın ve funktörün özellikleri)
$f \colon H \to G$ sonlu grupların bir homomorfizması ve $K$ bir cisim olsun.

1. $f$, ancak ve ancak $f^*$ funktörü tam ise örtendir.
2. $f$, ancak ve ancak $\operatorname{Rep}_K(H)$'deki her $W$, $\operatorname{Rep}_K(G)$'deki bir $V$ için $f^* V$'nin bir bölümü ise birebirdir.
:::

::: proof
1. $f$ örten olsun. Bir doğrusal dönüşüm bütün $f(h)$'ler ile değişmeli ise $G$ ile değişmelidir. Demek ki $f^*$ tamdır. Tersine, $f^*$ tam olsun ve $V$, tabanı $G/f(H)$ olan, üzerinde $G$'nin yan kümeleri permüte ettiği uzay olsun. $f(H)$ yan kümesi, $V$'nin, $H$'nin sabit bıraktığı bir vektörüdür, dolayısıyla $1 \mapsto f(H)$, $H$'nin temsillerinin bir $K \to f^* V$ dönüşümüdür. $f^*$ tam olduğundan $G$'nin tamamı bu yan kümeyi sabit bırakır. Buna göre $f(H) = G$ olur.
2. $f$ birebir olsun. O zaman $H$, $G$ kümesi üzerinde $h \cdot x = f(h) x$ ile serbestçe etki eder, dolayısıyla $f^* K[G]$, $K[H]$'nin kopyalarının bir toplamıdır. Her $W$, bir $K[H]^n$'nin, dolayısıyla $f^*(K[G]^n)$'nin bir bölümüdür. Tersine, $K[H]$, $f^* V$'nin bir bölümü ve $f(h) = 1$ olsun. O zaman $h$, $f^* V$ üzerinde ve $K[H]$ üzerinde $1$ olarak etki eder, dolayısıyla $h = 1$'dir.
:::

## Normal alt gruplar

Bir $N$ normal alt grubu için $G \to G/N$'nin funktörü, $\operatorname{Rep}_K(G/N)$'yi $\operatorname{Rep}_K(G)$'nin bir tam alt kategorisiyle özdeşleştirir: üzerinde $N$'nin birim dönüşüm olarak etki ettiği temsiller. Bu yolla hangi tam alt kategorileri elde ederiz?

::: proposition prop:tnfg-normal (Kategorideki normal alt gruplar)
$G$ sonlu bir grup ve $K$ bir cisim olsun. Bir $N$ normal alt grubu için $\mathcal{D}_N$, $\operatorname{Rep}_K(G)$'nin, üzerinde $N$'nin birim dönüşüm olarak etki ettiği $V$'lerinin tam alt kategorisi olsun. O zaman $N \mapsto \mathcal{D}_N$, normal alt gruplardan, $K$ birimini içeren ve izomorfizmalar, sonlu direkt toplamlar, alt nesneler ve tensör çarpımları altında kapalı olan $\mathcal{D}$ tam alt kategorilerine bir birebir eşlemedir. Tersi, $\mathcal{D}$'yi, $\mathcal{D}$'deki bütün $V$'ler üzerinde birim dönüşüm olarak etki eden elemanların alt grubuna gönderir.
:::

::: proof
$\mathcal{D}_N$ kategorisinin bu özellikleri vardır. Üzerinde tam olarak $N$'nin elemanlarının birim dönüşüm olarak etki ettiği $K[G/N]$'yi içerir. Demek ki $N$, $\mathcal{D}_N$'den bulunur.

Şimdi $\mathcal{D}$ verilmiş olsun ve $N$, $\mathcal{D}$'deki bütün $V$'ler üzerinde birim dönüşüm olarak etki eden elemanların normal alt grubu olsun. O zaman $\mathcal{D} \subseteq \mathcal{D}_N$ olur ve eşitliği gösteririz. $G$'nin yerine $G/N$'yi koyarız. Demek ki $\mathcal{D}$'deki bütün $V$'ler üzerinde yalnızca $1$'in birim dönüşüm olarak etki ettiğini varsayabiliriz ve $\mathcal{D} = \operatorname{Rep}_K(G)$ olduğunu göstermeliyiz.

*Adım 1: $G$ üzerindeki her fonksiyon bir katsayıdır.* $B \subseteq K^G$, $V$, $\mathcal{D}$'de olmak üzere, @eq:tnfg-coefficient içindeki bütün $c_\xi(v)$ fonksiyonlarının kümesi olsun. Toplama altında kapalıdır, çünkü $V \oplus W$ için $c_\xi(v) + c_\zeta(w) = c_{(\xi, \zeta)}(v, w)$ olur. @lem:tnfg-coefficients içindeki madde 3 gereğince çarpma altında kapalıdır ve $K$ birimi $1 \in B$ verir. Demek ki $B$ bir alt cebirdir. Noktaları ayırır: $x \neq y$ için $x^{-1} y$ elemanı, $\mathcal{D}$'deki bir $V$'nin bir $v \in V$ vektörünü yerinden oynatır ve o zaman bir $\xi$ için $\xi(xv) \neq \xi(yv)$ olur. Her $x$ ve her $y \neq x$ için $b_y(x) = 1$ ve $b_y(y) = 0$ olan bir $b_y \in B$ seçin. $b_y$'lerin çarpımı $\delta_x$'tir, dolayısıyla $B = K^G$ olur.

*Adım 2: $K^G$, $\mathcal{D}$'dedir.* Adım 1 gereğince $c_\xi(v) = \delta_1$ olan, $\mathcal{D}$'de bir $V$, bir $v \in V$ ve bir $\xi \in V^*$ vardır. $c_\xi \colon V \to K^G$'nin görüntüsü bütün $g \delta_1 = \delta_{g^{-1}}$'leri içerir, dolayısıyla $c_\xi$ örtendir. $K^G$ temsili, $x \mapsto \delta_{x^{-1}}$ ile, $K[G]$'ye izomorftur. Bu serbest bir modüldür, dolayısıyla $c_\xi$'nin bir kesiti vardır ve $K^G$, $V$'nin bir alt nesnesine izomorftur.

*Adım 3: her $W$, $\mathcal{D}$'dedir.* $\xi_1, \dots, \xi_m$, $W^*$'ın bir tabanı olsun. $(c_{\xi_1}, \dots, c_{\xi_m}) \colon W \to (K^G)^m$ dönüşümü birebirdir, çünkü $c_{\xi_i}(w)(1) = \xi_i(w)$'dir. Demek ki $W$, $\mathcal{D}$'nin bir nesnesinin bir alt nesnesine izomorftur.
:::

Demek ki sonlu bir grup için böyle bir $\mathcal{D}$, dualler ve bölümler altında da kapalıdır. Örneğin $S_3$ ve $K = \mathbb{C}$ için, $K$'nin ve $L$ işaret temsilinin kopyalarının toplamları, $N = A_3$ için $\mathcal{D}_N$ kategorisini oluşturur.

Direkt toplamlar çıkarılamaz: boyutu en çok $1$ olan aşikâr temsiller birimi içerir ve alt nesneler, tensör çarpımları ve dualler altında kapalıdır. Boyutu $0$ olan temsiller, birimin çıkarılamayacağını gösterir.

::: check chk:tnfg-homomorphisms
1. $G$ üzerinde $f(x) = g x g^{-1}$ olsun. $\operatorname{Rep}_K(G)$'nin birim funktöründen $f^*$'a bir monoidal izomorfizma verin.
2. $\mathbb{Z}/4$'ün hangi normal alt grubu, $\mathbb{C}$ üzerinde, üretecin $1$ ya da $-1$ ile etki ettiği doğruların toplamlarından oluşan tam alt kategoriye karşılık gelir?
:::

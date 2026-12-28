---
title: "Dirichlet bölgeleri"
source: content/G6-riemann-surfaces/10-fuchsian-groups/03-fuch-dirichlet.md
source_hash: "6d08a9bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Fuchs grubunun bir karosu yalnızca uzaklıklardan kurulabilir. Bir $p$ noktasını ve bütün görüntülerini alın ve her görüntüye, $H$'nin ona en yakın olan noktalarını verin.

## Bir noktanın bölgesi

$\Gamma$ bir Fuchs grubu olsun. $g \in \Gamma$ olmak üzere $gF$ kümeleri $H$'yi örtüyorsa ve bunların içleri ikişer ikişer ayrıksa kapalı bir $F \subset H$ kümesine $\Gamma$'nın bir *temel bölgesi* deriz.

::: definition def:fuch-dirichlet-domain (Dirichlet bölgesi)
$p \in H$, $\Gamma_p = \{ 1 \}$ olan bir nokta olsun. $\Gamma$'nın $p$ merkezli **Dirichlet bölgesi** (Dirichlet domain) şudur:
$$ D_p = \{ z \in H : d(z, p) \leq d(z, gp) \text{ şu elemanların her biri için: } g \in \Gamma \} . $$
:::

::: lean def:fuch-dirichlet-domain
:::

Böyle $p$ noktaları vardır. @thm:fuch-discrete gereğince her kompakt kümede yalnızca sonlu sayıda eliptik nokta bulunur. $p \neq q$ için $d(z, p) = d(z, q)$ olan noktalar, $p$ ile $q$'nun *orta dikmesini* oluşturur.

::: lemma lem:fuch-bisector (Orta dikmeler) {lean="none: a bisector is a geodesic, and Mathlib has no geodesics in the upper half-plane"}
$H$'nin iki $p \neq q$ noktasının orta dikmesi bir jeodeziktir. $d(z, p) \leq d(z, q)$ olan $z$ noktalarının kümesi onun iki tarafından biridir ve dışbükeydir.
:::

::: proof
Bir otomorfizma, $p$ ve $q$'dan geçen jeodeziği birim çembere, aralarındaki orta noktayı da $i$'ye taşır. O zaman $q = - \bar{p}$'dir ve $\operatorname{Re} p > 0$ olduğunu varsayabiliriz. @eq:unfm-cosh gereğince $d(z, p) \leq d(z, q)$, $|z - p| \leq |z + \bar{p}|$, yani $\operatorname{Re} z \geq 0$ demektir. Sınır, $\operatorname{Re} z = 0$ jeodeziğidir. Bir yarım çember ya da düşey bir doğru üzerinde $\operatorname{Re} z$ monotondur. Demek ki iki ucu $\operatorname{Re} z \geq 0$'da olan bir jeodezik parçası orada kalır.
:::

::: theorem thm:fuch-dirichlet (Dirichlet bölgeleri) {lean="none: the sides of a Dirichlet domain are bisectors, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
$\Gamma$ bir Fuchs grubu ve $D = D_p$ bir Dirichlet bölgesi olsun.

1. $D$ kapalı ve dışbükeydir. $p$'nin çevresindeki her kapalı diskte, $p$ ile $gp$ noktalarının sonlu sayıda orta dikmesiyle sınırlanır.
2. $D$, $\Gamma$'nın bir temel bölgesidir ve her kompakt küme $gD$ kümelerinden yalnızca sonlu sayıdasıyla kesişir.
3. $D$ ancak ve ancak $H/\Gamma$ kompakt ise kompakttır.
:::

::: proof
1. @lem:fuch-bisector gereğince $D$, kapalı dışbükey kümelerin bir kesişimidir. $d(z, p) \leq R$ olsun. $d(z, gp) \leq d(z, p)$ ise $d(p, gp) \leq 2R$'dir. @thm:fuch-discrete gereğince bu, yalnızca sonlu sayıda $g$ için geçerlidir.
2. $\Gamma p$ yörüngesinin $H$'de yığılma noktası yoktur, dolayısıyla her $z$ için en yakın bir $gp$ noktası vardır. O zaman bütün $h$'ler için $d(z, gp) \leq d(z, hp)$'dir, dolayısıyla $g^{-1} z \in D$'dir. Demek ki $gD$ kümeleri $H$'yi örter. $z$, $D$'nin bir iç noktası ve $g \neq 1$ olsun. O zaman $d(z, p) < d(z, gp)$'dir, çünkü bir orta dikme üzerinde olsaydı $z$'nin yakınında $gp$'ye daha yakın noktalar bulunurdu. $D$'nin ve $gD$'nin ortak bir iç noktası bu eşitsizliği ve, $gD$ için aynı akıl yürütmeyle, ters yöndekini sağlardı. $gD$, $d(z, p) \leq R$ olan bir $z$ içeriyorsa $d(z, gp) \leq d(z, p) \leq R$ ve $d(p, gp) \leq 2R$'dir, dolayısıyla böyle sonlu sayıda $g$ vardır.
3. $D$, $H/\Gamma$ üzerine gönderilir, dolayısıyla bir yön açıktır. $H/\Gamma$ kompakt ise $\{ d(z, p) < n \}$ açık disklerinden sonlu sayıdasının görüntüleriyle, dolayısıyla bunlardan $R$ yarıçaplı birinin görüntüsüyle örtülür. O zaman $z \in D$ için $d(z, gp) < R$ olan bir $g$ vardır, dolayısıyla $d(z, p) < R$'dir. Demek ki $D$ kapalı ve sınırlıdır.
:::

@fig:fuch-dirichlet, biçimin $p$'ye bağlı olduğunu gösterir. Kısım 10.5 alanın bağlı olmadığını ispatlar.

::: figure fig:fuch-dirichlet {fig=g6-fuch-dirichlet width=0.95}
Kısım 10.1'in sekizgen grubu için diskteki Dirichlet bölgeleri. Noktalar $p$ merkezinin görüntüleridir, ince eğriler ise $p$ ile en yakın görüntülerinin orta dikmeleridir. (a) $p = 0$ düzgün sekizgeni verir. (b) Başka bir $p$ merkezi, daha çok kenarı olan ve alanı aynı olan bir çokgen verir.
:::

## Kenarlar ve eşleştirmeler

$g \neq 1$ olsun. $D \cap gD$ kümesi $p$ ile $gp$'nin orta dikmesi üzerindedir ve dışbükeydir. Demek ki boştur, bir noktadır ya da uzunluğu sonsuz olabilen bir jeodezik parçasıdır. Son durumda $D$'nin bir *kenarıdır*. Bir nokta olan bir $D \cap gD$ kümesi bir köşe verir; bir kenarın $H$'deki her ucu da bir köşe verir.

$s = D \cap gD$ bir kenarsa $g^{-1} s = g^{-1} D \cap D$ de bir kenardır. $g_s = g^{-1}$ dönüşümü $s$'yi bir $s'$ kenarına taşır ve $g_{s'} = g = g_s^{-1}$'dir. $s' = s$ olabilir. O zaman $s$, $p, gp$'nin ve $p, g^{-1} p$'nin orta dikmeleri üzerindedir. Demek ki $gp = g^{-1} p$ ve $g^2 = 1$'dir. $z \in s$ için $z$ ile $gz$'nin orta noktası $s$'dedir ve $g$ onu sabit bırakır. Demek ki $g$, mertebesi $2$ olan bir eliptik elemandır ve $s$'nin orta noktasını sabit bırakır. Bu durumda orta noktayı, açısı $\pi$ olan bir köşe olarak ekleriz ve $g_s$ iki yarının yerini değiştirir. Bundan sonra hiçbir kenar kendisiyle eşleşmez.

::: definition def:fuch-side-pairing (Kenar eşleştirmesi) {lean="none: the definition uses the sides of a Dirichlet domain, which are geodesics, and Mathlib has no geodesics in the upper half-plane"}
$P$ bir jeodezik çokgen olsun. $P$'nin bir **kenar eşleştirmesi** (side pairing), her $s$ kenarına bir $s' \neq s$ kenarı ve $H$'nin $g_s(s) = s'$ olan bir $g_s$ otomorfizmasını verir, öyle ki $s'' = s$, $g_{s'} = g_s^{-1}$'dir ve $P$ ile $g_s P$, $s'$'nün farklı taraflarındadır.
:::

Demek ki bir jeodezik çokgen olan bir Dirichlet bölgesinin, $\Gamma$'nın elemanlarıyla bir kenar eşleştirmesi vardır. Bu elemanlar yeterlidir.

::: proposition prop:fuch-pairings-generate (Eşleştirmeler grubu üretir) {lean="none: the statement uses the side pairings of a Dirichlet domain, which need geodesics that Mathlib does not have"}
$D$, $\Gamma$'nın bir Dirichlet bölgesi olsun. $D$'nin $s$ kenarları için $g_s$ elemanları $\Gamma$'yı üretir.
:::

::: proof
$\Gamma'$, bunların ürettiği alt grup olsun. $N$, $gD$ kümelerinden en az üçünde bulunan noktaların kümesi olsun. Birbirinden farklı $1, g, h$ ile $z \in D \cap gD \cap hD$ ise $z$, $p, gp$'nin ve $p, hp$'nin orta dikmeleri üzerindedir. $gp$, $p$'nin birinci orta dikmeye göre ayna görüntüsü olduğundan bunlar iki ayrı jeodeziktir. En çok bir noktada kesişirler. @thm:fuch-dirichlet teoreminin 2. maddesi gereğince her kompakt küme $N$'nin yalnızca sonlu sayıda noktasını içerir. Demek ki $H \setminus N$ bağlantılıdır.

$A$, $g \in \Gamma'$ olan $gD$ kümelerinin, $B$ de ötekilerin birleşimi olsun. Her kompakt küme bu kümelerden yalnızca sonlu sayıdasıyla kesiştiğinden ikisi de kapalıdır ve $A \cup B = H$'dir. $B$'nin boş olmadığını varsayalım. O zaman $A \setminus N$ ve $B \setminus N$ boş değildir ve $N$'nin dışında bir $z \in A \cap B$ noktası vardır. Demek ki $z$ tam olarak iki kümededir: $g \in \Gamma'$ ile $gD$ ve $h \notin \Gamma'$ ile $hD$. $z$'nin çevresindeki küçük bir $U$ diski bu ikisiyle örtülür. İç noktaları olan dışbükey kümeler olduklarından ikisinin de $U$'da iç noktaları vardır. $gD \cap hD \cap U$, $\{ z \}$ olsaydı bağlantılı $U \setminus \{ z \}$ kümesi, boş olmayan iki ayrık kapalı kümenin birleşimi olurdu. Demek ki $gD \cap hD$ bir jeodezik parçasıdır ve $D \cap g^{-1} h D$ bir kenardır. Demek ki $g^{-1} h \in \Gamma'$ ve $h \in \Gamma'$'dır; bu bir çelişkidir.
:::

## Modüler grup

$S(z) = - 1/z$ ve $T(z) = z + 1$ olsun. N5, $H$'nin her noktasının $F = \{ z \in H : |\operatorname{Re} z| \leq \frac{1}{2}, \, |z| \geq 1 \}$ içinde bir görüntüsü olduğunu gösterir (@prop:ell-fundamental-domain). $F$'nin bu özelliği taşıyan daha küçük bir parçası olmadığını tam olarak ispatlamaz. $\rho = e^{2 \pi i/3}$ koyarız.

::: proposition prop:fuch-modular-domain (Modüler bölge) {lean="none: Lean proves only that S and T generate the group and that each point has a translate in F; that F is the Dirichlet domain with centre 2i and the elliptic points are missing"}
$F$, $\operatorname{PSL}(2, \mathbb{Z})$'nin $2i$ merkezli Dirichlet bölgesidir ve $S$ ile $T$, $\operatorname{PSL}(2, \mathbb{Z})$'yi üretir. $F$'deki eliptik noktalar, mertebesi $2$ olan $i$ ve mertebesi $3$ olan $\rho$ ile $\rho + 1$'dir.
:::

::: proof
$M$, $2i$'yi sabit bırakıyorsa @eq:fuch-imaginary-part gereğince $4c^2 + d^2 = 1$'dir. Demek ki $c = 0$'dır ve $M$, sabit noktası olan bir ötelemedir, dolayısıyla $M = 1$'dir. $2i$ ile $2i \pm 1$'in orta dikmeleri $\operatorname{Re} z = \pm \frac{1}{2}$ doğrularıdır. $z \mapsto 1/\bar{z}$ dönüşümü $m_H$'yi korur, $2i$ ile $S(2i) = \frac{i}{2}$'nin yerini değiştirir ve birim çemberi sabit bırakır. Demek ki birim çember bunların orta dikmesidir. Demek ki $D_{2i} \subset F$'dir.

$z \in F$ ve $c, d$ tam sayıları için
$$ |cz + d|^2 = c^2 |z|^2 + 2cd \operatorname{Re} z + d^2 \geq c^2 - |cd| + d^2 , $$ {#eq:fuch-modular-estimate}
sağlanır ve $(c, d) \neq (0, 0)$ ise bu en az $1$'dir, çünkü o zaman $c^2 - |cd| + d^2$ pozitif bir tam sayıdır. $z$, $F$'nin bir iç noktası ve $c \neq 0$ ise eşitsizlik kesindir. $D_{2i} \neq F$ olduğunu varsayalım. O zaman $F$'nin, $D_{2i}$'de olmayan bir $z$ iç noktası vardır. Bir $M \neq 1$ onu $D_{2i} \subset F$ içine taşır. $c \neq 0$ ise $\operatorname{Im} Mz < \operatorname{Im} z$'dir. Ama $M^{-1}$ ve $Mz \in F$ için @eq:fuch-modular-estimate, $\operatorname{Im} z \leq \operatorname{Im} Mz$ verir. $c = 0$ ise $M$, bir $b \neq 0$ tam sayısıyla ötelemedir ve $|\operatorname{Re} Mz| > \frac{1}{2}$'dir. İkisi de olanaksızdır. Demek ki $D_{2i} = F$'dir. $F$'nin her kenarı, $2i$ ile $2i \pm 1$ ve $S(2i)$'den birinin orta dikmesi üzerindedir, dolayısıyla eşleştirmeler $T^{\pm 1}$ ve $S$'dir. @prop:fuch-pairings-generate gereğince grubu üretirler.

$M \neq 1$, $z \in F$'yi sabit bıraksın. O zaman $c \neq 0$ ve $|cz + d| = 1$'dir, dolayısıyla @eq:fuch-modular-estimate içinde eşitlik vardır ve $c^2 - |cd| + d^2 = 1$'dir. Demek ki $|z| = 1$'dir ve $(c, d) = \pm (1, 0)$'dır ya da $\pm (1, \pm 1)$'dir ve o zaman $|\operatorname{Re} z| = \frac{1}{2}$'dir. Birinci durumda $Mz = a - 1/z = a - \bar{z}$'dir, dolayısıyla $a = 2 \operatorname{Re} z$'dir ve $z$; $i$, $\rho$ ya da $\rho + 1$'dir. $i$'de yalnızca $\pm (c, d) = (1, 0), (0, 1)$, $|ci + d| = 1$'i sağlar; $\rho$'da ise yalnızca $(1, 0), (0, 1), (1, 1)$. Her ikili, sabitleyenin en çok bir elemanına aittir. Demek ki mertebeler en çok $2$ ve $3$'tür. $S$ ve $ST$ elemanları $i$'yi ve $\rho$'yu sabit bırakır ve mertebeleri bunlardır; $T \rho = \rho + 1$'dir.
:::

@fig:fuch-modular görüntülerden bazılarını gösterir. $i$ noktası, $F$'nin yayının orta noktasıdır; orada $S$ yayı kendisiyle eşleştirir.

::: figure fig:fuch-modular {fig=g6-fuch-modular width=0.95}
$F$ modüler bölgesi (boyalı) ve $S$ ile $T$'nin kısa kelimeleri altındaki görüntüleri. Kalın eğriler $F$'yi sınırlar. $2i$ noktası merkezdir, $i$'nin mertebesi $2$, $\rho$'nun ve $\rho + 1$'in mertebesi $3$'tür.
:::

::: algorithm alg:fuch-reduce (Modüler bölgeye indirgeme)
Girdi: bir $z \in H$ noktası.

Çıktı: bir $w \in F$ noktası ve $w = Mz$ olan bir $M \in \operatorname{SL}_2(\mathbb{Z})$ matrisi.
1. $w = z$ ve $M = I$ olsun.
2. $n$, $\operatorname{Re} w$'ye en yakın bir tam sayı olsun. $w$'nin yerine $w - n$, $M$'nin yerine $T^{-n} M$ koyun.
3. $|w| \geq 1$ ise $w$'yi ve $M$'yi döndürün. Aksi hâlde $w$'nin yerine $- 1/w$, $M$'nin yerine $SM$ koyun ve adım 2'ye gidin.
:::

::: lean alg:fuch-reduce
:::

Algoritma durur. Adım 3'te $w$'nin sanal kısmı $|w|^2 < 1$'e bölünür, dolayısıyla büyür. Bütün değerleri, $c$, $d$ tam sayılarıyla $\operatorname{Im} z / |cz + d|^2$'dir. Yalnızca sonlu sayıda $(c, d)$ ikilisi $|cz + d| \leq 1$'i sağlar.

```go file=examples/G6/fuchsian/fuchsian.go region=reduce
// Reduce moves z into the modular domain F. It returns the image w and the
// matrix [a, b, c, d] with w = (az + b)/(cz + d). The tolerance is for
// rounding errors on the boundary arc of F.
func Reduce(z complex128) (complex128, [4]int) {
    w, m := z, [4]int{1, 0, 0, 1}
    for {
        n := int(math.Round(real(w)))
        w -= complex(float64(n), 0)
        m[0], m[1] = m[0]-n*m[2], m[1]-n*m[3]
        if cmplx.Abs(w) >= 1-1e-12 {
            return w, m
        }
        w = -1 / w
        m = [4]int{-m[2], -m[3], m[0], m[1]}
    }
}
```

$z = 0.3 + 0.1i$ için adım 2 hiçbir şey yapmaz ve $|z|^2 = 0.1$'dir. O zaman $S(z) = - \bar{z}/|z|^2 = - 3 + i$'dir ve $T^3$ bunu $i$'ye taşır (@fig:fuch-reduction). Demek ki $z$, mertebesi $2$ olan bir eliptik noktadır.

::: figure fig:fuch-reduction {fig=g6-fuch-reduction width=0.9}
$z = 0.3 + 0.1i$'nin indirgenmesi. Düz çizgili ok $S$'dir ve $z$'yi $-3 + i$'ye taşır. Kesikli ok $T^3$'tür ve bu noktayı $F$'nin (boyalı) sınırındaki $i$'ye taşır.
:::

::: check chk:fuch-dirichlet
1. $z \mapsto 4z$ tarafından üretilen grubun $i$ merkezli Dirichlet bölgesini bulun.
2. $\operatorname{PSL}(2, \mathbb{Z})$'nin hangi elemanı, $2i$ ile $2i$'nin bir görüntüsünün $|z - 1| = 1$ orta dikmesini verir? $F$ için gerekli midir?
3. $z = \frac{2 + i}{5}$'i indirgeyin.
:::

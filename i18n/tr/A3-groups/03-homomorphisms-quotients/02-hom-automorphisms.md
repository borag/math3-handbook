---
title: Eşleme ve otomorfizmalar
source: content/A3-groups/03-homomorphisms-quotients/02-hom-automorphisms.md
source_hash: "ebcce3fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzgün bir altıgeni $60°$ döndürün, yatay eksene göre yansıtın ve geri döndürün. Sonuç yine bir yansımadır, ama $60°$ döndürülmüş eksene göre yansımadır (@fig:hom-conjugation). Başka bir yere gitmek, orada bir şey yapmak ve geri gelmek eşlemedir. Bu, bir gruptan kendisine giden en yararlı dönüşümdür.

::: figure fig:hom-conjugation {fig=a3-hom-conjugation width=0.55}
Köşeleri 1'den 6'ya numaralanmış düzgün bir altıgen. $s$ yansımasının ekseni 1 ve 4 numaralı köşelerden geçer. $r$ dönmesiyle alınan $rsr^{-1}$ eşleniği, 2 ve 5 numaralı köşelerden geçen eksene göre yansımadır. Bu eksen, $s$'nin eksenini $r$ ile döndürmekle elde edilir.
:::

## Otomorfizmalar

::: definition def:hom-automorphism (Otomorfizma)
$G$'den $G$'ye bir izomorfizmaya $G$ grubunun bir **otomorfizma**sı (automorphism) denir. $G$'nin otomorfizmaları bileşke altında bir grup oluşturur ve bu grup $\operatorname{Aut}(G)$ ile gösterilir.
:::

::: lean def:hom-automorphism
:::

İki otomorfizmanın bileşkesi, @prop:hom-basic gereğince birebir örten bir homomorfizmadır ve bir otomorfizmanın ters dönüşümü de yine bir homomorfizmadır. Dönüşümlerin bileşkesi birleşmelidir ve birim dönüşüm birim elemandır. Demek ki $\operatorname{Aut}(G)$ bir gruptur.

Otomorfizma, elemanların Cayley tablosunu koruyan bir yeniden adlandırmasıdır. @prop:hom-basic önermesinin 3. maddesi otomorfizmaya ve tersine uygulanırsa, otomorfizma her elemanı aynı mertebeden bir elemana gönderir. Otomorfizma, üreteçler üzerindeki değerleriyle belirlenir, çünkü üreteçlerdeki bir kelimeyi, görüntülerindeki aynı kelimeye gönderir.

::: example ex:hom-automorphisms (Otomorfizma grupları)
1. $\mathbb{Z}$'nin bir otomorfizması $1$ üretecini bir üretece, yani $1$'e ya da $-1$'e gönderir. $x \mapsto x$ ve $x \mapsto -x$ dönüşümlerinin ikisi de otomorfizmadır, bu yüzden $\operatorname{Aut}(\mathbb{Z})$'nin iki elemanı vardır.
2. [[klein-four-group|Klein dörtlü grubu]] $V_4 = \{e, a, b, c\}$ içinde (@def:grp-klein-four) $\{a, b, c\}$'nin iki farklı elemanının çarpımı üçüncüsüdür. Bu yüzden $e$'yi sabit tutan $a$, $b$, $c$ permütasyonlarının her biri tabloyu korur ve $\operatorname{Aut}(V_4)$, $S_3$'ün bir kopyasıdır.
3. $\mathbb{Z}/n$ içindeki $k$ için $\mu_k(a) = ka$ dönüşümü, $\mathbb{Z}/n$'den kendisine bir homomorfizmadır. Bu dönüşüm, ancak ve ancak $k$ tersinir bir eleman ise otomorfizmadır. $n = 5$ için dört otomorfizma $\mu_1, \mu_2, \mu_3, \mu_4$'tür.
:::

::: proposition prop:hom-aut-cyclic (Devirli bir grubun otomorfizmaları)
$k \mapsto \mu_k$ dönüşümü, $U(n)$ tersinir elemanlar grubundan (@def:grp-units-mod-n) $\operatorname{Aut}(\mathbb{Z}/n)$'ye bir izomorfizmadır.
:::

::: lean prop:hom-aut-cyclic
:::

İspat @exr:hom-aut-cyclic-proof alıştırmasındadır. İspat iki olguyu kullanır: bir $\varphi$ otomorfizması $k = \varphi(1)$ ile belirlenir ve $\varphi(1)$ bir üreteç olmalıdır. @cor:cos-generators gereğince bu, $\gcd(k, n) = 1$ demektir. Demek ki $\operatorname{Aut}(\mathbb{Z}/n)$'nin $\varphi(n)$ elemanı vardır. Burada bu $\varphi$, Euler fonksiyonudur.

## Eşleme

::: definition def:hom-conjugation (Eşleme)
$g$, bir $G$ grubunun bir elemanı olsun. $g$ ile **eşleme** (conjugation), $c_g : G \to G$, $c_g(x) = gxg^{-1}$ dönüşümüdür. $G$ içindeki bir $g$ için $y = gxg^{-1}$ ise $x$ ve $y$ elemanlarına **eşlenik** (conjugate) denir.
:::

::: lean def:hom-conjugation
:::

$g$ ile eşleme bir homomorfizmadır: $c_g(x)c_g(y) = gxg^{-1}gyg^{-1} = gxyg^{-1} = c_g(xy)$. Bu dönüşüm birebir örtendir ve tersi $c_{g^{-1}}$'dir. Yani $c_g$ bir otomorfizmadır. Ayrıca
$$ c_g(c_h(x)) = g(hxh^{-1})g^{-1} = (gh)x(gh)^{-1} = c_{gh}(x) . $$
Demek ki $g \mapsto c_g$ dönüşümü $G$'den $\operatorname{Aut}(G)$'ye bir homomorfizmadır. $c_g$ biçimindeki bir otomorfizmaya **iç otomorfizma** (inner automorphism) denir ve iç otomorfizmalar, $g \mapsto c_g$ dönüşümünün görüntüsü olan $\operatorname{Inn}(G)$ alt grubunu oluşturur.

Eşleme bakış açısını değiştirir, hareket aynı kalır. @fig:hom-conjugation içindeki resim bunu $D_6$ için gösterir. Simetrik grupta eşleme noktaları yeniden adlandırır.

::: example ex:hom-conjugate-permutations (Bir permütasyonu eşlemek)
$\sigma$ ve $\tau$, $S_n$ içinde permütasyonlar olsun. $\tau(i) = j$ ise
$$ \sigma\tau\sigma^{-1}(\sigma(i)) = \sigma(\tau(i)) = \sigma(j) . $$
Demek ki $\sigma\tau\sigma^{-1}$, $\tau$'nun devirlerindeki her $i$ sayısının yerine $\sigma(i)$ yazılmış hâlidir. Örneğin $\sigma = (1\ 2\ 3)$ ve $\tau = (1\ 2)(3\ 4)$ için $\sigma\tau\sigma^{-1} = (2\ 3)(1\ 4)$ buluruz. İki ayrık transpozisyonun çarpımının bir eşleniği yine böyle bir çarpımdır.
:::

Aynısı, $r$ dönmesi $2\pi/n$ açısıyla olmak üzere $D_n$ içinde de geçerlidir. @prop:grp-dihedral-relations gereğince $sr^{-1} = rs$ olduğundan
$$ rsr^{-1} = r(sr^{-1}) = r(rs) = r^2 s . $$
Kare için $r = (1\ 2\ 3\ 4)$ ve $s = (2\ 4)$ alınırsa $rsr^{-1} = (1\ 3)$ olur. Bu, $s$'nin $r$ ile yeniden adlandırılmasıdır.

## Merkez

::: definition def:hom-center (Merkez)
Bir $G$ grubunun **merkez**i (center), her elemanla değişmeli olan elemanların kümesi olan $Z(G) = \{ z \in G : zg = gz \text{ şu elemanların her biri için: } g \in G \}$ kümesidir.
:::

::: lean def:hom-center
:::

Bir $z$ elemanı, ancak ve ancak her $g$ için $gzg^{-1} = z$ ise, yani $c_z$ birim dönüşüm ise merkezdedir. Demek ki $Z(G)$, $g \mapsto c_g$ dönüşümünün çekirdeğidir ve @prop:hom-kernel-image gereğince bir alt gruptur. Bir grup, ancak ve ancak $Z(G) = G$ ise değişmelidir.

::: example ex:hom-centers (Merkezler)
1. $D_4$ içinde $r^2$ yarım dönüşü $r$ ile değişmelidir ve $sr^2 = r^{-2}s = r^2 s$ olduğundan $r^2$ üreteçlerle ve dolayısıyla her elemanla değişmelidir. $r$ ve $r^3$ dönmeleri $s$ ile değişmeli değildir, çünkü $rsr^{-1} = r^2 s \neq s$. Bir $r^k s$ yansıması $r$ ile değişmeli değildir, çünkü $r(r^k s)r^{-1} = r^{k+2} s$. Demek ki $Z(D_4) = \{e, r^2\}$.
2. $S_3$ içinde $e$ dışında, her elemanla değişmeli olan bir eleman yoktur. Transpozisyonlar $(1\ 2\ 3)$ ile değişmeli değildir ve $(1\ 2\ 3)$ de $(1\ 2)$ ile değişmeli değildir. Demek ki $Z(S_3) = \{e\}$.
3. $Q_8$ içinde $1$ ve $-1$ elemanları her elemanla değişmelidir ve $ij = k \neq -k = ji$ olur. Demek ki $Z(Q_8) = \{1, -1\}$.
:::

::: check chk:hom-automorphisms
1. $\operatorname{Aut}(\mathbb{Z}/6)$ elemanlarını sıralayın.
2. $(1\ 2\ 3\ 4)(1\ 3)(1\ 2\ 3\ 4)^{-1}$ çarpımını yeniden adlandırma kuralıyla hesaplayın.
3. Bir otomorfizma, mertebesi 4 olan bir elemanı neden mertebesi 4 olan bir elemana gönderir?
4. $G$ değişmeli olduğunda $\operatorname{Inn}(G)$ nedir?
:::

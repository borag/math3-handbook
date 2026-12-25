---
title: Temel cebirler ve Brauer grubu
source: content/A6-modules/14-morita-equivalence/06-mrt-basic.md
source_hash: "b4eac9c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sol Artin halkalarında her Morita sınıfı bir temel halka içerir. Bu halkada hiçbir ayrışmaz projektif modül tekrar etmez.

## Temel halkalar

$R$ sol Artin halkası olsun. O zaman @thm:jrad-hopkins-levitzki gereğince $R$, sol modül olarak sonlu uzunluklu bir modüldür. @thm:flen-krull-schmidt ve @thm:lmod-summands-idempotents gereğince $R = Re_1 \oplus \dots \oplus Re_m$ olur; burada $e_i$ elemanları tam ortogonal [[primitive-idempotent|ilkel idempotentler]]dir. $Re_i$ modülleri [[principal-indecomposable-module|esas ayrışmaz modüller]]dir (@def:jrad-principal-indecomposable). @thm:flen-krull-schmidt, bunların izomorfizma sınıflarının ve katlılıklarının $e_i$ seçimine bağlı olmadığını gösterir.

::: definition def:mrt-basic-algebra (Temel halka)
Bir sol Artin halkası $R$ için, esas ayrışmaz modüllere ayrışım $R = Re_1 \oplus \dots \oplus Re_m$ içinde $Re_i$ modüllerinden hiçbir ikisi izomorf değilse $R$ halkasına **temel halka** (basic ring) denir. Bir cisim üzerinde temel cebir, sonlu boyutlu bir cebir olan temel halkadır.
:::

::: lean def:mrt-basic-algebra
:::

Bir bölme halkası $m = 1$ ile temeldir. Bölme halkalarının $D_1 \times \dots \times D_m$ çarpımı da temeldir: $D_i$ halkasının birimi $e_i$, $Re_i = D_i$ üzerinde $1$ olarak, $j \neq i$ için $Re_j$ üzerinde $0$ olarak etki eder. $M_2(k)$ halkası temel değildir: $M_2(k)E_{11} \cong M_2(k)E_{22}$ olur, çünkü ikisi de $k^2$ sütun modülüdür.

::: theorem thm:mrt-basic (Bir Morita sınıfının temel halkası) {lean="none: the proof rests on the corollary on corner rings, which is not in Lean yet"}
$R = Re_1 \oplus \dots \oplus Re_m$, tam ortogonal ilkel idempotentleri $e_i$ olan bir sol Artin halkası olsun. Her $Re_i$ modülü tek bir $Re_{i_j}$ modülüne izomorf olacak biçimde $i_1, \dots, i_s$ seçin ve $e = e_{i_1} + \dots + e_{i_s}$ alın. O zaman

1. $e$ tam bir idempotenttir ve $R \sim eRe$ olur;
2. $eRe$ temel bir halkadır ve $eRe = eRe_{i_1} \oplus \dots \oplus eRe_{i_s}$ ayrışımı vardır.
:::

::: proof
1. $e_{i_j}$ idempotentleri ortogonal olduğu için $e$ bir idempotenttir ve $Re = Re_{i_1} \oplus \dots \oplus Re_{i_s}$ olur. Her $Re_i$, $Re$ modülünün bir toplam terimine izomorftur, bu yüzden $R$, $(Re)^m$ modülünün bir toplam terimidir ve $Re$ bir üreteçtir. @prop:mrt-full-idempotent gereğince $e$ tamdır ve @cor:mrt-corner, $F(M) = eM$ denkliği ile $R \sim eRe$ verir.

2. $F(Re) = eRe$, $eRe$ halkasının kendi üzerinde sol modül olarak görülmesidir. $Re$ modülü, $R$'nin bir toplam terimi olarak Artin modülüdür, bu yüzden @thm:mrt-keeps gereğince $eRe$ sol Artin halkasıdır. $e_{i_j}$ elemanları $eRe$ içindedir, ortogonaldir ve toplamları $e$, $eRe$ halkasının birimidir. Böylece $eRe = \bigoplus_j (eRe)e_{i_j}$ olur ve $(eRe)e_{i_j} = eRe_{i_j} = F(Re_{i_j})$ eşitliği geçerlidir. @thm:mrt-keeps gereğince her $F(Re_{i_j})$ ayrışmazdır, bu yüzden her $e_{i_j}$, $eRe$ içinde ilkeldir. $F(Re_{i_j}) \cong F(Re_{i_l})$ ise $Re_{i_j} \cong GF(Re_{i_j}) \cong GF(Re_{i_l}) \cong Re_{i_l}$ olur, dolayısıyla $j = l$ çıkar.
:::

$eRe$ halkasına $R$'nin temel halkası diyoruz. @exr:mrt-basic-unique, bu halkanın izomorfizma farkıyla seçimlere bağlı olmadığını ve Morita denk sol Artin halkalarının temel halkalarının izomorf olduğunu gösterir.

::: example ex:mrt-basic-examples (Temel halkalar)
1. $R = M_2(k) \times k$ olsun. $(E_{11}, 0)$, $(E_{22}, 0)$, $(0, 1)$ idempotentleri tam ortogonal bir aile oluşturur. Bunların her biri için $e$ alınırsa $eRe \cong k$ olur, yani $\operatorname{End}_R(Re) \cong k$ halkasında $0$ ve $1$ dışında idempotent yoktur ve $e$ ilkeldir. İlk ikisi izomorf modüller verir. $e = (E_{11}, 1)$ ile $eRe = kE_{11} \times k \cong k \times k$ olur. Böylece @ex:mrt-product içindeki gibi $M_2(k) \times k \sim k \times k$ bulunur.
2. $\Lambda = T_2(k)$ temeldir: esas ayrışmaz modülleri $\Lambda E_{11}$ ve $\Lambda E_{22}$ sırasıyla $1$ ve $2$ boyutludur (@fig:jrad-pims).
3. $1 \xrightarrow{a} 2$ sadağının yol cebiri $kA_2$, $e_1 \mapsto E_{22}$, $e_2 \mapsto E_{11}$, $a \mapsto E_{12}$ ile $\Lambda$'ya izomorftur, dolayısıyla temeldir. Yönlü döngüsü olmayan sonlu bir sadağın her $kQ$ yol cebiri temeldir. $kQe_v$ modülünün tabanı, $v$'den başlayan yollardır. $\operatorname{Hom}(kQe_v, kQe_w) \cong e_vkQe_w$ uzayını (@prop:mrt-full-idempotent) $w$'den $v$'ye giden yollar gerer. Bu yüzden $kQe_v \cong kQe_w$ olması iki yönde de yol gerektirir ve o zaman $v = w$ olur. Ayrıca $e_vkQe_v = ke_v$ olduğundan $kQe_v$ ayrışmazdır.
:::

@fig:mrt-basic bu halkaları sadaklarla gösterir: izomorfizma farkıyla her esas ayrışmaz modül için bir köşe.

::: figure fig:mrt-basic {fig=a6-mrt-basic width=0.95}
Üç Morita sınıfı ve temel halkaları. Solda: $M_2(k) \times k$ halkasının, ikisi izomorf olan üç esas ayrışmaz modülü vardır ve temel halkası $k \times k$ iki köşelidir. Ortada: $T_2(k)$ ve $kA_2$ temeldir, iki köşeli ve tek oklu. Sağda: $M_3(k)$, $k$ sınıfındadır, tek köşe.
:::

::: algorithm alg:mrt-basic (Matris halkaları çarpımının temel halkası) {lean="none: the proof that the method is correct rests on the basic ring of a Morita class, which is not in Lean yet"}
Girdi: bir $p$ asalı ve $n_1, \dots, n_r$ boyutları. Çıktı: $R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$ için @thm:mrt-basic içindeki $e$ idempotenti ile $R$, $ReR$ ve $eRe$ boyutları.

1. $R$ halkasını, blokların matris birimleri tabanıyla, $n_1 + \dots + n_r$ boyutlu blok köşegen matrisler olarak yazın
2. $e$ matrisinin her bloğun ilk yerinde $1$, başka yerlerde $0$ olsun
3. $e^2 = e$ olduğunu ve $e$'nin tabanın gerdiği uzayda olduğunu kontrol edin
4. $\dim ReR$ değerini taban elemanlarının $aeb$ çarpımlarından hesaplayın ve bunun $\dim R$ olduğunu kontrol edin
5. $eRe$ halkasını $eae$ çarpımlarından hesaplayın ve değişmeli olduğunu kontrol edin; $e$ matrisini ve üç boyutu döndürün
:::

`examples/A6/morita` içindeki `BasicAlgebra` fonksiyonu 3'ten 5'e kadar olan adımları yapar. Adım 4, @prop:mrt-full-idempotent önermesidir. Adım 5, temel halkası $\mathbb{F}_p^r$ olan matris halkaları çarpımlarına uygundur. $e = 1$ ile $T_2(\mathbb{F}_p)$ gibi değişmeli olmayan temel halkaları reddeder. @exr:mrt-compute-basic bunu kullanır.

## Brauer denkliği Morita denkliğidir

::: proposition prop:mrt-brauer (Brauer ve Morita denkliği) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
Bir $k$ cismi üzerindeki merkezî basit cebirler $A$ ve $B$, ancak ve ancak $k$ üzerinde Morita denk ise Brauer denktir.
:::

::: proof
$k$-cebirleri olarak $M_m(A) \cong M_n(B)$ ise, funktörleri $k$-doğrusal olan @thm:mrt-matrix gereğince $k$ üzerinde $A \sim M_m(A) \cong M_n(B) \sim B$ olur. Tersine, $F$ bir $k$-doğrusal denklik olsun. @thm:artw-wedderburn gereğince $k$-cebirleri olarak $A \cong M_r(D)$ ve $B \cong M_s(D')$ olur; burada $D$ ve $D'$ bölme cebirleridir. Basit $A$-modülü $V = D^r$, @thm:mrt-keeps gereğince basit bir $B$-modülü $FV$ modülüne gider ve @thm:artw-matrix-simple gereğince tek basit modül olan $D'^s$ için $FV \cong D'^s$ olur. $F$ tam sadık ve $k$-doğrusal olduğundan bir $k$-cebir izomorfizması $\operatorname{End}_A(V) \to \operatorname{End}_B(FV)$ verir. @thm:artw-matrix-simple gereğince bunlar $k$-cebirleri olarak $D^{\mathrm{op}}$ ve $D'^{\mathrm{op}}$ cebirleridir, dolayısıyla $k$ üzerinde $D \cong D'$ olur. O zaman $k$-cebirleri olarak $M_s(A) \cong M_{rs}(D) \cong M_{rs}(D') \cong M_r(B)$ olur ve @def:csa-brauer-equivalence gereğince $A$ ve $B$ Brauer denktir.
:::

“$k$ üzerinde” koşulu gereklidir. $k = \mathbb{Q}(\sqrt 2)$, $D = (-1, \sqrt 2)_k$ ve $D' = (-1, -\sqrt 2)_k$ olsun. $k$ cisminin $\sqrt 2 \mapsto -\sqrt 2$ otomorfizması, $i \mapsto i$ ve $j \mapsto j$ ile birlikte bir halka izomorfizması $D \to D'$ verir, yani halkalar olarak $D \sim D'$ olur. $k$ cismini $\sqrt 2 > 0$ olacak biçimde $\mathbb{R}$ içine gömün. O zaman $j^2 = \sqrt 2$ olduğundan $D \otimes_k \mathbb{R}$ cebirinin $j - 2^{1/4}$ sıfır böleni vardır ve $j \mapsto 2^{-1/4}j$ sonrasında $D' \otimes_k \mathbb{R} \cong (-1, -1)_{\mathbb{R}} = \mathbb{H}$ olur. Bir $k$-cebir izomorfizması $D \cong D'$, $D \otimes_k \mathbb{R} \cong \mathbb{H}$ sonucunu verirdi; oysa $\mathbb{H}$ cebirinin sıfır böleni yoktur. Demek ki $D$ ve $D'$ Brauer denk değildir. @fig:mrt-brauer, $\mathbb{R}$ üzerindeki basit cebirlerin Morita sınıflarını gösterir.

::: figure fig:mrt-brauer {fig=a6-mrt-brauer width=0.9}
$\mathbb{R}$ üzerindeki sonlu boyutlu basit cebirler üç Morita sınıfında; $n = 1, 2, 3$ için $M_n(\mathbb{R})$, $M_n(\mathbb{C})$ ve $M_n(\mathbb{H})$ sütunları. $\mathbb{R}$ ve $\mathbb{H}$ sütunları $\mathbb{R}$ üzerinde merkezîdir ve $\operatorname{Br}(\mathbb{R})$ grubunun iki sınıfıdır.
:::

::: check chk:mrt-basic
1. $M_4(\mathbb{H})$ halkasının temel halkası nedir?
2. $k \times k$ temel bir halka mıdır?
3. $M_2(\mathbb{H})$ ve $\mathbb{H}$ Brauer denk midir?
:::

---
title: Çözümler
source: content/A6-modules/14-morita-equivalence/solutions.md
source_hash: "c94df2df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mrt-matrices
1. $R$ modülünün kendisi: $R^3$ sütun modülü, $M = R$ için $M^3$'tür.
2. Altı. @ex:mrt-lattices gereğince $q = 3$ için $q + 3$ tane sol ideal vardır: $0$, bütün halka ve $\mathbb{F}_3^2$'nin dört doğrusunun her biri için bir tane.
3. $M = R^2$ ile $M^2$ modülü, satırları $R^2$'de olan $2 \times 2$ matrislerin kümesidir, yani kendi üzerinde sol modül olarak $M_2(R)$'dir.
:::

::: answer chk:mrt-equivalences
1. $GF(f) = \eta_{M'} f \eta_M^{-1}$ olduğundan $F(f) = 0$ ise $f = 0$ olur.
2. Basit olmak ve sonlu üreteçli olmak, @thm:mrt-keeps gereğince Morita değişmezidir. Serbest olmak, @prop:mrt-free-not-kept gereğince değişmez değildir. $2$ boyutlu olmak da değildir: $k^2$, $4$ boyutlu $M_2(k)$'ye gider.
3. $(k^3)^3$ modülü, yani kendi üzerinde sol modül olarak $M_3(k)$.
:::

::: answer chk:mrt-progenerators
1. Hayır. $\mathbb{Z}$'de mertebesi $3$ olan eleman olmadığından her $\mathbb{Z}/3 \to \mathbb{Z}$ dönüşümü $0$'dır. Dolayısıyla $\mathbb{Z}/3$ kopyalarının hiçbir toplamından $\mathbb{Z}$'ye örten bir dönüşüm yoktur.
2. Evet: bütün $i, j$ için $E_{ij} = E_{i2}E_{22}E_{2j}$.
3. $\operatorname{End}_R(R) \cong (1R1)^{\mathrm{op}} = R^{\mathrm{op}}$, bu da @thm:lmod-end-of-r teoremidir.
:::

::: answer chk:mrt-theorem
1. $\operatorname{End}_R(R^2)^{\mathrm{op}} \cong M_2(R^{\mathrm{op}})^{\mathrm{op}} \cong M_2(R)$.
2. Adım 1: $P$ sonlu üreteçli olduğundan $\operatorname{Hom}_R(P, -)$ sonsuz direkt toplamlarla değişmelidir.
3. Hayır. Halka değişmeli olduğundan $ReR = Re = k \times 0$ olur ve bu küme $(0, 1)$'i içermez.
:::

::: answer chk:mrt-invariants
1. Hayır. Merkezleri $\mathbb{Q} \times \mathbb{Q}$ ve $\mathbb{Q}$ izomorf değildir, çünkü $\mathbb{Q}$'da $0$ ve $1$ dışında idempotent yoktur. @thm:mrt-center kullanın.
2. $M_3(\mathbb{Q} \times \mathbb{Q}) \sim \mathbb{Q} \times \mathbb{Q}$ olduğundan merkez $\mathbb{Q} \times \mathbb{Q}$'ya izomorftur: elemanları $\mathbb{Q} \times \mathbb{Q}$'da olan skaler matrisler.
3. @prop:mrt-ideals gereğince $\mathbb{Z}/6$'nın ideal sayısı kadar, yani dört tane: $0$, $2\mathbb{Z}/6$, $3\mathbb{Z}/6$ ve $\mathbb{Z}/6$.
:::

::: answer chk:mrt-basic
1. $\mathbb{H}$: $e = E_{11}$ ile $eM_4(\mathbb{H})e$ halkası $\mathbb{H}E_{11}$'dir.
2. Evet. $(k \times k)e_1$ ve $(k \times k)e_2$ modülleri izomorf değildir, çünkü $e_1$ birincide $1$ gibi, ikincide $0$ gibi etki eder.
3. Evet, $M_1(M_2(\mathbb{H})) \cong M_2(\mathbb{H})$; ayrıca @thm:mrt-matrix gereğince $\mathbb{R}$ üzerinde de Morita denktirler.
:::

## Alıştırmalar

::: solution exr:mrt-simple-modules
@thm:mrt-matrix gereğince her modül, $\mathbb{Q}$ üzerinde bir vektör uzayı olan $M$ ile $M^3$ biçimindedir ve $M^3$ ancak ve ancak $M$ basit ise, yani $\dim M = 1$ ise basittir. Dolayısıyla tek basit modül $\mathbb{Q}^3$'tür. Sol modül olarak $M_3(\mathbb{Q}) = M^3$'tür, burada $M = \mathbb{Q}^3$ ve elemanlar satırları $\mathbb{Q}^3$'te olan matrislerdir. Alt modülleri $L^3$ biçimindedir: satırları bir $L$ alt uzayında olan matrisler. Dolayısıyla basit sol idealler, satır vektörlerinin her $\mathbb{Q}v^{\mathsf{T}}$ doğrusu için bir tane olmak üzere $\{cv^{\mathsf{T}} : c \in \mathbb{Q}^3\}$ kümeleridir ve bunlar sonsuz tanedir.
:::

::: solution exr:mrt-center-matrix
$AE_{ij}$ matrisinin $j$. sütunu $A$'nın $i$. sütununa eşittir, başka yerleri $0$'dır. $E_{ij}A$ matrisinin $i$. satırı $A$'nın $j$. satırına eşittir. Bunlar bütün $i, j$ için eşitse $k \neq i$ için $a_{ki} = 0$ ve $a_{ii} = a_{jj}$ olur. Dolayısıyla merkez, $a \in \mathbb{Z}$ olmak üzere $aI$ matrislerinin kümesidir ve $\mathbb{Z} = Z(\mathbb{Z})$'ye izomorftur. @thm:mrt-center de $M_n(\mathbb{Z}) \sim \mathbb{Z}$ için bunu öngörür.
:::

::: solution exr:mrt-z2-columns
$\mathbb{Z}^2$ sütun modülü, $S = M_2(\mathbb{Z})$ için $SE_{11}$'dir, yani ikinci sütunu $0$ olan matrisler. @ex:mrt-matrix-progenerator gereğince $E_{11}$ tamdır, dolayısıyla $SE_{11}$ bir proüreteçtir ve $\operatorname{End}_S(SE_{11}) \cong (E_{11}SE_{11})^{\mathrm{op}} \cong \mathbb{Z}$ olur. Serbest bir $S^{(I)}$ modülü, rankı $4|I|$ olan ya da rankı sonsuz olan serbest bir değişmeli gruptur. $\mathbb{Z}^2$ grubunun rankı $2$'dir, dolayısıyla $S$ üzerinde serbest değildir.
:::

::: solution exr:mrt-count-f3
$N = M^2$ olup $M = \mathbb{F}_3^3$ satırlar modülüdür. Dolayısıyla @thm:mrt-matrix gereğince alt modülleri, $\mathbb{F}_3^3$'ün $L$ alt uzayları için $L^2$ biçimindedir. Bunlar $1 + 13 + 13 + 1 = 28$ tanedir: $0$ uzayı, $(27 - 1)/2 = 13$ doğru, $13$ düzlem ve bütün uzay.
:::

::: solution exr:mrt-two-units
$e$ bir idempotenttir ve $E_{11} = E_{11}eE_{11}$ elemanı $SeS$ içindedir. @ex:mrt-matrix-progenerator gereğince $SE_{11}S = S$, dolayısıyla $SeS = S$ olur. $eSe$ halkası, sol üst $2 \times 2$ bloğun dışında elemanları $0$ olan matrislerin kümesidir, bu da $M_2(R)$'dir. @cor:mrt-corner, $N \mapsto eN$ ile $M_3(R) \sim M_2(R)$ verir. $N = R^3$ için $eN$, $(a, b, 0)$ sütunlarının kümesidir, yani $M_2(R)$ üzerinde $R^2$ sütun modülüdür.
:::

::: solution exr:mrt-basic-product
$(E_{ii}, 0)$ ilkel idempotentlerinin hepsi $k^2$ sütun modülünü, $(0, E_{jj})$ olanlar $k^3$'ü verir. Bu ikisi izomorf değildir, çünkü $(1, 0)$ birincide $1$ gibi, ikincide $0$ gibi etki eder. Dolayısıyla $e = (E_{11}, E_{11})$ alın. O zaman $eRe = kE_{11} \times kE_{11} \cong k \times k$.
:::

::: solution exr:mrt-k-kk
Bir $F$ denkliği basit modülleri basit modüllere götürür (@thm:mrt-keeps). $FM \cong FM'$ ise $M \cong GFM \cong GFM' \cong M'$ olur ve her basit $S$-modülü $N$, izomorfizma farkıyla, basit $G(N)$ modülünün $F$ altındaki görüntüsüdür. Dolayısıyla $F$, basit modüllerin sınıfları arasında birebir örten eşleme verir. Basit bir $k$-modülünün boyutu $1$'dir, yani tek sınıf vardır. Basit bir $(k \times k)$-modülü $M$, $e_1M \oplus e_2M$'dir, dolayısıyla $k \times 0$ ya da $0 \times k$'dir ve bunlar izomorf değildir, çünkü $e_1$ birincide $1$ gibi, ikincide $0$ gibi etki eder. Dolayısıyla iki sınıf vardır ve $k \not\sim k \times k$.
:::

::: solution exr:mrt-z6
@prop:proj-crt-summands gereğince $R = 3R \oplus 4R$ olup $3R \cong \mathbb{Z}/2$ ve $4R \cong \mathbb{Z}/3$'tür. Dolayısıyla $\mathbb{Z}/2$, $R$'nin bir toplam terimidir, sonlu üreteçli ve projektiftir. Her $(\mathbb{Z}/2)^n \to R$ dönüşümünün görüntüsü $2x = 0$ olan $x$ elemanlarındadır, yani $\{0, 3\}$ içindedir. Dolayısıyla örten değildir ve $\mathbb{Z}/2$ bir üreteç değildir. $R \cong \mathbb{F}_2 \times \mathbb{F}_3$ halkası yarı basittir ve @prop:mrt-semisimple ile ispatı gereğince proüreteçler $a, b \geq 1$ için $(\mathbb{Z}/2)^a \oplus (\mathbb{Z}/3)^b$ modülleridir. $a = 2$, $b = 1$ için halka $M_2(\mathbb{F}_2) \times \mathbb{F}_3$'tür, çünkü $\mathbb{Z}/2$ ile $\mathbb{Z}/3$ arasındaki her dönüşüm $0$'dır.
:::

::: solution exr:mrt-t3
Ana adım $E_{ai}E_{ii}E_{ib} = E_{ab}$ eşitliğidir; burada $E_{ai} \in \Lambda$ için $a \leq i$ ve $E_{ib} \in \Lambda$ için $i \leq b$ gerekir. Dolayısıyla $\Lambda E_{ii}\Lambda$, $a \leq i \leq b$ olan $E_{ab}$'lerin gerdiği uzaydır:

- $\Lambda E_{11}\Lambda$: $E_{11}, E_{12}, E_{13}$, yani ilk satır;
- $\Lambda E_{22}\Lambda$: $E_{12}, E_{13}, E_{22}, E_{23}$;
- $\Lambda E_{33}\Lambda$: $E_{13}, E_{23}, E_{33}$, yani üçüncü sütun;
- $\Lambda(E_{11} + E_{33})\Lambda = \Lambda E_{11}\Lambda + \Lambda E_{33}\Lambda$, $E_{22}$ dışındaki bütün $E_{ab}$'lerin gerdiği uzay.

$e = \sum_{i \in I} E_{ii}$ için, $i \in I$ olan her $E_{ii} = E_{ii}eE_{ii}$ elemanı $\Lambda e\Lambda$ içindedir, dolayısıyla $\Lambda e\Lambda = \sum_{i \in I} \Lambda E_{ii}\Lambda$. Bu ideal $E_{jj}$'yi yalnızca $j \in I$ için içerir, dolayısıyla yalnızca $e = 1$ tamdır. $\Lambda E_{jj}$ modüllerinin boyutları $1$, $2$, $3$'tür, dolayısıyla hiçbir ikisi izomorf değildir. Her biri ayrışmazdır, çünkü $\operatorname{End}(\Lambda E_{jj}) \cong (E_{jj}\Lambda E_{jj})^{\mathrm{op}} = k$ halkasında $0$ ve $1$ dışında idempotent yoktur. Dolayısıyla $\Lambda$ temeldir.
:::

::: solution exr:mrt-converse
$S$, sonlu üreteçli projektif bir $S$-modülüdür, dolayısıyla @thm:mrt-keeps gereğince $P = G(S)$ sonlu üreteçli ve projektiftir. $F(R)$ modülü sonlu üreteçli ve projektiftir, dolayısıyla bir $S^n$'nin toplam terimidir. O zaman $R \cong GF(R)$, @thm:mrt-keeps teoreminin 5. maddesi gereğince $G(S^n) \cong P^n$'nin toplam terimidir ve $P$ bir üreteçtir. $F$ tam sadık olduğundan, $\varepsilon_S$ ve @thm:lmod-end-of-r gereğince $\operatorname{End}_R(P) \cong \operatorname{End}_S(FG(S)) \cong \operatorname{End}_S(S) \cong S^{\mathrm{op}}$ olur. Son olarak
$$ \operatorname{Hom}_R(GS, M) \cong \operatorname{Hom}_S(FGS, FM) \cong \operatorname{Hom}_S(S, FM) \cong FM , $$
burada eşleme $f \mapsto F(f)\varepsilon_S^{-1}(1)$ ile verilir. Her adım $M$'de doğaldır ve $S$'nin $S \cong \operatorname{End}_R(P)^{\mathrm{op}}$ üzerinden etkisi için $S$-doğrusaldır.
:::

::: solution exr:mrt-artinian
$F$, $G$; $R\text{-Mod}$ ile $S\text{-Mod}$ arasında bir denklik olsun ve $R$ sol Artin olsun. $G(S)$ modülü sonlu üreteçli ve projektiftir (@thm:mrt-keeps), dolayısıyla bir $R^n$'nin toplam terimidir. O zaman $S \cong FG(S)$, $F(R^n)$'nin toplam terimidir. $R^n$ modülü Artin olduğundan, @thm:mrt-keeps gereğince $F(R^n)$ de Artin modülüdür ve toplam terimi $S$ de öyledir. Dolayısıyla $S$ sol Artin halkasıdır. Aynı adımlar Noether için de işler.
:::

::: solution exr:mrt-local
@thm:mrt-morita ve @exr:mrt-converse gereğince $R$'ye Morita denk halkalar, $P$ bir proüreteç olmak üzere $\operatorname{End}_R(P)^{\mathrm{op}}$ halkalarıdır. Ana adım: @prop:jrad-local-free gereğince $P$ serbesttir, $P \cong R^n$; $0$ bir üreteç olmadığından $n \geq 1$'dir. O zaman @thm:lmod-end-free ve devrik alma $\operatorname{End}_R(R^n)^{\mathrm{op}} \cong M_n(R^{\mathrm{op}})^{\mathrm{op}} \cong M_n(R)$ verir.
:::

::: solution exr:mrt-trace
1. $R$-doğrusal bir $f \colon P \to R$ dönüşümünün görüntüsü bir sol idealdir ve $x \mapsto f(x)r$ dönüşümü $R$-doğrusaldır, görüntüsü $f(P)r$'dir. Dolayısıyla $\tau(P)$ iki yanlı bir idealdir. $P$ bir üreteçse, örten bir $P^n \to R$ dönüşümünün görüntüsü $\tau(P)$ içindedir, dolayısıyla $\tau(P) = R$. $\tau(P) = R$ ise $1 = \sum_{i=1}^n f_i(p_i)$ olur ve $(x_i) \mapsto \sum_i f_i(x_i)$ dönüşümü $P^n$'yi $R$'nin üzerine götürür. Dolayısıyla @lem:mrt-generator gereğince $P$ bir üreteçtir.
2. $P$, serbest bir $R^{(I)}$ modülünün toplam terimidir. $f_i \colon P \to R$ içerme dönüşümünün koordinatları, $p_i \in P$ de $e_i$ taban vektörünün izdüşümü olsun. O zaman $x \in P$ için $x = \sum_i f_i(x)p_i$ olur, sonlu bir toplamdır ve her $f_i(x) \in \tau(P)$. Dolayısıyla $P \subseteq \tau(P)P \subseteq P$.
3. $\mathbb{Z}/6$'da $9 = 3$ olduğundan $\mathbb{Z}/2 \cong Re$, $e = 3$ idempotentiyle. @prop:mrt-full-idempotent gereğince $Re \to R$ dönüşümleri $c \in eR$ için $x \mapsto xc$ biçimindedir, dolayısıyla $\tau(\mathbb{Z}/2) = ReR = 3R = \{0, 3\}$.
:::

::: solution exr:mrt-basic-unique
@thm:jrad-hopkins-levitzki gereğince $R$ halkası sonlu uzunlukludur. @thm:flen-krull-schmidt gereğince, esas ayrışmaz modüllere iki $R = \bigoplus Re_i = \bigoplus Rf_j$ ayrışımında sınıflar ve katlılıklar aynıdır. Dolayısıyla $e$ ve $e'$ gibi iki seçim için $Re$ ve $Re'$ modüllerinin ikisi de her sınıftan birer modülün toplamıdır ve $Re \cong Re'$. @prop:mrt-full-idempotent gereğince $eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_R(Re')^{\mathrm{op}} \cong e'Re'$.

$F \colon R\text{-Mod} \to S\text{-Mod}$, sol Artin halkaları arasında bir denklik olsun. @thm:jrad-hopkins-levitzki gereğince sonlu uzunluklu olan sol Artin bir halka üzerinde, $R^n$'nin toplam terimlerine uygulanan @thm:flen-krull-schmidt gereğince, ayrışmaz sonlu üreteçli projektif modüller izomorfizma farkıyla esas ayrışmaz modüllerdir. @thm:mrt-keeps gereğince $F$, $R$'nin bu modüllerini $S$'nin bu modüllerine götürür ve @exr:mrt-k-kk alıştırmasındaki gibi sınıflar üzerinde birebir örten eşleme verir. Dolayısıyla $F(Re) \cong Sf$ olur; burada $f$, @thm:mrt-basic içindeki gibi $S$ için seçilmiş bir idempotenttir. O zaman $eRe \cong \operatorname{End}_R(Re)^{\mathrm{op}} \cong \operatorname{End}_S(Sf)^{\mathrm{op}} \cong fSf$.
:::

::: solution exr:mrt-morita1958
Bir sol $R$-modülü $M$ için $\operatorname{Hom}_R(M, P)$, $(f \cdot s)(m) = s(f(m))$ ile bir sağ $S$-modülüdür. Burada $f \mapsto f(1)$ ile $\operatorname{Hom}_R(R, P) \cong P_S$ ve $\operatorname{Hom}_R(P, P) = S_S$.

1. $R$, $P^n$'nin toplam terimidir, dolayısıyla $P_S = \operatorname{Hom}_R(R, P)$, $\operatorname{Hom}_R(P^n, P) \cong S^n$'nin toplam terimidir: sonlu üreteçli ve projektiftir. $P$, $R^m$'nin toplam terimidir, dolayısıyla $S_S = \operatorname{Hom}_R(P, P)$, $\operatorname{Hom}_R(R^m, P) \cong P^m$'nin toplam terimidir ve $P_S$ bir üreteçtir.
2. Ana adım, $\alpha_M \colon M \to \operatorname{Hom}_S(\operatorname{Hom}_R(M, P), P)$, $m \mapsto (f \mapsto f(m))$ dönüşümüdür. $M$'de doğal ve toplamsaldır ve $\alpha_R$, $\operatorname{Hom}_R(R, P) \cong P$ altında $r \mapsto (p \mapsto rp)$'dir. $M = P$ için hedef, $\varphi \mapsto \varphi(1)$ ile $\operatorname{Hom}_S(S_S, P_S) \cong P$'dir ve $\alpha_P(p)$, $p$'ye gider. Dolayısıyla $\alpha_P$ birebir örtendir. O zaman $\alpha$, $P^n$ üzerinde ve $P^n$'nin her toplam teriminde, özellikle $R$ üzerinde birebir örtendir. $r \mapsto (p \mapsto rp)$ dönüşümü çarpımsaldır, dolayısıyla bir halka izomorfizmasıdır.
:::

::: solution exr:mrt-bass1968
1. Dönüşüm iyi tanımlıdır, çünkü $(p \cdot s, f)$ ve $(p, sf)$ ikisi de $f(s(p))$'ye gider; ayrıca bir $(R, R)$-çift modül dönüşümüdür. Görüntüsü, @exr:mrt-trace gereğince $\tau(P) = R$'dir. Birebirlik için $g_j \in Q$, $q_j \in P$ olmak üzere $1 = \sum_j g_j(q_j)$ yazın. $s_{ij} \in S$, $x \mapsto f_i(x)q_j$ dönüşümü olsun. O zaman $f_i g_j(q_j) = s_{ij}g_j$ olur ve $\sum_i f_i(p_i) = 0$ ise
$$ \sum_i p_i \otimes f_i = \sum_{i,j} p_i \otimes s_{ij}g_j = \sum_{i,j} p_i \cdot s_{ij} \otimes g_j = \sum_j \Bigl(\sum_i f_i(p_i)\Bigr)q_j \otimes g_j = 0 . $$
2. $P$, bir $R^m$'nin toplam terimidir. $\iota$ ve $\pi$ içerme ve izdüşüm, $f_k$ ise $\iota$'nın $k$. koordinatı, $p_k = \pi(e_k)$ olsun. O zaman bütün $x \in P$ için $x = \sum_k f_k(x)p_k$ olur. Dolayısıyla $1_P$, $\sum_k f_k \otimes p_k$'nin görüntüsüdür ve $S$'nin iki yanlı bir ideali olan görüntü $S$'dir. Bütün $x$ için $\sum_i f_i(x)p_i = 0$ ise
$$ \sum_i f_i \otimes p_i = \sum_{i,k} f_i f_k(p_i) \otimes p_k = 0 , $$
çünkü her $x$ için $\sum_i f_i(x)f_k(p_i) = f_k\bigl(\sum_i f_i(x)p_i\bigr) = 0$.
3. Tensör çarpımı, saf tensörler üzerindeki dengeli dönüşümler sayesinde birleşmelidir. Dolayısıyla 1, 2 ve @prop:tnsm-unit gereğince doğal olarak $Q \otimes_R (P \otimes_S N) \cong (Q \otimes_R P) \otimes_S N \cong S \otimes_S N \cong N$ ve $P \otimes_S (Q \otimes_R M) \cong R \otimes_R M \cong M$.
:::

::: solution exr:mrt-compute-basic
Program şunu verir:

| $p$ | boyutlar | $\dim R$ | $\dim ReR$ | $\dim eRe$ |
|---|---|---|---|---|
| $2$ | $2, 2, 3$ | $17$ | $17$ | $3$ |
| $3$ | $1, 2, 2$ | $9$ | $9$ | $3$ |
| $5$ | $3, 1, 1, 2$ | $15$ | $15$ | $4$ |

Burada $\dim R = \sum_i n_i^2$. $eRe$ halkası, $E_{11}M_{n_i}(\mathbb{F}_p)E_{11} = \mathbb{F}_pE_{11}$ halkalarının çarpımıdır, yani $r$ boyutlu $\mathbb{F}_p^r$'dir ve @ex:mrt-matrix-progenerator örneğindeki gibi $ReR = R$. $e = 1$ için, en az bir $n_i > 1$ olduğunda $E_{12}E_{21} \neq E_{21}E_{12}$ olduğundan $eRe = R$ değişmeli değildir. O zaman $R$ temel değildir ve $eRe$'nin değişmeli olduğu kontrolü başarısız olur.
:::

::: solution exr:mrt-lean
Matris birimlerinin çarpımı `Matrix.single_mul_single_same` ile bulunur, sonra $1 \cdot 1 = 1$.

```lean
example : IsIdempotentElem (Matrix.single (0 : Fin 2) (0 : Fin 2) (1 : ℚ)) := by
  rw [IsIdempotentElem, Matrix.single_mul_single_same, mul_one]
```
:::

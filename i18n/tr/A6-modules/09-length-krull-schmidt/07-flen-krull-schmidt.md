---
title: Krull-Schmidt teoremi
source: content/A6-modules/09-length-krull-schmidt/07-flen-krull-schmidt.md
source_hash: "c187be14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Teorem

Sonlu uzunluklu bir modül, ayrışmaz modüllere ayrışır: $M$ ayrışmaz değilse $N, K \neq 0$ olmak üzere $M = N \oplus K$ olur ve @cor:flen-length-rules gereğince ikisinin de uzunluğu daha küçüktür. Soru, parçaların tek olup olmadığıdır. Alt modül olarak tek değildir: $\mathbb{Z}/2 \oplus \mathbb{Z}/2$, üç doğrusundan ikisinin toplamı olarak üç farklı biçimde yazılır. Ama parçalar izomorfizma farkıyla tektir. Buna **Krull-Schmidt teoremi** (Krull-Schmidt theorem) denir.

::: theorem thm:flen-krull-schmidt (Krull-Schmidt) {lean="none: the Krull-Schmidt theorem is not in Mathlib"}
$M$ sonlu uzunluklu olsun.

1. $M$, $m \geq 0$ olmak üzere ayrışmaz modüllerin $M_1 \oplus \dots \oplus M_m$ direkt toplamıdır.
2. Ayrıca her $N_j$ ayrışmaz olmak üzere $M = N_1 \oplus \dots \oplus N_n$ ise $m = n$ olur ve $N_j$'lerin sırası değiştirildikten sonra her $i$ için $M_i \cong N_i$ olur.
:::

İspat, her seferinde bir toplam terimini bir başkasıyla değiştirir (@fig:flen-exchange).

::: lemma lem:flen-exchange (Değiştirme lemması) {lean="none: the exchange lemma needs a long induction on the summands with local endomorphism rings, which is not in Lean yet"}
$M = M_1 \oplus M' = N_1 \oplus \dots \oplus N_n$ olsun. Burada $\operatorname{End}_R(M_1)$ yerel olsun ve her $N_j$ ayrışmaz olsun. O zaman $M_1 \cong N_j$ olan ve $M = N_j \oplus M'$ eşitliğini sağlayan bir $j$ vardır.
:::

::: proof
$\pi : M \to M_1$, $M'$ boyunca izdüşüm olsun. $q_j : M \to N_j$ de diğer $N_i$'ler boyunca izdüşüm olsun. $x \in M_1$ için $x = \pi(x) = \sum_j \pi q_j(x)$ olur. Yani $M_1$'in birim dönüşümü, $M_1$'in endomorfizmaları olan $\pi q_j|_{M_1}$ dönüşümlerinin toplamıdır. Yerel bir halkada tersinir olmayan elemanların toplamı tersinir değildir. Bu yüzden bir $\alpha = \pi q_j |_{M_1}$, $M_1$'in bir otomorfizmasıdır.

$\varphi = q_j|_{M_1} : M_1 \to N_j$ ve $\psi = \pi|_{N_j} : N_j \to M_1$ olsun. Bu durumda $\psi\varphi = \alpha$ olur. O zaman $e = \varphi\alpha^{-1}\psi$, $\operatorname{End}_R(N_j)$ içinde bir idempotenttir, çünkü $e^2 = \varphi\alpha^{-1}(\psi\varphi)\alpha^{-1}\psi = e$. Ayrıca $\alpha$ birebir olduğundan ve $M_1 \neq 0$ olduğundan $e\varphi = \varphi \neq 0$ olur. $N_j$ ayrışmaz olduğu için $e = 1$ olur. Böylece $\psi$ birebirdir ve $\psi(\varphi\alpha^{-1}) = 1$ olduğundan örtendir. Yani $\psi : N_j \to M_1$ bir izomorfizmadır.

$y \in N_j \cap M'$ ise $\psi(y) = \pi(y) = 0$ olur, dolayısıyla $y = 0$ olur. $x \in M_1$ ise bir $y \in N_j$ için $x = \psi(y) = \pi(y)$ olur ve $y - \pi(y) \in M'$ olmak üzere $x = y - (y - \pi(y))$ yazılır. Böylece $N_j + M'$, $M_1 + M' = M$ kümesini içerir ve $M = N_j \oplus M'$ olur.
:::

::: figure fig:flen-exchange {fig=a6-flen-exchange width=0.9}
Değiştirme adımı. Üstte: $M = M_1 \oplus M'$. Altta: $M = N_1 \oplus N_2 \oplus N_3$. $\varphi = q_j|_{M_1}$ ve $\psi = \pi|_{N_j}$ dönüşümleri, $\alpha = \psi\varphi$ otomorfizması farkıyla birbirinin tersi olan izomorfizmalardır. Burada $j = 2$ alınmıştır. Sonra $N_2$, $M_1$'in yerini alır: $M = N_2 \oplus M'$.
:::

::: proof (@thm:flen-krull-schmidt ispatı)
Madde 1, bu kısmın başındaki argümandır ve $\ell(M)$ üzerinden tümevarımla elde edilir. 2. madde için $m$ üzerinden tümevarım kullanırız. $m = 0$ ise $M = 0$ olur, dolayısıyla $n = 0$ olur. $m \geq 1$ olsun ve $M' = M_2 \oplus \dots \oplus M_m$ alalım. $M_1$ modülü sonlu uzunluklu olduğundan @thm:flen-local-endomorphisms gereğince $\operatorname{End}_R(M_1)$ yereldir. @lem:flen-exchange gereğince $M_1 \cong N_j$ olan ve $M = N_j \oplus M'$ eşitliğini sağlayan bir $j$ vardır. $N_i$'leri $j = 1$ olacak biçimde yeniden numaralandırın. O zaman
$$ M' \cong M/N_1 \cong N_2 \oplus \dots \oplus N_n . $$
$\theta$ böyle bir izomorfizma olsun. O zaman $M' = M_2 \oplus \dots \oplus M_m = \theta(N_2) \oplus \dots \oplus \theta(N_n)$ olur ve bu, ayrışmaz modüllere iki ayrışımdır. Tümevarımla $m - 1 = n - 1$ olur ve sıra değiştirildikten sonra $i \geq 2$ için $M_i \cong \theta(N_i) \cong N_i$ olur.
:::

Madde 2'nin ispatı yalnızca her $\operatorname{End}_R(M_i)$ halkasının yerel olmasını kullanır. Azumaya teoremi bu biçimde, sonsuz direkt toplamlar için de ispatlamıştır [@azumaya1950].

::: example ex:flen-t2-columns ($T_2(k)$ halkasının sütunları)
$R = T_2(k)$ olsun; yani bir $k$ cismi üzerinde üst üçgen $2 \times 2$ matrisler. Soldan çarpma her sütuna kendi içinde etki eder. Bu yüzden sol modül olarak $R = C_1 \oplus C_2$ olur. Burada $C_1 = kE_{11}$ ve $C_2 = kE_{12} + kE_{22}$.

$C_1$ modülünün boyutu $1$'dir, dolayısıyla basittir. $C_2$ içinde $\begin{bmatrix} p & q \\ 0 & r \end{bmatrix}$ ile $bE_{12} + dE_{22}$ çarpımı $(pb + qd)E_{12} + rdE_{22}$ olur. $E_{12}$, $E_{22}$'yi $E_{12}$'ye götürdüğü için $k(bE_{12} + dE_{22})$ doğrusu yalnızca $d = 0$ olduğunda bir alt modüldür. Yani $kE_{12}$, $C_2$'nin tek basit alt modülüdür. $N, K \neq 0$ için $C_2 = N \oplus K$ olsaydı, $N$ ve $K$ sonlu uzunluklu olurdu ve her biri bir basit alt modül içerirdi. Bu ikisi farklı olurdu. Dolayısıyla $C_2$ ayrışmazdır ama basit değildir.

$R \supset C_2 \supset kE_{12} \supset 0$ serisi $\ell(R) = 3$ verir. $kE_{12}$ üzerinde ve $C_1$ üzerinde matris $p$ aracılığıyla, $C_2/kE_{12}$ üzerinde ise $r$ aracılığıyla etki eder. Bu iki basit modül izomorf değildir, çünkü $E_{11}$ onlara sırasıyla $1$ ve $0$ olarak etki eder. @thm:flen-krull-schmidt gereğince, $R$'nin iki ayrışmaz sol ideale her ayrışımında bir toplam terimi $C_1$'e, bir toplam terimi $C_2$'ye izomorftur. Örneğin $R = k(E_{11} + E_{12}) \oplus C_2$ böyle bir başka ayrışımdır.
:::

## Esas ideal bölgesi üzerinde modüller

::: proposition prop:flen-kx-indecomposable (Esas ideal bölgesi üzerinde ayrışmaz modüller) {lean="none: the proof needs the primary decomposition with uniqueness for modules of finite length over a principal ideal domain, which is not in Lean yet"}
$R$, cisim olmayan bir esas ideal bölgesi olsun. Sonlu uzunluklu bir $M$ modülü ancak ve ancak bir $p$ asalı ve bir $e \geq 1$ için $M \cong R/(p^e)$ ise ayrışmazdır.
:::

::: proof
$p^e$'yi içeren idealler $(p^i)$ olduğundan, karşılık gereğince $R/(p^e)$ modülünün alt modülleri $0 \leq i \leq e$ için $(p^i)/(p^e)$ alt modülleridir. Bunlar bir zincir oluşturur. Bu yüzden sıfırdan farklı iki alt modül sıfırdan farklı bir alt modülde kesişir ve $R/(p^e)$ ayrışmazdır.

Tersine, $M$ Noether modülüdür, dolayısıyla @thm:noeth-equivalent gereğince sonlu üreteçlidir. Bir $p$ asalı için $R \supset (p) \supset (p^2) \supset \cdots$ zinciri durmaz. Bu yüzden $R$ sonsuz uzunluklu olur ve $M$'nin $R$ toplam terimi yoktur. @thm:snf-elementary gereğince $M \cong R/(q_1) \oplus \dots \oplus R/(q_l)$ olur ve her $q_i$ bir asalın kuvvetidir. $M$ ayrışmazsa $l = 1$ olur.
:::

$R = \mathbb{Z}$ için @thm:flen-krull-schmidt, sonlu bir değişmeli grubun elemanter bölenlerinin tek olduğunu söyler. $R = k[x]$ için Jordan biçiminin tekliğini verir. $A$, $k$ üzerinde $n \times n$ bir matris olsun ve $\chi_A$ parçalansın. $V_A$ modülü, $x$'in $A$ olarak etki ettiği $k^n$'dir ve alt modülleri alt uzaylar olduğundan sonlu uzunlukludur. Ayrışmaz toplam terimleri $k[x]/((x - \lambda)^e)$ modülleridir ve bunların her birinde $x$, bir $J_e(\lambda)$ Jordan bloğuyla etki eder (@thm:canf-jordan). Dolayısıyla $A$'nın blokları sıralama farkıyla tektir.

::: example ex:flen-jordan-blocks (İki blok)
$A = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ olsun. O zaman $V_A \cong k[x]/(x^2) \oplus k[x]/(x - 1)$ olur: birinci toplam terimi $e_2$ ve $Ae_2 = e_1$ ile, ikincisi $e_3$ ile gerilir (@fig:flen-jordan-blocks). Toplam terimlerinin endomorfizma halkaları $k[x]/(x^2)$ ve $k$'dir ve ikisi de yereldir.
:::

::: figure fig:flen-jordan-blocks {fig=a6-flen-jordan-blocks width=0.85}
@ex:flen-jordan-blocks içindeki $A$ matrisi, iki Jordan bloğu olarak. $J_2(0)$ bloğu, $e_1$ ve $e_2$'nin gerdiği uzay, yani $k[x]/(x^2)$ toplam terimi üzerinde $e_2 \mapsto e_1 \mapsto 0$ olarak etki eder. $J_1(1)$ bloğu, $e_3$ doğrusu, yani $k[x]/(x - 1)$ toplam terimi üzerinde $e_3 \mapsto e_3$ olarak etki eder.
:::

## Uzunluk sonlu olmadığında

Uzunluk sonlu olmadığında toplam terimleri tek olmayabilir. $R = \mathbb{Z}[\sqrt{-5}]$ olsun, $I = (2, 1 + \sqrt{-5})$, @sec:proj-ideal kısmındaki ideal olsun ve $J = (3, 1 + \sqrt{-5})$ alalım.

::: proposition prop:flen-ks-fails ($\mathbb{Z}[\sqrt{-5}]$ üzerinde ayrışımın tekliği bozulur) {lean="none: the proof needs arithmetic in the ring ℤ[√-5] and a proof that an ideal is not principal, a long computation that is not in Lean yet"}
1. Bir tamlık bölgesinin sıfırdan farklı her ideali ayrışmaz bir modüldür.
2. $IJ = (1 + \sqrt{-5})$ olur, dolayısıyla $I \oplus J \cong R \oplus IJ \cong R \oplus R$ olur.
3. $I$, $R$'ye izomorf değildir. Yani $R^2$ modülünün ayrışmaz modüllere iki ayrışımı vardır, $R \oplus R$ ve $I \oplus J$, ve bunlar birbirine karşılık gelmez.
:::

::: proof
Madde 1 için $A$ ve $B$ sıfırdan farklı idealler olsun ve $a \in A$ ile $b \in B$ sıfırdan farklı olsun. O zaman $ab \neq 0$ ve $ab \in A \cap B$ olur. Yani $A \cap B \neq 0$ olur ve bir ideal, sıfırdan farklı iki idealin direkt toplamı olamaz. 2. madde için $IJ$ ideali $6$, $2(1 + \sqrt{-5})$, $3(1 + \sqrt{-5})$ ve $(1 + \sqrt{-5})^2 = -4 + 2\sqrt{-5}$ ile üretilir. $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ olduğundan her biri $1 + \sqrt{-5}$'in katıdır. Tersine $1 + \sqrt{-5} = 3(1 + \sqrt{-5}) - 2(1 + \sqrt{-5}) \in IJ$ olur. Sonra, $3 \in J$ ve $2 \in I$ için $3 - 2 = 1$ olduğundan $I + J = R$ olur. $(a, b) \mapsto a + b$ dönüşümü $I \oplus J$'yi $R$ üzerine götürür ve çekirdeği $\{(x, -x) : x \in I \cap J\} \cong I \cap J$ olur. $I + J = R$ olduğundan $I \cap J = (I \cap J)(I + J) \subseteq IJ$ olur ve $IJ \subseteq I \cap J$ olduğundan $I \cap J = IJ$ olur. $r \mapsto (-2r, 3r)$ dönüşümü diziyi parçalar, bu yüzden $I \oplus J \cong R \oplus IJ$ olur. Son olarak $r \mapsto r(1 + \sqrt{-5})$ ile $IJ \cong R$ olur. 3. madde, @thm:proj-ideal-not-free teoreminin 2. maddesidir.
:::

@fig:flen-ks-fails iki ayrışımı gösteriyor. $R$ modülü ayrışmazdır ve Noether modülüdür ama Artin modülü değildir: $R \supset 2R \supset 4R \supset \cdots$. Endomorfizma halkası $R$'dir ve yerel değildir, çünkü $3$ ve $-2$ tersinir olmayan elemanlardır ve toplamları $1$'dir. Bu yüzden @lem:flen-exchange uygulanamaz.

::: figure fig:flen-ks-fails {fig=a6-flen-ks-fails width=0.9}
$R = \mathbb{Z}[\sqrt{-5}]$ için $R^2$ modülünün iki ayrışımı. Solda: $R \oplus R$. Sağda: $I \oplus J$; burada $I = (2, 1 + \sqrt{-5})$ ve $J = (3, 1 + \sqrt{-5})$ esas değildir. Ortada $IJ = (1 + \sqrt{-5}) \cong R$ olmak üzere $I \oplus J \cong R \oplus IJ$ görülür. Dört toplam teriminin hepsi ayrışmazdır ve $I$, $R$'ye izomorf değildir.
:::

::: check chk:flen-krull-schmidt
1. $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ modülünü ayrışmaz modüllerin toplamı olarak yazın.
2. $\mathbb{Q}$ üzerinde $A = \operatorname{diag}(2, 2, 3)$ olsun. $V_A$ modülünü ayrışmaz $\mathbb{Q}[x]$-modüllerinin toplamı olarak yazın. Toplam terimleri alt uzay olarak tek midir?
3. $\mathbb{Z}$-modülü $\mathbb{Z}$, sıfırdan farklı iki alt grubunun direkt toplamı mıdır?
:::

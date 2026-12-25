---
title: İzotipik bileşenler ve kaide
source: content/A6-modules/10-semisimple-modules/06-ssm-isotypic.md
source_hash: "ab78c59a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Basit toplam terimlerini gruplamak

Yarı basit bir modül, basit modüllerin direkt toplamı olarak birçok biçimde yazılabilir. Bir $k$ cismi üzerinde $k^2$ içinde, birbirinden farklı her doğru çifti bir yazım verir. Seçime bağlı olmayan şey, her tipten toplam teriminin sayısıdır. Toplam terimlerini izomorfizma sınıflarına göre grupluyoruz.

::: definition def:ssm-isotypic (İzotipik bileşen)
$M$ bir sol $R$-modül ve $S$ bir basit sol $R$-modül olsun. $M$ modülünün $S$ tipindeki **izotipik bileşen**i (isotypic component) $M_S$, $M$ içindeki $S$'ye izomorf olan bütün alt modüllerin toplamıdır.
:::

::: lean def:ssm-isotypic
:::

::: proposition prop:ssm-isotypic (İzotipik ayrışım)
$M = \bigoplus_{i \in I} S_i$ olsun; burada $S_i$ basit alt modüllerdir. $S$ de basit olsun. O zaman
$$ M_S = \bigoplus_{i \,:\, S_i \cong S} S_i , $$ {#eq:ssm-isotypic}
ve $M = \bigoplus_S M_S$ olur; burada her izomorfizma sınıfından bir $S$ alınır.
:::

::: proof
$T \subseteq M$, $T \cong S$ olan bir alt modül olsun ve $\pi_i : M \to S_i$ direkt toplamın izdüşümleri olsun. @thm:ssm-schur gereğince, $S_i \cong T \cong S$ değilse $\pi_i$'nin $T$'ye kısıtlaması $0$'dır. Her $t \in T$ elemanı bileşenleri $\pi_i(t)$'nin toplamıdır, dolayısıyla $T \subseteq \bigoplus_{S_i \cong S} S_i$. Bu, @eq:ssm-isotypic eşitliğinin bir içermesini verir, öbürü açıktır. Her $S_i$ tek bir $M_S$ içinde yer alır, bu yüzden $M = \bigoplus_S M_S$.
:::

::: lean prop:ssm-isotypic
:::

Demek ki izotipik bileşenler ayrışıma bağlı değildir. $M$ sonlu bir direkt toplam olduğunda, $S_i \cong S$ olan $i$ indislerinin sayısı $n_S$ de ayrışıma bağlı değildir. Basit modüllerin bir $S_1 \oplus \dots \oplus S_r$ direkt toplamının, $S_1 \oplus \dots \oplus S_r \supset S_2 \oplus \dots \oplus S_r \supset \dots \supset 0$ bileşim serisi vardır ve çarpanları $S_1, \dots, S_r$'dir. Jordan-Hölder teoremi (@thm:flen-jordan-holder) gereğince $n_S$, $M$ modülünün $S$'ye izomorf bileşim çarpanlarının sayısıdır. Buna $S$'nin $M$ içindeki *katlılığı* denir ve $M_S \cong S^{n_S}$ olur.

Katlılık, bir ayrışım olmadan da bulunabilir. $D = \operatorname{End}_R(S)$ olsun. $S \to M$ dönüşümleri, $D$ üzerinde bir sağ vektör uzayı olan $\operatorname{Hom}_R(S, M)$ uzayını oluşturur; burada $\varphi \cdot d = \varphi \circ d$.

::: proposition prop:ssm-multiplicity (Boyut olarak katlılık) {lean="none: the proof needs Hom out of a direct sum and Schur's lemma over a division ring, a long argument that is not in Lean yet"}
$M = S_1 \oplus \dots \oplus S_r$ olsun; burada $S_i$ basittir. $S$ basit ve $D = \operatorname{End}_R(S)$ olsun. O zaman $n_S = \dim_D \operatorname{Hom}_R(S, M)$.
:::

::: proof
Sonlu bir direkt toplama giden bir dönüşüm, bileşenlerinin ailesidir. Bu yüzden sağ $D$-uzayları olarak $\operatorname{Hom}_R(S, M) \cong \bigoplus_i \operatorname{Hom}_R(S, S_i)$. @thm:ssm-schur gereğince $S_i \not\cong S$ ise $\operatorname{Hom}_R(S, S_i) = 0$. $\alpha : S \to S_i$ bir izomorfizma ise, her $S \to S_i$ dönüşümü tek bir $d \in D$ için $\alpha \circ d$ biçimindedir. Böylece bu toplam teriminin boyutu $1$'dir ve boyutların toplamı $n_S$ eder.
:::

$V$ üzerinde bir $A$ operatörü ve $S = k[x]/(x - \lambda)$ için, bir $S \to V_A$ dönüşümü, $1$'in görüntüsü $v$ ile belirlenir ve $v$, $Av = \lambda v$ sağlayan herhangi bir vektör olabilir. Yani $\operatorname{Hom}(S, V_A)$, $\lambda$ özdeğerinin özuzayıdır ve köşegenleştirilebilir bir $A$ için katlılık onun boyutudur. $M = \mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ ve $S = \mathbb{Z}/2$ için, $S \to M$ dönüşümleri $2v = 0$ olan $v$ elemanlarıyla verilir. Bunlar $(\mathbb{Z}/2)^2$ oluşturur, dolayısıyla $n_S = 2$.

$\mathbb{C}^n$ üzerinde köşegenleştirilebilir bir $A$ operatörü için, $V_A$ modülünün basit toplam terimleri $\mathbb{C}[x]/(x - \lambda)$ doğrularıdır ve her özdeğer için bir tip vardır. İzotipik bileşenler özuzaylardır ve katlılıklar onların boyutlarıdır. Kendi üzerinde bir modül olarak $\mathbb{Q}[C_6]$ için, @eq:ssm-x6 içindeki dört toplam teriminin dört tipi vardır, bu yüzden her izotipik bileşen tek bir toplam terimidir ve katlılığı $1$'dir.

## Endomorfizmalar

::: theorem thm:ssm-end-isotypic (Yarı basit bir modülün endomorfizmaları)
$S_1, \dots, S_r$, hiçbir ikisi izomorf olmayan basit sol $R$-modüller olsun, $D_i = \operatorname{End}_R(S_i)$ ve $M = S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$ olsun. O zaman
$$ \operatorname{End}_R(M) \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) . $$ {#eq:ssm-end-isotypic}
:::

::: proof
$N = n_1 + \dots + n_r$ olmak üzere $M = T_1 \oplus \dots \oplus T_N$ yazalım; burada her $T_a$, bir $S_i$'nin kopyasıdır. $\iota_a : T_a \to M$ ve $\pi_a : M \to T_a$ içerme dönüşümleri ve izdüşümler olsun, böylece $\sum_a \iota_a \pi_a = \mathrm{id}_M$. Bir $f$ endomorfizması, $f_{ab} = \pi_a f \iota_b : T_b \to T_a$ dönüşümlerinin matrisini verir ve $f = \sum_{a, b} \iota_a f_{ab} \pi_b$. O zaman
$$ (fg)_{ac} = \pi_a f \Bigl(\sum_b \iota_b \pi_b\Bigr) g \iota_c = \sum_b f_{ab} \, g_{bc} , $$
yani bileşke, matris çarpımıdır. Böylece $f \mapsto (f_{ab})$, $\operatorname{End}_R(M)$ halkasından $f_{ab} \in \operatorname{Hom}_R(T_b, T_a)$ olan matrislerin halkasına bir halka izomorfizmasıdır.

@thm:ssm-schur gereğince, $T_a$ ve $T_b$ farklı $S_i$'lerin kopyaları ise $f_{ab} = 0$'dır. Bu yüzden matris, @fig:ssm-isotypic içindeki gibi, her $i$ için bir tane olmak üzere köşegen bloklara sahiptir. $S_i$ bloğu, elemanları $\operatorname{Hom}_R(S_i, S_i) = D_i$ içinde olan $n_i \times n_i$ bir matristir ve blokların çarpımı, $D_i$ üzerindeki matrislerin çarpımıdır. Bu, @eq:ssm-end-isotypic eşitliğini verir.
:::

::: lean thm:ssm-end-isotypic
:::

::: figure fig:ssm-isotypic {fig=a6-ssm-isotypic width=0.85}
$S_1 \not\cong S_2$ olmak üzere $M = S_1^2 \oplus S_2$ modülü ve bir endomorfizmanın matrisi. $S_1$'in iki kopyası arasındaki elemanlar $D_1 = \operatorname{End}(S_1)$ içindedir, $S_2$'nin elemanı $D_2$ içindedir ve $S_1$ ile $S_2$ arasındaki elemanlar Schur lemması gereğince $0$'dır. Yani $\operatorname{End}(M) \cong M_2(D_1) \times D_2$.
:::

@fig:ssm-isotypic matrislerin biçimini gösteriyor. Örneğin $\mathbb{Q}$ üzerinde $A = \operatorname{diag}(2, 2, 3)$ olsun. O zaman $S_1 = \mathbb{Q}[x]/(x - 2)$ ve $S_2 = \mathbb{Q}[x]/(x - 3)$ için $V_A \cong S_1^2 \oplus S_2$ ve $D_1 = D_2 = \mathbb{Q}$ olur. Teorem, $A$ ile değişmeli olan matrislerin $5$ boyutlu $M_2(\mathbb{Q}) \times \mathbb{Q}$ halkasını oluşturduğunu söyler. Bunlar, keyfî bir $2 \times 2$ bloğu ve bir $1 \times 1$ bloğu olan blok köşegen matrislerdir ve doğrudan bir hesap bunu doğrular.

## Kaide

Yarı basit olmayan bir modülün de en büyük yarı basit alt modülü vardır.

::: definition def:ssm-socle (Kaide)
Bir $M$ sol $R$-modülünün **kaide**si (socle) $\operatorname{soc}(M)$, $M$ içindeki bütün basit alt modüllerin toplamıdır; hiç basit alt modül yoksa $0$'dır.
:::

::: lean def:ssm-socle
:::

Kaide, tanımı gereği yarı basittir ve her yarı basit alt modül onun içinde yer alır. Bu yüzden $M$, ancak ve ancak $\operatorname{soc}(M) = M$ ise yarı basittir. $R$-doğrusal bir $f : M \to N$ dönüşümü her basit alt modülü $0$'a ya da bir basit alt modüle gönderir, dolayısıyla $f(\operatorname{soc} M) \subseteq \operatorname{soc} N$.

::: proposition prop:ssm-socle-zn (Devirli bir grubun kaidesi) {lean="none: the proof needs the simple subgroups of a finite cyclic group, a long argument that is not in Lean yet"}
$n \geq 2$ olsun ve $r$, $n$'yi bölen farklı asalların çarpımı olsun. O zaman $\operatorname{soc}(\mathbb{Z}/n)$, $n/r$ ile üretilen alt gruptur ve mertebesi $r$ olan devirli bir gruptur. Yani $\mathbb{Z}/n$, ancak ve ancak $n$ kare çarpan içermiyorsa yarı basittir. Aynı biçimde, bir $k$ cismi ve sabit olmayan $f \in k[x]$ için $\operatorname{soc}(k[x]/(f)) = (f/r)/(f)$ olur; burada $r$, $f$'nin farklı monik indirgenemez çarpanlarının çarpımıdır.
:::

::: proof
$\mathbb{Z}/n$ içindeki bir basit alt modül, $p \mid n$ olmak üzere mertebesi bir $p$ asalı olan alt gruptur. Devirli $\mathbb{Z}/n$ grubunun, $n$'yi bölen her mertebe için tek bir alt grubu vardır ve $p$ mertebeli olan $n/p$ ile üretilir. Böylece kaide, $p \mid n$ olan $n/p$ elemanlarıyla üretilen alt gruptur; bu da onların en büyük ortak böleni ile üretilir. $q^e$, $q$ asalının $n$ içindeki tam kuvveti ise, $n/p$ sayıları arasında $q$'nün en küçük kuvveti $q^{e-1}$'dir. Dolayısıyla en büyük ortak bölen $n/r$'dir ve onun ürettiği alt grubun mertebesi $r$'dir. Bu alt grup, ancak ve ancak $r = n$ ise $\mathbb{Z}/n$'nin tamamıdır. $k[x]/(f)$ için ispat aynıdır: alt modüller, $f$'nin monik bölenleri $g$ için $(g)/(f)$ olur ve mertebe yerine, monik indirgenemez bir $h$ için $\dim k[x]/(h) = \deg h$ kullanılır.
:::

$n = 72 = 2^3 \cdot 3^2$ için $r = 6$ bulunur ve $\operatorname{soc}(\mathbb{Z}/72)$, $12$ ile üretilen, mertebesi $6$ olan alt gruptur (@fig:ssm-socle). Onun iki basit alt modülü $36$ ve $24$ ile üretilir ve mertebeleri $2$ ve $3$'tür. $f = x^n$ için $r = x$ bulunur ve $k[x]/(x^n)$ modülünün kaidesi, $x^{n-1}$ ile gerilen doğrudur. Operatör dilinde bu, nilpotent Jordan bloğunun çekirdeğidir; bir doğrudur, oysa modülün boyutu $n$'dir.

::: figure fig:ssm-socle {fig=a6-ssm-socle width=0.9}
$\mathbb{Z}/72$ grubunun on iki alt grubu, içermeye göre sıralanmış; $(d)$, $d$ ile üretilen alt gruptur. Mertebeleri $2$ ve $3$ olan iki basit alt grup $(36)$ ve $(24)$ ile bunların toplamı olan, mertebesi $6$ olan $(12)$ kaidesi vurgu renginde gösterilmiştir.
:::

::: check chk:ssm-isotypic
1. $\mathbb{Z}/2 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/3$ modülünün izotipik bileşenlerini ve endomorfizma halkasını bulun.
2. $\operatorname{soc}(\mathbb{Z}/100)$ ve $\operatorname{soc}(\mathbb{Z}/4 \oplus \mathbb{Z}/2)$ kaidelerini bulun.
3. $\operatorname{diag}(1, 1, 1, 2)$ ile değişmeli olan matrislerin boyutu kaçtır?
:::

---
title: "Sınırsız kompleksler"
source: content/A10-homological-algebra/12-derived-categories/05-dcat-unbounded.md
source_hash: "cb6186d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Doğru tanım

Sınırsız kompleksler için projektif terimler yetmez. Gereken şey @prop:dcat-hom önermesinin varsayımıdır, bu yüzden onu bir tanım yaparız [@spaltenstein1988].

::: definition def:dcat-k-injective (K-injektif ve K-projektif)
Bir $I$ kompleksine, her asiklik $N$ kompleksi için $\operatorname{Hom}^\bullet(N, I)$ asiklik ise **K-injektif kompleks** (K-injective complex) denir. Bir $P$ kompleksine, her asiklik $N$ için $\operatorname{Hom}^\bullet(P, N)$ asiklik ise **K-projektif kompleks** (K-projective complex) denir.
:::

::: lean def:dcat-k-injective
:::

@thm:chcx-hom-cohomology gereğince bu, her $N \to I$ ya da $P \to N$ morfizmasının $0$'a homotop olduğunu söyler. İki örnek ailemiz vardır. İnjektif nesnelerin alttan sınırlı kompleksleri K-injektiftir (@lem:resl-acyclic-maps), projektif nesnelerin üstten sınırlı kompleksleri de K-projektiftir (@cor:resl-complex-projective).

::: example ex:dcat-not-k-projective (Terimleri serbest, ama K-projektif değil)
$C$, her $i \in \mathbb{Z}$ için $C^i = \mathbb{Z}/4$ ve $d^i = 2$ olan, $\mathbb{Z}/4$ üzerindeki kompleks olsun. Terimleri serbesttir. @prop:chcx-not-contractible gereğince asikliktir ve $1_C$, $0$'a homotop değildir. Dolayısıyla $C$ ne K-projektif ne K-injektiftir. $\mathsf{D}(\mathbb{Z}/4)$'te bir sıfır nesnesidir, ama $C \otimes \mathbb{Z}/2$'nin her derecede kohomolojisi vardır. Dolayısıyla türetilmiş bir funktör $C$ ile hesaplanamaz.
:::

::: lemma lem:dcat-k-closure (Kapalılık) {lean="none: the proof is long and is left to a later pass"}
$R$-modüllerinin K-projektif kompleksleri kaydırmalar, direkt toplamlar ve direkt toplam terimleri altında kapalıdır. $\mathsf{K}(R)$'deki seçkin bir üçgenin iki nesnesi K-projektif ise üçüncüsü de öyledir. K-projektif kompleksler arasındaki bir kuazi izomorfizma bir homotopi denkliğidir. Aynısı, direkt toplamların yerine çarpımlarla, K-injektif kompleksler için de geçerlidir.
:::

::: proof
$N$ asiklik olsun. $\operatorname{Hom}_{\mathsf{K}(R)}(-, N)$ funktörü direkt toplamları çarpımlara, seçkin üçgenleri uzun tam dizilere gönderir. Bu, ilk iki cümleyi verir. Üçüncüsü için $s\colon P \to P'$, K-projektif komplekslerin bir kuazi izomorfizması olsun. @prop:dcat-hom gereğince $Q$, $P$ ile $P'$ arasındaki morfizmalar üzerinde her iki yönde de birebir örtendir. Dolayısıyla $Q(s)$'nin tersi, $s$'nin bir homotopi tersinden gelir. K-injektif kompleksler için ispat dualdir.
:::

## Her modül kompleksinin bir çözülümü vardır

::: theorem thm:dcat-unbounded (Sınırsız çözülümler) {lean="none: the proof needs K-injective resolutions of unbounded complexes, which Mathlib does not have"}
$X$ herhangi bir $R$-modül kompleksi olsun.

1. Terimleri projektif olan K-projektif bir kompleksten bir $P \to X$ kuazi izomorfizması vardır.
2. Terimleri injektif olan K-injektif bir komplekse bir $X \to I$ kuazi izomorfizması vardır.
:::

Madde 1'in düşüncesi @fig:dcat-telescope içindedir. $X$ kompleksi $\tau^{\le n}X$ kesmelerinin birleşimidir. Bunlar üstten sınırlıdır ve $P_n$ çözülümleri vardır. Aralarındaki kareler yalnızca homotopi farkıyla değişmelidir, dolayısıyla $P_n$'lerin birleşimi alınamaz. Bölüm 11'in teleskopu oluşturulabilir.

::: figure fig:dcat-telescope {fig=a10-dcat-telescope width=0.95}
Bir kompleksin kesmeleri ve onların çözülümleri. Aşağıda her çubuk, $\tau^{\le n}X$'in terimlerinin bulunabileceği dereceleri kaplar ve çubuklar $X$'e doğru büyür. Yukarıda $P_n$ çözülümleri ve $j_n$ morfizmaları. Üst satırın teleskopu $P$'dir.
:::

::: proof
*Madde 1.* $n \geq 0$ için $X_n = \tau^{\le n}X$ olsun, $i_n\colon X_n \to X_{n+1}$ de içermeler olsun. @cor:resl-complex-projective gereğince projektif modüllerin üstten sınırlı komplekslerinden $\varepsilon_n\colon P_n \to X_n$ kuazi izomorfizmaları vardır ve $\varepsilon_{n+1}j_n$ ile $i_n\varepsilon_n$ homotop olacak biçimde $j_n\colon P_n \to P_{n+1}$'ler vardır. $1 - j$, $\bigoplus P_n$'nin $x \in P_n$'yi $x - j_n(x)$'e gönderen endomorfizması olsun ve $\bigoplus X_n$ üzerinde $1 - i$'yi aynı biçimde tanımlayın. $P$, $1 - j$'nin konisi olsun. Terimleri projektiftir ve @lem:dcat-k-closure gereğince K-projektiftir.

Kenarları $1 - j$, $1 - i$ ve iki kez $\bigoplus \varepsilon_n$ olan kare $\mathsf{K}(R)$'de değişmelidir. Dolayısıyla $P$'den $1 - i$'nin konisine, bir üçgen morfizmasını tamamlayan bir morfizma vardır. Kohomoloji için beş lemması gereğince bu bir kuazi izomorfizmadır. Şu dizi,
$$ 0 \to \bigoplus\nolimits_n X_n \xrightarrow{1 - i} \bigoplus\nolimits_n X_n \to X \to 0 $$ {#eq:dcat-telescope}
tamdır, çünkü $X$'in her elemanı bir $X_n$'dedir. Dolayısıyla $1 - i$'nin konisi, @prop:lexh-ses-cone gereğince $X$'e kuazi izomorftur. $P \to X$ bileşkesi bir kuazi izomorfizmadır.

*Madde 2.* $X_n = \tau^{\ge -n}X$ olsun, $q_n\colon X_{n+1} \to X_n$ de bölüm dönüşümleri olsun. Her derecede $q_n$ örtendir ve büyük $n$ için birim dönüşümdür. Dolayısıyla kulenin limiti $X$'tir ve @thm:drvf-lim gereğince şu dizi,
$$ 0 \to X \to \prod\nolimits_n X_n \xrightarrow{1 - q} \prod\nolimits_n X_n \to 0 $$ {#eq:dcat-cotelescope}
tamdır. $X_n \to I_n$, injektif modüllerin alttan sınırlı komplekslerine kuazi izomorfizmalar olsun. @prop:resl-qis-hom gereğince, homotopi farkıyla, $q_n$ üzerinde $p_n\colon I_{n+1} \to I_n$ morfizmaları vardır. $I$, $\prod I_n$ üzerindeki $1 - p$'nin $-1$ kadar kaydırılmış konisi olsun. Terimleri injektiftir ve @lem:dcat-k-closure gereğince K-injektiftir.

Modüllerin çarpımları iki yandan tamdır, dolayısıyla $\prod X_n \to \prod I_n$ bir kuazi izomorfizmadır. Madde 1'deki gibi, bu, $\operatorname{cone}(1 - q)[-1]$'den $I$'ya bir kuazi izomorfizma verir. $X$'ten $\operatorname{cone}(1 - q)[-1]$'e $x \mapsto ((x_n)_n, 0)$ morfizması da bir kuazi izomorfizmadır. Bu, @prop:lexh-ses-cone önermesinin @eq:dcat-cotelescope için dualidir. $X \to I$ bileşkesi istediğimizdir.
:::

Demek ki $\mathsf{D}(R)$'deki her morfizma grubu çatısız hesaplanabilir. Bütün $X$ ve $Y$ $R$-modül kompleksleri için, $P \to X$ ve $Y \to I$ teoremdeki gibi olmak üzere,
$$ \operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n]) \cong H^n\operatorname{Hom}^\bullet(P, Y) \cong H^n\operatorname{Hom}^\bullet(X, I) . $$ {#eq:dcat-hom-unbounded}
Özel olarak bu bir kümedir. K-projektif kompleksler $\mathsf{K}(R)$'nin, $\mathsf{D}(R)$'ye denk olan üçgenlenmiş bir tam alt kategorisini oluşturur; K-injektif olanlar da öyle.

Madde 2, modüllerin çarpımlarının iki yandan tam olmasını kullanır. Demetler için bu yanlıştır, dolayısıyla bu ispat orada işlemez. İfade yine de, başka ispatlarla, doğrudur.

::: theorem thm:dcat-spaltenstein (Demetler ve Grothendieck kategorileri) {lean="none: the proof needs K-injective resolutions of unbounded complexes, which Mathlib does not have"}
1. $\mathcal{O}$ bir uzay üzerinde bir halka demeti olsun. $\mathcal{O}$-modül demetlerinin her kompleksinden K-injektif bir komplekse bir kuazi izomorfizma vardır.
2. Aynısı bir Grothendieck kategorisindeki her kompleks için doğrudur.
:::

Madde 1 Spaltenstein'ın bir teoremidir [@spaltenstein1988], madde 2 ise [@alonsojeremiassouto2000] içinde ispatlanır. Onları ispatlamıyoruz. Bunlarla birlikte $\operatorname{Hom}(X, Y)$, her $\mathcal{A}$ Grothendieck kategorisi için $\mathsf{D}(\mathcal{A})$'da bir kümedir.

::: check chk:dcat-unbounded
1. Bir cisim üzerindeki her vektör uzayı kompleksi K-projektif midir?
2. Madde 1'in ispatında, @eq:dcat-telescope içindeki $1 - i$ dönüşümü neden birebirdir?
3. $P$ hem K-projektif hem asiklik olsun. $P$'nin büzülebilir olduğunu gösterin.
:::

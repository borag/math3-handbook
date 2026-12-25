---
title: "Projektif ve injektif nesneler"
source: content/A10-homological-algebra/03-resolutions/02-resl-objects.md
source_hash: "661739a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanımlar

Projektif ve injektif modüllerin yalnızca oklarla yapılan bir tanımı vardır (@def:proj-projective, @def:injf-injective), dolayısıyla onu kopyalayabiliriz.

::: definition def:resl-projective-injective (Projektif ve injektif nesneler)
$\mathcal{A}$ bir Abel kategorisi olsun. Her $g\colon B \to C$ episi ve her $x\colon P \to C$ için $gy = x$ olan bir $y\colon P \to B$ varsa $P$ nesnesine **projektif nesne** (projective object) denir. Her $f\colon A \to B$ monosu ve her $x\colon A \to I$ için $yf = x$ olan bir $y\colon B \to I$ varsa $I$ nesnesine **injektif nesne** (injective object) denir.
:::

::: lean def:resl-projective-injective
:::

$\mathcal{A}$'nın bir injektif nesnesi, $\mathcal{A}^{\mathrm{op}}$ Abel kategorisinin bir projektif nesnesidir. Demek ki projektif nesneler hakkındaki her önermenin bir duali vardır. $P$ nesnesi, ancak ve ancak soldan tam $\operatorname{Hom}(P, -)$ funktörü iki yandan tam ise projektiftir; $I$, ancak ve ancak $\operatorname{Hom}(-, I)$ kısa tam dizileri kısa tam dizilere gönderiyorsa injektiftir (@thm:abc-hom-left-exact). Projektif nesnelerin bir direkt toplamı projektiftir ve bir projektif nesnenin bir direkt toplam terimi de öyledir. İnjektif nesnelerin bir çarpımı injektiftir (@exr:resl-product). Bir injektif nesneden çıkan bir $I \to B$ monosu parçalanır, çünkü $1_I$, $B$'ye genişler; projektif bir nesne üzerine bir epi de parçalanır.

::: definition def:resl-enough (Yeterince projektif, yeterince injektif nesne)
Her $A$ nesnesi için projektif bir nesneden gelen bir $P \to A$ episi varsa $\mathcal{A}$ kategorisinde **yeterince projektif nesne** (enough projectives) vardır. Her $A$ nesnesi için injektif bir nesneye giden bir $A \to I$ monosu varsa **yeterince injektif nesne** (enough injectives) vardır.
:::

::: lean def:resl-enough
:::

Bir halka üzerindeki modüllerde ikisi de vardır: her modül serbest bir modülün bir bölüm modülüdür ve injektif bir modülün içine gömülür (@thm:injf-enough-injectives). Sonlu değişmeli grupların kategorisinde yalnızca $0$ projektiftir (@exr:resl-finite-groups) ve $\operatorname{Hom}(-, \mathbb{Q}/\mathbb{Z})$ dualitesi gereğince yalnızca $0$ injektiftir. @sec:resl-enough-injectives, yeterince injektif nesnesi olan ve projektif nesneleri çok az olan bir kategori bulur.

## Çözülümler

::: definition def:resl-resolution (Bir Abel kategorisinde çözülümler)
$M$, $0$ derecesinde $M$ olan bir kompleks olarak okunan, $\mathcal{A}$'nın bir nesnesi olsun.

1. $M$'nin bir *projektif çözülümü*, $i > 0$ için $P^i = 0$ olan, projektif nesnelerin bir $P$ kompleksi ve bir $\varepsilon\colon P \to M$ kuazi izomorfizmasıdır.
2. $M$'nin bir **injektif çözülüm**ü (injective resolution), $i < 0$ için $I^i = 0$ olan, injektif nesnelerin bir $I$ kompleksi ve bir $\eta\colon M \to I$ kuazi izomorfizmasıdır.

$i > n$ için $P^{-i}$ ya da $I^i$ terimleri $0$ ise bir çözülümün *uzunluğu* en çok $n$'dir.
:::

::: lean def:resl-resolution
:::

A6'daki gibi, bir projektif çözülümün terimleri için $P_n = P^{-n}$, dönüşümleri için $d_n\colon P_n \to P_{n-1}$ yazarız. $\varepsilon$ morfizması ancak ve ancak şu dizi
$$ \cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} M \to 0 $$ {#eq:resl-projective-row}
tam ise bir kuazi izomorfizmadır. Aynı biçimde bir injektif çözülüm için $0 \to M \to I^0 \to I^1 \to \cdots$ tamdır. Modüller için bu, A6'nın @def:proj-resolution tanımıdır.

$\mathcal{A}$'da yeterince projektif nesne varsa her $M$'nin bir projektif çözülümü vardır. Bir $\varepsilon\colon P_0 \to M$ episi, sonra bir $P_1 \to \ker \varepsilon$ episi, sonra bir $P_2 \to \ker d_1$ episi seçin ve böyle sürdürün. Her $P_{n+1} \to P_n$'nin görüntüsü $\ker d_n$'dir, dolayısıyla satır tamdır. $\mathcal{A}$'da yeterince injektif nesne varsa, dual adımlarla her $M$'nin bir injektif çözülümü vardır: $I^0 \supseteq M$, sonra $I^1 \supseteq I^0/M$ ve sonrakiler.

::: example ex:resl-z-injective (Tam sayılar)
$\mathbb{Q}$ grubu bölünebilirdir, dolayısıyla injektiftir (@thm:injf-pid-divisible) ve $\mathbb{Z} \subseteq \mathbb{Q}$'dur. $\mathbb{Q}/\mathbb{Z}$ bölüm grubu bölünebilirdir, dolayısıyla zaten injektiftir. Buradan $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$, $\mathbb{Z}$'nin uzunluğu $1$ olan bir injektif çözülümüdür. Aynı biçimde $0 \to \mathbb{Z}/n \to \mathbb{Q}/\mathbb{Z} \xrightarrow{n} \mathbb{Q}/\mathbb{Z} \to 0$, $n \geq 1$ için, $1 \mapsto 1/n$ ile, $\mathbb{Z}/n$'nin bir injektif çözülümüdür.
:::

## Eşlenik funktörler

A6'da ilk injektif modüller, $D$ bölünebilir olmak üzere, $\operatorname{Hom}_{\mathbb{Z}}(R, D)$'lerdir. $\operatorname{Hom}_{\mathbb{Z}}(R, -)$ funktörü, $R$'nin etkisini unutan iki yandan tam funktörün sağ eşleniğidir. Genel neden budur.

::: proposition prop:resl-adjoint (İki yandan tam funktörlerin eşlenikleri)
$F\colon \mathcal{A} \to \mathcal{B}$ ve $G\colon \mathcal{B} \to \mathcal{A}$, Abel kategorileri arasında toplamsal funktörler ve $F$, $G$'nin sol eşleniği olsun.

1. $F$ iki yandan tam ise $G$ injektif nesneleri injektif nesnelere gönderir.
2. $G$ iki yandan tam ise $F$ projektif nesneleri projektif nesnelere gönderir.
:::

::: proof
$F$ iki yandan tam, $J$, $\mathcal{B}$'de injektif, $f\colon A \to A'$ mono ve $x\colon A \to G(J)$ olsun. Eşleniklik gereğince $x$'e bir $x'\colon F(A) \to J$ morfizması karşılık gelir. $F(f)$ morfizması monodur, dolayısıyla bir $y'\colon F(A') \to J$ için $x' = y'F(f)$ olur. $y\colon A' \to G(J)$, $y'$'ye karşılık gelsin. Eşleniklik $A$'ya göre doğaldır, dolayısıyla $yf$'ye $y'F(f) = x'$ karşılık gelir. Buradan $yf = x$ çıkar. Madde 2 bunun dual önermesidir.
:::

::: lean prop:resl-adjoint
:::

::: example ex:resl-adjoints (Üç kullanım)
1. $R \to S$ bir halka homomorfizması olsun. $S$-modüllerden $R$-modüllere kısıtlama iki yandan tamdır ve sol eşleniği $S \otimes_R -$, sağ eşleniği $\operatorname{Hom}_R(S, -)$'dir (@thm:hadj-scalars, @thm:hadj-adjunction). Demek ki $S \otimes_R -$ projektif modülleri, $\operatorname{Hom}_R(S, -)$ injektif modülleri korur.
2. $S$, sağ $R$-modül olarak düz ise $S \otimes_R -$ iki yandan tamdır. Demek ki injektif bir $S$-modül $R$ üzerinde injektiftir.
3. $x$ bir $X$ uzayının bir noktası olsun. $x$'teki sap, değişmeli grupların demetlerinden değişmeli gruplara iki yandan tam bir funktördür (@thm:shv-abelian). Onun sağ eşleniği $x_\ast$ gökdelen funktörüdür (@sec:resl-enough-injectives). Demek ki $x_\ast D$ her $D$ bölünebilir grubu için injektif bir demettir.
:::

Tamlık gereklidir. $\mathbb{Z} \to \mathbb{Z}/2$ boyunca kısıtlama, iki yandan tam olmayan $- \otimes \mathbb{Z}/2$'nin sağ eşleniğidir ve injektif $\mathbb{Z}/2$-modül $\mathbb{Z}/2$'yi bölünebilir olmayan bir gruba gönderir.

::: check chk:resl-objects
1. $0$ her Abel kategorisinde projektif ve injektif midir?
2. Bir cisim üzerindeki her vektör uzayı projektif ve injektiftir. Bir vektör uzayının en kısa projektif çözülümü nedir?
3. $P$ projektif olmak üzere $f\colon P \to M$ epi ve $M$ projektif olsun. $\ker f$ neden projektiftir?
:::

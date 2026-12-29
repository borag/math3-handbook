---
title: "Bir Noether uzayı üzerinde direkt limitler"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/04-shfc-noetherian.md
source_hash: "01eb24fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok demet küçük parçaların birleşimidir. Bir Noether şeması üzerindeki bir [[quasi-coherent-sheaf|kuazi koherent demet]], koherent alt modüllerinin birleşimidir ve herhangi bir değişmeli grup demeti, sonlu sayıda kesitin ürettiği alt demetlerin birleşimidir. Birleşimin kohomolojisini parçalardan hesaplayabilir misiniz? Bir [[noetherian-space|Noether uzayı]] üzerinde hesaplayabilirsiniz. İspat, funktör olan bir çözülüm gerektirir.

## Seçimsiz bir çözülüm

Bir injektif çözülüm seçimler gerektirir. Godement hiçbir seçim içermeyen bir gevşek çözülüm buldu [@godement1958].

Bir $X$ uzayı üzerindeki bir $\mathcal{F}$ demeti için $\mathcal{C}^0(\mathcal{F})$ **süreksiz kesitler demeti**nin (sheaf of discontinuous sections) kesitleri
$$ \mathcal{C}^0(\mathcal{F})(V) = \prod_{x \in V} \mathcal{F}_x , $$ {#eq:shfc-discontinuous}
şeklindedir ve kısıtlama dönüşümleri, küçük kümenin dışındaki çarpanları unutur. $V$ üzerindeki bir kesit, $V$'nin her noktası için bir tane olmak üzere, farklı noktalar arasında hiçbir koşul olmadan, herhangi bir filiz ailesidir. Kısım 1.2'nin yazımıyla bu, $\prod_{x \in X} x_\ast\mathcal{F}_x$'tir. Bir $s \in \mathcal{F}(V)$ kesiti, filizlerinin $(s_x)_{x \in V}$ ailesini verir. Bu, bir $\mathcal{F} \to \mathcal{C}^0(\mathcal{F})$ morfizmasıdır ve bütün filizleri $0$ olan bir kesit $0$ olduğundan bir monomorfizmadır.

Şimdi bunu tekrarlayın. $\mathcal{Z}^1$, $\mathcal{F} \to \mathcal{C}^0(\mathcal{F})$'nin koçekirdeği ve $\mathcal{C}^1(\mathcal{F}) = \mathcal{C}^0(\mathcal{Z}^1)$ olsun. $\mathcal{Z}^2$, $\mathcal{Z}^1 \to \mathcal{C}^1(\mathcal{F})$'nin koçekirdeği olsun ve böyle devam edin. Sonuç, *Godement çözülümüdür*:
$$ 0 \to \mathcal{F} \to \mathcal{C}^0(\mathcal{F}) \to \mathcal{C}^1(\mathcal{F}) \to \mathcal{C}^2(\mathcal{F}) \to \cdots . $$ {#eq:shfc-godement}

::: proposition prop:shfc-godement (Godement çözülümü) {lean="none: the statement is left to a later pass, with the results that use it"}
$\mathcal{F}$, bir $X$ uzayı üzerinde bir değişmeli grup demeti olsun.

1. @eq:shfc-godement dizisi tamdır ve bütün $\mathcal{C}^n(\mathcal{F})$'ler gevşektir. Demek ki $H^i(X, \mathcal{F})$, $\Gamma(X, \mathcal{C}^\bullet(\mathcal{F}))$ kompleksinin $i$ derecesindeki kohomolojisidir.
2. Bir $\mathcal{F} \to \mathcal{G}$ morfizması, komplekslerin bir $\mathcal{C}^\bullet(\mathcal{F}) \to \mathcal{C}^\bullet(\mathcal{G})$ morfizmasını indükler ve bu bir funktördür. İki yandan tamdır: demetlerin bir kısa tam dizisi, her $n$ için, $\mathcal{C}^n$'lerin bir kısa tam dizisini verir.
3. $\mathcal{F}$ bir $\mathcal{O}_X$ halka demeti üzerinde bir modül ise $\mathcal{C}^n(\mathcal{F})$'ler $\mathcal{O}_X$-modülleridir ve dönüşümler doğrusaldır.
:::

::: proof

1. Her $\mathcal{Z}^n \to \mathcal{C}^n(\mathcal{F})$, koçekirdeği $\mathcal{Z}^{n+1}$ olan bir monomorfizma olduğundan dizi kuruluşu gereği tamdır. $U \subseteq V$ için $\prod_{x \in V} \to \prod_{x \in U}$ izdüşümü örtendir. Demek ki $\mathcal{C}^0(\mathcal{G})$ biçimindeki demetler gevşektir ve @thm:drvf-flasque uygulanır.
2. Bir morfizma filizler üzerinde etki eder, dolayısıyla $\mathcal{C}^0$ bir funktördür ve $\mathcal{F} \to \mathcal{C}^0(\mathcal{F})$ doğaldır. Buradan $\mathcal{Z}^1$ koçekirdeğinin bir funktör olduğu çıkar ve adımı tekrarlarız. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$ tam olsun. O zaman saplar tam diziler oluşturur ve $V$'nin noktaları üzerinden çarpımları da öyledir. Demek ki $\mathcal{C}^0$ her açık küme üzerinde iki yandan tamdır. Saplar üzerinde dokuz lemması gereğince $\mathcal{Z}^1$ koçekirdekleri de bir tam dizi oluşturur. $n$ üzerinde tümevarım iddiayı verir.
3. $V$ üzerindeki bir fonksiyon $\mathcal{F}_x$ üzerinde $x$'teki filiziyle etki eder. Bütün kuruluşlar bu etkiyi korur.
:::

$\mathcal{C}^0(\mathcal{F})$ demeti elle hesap için fazla büyüktür. İspatlara yarar. Sonlu bir uzay üzerinde bir program için yeterince küçüktür ve bu bölümün programı onu kullanır.

## Demetlerin kolimitleri

$J$ küçük bir filtreli kategori ve $j \mapsto \mathcal{F}_j$, $J$'den $X$ üzerindeki demetlere bir funktör olsun. Demetler kategorisindeki $\operatorname{colim} \mathcal{F}_j$ kolimiti, $V \mapsto \operatorname{colim} \mathcal{F}_j(V)$ ön demetine eşlik eden demettir. Bir Noether uzayı üzerinde ikinci adım hiçbir şey yapmaz.

::: lemma lem:shfc-colimit-sheaf (Kolimit zaten bir demettir) {lean="none: the statement is left to a later pass, with the results that use it"}
$X$ bir Noether uzayı, $J$ küçük bir filtreli kategori ve $j \mapsto \mathcal{F}_j$, $X$ üzerindeki değişmeli grup demetlerine bir funktör olsun.

1. $P(V) = \operatorname{colim} \mathcal{F}_j(V)$ ön demeti bir demettir. Demek ki her $V$ açık kümesi için $(\operatorname{colim} \mathcal{F}_j)(V) = \operatorname{colim} \mathcal{F}_j(V)$'dir.
2. Bütün $\mathcal{F}_j$'ler gevşek ise $\operatorname{colim} \mathcal{F}_j$ gevşektir.
:::

::: proof

1. *Sonlu açık örtüler.* $V = V_1 \cup \dots \cup V_n$, $n \geq 0$ olan bir açık örtü olsun. $\mathcal{F}_j$ için demet koşulu, son dönüşüm $(s_a) \mapsto (s_b - s_a)$ olmak üzere, şu dizinin tam olduğunu söyler:
$$ 0 \to \mathcal{F}_j(V) \to \bigoplus_{a} \mathcal{F}_j(V_a) \to \bigoplus_{a < b} \mathcal{F}_j(V_a \cap V_b) $$ {#eq:shfc-finite-cover}
Çarpımlar sonludur, dolayısıyla direkt toplamlardır ve kolimitle değişmelidir. Grupların filtreli kolimitleri tamlığı korur (@prop:lexh-filtered). Demek ki $P$ ile yazılan aynı dizi tamdır ve $P$, sonlu açık örtüler için demet koşulunu sağlar. $n = 0$ durumu $P(\varnothing) = 0$ verir.

   *Bütün açık örtüler.* $V = \bigcup_{a \in A} V_a$ olsun. Bir Noether uzayının her açık alt kümesi kuazi kompakttır, dolayısıyla $V = \bigcup_{a \in A_0} V_a$ olan sonlu bir $A_0 \subseteq A$ kümesi vardır. $P$'nin $V$ üzerindeki, bütün $V_a$'lar üzerinde $0$ olan bir kesiti, $A_0$'lı açık örtü gereğince $0$'dır. $s_a \in P(V_a)$ kesitleri bütün kesişimler üzerinde uyuşsun. Sonlu durum gereğince $a \in A_0$ için $s|_{V_a} = s_a$ olan bir $s \in P(V)$ vardır. $b \in A$ olsun. $a \in A_0$ olan her $V_b \cap V_a$ üzerinde $s|_{V_b}$ ve $s_b$ kesitleri $s_a$ ile uyuşur. Bu kümeler $V_b$'nin sonlu bir açık örtüsüdür, dolayısıyla $s|_{V_b} = s_b$'dir.
2. Örten $\mathcal{F}_j(X) \to \mathcal{F}_j(U)$ dönüşümlerinin bir filtreli kolimiti örtendir. 1\. madde gereğince bu, kolimitin kısıtlama dönüşümüdür.
:::

::: theorem thm:shfc-colimit (Kohomoloji ve filtreli kolimitler) {lean="none: the statement is left to a later pass, with the results that use it"}
$X$ bir Noether uzayı, $J$ küçük bir filtreli kategori ve $j \mapsto \mathcal{F}_j$, $X$ üzerindeki değişmeli grup demetlerine bir funktör olsun. Her $i \geq 0$ için
$$ \operatorname{colim} H^i(X, \mathcal{F}_j) \to H^i(X, \operatorname{colim} \mathcal{F}_j) $$ {#eq:shfc-colimit}
kanonik dönüşümü bir izomorfizmadır. Özel olarak her demet ailesi için $H^i(X, \bigoplus_a \mathcal{F}_a) = \bigoplus_a H^i(X, \mathcal{F}_a)$'dır.
:::

::: proof
$\mathcal{F} = \operatorname{colim} \mathcal{F}_j$ ve $\mathcal{G}^n = \operatorname{colim} \mathcal{C}^n(\mathcal{F}_j)$ olsun. Godement çözülümü bir funktör olduğundan $\mathcal{G}^n$'ler vardır. @lem:shfc-colimit-sheaf gereğince gevşektirler. $0 \to \mathcal{F} \to \mathcal{G}^0 \to \mathcal{G}^1 \to \cdots$ dizisi tamdır, çünkü kolimitler her açık küme üzerinde ve her noktada grupların filtreli kolimitleridir. Demek ki $\mathcal{G}^\bullet$, $\mathcal{F}$'nin bir gevşek çözülümüdür ve
$$ H^i(X, \mathcal{F}) = H^i(\Gamma(X, \mathcal{G}^\bullet)) = H^i(\operatorname{colim} \Gamma(X, \mathcal{C}^\bullet(\mathcal{F}_j))) = \operatorname{colim} H^i(X, \mathcal{F}_j) . $$
İkinci eşitlik $V = X$ için @lem:shfc-colimit-sheaf lemmasıdır, üçüncüsü @prop:lexh-filtered önermesinin 2. maddesidir. Çözülümlerin $\mathcal{C}^\bullet(\mathcal{F}_j) \to \mathcal{G}^\bullet$ morfizmaları $\mathcal{F}_j \to \mathcal{F}$'nin üzerindedir, dolayısıyla izomorfizma kanonik dönüşümdür. Bir direkt toplam, sonlu kısmi toplamlarının filtreli kolimitidir ve $H^i(X, -)$ sonlu toplamlarla değişmelidir.
:::

::: example ex:shfc-rational-circle (Tam sayılardan rasyonel sayılara)
$X$, @ex:drvf-finite-circle örneğinin dört noktalı uzayı olsun. Bir Noether uzayıdır ve $H^1(X, \underline{\mathbb{Z}}) = \mathbb{Z}$'dir. $\underline{\mathbb{Z}[1/2]}$ sabit demeti şu dizinin kolimitidir:
$$ \underline{\mathbb{Z}} \xrightarrow{\ 2\ } \underline{\mathbb{Z}} \xrightarrow{\ 2\ } \underline{\mathbb{Z}} \xrightarrow{\ 2\ } \cdots . $$ {#eq:shfc-halves}
Demet üzerinde $2$ ile çarpma, $H^1$ üzerinde $2$ ile çarpmayı verir. Demek ki $H^1(X, \underline{\mathbb{Z}[1/2]})$, $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \cdots$'nin kolimitidir ve bu $\mathbb{Z}[1/2]$'dir. $H^0$ grupları da aynı biçimde davranır.
:::

$X$ üzerindeki hipotez gereklidir. Sonsuz ayrık $\mathbb{N}$ uzayı üzerinde $\mathcal{F}_n$, $n$'deki $\mathbb{Z}$ gökdelen demeti olsun. $\bigoplus \mathcal{F}_n$ demetinin her noktadaki sapı $\mathbb{Z}$'dir ve global kesitleri $\prod_n \mathbb{Z}$ çarpımıdır. $\Gamma(\mathbb{N}, \mathcal{F}_n)$ gruplarının direkt toplamı daha küçüktür. Bir alıştırma bu kusuru $H^1$'e taşır.

::: check chk:shfc-noetherian

1. $X = \{\eta, s\}$, @ex:shfc-two-point örneğinin uzayı ve $\mathcal{F} = (A_s \to A_\eta)$ olsun. $\mathcal{C}^0(\mathcal{F})$ ve $\mathcal{C}^1(\mathcal{F})$'yi homomorfizmalar olarak hesaplayın. Çözülüm ne zaman $\mathcal{C}^0(\mathcal{F})$ ile durur?
2. @lem:shfc-colimit-sheaf lemmasının ispatı, $\mathbb{N}$'nin noktalarından oluşan açık örtüsü için nerede geçersiz olur?
3. $X$ bir Noether uzayı olsun. $\mathcal{F}$, belli bir $i$ için ve sonlu sayıda kesitin ürettiği bütün $\mathcal{F}' \subseteq \mathcal{F}$ alt demetleri için $H^i(X, \mathcal{F}') = 0$ olan bir değişmeli grup demeti olsun. $H^i(X, \mathcal{F}) = 0$ olduğunu gösterin.
:::

---
title: "Asiklik nesneler"
source: content/A10-homological-algebra/04-derived-functors/04-drvf-acyclic.md
source_hash: "9a8a53b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dereceyi kaydırmak

İnjektif çözülümler ispatlar için iyi, hesaplar için kötüdür. $\mathbb{Q}$ ya da $\mathbb{Q}/\mathbb{Z}$ gibi injektif bir değişmeli grup hâlâ küçüktür, ama bir grup halkası üzerinde ya da demetler için injektif nesneler büyüktür. Bize injektiflikten daha azı yeter.

::: definition def:drvf-acyclic (Asiklik nesne) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{A}$'da yeterince injektif nesne bulunsun ve $F\colon \mathcal{A} \to \mathcal{B}$ soldan tam olsun. Her $i > 0$ için $R^iF(Q) = 0$ ise $\mathcal{A}$'nın bir $Q$ nesnesine, $F$ gibi bir **funktör için asiklik nesne** (acyclic object for a functor) ya da kısaca $F$-asiklik denir.
:::

İnjektif nesneler her $F$ için asikliktir. $0 \to A \to Q \to C \to 0$ tam ve $Q$, $F$-asiklik ise @eq:drvf-long dizisinin her üç teriminden biri pozitif derecelerde $0$'dır. Demek ki $i \geq 1$ için $R^iF(C) \cong R^{i+1}F(A)$'dır ve $R^1F(A)$, $F(Q) \to F(C)$'nin koçekirdeğidir. Bunu yineler ve dereceyi adım adım düşürürüz. Bu yönteme **boyut kaydırma** (dimension shifting) denir.

::: proposition prop:drvf-shifting (Boyut kaydırma) {lean="none: the proof is long and is left to a later pass"}
$n \geq 1$ olsun ve $0 \to A \to Q^0 \to \cdots \to Q^{n-1} \to C \to 0$, $F$-asiklik $Q^0, \dots, Q^{n-1}$ nesneleriyle tam olsun. O zaman her $i \geq 1$ için $R^iF(C) \cong R^{i+n}F(A)$'dır ve $R^nF(A)$, $F(Q^{n-1}) \to F(C)$'nin koçekirdeğine izomorftur.
:::

İspat @exr:drvf-shifting alıştırmasında istenir. @fig:drvf-shifting içindeki resim, ispatın dayandığı, kısa tam dizilere kesmeyi gösterir.

::: figure fig:drvf-shifting {fig=a10-drvf-shifting width=0.95}
$Q^j$ asiklik terimleriyle, kısa tam dizilere kesilmiş bir uzun tam dizi. Her kesim dereceyi bir artırır ya da azaltır: $R^3F(A)$, $R^2F(C^1)$'dir ve bu $R^1F(C^2)$'dir.
:::

## Her asiklik çözülüm iş görür

::: lemma lem:drvf-acyclic-complex (Asiklik nesnelerin asiklik kompleksleri) {lean="none: the proof is long and is left to a later pass"}
$C$, alttan sınırlı ve $C^i$ terimleri $F$-asiklik olan bir asiklik kompleks olsun. O zaman $F(C)$ asikliktir.
:::

::: proof
$0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$ dizileri tamdır. Küçük $i$ için $Z^i(C) = 0$'dır. $Z^i(C)$, $F$-asiklik ise $Z^{i+1}(C)$ de öyledir, çünkü @eq:drvf-long dizisinde $R^jF(Z^{i+1}(C))$, $R^jF(C^i) = 0$ ile $R^{j+1}F(Z^i(C)) = 0$ arasındadır. Demek ki bütün $Z^i(C)$'ler $F$-asikliktir ve her $i$ için $0 \to F(Z^i(C)) \to F(C^i) \to F(Z^{i+1}(C)) \to 0$ tamdır. Demek ki $F(C^i) \to F(C^{i+1})$'in çekirdeği $F(Z^i(C))$'dir ve bu, $F(C^{i-1})$'in görüntüsüdür.
:::

::: theorem thm:drvf-acyclic (Asiklik çözülümler türetilmiş funktörleri hesaplar) {lean="none: the proof is long and is left to a later pass"}
$F$ soldan tam olsun ve $\mathcal{A}$'da yeterince injektif nesne bulunsun. $A \to Q$, $A$'nın $F$-asiklik nesnelerle bir çözülümü olsun; yani $i < 0$ için $Q^i = 0$ olan ve bütün $Q^i$'leri $F$-asiklik olan bir kuazi izomorfizma olsun. $A \to I$ bir injektif çözülüm olsun. $1_A$'nın her $\varphi\colon Q \to I$ kaldırması, her $i$ için $H^i(F(Q)) \cong H^i(F(I)) = R^iF(A)$ izomorfizmalarını indükler ve bunlar $\varphi$'ye bağlı değildir.
:::

::: proof
@thm:resl-comparison gereğince kaldırma vardır ve homotopi farkıyla biriciktir. İki kompleksin de kohomolojisi $0$ derecesinde $A$, başka yerde $0$'dır, dolayısıyla $\varphi$ bir kuazi izomorfizmadır. @cor:lexh-cone-qis gereğince konisi asikliktir. Koni alttan sınırlıdır ve $Q^{i+1} \oplus I^i$ terimleri $F$-asikliktir. @lem:drvf-acyclic-complex gereğince $F(\operatorname{cone}(\varphi))$ asikliktir. $F$ toplamsal olduğundan bu kompleks $\operatorname{cone}(F(\varphi))$'dir. Demek ki $F(\varphi)$ bir kuazi izomorfizmadır.
:::

İzomorfizmalar doğaldır. Asiklik çözülümlerin bir $Q \to Q'$ morfizmasına kaldırılan bir $A \to A'$ morfizması değişmeli bir kare verir, çünkü $H^i(F(I'))$'ye giden iki yol da homotop $Q \to I'$ morfizmalarından gelir.

::: example ex:drvf-acyclic (Mertebesi iki olan grup için bir çözülüm)
@ex:drvf-c2 örneğindeki $E(M)$ modülleri değişmezler için asikliktir. $A \to E(A)$, $a \mapsto (a, sa)$ monosunun koçekirdeği $A'$'dır; bu, $s$'nin yerine $-s$ konmuş $A$ grubudur: $(x, y)$'yi $y - sx$'e gönderin. Demek ki $A \to E(A) \to E(A') \to E(A) \to \cdots$ asiklik bir çözülümdür. $E(M)$'nin değişmezleri $(z, z)$ ikilileridir ve $M$'nin bir kopyasını oluştururlar. Demek ki $R^i$'yi hesaplayan kompleksin, @eq:drvf-c2-complex içindeki gibi, her derecesinde $A$ grubu vardır.
:::

## İki yandan tam bir funktörle bileşke

::: proposition prop:drvf-exact-composite (İki yandan tam bir funktörle bileşke) {lean="none: the proof is long and is left to a later pass"}
$F\colon \mathcal{A} \to \mathcal{B}$ soldan tam olsun ve $\mathcal{A}$'da yeterince injektif nesne bulunsun.

1. $E\colon \mathcal{B} \to \mathcal{C}$ iki yandan tam ise her $i$ için $R^i(EF) \cong E(R^iF)$'dir.
2. $\mathcal{A}'$'da yeterince injektif nesne bulunsun; $E\colon \mathcal{A}' \to \mathcal{A}$ iki yandan tam olsun ve injektif nesneleri $F$-asiklik nesnelere göndersin. O zaman her $i$ için $R^i(FE) \cong (R^iF)E$'dir.

İkisi de delta funktörlerinin izomorfizmasıdır ve $0$ derecesinde birim dönüşümdür.
:::

::: proof
İki yandan tam bir funktör uzun tam dizileri ve kısa tam dizileri korur. Demek ki $E(R^iF)$ ve $(R^iF)E$, $0$ derecesinde $EF$ ve $FE$ olan delta funktörleridir. $i > 0$ için injektif nesneler üzerinde $0$'dırlar; ikinci durumda bu, varsayımdan gelir. Demek ki silinebilirdirler ve @cor:drvf-universal uygulanır.
:::

2\. madde için alışılmış araç @prop:resl-adjoint önermesidir: iki yandan tam bir sol eşleniği olan bir $E$ funktörü injektif nesneleri korur. Funktörlerden hiçbiri iki yandan tam değilse $F$, $E$ ve $FE$'nin türetilmiş funktörleri arasındaki ilişkiyi bir spektral dizi verir; bu, Bölüm 10'un konusudur.

::: check chk:drvf-acyclic
1. Hangi değişmeli gruplar $F(M) = \{m : 2m = 0\}$ için asikliktir? İnjektif olmayan birini verin.
2. Aynı $F$ için $R^iF(\mathbb{Z})$'yi hesaplamak üzere $0 \to \mathbb{Z} \to \mathbb{Z}[1/2] \to \mathbb{Z}[1/2]/\mathbb{Z} \to 0$ dizisini kullanın.
3. @lem:drvf-acyclic-complex içinde $C$ neden alttan sınırlı olmalıdır? (@prop:chcx-not-contractible önermesine bakın.)
:::

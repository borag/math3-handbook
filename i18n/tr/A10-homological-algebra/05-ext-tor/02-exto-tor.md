---
title: "Tor"
source: content/A10-homological-algebra/05-ext-tor/02-exto-tor.md
source_hash: "fd421853"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tensör çarpımının türetilmiş funktörleri

Bu bölümde $R$ bir halkadır ve başka bir şey söylenmediğinde modül, sol modül demektir. Bir $M$ sağ modülü için, sol modüllerden değişmeli gruplara giden $M \otimes_R -$ funktörü sağdan tamdır (@thm:tnsm-right-exact) ve yeterince projektif modül vardır.

::: definition def:exto-tor (Tor funktörü)
$M$ bir sağ $R$-modülü, $N$ bir sol $R$-modülü olsun. $i$ dereceli **Tor funktörü** (Tor functor), $M \otimes_R -$'nin sol türetilmiş funktörüdür:
$$ \operatorname{Tor}_i^R(M, N) = L_i(M \otimes_R -)(N) = H_i(M \otimes_R Q) , $$ {#eq:exto-tor}
burada $Q \to N$ bir projektif çözülümdür.
:::

::: lean def:exto-tor
:::

Demek ki $\operatorname{Tor}_0^R(M, N) \cong M \otimes_R N$'dir. Bir $0 \to N' \to N \to N'' \to 0$ kısa tam dizisi
$$ \cdots \to \operatorname{Tor}_1^R(M, N) \to \operatorname{Tor}_1^R(M, N'') \xrightarrow{\ \delta\ } M \otimes_R N' \to M \otimes_R N \to M \otimes_R N'' \to 0 , $$ {#eq:exto-tor-long}
uzun tam dizisini verir; bunu @thm:drvf-long-exact teoreminin duali söyler. Bir $M \to M'$ homomorfizması $M \otimes_R Q \to M' \otimes_R Q$ verir, dolayısıyla $\operatorname{Tor}_i^R$ iki değişkenin de funktörüdür.

İkinci bir uzun tam dizi daha vardır. $0 \to M' \to M \to M'' \to 0$ tam olsun. Her $Q_n$ projektiftir, dolayısıyla düzdür (@prop:injf-projective-flat). Demek ki $0 \to M' \otimes_R Q \to M \otimes_R Q \to M'' \otimes_R Q \to 0$, komplekslerin bir tam dizisidir ve @thm:lexh-long-exact şunu verir:
$$ \cdots \to \operatorname{Tor}_1^R(M, N) \to \operatorname{Tor}_1^R(M'', N) \xrightarrow{\ \delta\ } M' \otimes_R N \to M \otimes_R N \to M'' \otimes_R N \to 0 . $$ {#eq:exto-tor-long-first}

## Denge

$M$'nin çözülümünü de alabilirdik. Sıradaki teorem sonucun aynı olduğunu ve düz modüllerin yettiğini söyler. $N$'nin bir *düz çözülümü*, $n < 0$ için $Q_n = 0$ olan, düz modüllerden oluşan bir $Q$ kompleksi ve bir $Q \to N$ kuazi izomorfizmasıdır. Her bir değişkende türetilebilen ve ikisinde de aynı sonucu veren iki değişkenli bir funktör, bir **dengeli çift değişkenli funktör**dür (balanced bifunctor).

::: theorem thm:exto-tor-balance (Tor'un dengesi) {lean="none: Mathlib has Tor by a projective resolution of either variable, but not the balance of the two ways in this form"}
$P \to M$, $M$ sağ modülünün bir düz çözülümü, $Q \to N$ de $N$ sol modülünün bir düz çözülümü olsun. O zaman
$$ P \otimes_R N \leftarrow P \otimes_R Q \to M \otimes_R Q $$ {#eq:exto-tor-balance}
morfizmaları kuazi izomorfizmalardır. Demek ki bütün $i$ için $\operatorname{Tor}_i^R(M, N) \cong H_i(P \otimes_R N) \cong H_i(M \otimes_R Q)$'dur. Sabit tutulan bir $P$ için birinci izomorfizma $N$'de doğaldır, sabit tutulan bir $Q$ için ise bileşke $M$'de doğaldır. Bir homomorfizmanın çözülümlere bir kaldırması da değişmeli bir kare verir.
:::

::: proof
$P \otimes_R Q$ kompleksi, $P_p \otimes_R Q_q$ çift kompleksinin toplam kompleksidir; $M \otimes_R Q$ ise bir tek sütunu olan bir çift kompleksin toplam kompleksidir. $q$'yu sabit tutun. $Q_q$ düz olduğundan $- \otimes_R Q_q$ iki yandan tam bir funktördür, dolayısıyla $P \otimes_R Q_q \to M \otimes_R Q_q$ bir kuazi izomorfizmadır (@prop:chcx-exact-functors). Bu, her satırda geçerlidir.

Bütün terimler $\leq 0$ derecelerindedir. Çift kompleksleri değişmeli grupların karşıt kategorisinde okuyun. Orada $\geq 0$ derecelerinde bulunurlar ve toplam kompleksin işaretleri aynıdır, çünkü $(-1)^{-p} = (-1)^p$'dir. Demek ki @cor:chcx-rows-qis uygulanır ve $P \otimes_R Q \to M \otimes_R Q$ bir kuazi izomorfizmadır. Aynı biçimde, sütunlarla, $P \otimes_R Q \to P \otimes_R N$ de öyledir, çünkü her $P_p$ düzdür.

$Q$ bir projektif çözülümse $H_i(M \otimes_R Q)$, tanım gereği $\operatorname{Tor}_i^R(M, N)$'dir. Demek ki her düz $P$ için $H_i(P \otimes_R N) \cong \operatorname{Tor}_i^R(M, N)$'dir. Bu $P$ sabit tutulursa birinci önerme, her düz $Q$ için iddiayı verir. Projektif çözülümler için her homomorfizmanın bir kaldırması vardır (@thm:resl-comparison). @eq:exto-tor-balance içindeki morfizmalar, $M$ ve $N$'nin homomorfizmalarının kaldırmalarıyla değişmelidir ve bu, son iddiaları verir.
:::

@fig:exto-balance içindeki resimde yürüyüş bir merdivendir. $i = 1$ için $P_1 \otimes N$'de bir çevrim alın. Onu $P_1 \otimes Q_0$'a kaldırın, $P_0 \otimes Q_0$'a gönderin, sonucu $P_0 \otimes Q_1$'e kaldırın ve $M \otimes Q_1$'e gönderin.

::: figure fig:exto-balance {fig=a10-exto-balance width=0.95}
$P_p \otimes_R Q_q$ çift kompleksi ve onun iki kenarı $P_p \otimes_R N$ ile $M \otimes_R Q_q$. Kenarları eklediğimizde satırlar ve sütunlar tamdır. Demek ki bir sınıf, bir köşegen boyunca bir kenardan ötekine yürüyebilir.
:::

$R$ değişmeliyse bütün $\operatorname{Tor}_i^R(M, N)$ grupları $R$-modülleridir ve çarpanların yer değiştirmesi $\operatorname{Tor}_i^R(M, N) \cong \operatorname{Tor}_i^R(N, M)$ verir.

## Düzlük testi

::: theorem thm:exto-flat (Tor ile düzlük) {lean="none: this library has not stated the conditions with Tor yet"}
Bir $N$ sol $R$-modülü için aşağıdakiler denktir.

1. $N$ düzdür.
2. Bütün $M$ sağ modülleri ve bütün $i > 0$ için $\operatorname{Tor}_i^R(M, N) = 0$'dır.
3. $R$'nin her sonlu üreteçli $I$ sağ ideali için $\operatorname{Tor}_1^R(R/I, N) = 0$'dır.
4. Her sonlu üreteçli $I$ sağ ideali için $I \otimes_R N \to N$, $r \otimes n \mapsto rn$ dönüşümü birebirdir.
:::

::: proof
*1'den 2 çıkar.* $0$ derecesindeki $N$ modülü, kendisinin bir düz çözülümüdür. @thm:exto-tor-balance teoremini kullanın.

*2'den 3 çıkar*, çünkü 3 özel bir durumdur. *3 ile 4 denktir*; bunu $0 \to I \to R \to R/I \to 0$ için @eq:exto-tor-long-first verir, çünkü $\operatorname{Tor}_1^R(R, N) = 0$ ve $R \otimes_R N = N$'dir.

*4'ten 1 çıkar.* Önce $I$ herhangi bir sağ ideal olsun ve $\sum_j a_j \otimes n_j$, $N$'de $0$'a gitsin. $I_0$, sonlu sayıdaki $a_j$'lerin ürettiği ideal olsun. $I_0 \otimes_R N$'de aynı toplam $N$'de $0$'a gider, dolayısıyla orada $0$'dır ve bu yüzden $I \otimes_R N$'de de $0$'dır. Demek ki $I \otimes_R N \to N$, her $I$ sağ ideali için birebirdir.

$N^+ = \operatorname{Hom}_{\mathbb{Z}}(N, \mathbb{Q}/\mathbb{Z})$, [[character-module|karakter modülü]] olsun; bu bir sağ $R$-modülüdür. @thm:chcx-adjunction teoreminin 1. maddesindeki eşleniklik gereğince $\operatorname{Hom}_R(A, N^+) \cong (A \otimes_R N)^+$'dır ve bu, $A$ sağ modülünde doğaldır. Demek ki $\operatorname{Hom}_R(R, N^+) \to \operatorname{Hom}_R(I, N^+)$ kısıtlaması, $I \otimes_R N \to N$'nin dualidir. Bu dönüşüm birebirdir, dolayısıyla duali örtendir (@prop:injf-character). Baer ölçütü (@thm:injf-baer) gereğince $N^+$ injektif bir sağ modüldür.

Şimdi $A \to B$, sağ modüllerin birebir bir dönüşümü olsun. O zaman $\operatorname{Hom}_R(B, N^+) \to \operatorname{Hom}_R(A, N^+)$ örtendir. Bu, $A \otimes_R N \to B \otimes_R N$'nin dualidir, dolayısıyla @prop:injf-character gereğince bu dönüşüm birebirdir. Demek ki $N$ düzdür.
:::

A6'da, değişmeli bir halka üzerinde karakter modülleriyle yapılan test vardır (@prop:injf-lambek). Burada $R$ herhangi bir halkadır.

## Tam sayılar üzerinde ve Z/4 üzerinde Tor

::: proposition prop:exto-tor-z (Değişmeli grupların Tor'u) {lean="none: the proof is long and is left to a later pass"}
$A$ ve $B$ değişmeli gruplar olsun.

1. $i \geq 2$ için $\operatorname{Tor}_i^{\mathbb{Z}}(A, B) = 0$'dır.
2. $n \geq 1$ için $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/n, B) \cong {}_nB$'dir ve $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z}, B)$, $B$'nin burulma alt grubuna izomorftur.
3. $\operatorname{Tor}_1^{\mathbb{Z}}(A, B)$ bir burulma grubudur ve $A$ ya da $B$ burulmasızsa $0$'dır.
:::

::: proof
$F \to B$, $F$ serbest olmak üzere örten olsun ve $K$ onun çekirdeği olsun. $K$ grubu burulmasızdır, dolayısıyla düzdür (@thm:injf-flat-torsion-free). Demek ki $K \to F$, $B$'nin bir düz çözülümüdür; bu, madde 1'i verir ve $\operatorname{Tor}_1(A, B)$, $A \otimes K \to A \otimes F$'nin çekirdeğidir.

Madde 2 için $\mathbb{Z}/n$'nin $\mathbb{Z} \xrightarrow{n} \mathbb{Z}$ çözülümünü $B$ ile tensör çarpımına sokun. $n$'nin $B$ üzerindeki çekirdeği ${}_nB$'dir. $0 \to \mathbb{Z} \to \mathbb{Q} \to \mathbb{Q}/\mathbb{Z} \to 0$ dizisi ve $\operatorname{Tor}_1(\mathbb{Q}, B) = 0$ eşitliği, $\operatorname{Tor}_1(\mathbb{Q}/\mathbb{Z}, B)$'nin $B \to \mathbb{Q} \otimes B$'nin çekirdeği olduğunu gösterir. @thm:injf-localization-tensor gereğince bu, bir $n \neq 0$ için $nb = 0$ olan $b$'lerin kümesidir.

Madde 3 için: burulmasız gruplar düzdür, dolayısıyla @thm:exto-flat ve denge ikinci iddiayı verir. $\mathbb{Q} \otimes -$ funktörü iki yandan tamdır, dolayısıyla $\mathbb{Q} \otimes \operatorname{Tor}_1(A, B)$, $(\mathbb{Q} \otimes A) \otimes K \to (\mathbb{Q} \otimes A) \otimes F$'nin çekirdeğidir. $\mathbb{Q} \otimes A$ grubu düzdür, dolayısıyla bu çekirdek $\operatorname{Tor}_1(\mathbb{Q} \otimes A, B) = 0$'dır. Demek ki $\operatorname{Tor}_1(A, B)$'nin her elemanını sıfırdan farklı bir tam sayı sıfırlar.
:::

Tor adı burulma (torsion) sözcüğünden gelir. @sec:exto-opening kısmında $6$'nın $\mathbb{Z}/4$ üzerindeki çekirdeği $\operatorname{Tor}_1(\mathbb{Z}/6, \mathbb{Z}/4)$'tür ve $\gcd(6, 4) = 2$ elemanı vardır.

::: example ex:exto-tor-z4 (Hiç bitmeyen bir Tor)
$R = \mathbb{Z}/4$ olsun. $\cdots \xrightarrow{2} R \xrightarrow{2} R \xrightarrow{2} R$ kompleksi, $\mathbb{Z}/2$'nin bir serbest çözülümüdür. Onu $\mathbb{Z}/2$ ile tensör çarpımına sokun. Bütün dönüşümler $0$ olur, dolayısıyla
$$ \operatorname{Tor}_i^{\mathbb{Z}/4}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2 \qquad \text{şu değerlerin her biri için: } i \geq 0 . $$
$\mathbb{Z}$ üzerinde gruplar $i = 0, 1$ için $\mathbb{Z}/2$, $i \geq 2$ için $0$'dır. Demek ki üstteki $R$ indisi önemlidir.
:::

::: check chk:exto-tor
1. $\operatorname{Tor}_1^{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/8 \oplus \mathbb{Z})$'yi bulun.
2. $I$, $R$'nin bir sağ ideali, $J$ de bir sol ideali olsun. $\operatorname{Tor}_1^R(R/I, R/J) \cong (I \cap J)/IJ$ olduğunu gösterin.
3. $M$ düz olduğunda $i > 0$ için $\operatorname{Tor}_i^R(M, N) = 0$ olması neden doğrudur?
:::

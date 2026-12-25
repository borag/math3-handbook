---
title: "Türetilmiş funktörler"
source: content/A10-homological-algebra/04-derived-functors/02-drvf-derived.md
source_hash: "c78d71e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarif

$F\colon \mathcal{A} \to \mathcal{B}$, Abel kategorileri arasında bir toplamsal funktör olsun. $\mathcal{A}$'da [[enough-injectives|yeterince injektif nesne]] bulunduğunu varsayın. Bir $A \to I$ injektif çözülümü $A$'nın yerine bir kompleks koyar ve hiçbir şey yitirmez: $A \to I$ bir kuazi izomorfizmadır. Ama $F$'nin bunu koruması gerekmez. $F(I)$'nın kohomolojisi, $F$'nin ne yaptığını ölçer.

::: definition def:drvf-right (Sağ türetilmiş funktör)
$\mathcal{A}$'nın her $A$ nesnesi için bir $A \to I$ injektif çözülümü seçin. $F$'nin $i$ dereceli sağ **türetilmiş funktör**ünün (right derived functor) değeri şudur:
$$ R^iF(A) = H^i(F(I)) , $$ {#eq:drvf-right}
ve bu funktör $a\colon A \to A'$ morfizmasını $H^i(F(\tilde a))$'ya gönderir; burada $\tilde a\colon I \to I'$, $a$'nın seçilen çözülümlere bir kaldırmasıdır.
:::

::: lean def:drvf-right
:::

Demek ki ilk adım $A$'yı unutmak ve $I^0 \to I^1 \to I^2 \to \cdots$ kompleksini tutmaktır. @fig:drvf-recipe içindeki resim üç adımı gösterir.

::: figure fig:drvf-recipe {fig=a10-drvf-recipe width=0.95}
$F(M) = \{m \in M : 2m = 0\}$ ve $M = \mathbb{Z}$ için tarif. Üstte: $\mathbb{Z}$'nin $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ injektif çözülümü. Ortada: $F$, her terimde $2m = 0$ olan $m$ elemanlarını tutar. Altta: sonucun kohomolojisi $0$ derecesinde $0$, $1$ derecesinde $\mathbb{Z}/2$'dir.
:::

::: definition def:drvf-left (Sol türetilmiş funktör)
$\mathcal{A}$'da yeterince projektif nesne bulunsun. $F$'nin $i$ dereceli sol **türetilmiş funktör**ünün (left derived functor) değeri, $P \to A$ seçilen bir projektif çözülüm olmak üzere $L_iF(A) = H_i(F(P))$'dir; bu funktör $a$'yı, bir $\tilde a\colon P \to P'$ kaldırması için $H_i(F(\tilde a))$'ya gönderir.
:::

::: lean def:drvf-left
:::

Bu, ilk tanımın karşıt kategorilerdeki hâlidir, dolayısıyla aşağıdaki her teoremin bir duali vardır. $\mathcal{A}$ üzerindeki kontravaryant bir funktör, $\mathcal{A}^{\mathrm{op}}$ üzerindeki bir funktördür. $\mathcal{A}^{\mathrm{op}}$'taki bir injektif çözülüm, $\mathcal{A}$'daki bir projektif çözülümdür. Demek ki $\operatorname{Hom}(-, N)$ gibi soldan tam kontravaryant bir funktörün sağ türetilmiş funktörleri projektif çözülümlerle bulunur.

::: proposition prop:drvf-independent (Çözülümden bağımsızlık) {lean="none: this library has not stated that the derived functors do not depend on the resolution yet"}
$F\colon \mathcal{A} \to \mathcal{B}$ toplamsal olsun ve $\mathcal{A}$'da yeterince injektif nesne bulunsun.

1. $R^iF$ iyi tanımlı bir toplamsal funktördür. Çözülümlerin başka bir seçimi, $1_A$ birim morfizmalarının kaldırmalarından gelen izomorfizmalarla, izomorf bir funktör verir.
2. $i < 0$ için $R^iF = 0$'dır. $F$ soldan tam ise $R^0F \cong F$'dir.
3. $A$ injektif ise her $i > 0$ için $R^iF(A) = 0$'dır.
4. Bir $F \to G$ doğal dönüşümü, $R^iF \to R^iG$ doğal dönüşümlerini indükler.
:::

::: proof
@thm:resl-comparison gereğince bir $a\colon A \to A'$ morfizmasının bir $\tilde a\colon I \to I'$ kaldırması vardır ve herhangi iki kaldırma homotoptur. @prop:chcx-additive-homotopy gereğince $F$ homotopiyi korur ve @prop:chcx-homotopy-cohomology gereğince kohomoloji üzerindeki dönüşüm kaldırmaya bağlı değildir. Kaldırmaların bileşkeleri ve toplamları, bileşkelerin ve toplamların kaldırmalarıdır. Demek ki $R^iF$ bir toplamsal funktördür. $A$'nın iki $I$ ve $J$ çözülümü için $1_A$'nın bir $I \to J$ kaldırması bir homotopi denkliğidir (@cor:resl-unique). Demek ki bu kaldırma, kaldırmaya bağlı olmayan bir $H^i(F(I)) \cong H^i(F(J))$ izomorfizması verir. Bu izomorfizma doğaldır, çünkü $a$'nın karesinin çevresindeki iki yol da $a$'nın kaldırmalarından gelir.

2\. madde için $0 \to A \to I^0 \to I^1$ tamdır. $F$ soldan tam ise $0 \to F(A) \to F(I^0) \to F(I^1)$ tamdır, dolayısıyla $F(A) \cong H^0(F(I))$'dır. 3\. madde için $0$ derecesindeki $I = A$ çözülümünü alın. 4\. madde için $F(I^n) \to G(I^n)$ dönüşümleri bir kompleks morfizması oluşturur ve $F(\tilde a)$ ile $G(\tilde a)$ ile değişmelidir.
:::

## Uzun tam dizi

::: theorem thm:drvf-long-exact (Türetilmiş funktörlerin uzun tam dizisi) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{A}$'da yeterince injektif nesne bulunsun, $F\colon \mathcal{A} \to \mathcal{B}$ soldan tam olsun ve $0 \to A \to B \to C \to 0$, $\mathcal{A}$'da tam olsun. Şöyle bir uzun tam dizi vardır:
$$ 0 \to F(A) \to F(B) \to F(C) \xrightarrow{\ \delta\ } R^1F(A) \to R^1F(B) \to R^1F(C) \xrightarrow{\ \delta\ } R^2F(A) \to \cdots . $$ {#eq:drvf-long}
Bu dizi doğaldır: kısa tam dizilerin bir morfizması uzun tam dizilerin bir morfizmasını verir ve $\delta$'lı kareler değişmelidir.
:::

::: proof
*Tamlık.* @thm:resl-horseshoe gereğince $A$, $B$, $C$'nin $I$, $J$, $K$ injektif çözülümleri ve verilen diziyi genişleten bir $0 \to I \to J \to K \to 0$ kompleks tam dizisi vardır. $I^n$ injektif olduğundan her $0 \to I^n \to J^n \to K^n \to 0$ parçalanır. Bir toplamsal funktör parçalanan tam dizileri korur. Demek ki $0 \to F(I) \to F(J) \to F(K) \to 0$ komplekslerin bir tam dizisidir ve @thm:lexh-long-exact, @eq:drvf-long dizisini verir. $0$ derecesinde $R^0F \cong F$'yi kullanın.

*Doğallık.* $(a, b, c)$, aynı türden $I'$, $J'$, $K'$ çözülümleri olan ikinci bir $0 \to A' \to B' \to C' \to 0$ dizisine giden bir morfizma olsun. $\tilde a\colon I \to I'$, $a$'nın bir kaldırması olsun. $b$'nin, $I$ üzerine kısıtlaması $\tilde a$ olan bir $\tilde b\colon J \to J'$ kaldırmasını kuruyoruz. $Q$, $I^0$ ile $B$'nin $A$ altındaki ileri itmesi olsun. $Q \to J^0$'ın mono olduğunu gösteriyoruz. $I^0 \oplus B \to Q$ epi olduğundan $Q$'ya giden bir morfizma, bir örtüden sonra, $I^0$'a giden bir $x$ ile $B$'ye giden bir $y$'nin farkıdır. $x$ ile $y$'nin $J^0$'daki görüntülerinin aynı olduğunu varsayın. O zaman $y$, $K^0$'da $0$'a gider; $C \to K^0$ mono olduğundan $C$'de de $0$'a gider. Demek ki $y$, $A$'ya giden bir $z$'den gelir ve $x$, $z$'nin görüntüsüdür. Demek ki fark $Q$'da $0$'dır. $I^0 \to I'^0 \to J'^0$ ve $B \to B' \to J'^0$ morfizmaları $A$ üzerinde uyuşur, dolayısıyla $Q \to J'^0$'ı tanımlarlar. $J'^0$ injektif olduğundan bu, $\tilde b^0\colon J^0 \to J'^0$'a genişler.

@lem:chcx-three-by-three gereğince koçekirdekler bir $0 \to I^0/A \to J^0/B \to K^0/C \to 0$ tam dizisi oluşturur. Terimlerinin çözülümleri, $0$ derecesindeki terimleri atılmış $I$, $J$, $K$'dir. $\tilde a^0$ ve $\tilde b^0$ morfizmaları bu diziden ikinci dizininkine bir morfizma indükler. Demek ki adımı yineleyebiliriz ve $\tilde b$'yi derece derece elde ederiz. O zaman $\tilde b$, bölüm kompleksleri üzerinde $\tilde c\colon K \to K'$ morfizmasını indükler ve $\tilde c$, $c$'yi kaldırır. $F$'yi, komplekslerin kısa tam dizilerinin $(\tilde a, \tilde b, \tilde c)$ morfizmasına uygularız ve @prop:lexh-natural önermesini kullanırız. Bir dizinin birim morfizması için, $I$, $J$, $K$'nin iki seçimiyle, bu aynı zamanda $\delta$'nın seçime bağlı olmadığını gösterir.
:::

Dizi @fig:drvf-long içinde çizilmiştir. Duali şunu söyler. $F$ sağdan tam olsun ve $\mathcal{A}$'da yeterince projektif nesne bulunsun. O zaman $L_0F \cong F$'dir, $i > 0$ için $L_iF$ projektif nesneler üzerinde $0$'dır ve şöyle bir doğal uzun tam dizi vardır:
$$ \cdots \to L_1F(B) \to L_1F(C) \xrightarrow{\ \delta\ } F(A) \to F(B) \to F(C) \to 0 . $$ {#eq:drvf-long-left}

::: figure fig:drvf-long {fig=a10-drvf-long width=0.95}
Bir merdiven olarak uzun tam dizi. Her satır bir derecedir. $\delta$ bağlantı morfizması bir satırın sağ ucundan çıkar ve sıradaki satırın sol ucuna girer. İlk satır $0$ ile başlar, çünkü $F$ soldan tamdır.
:::

Türetilmiş funktörler tamlığı ölçer: soldan tam bir $F$, ancak ve ancak $R^1F = 0$ ise iki yandan tamdır. Yönlerden biri @eq:drvf-long dizisidir. Öteki yön için $F$ iki yandan tam olsun. O zaman $F(I)$, $F(A)$'nın bir çözülümüdür, dolayısıyla $i > 0$ olan bütün $R^iF$'ler $0$'dır.

::: example ex:drvf-two-torsion (Mertebesi iki olan elemanlar)
Değişmeli gruplar üzerinde $F(M) = \{m \in M : 2m = 0\}$ olsun. $M$'yi bir $I$ injektif grubunun içine gömün. $I/M$ bölüm grubu bölünebilirdir, dolayısıyla injektiftir ve $I \to I/M$, $M$'nin bir injektif çözülümüdür. Demek ki $i \geq 2$ için $R^iF = 0$'dır ve $R^1F(M)$, $F(I) \to F(I/M)$'nin koçekirdeğidir. $2$ ile çarpma, $0 \to M \to I \to I/M \to 0$'dan kendisine bir morfizmadır. Yılan lemması (@thm:chcx-snake) şu tam diziyi verir:
$$ F(I) \to F(I/M) \to M/2M \to I/2I = 0 . $$
Demek ki $R^1F(M) \cong M/2M$'dir. $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi şunu verir:
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\ \delta\ } \mathbb{Z}/2 \xrightarrow{\ 0\ } \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0 , $$
burada $\delta$ ve son dönüşüm izomorfizmadır.
:::

::: check chk:drvf-derived
1. Bölünebilir bir $M$ grubu ve @ex:drvf-two-torsion örneğindeki $F$ funktörü için neden $R^1F(M) = 0$'dır?
2. Değişmeli gruplar üzerinde $G(M) = M/2M$ olsun. $L_1G$'yi ve $i \geq 2$ için $L_iG$'yi bulun. (Serbest bir Abel grubunun her alt grubu serbesttir.)
3. $F$ soldan tam ve $R^1F(A) = 0$ olsun. Bu, $A$ ile başlayan her kısa tam dizi hakkında ne söyler?
:::

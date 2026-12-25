---
title: Birim
source: content/F14-monoidal-categories/01-monoidal-categories/03-mnct-unit.md
source_hash: "a9d06566"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vektör uzayları için $\lambda_K$ ve $\rho_K$'nin her ikisi de $K \otimes K \to K$, $c \otimes d \mapsto cd$ dönüşümüdür. Kümeler için $(1 \times A) \times B$'den $A \times B$'ye iki yol vardır. Noktayı hemen kaldırırız ya da önce parantezleri kaydırırız:
$$ ((\ast, a), b) \mapsto (a, b) , \qquad ((\ast, a), b) \mapsto (\ast, (a, b)) \mapsto (a, b) . $$
Sonuçlar aynıdır. Monoidal kategori tanımında bu iki olgunun hiçbiri hakkında bir aksiyom yoktur. Bir aksiyom eklememiz gerekir mi, yoksa bu kendiliğinden çıkar mı?

## Birim hiçbir şeyi unutmaz

Bir denklemi ispatlamak için onu $I$ ile çarpacağız ve sonunda bu çarpanı kaldıracağız.

::: lemma lem:mnct-cancel (Birimin sadeleştirilmesi)
$f, g \colon A \to B$ bir monoidal kategorinin morfizmaları olsun.

1. $1_I \otimes f = 1_I \otimes g$ ise $f = g$ olur.
2. $f \otimes 1_I = g \otimes 1_I$ ise $f = g$ olur.

Dolayısıyla $I \otimes -$ ve $- \otimes I$ funktörleri sadıktır.
:::

::: proof
$\lambda$'nın doğallığı $f \circ \lambda_A = \lambda_B \circ (1_I \otimes f)$ olduğunu söyler. $\lambda_A$ bir izomorfizma olduğundan $f = \lambda_B \circ (1_I \otimes f) \circ \lambda_A^{-1}$ olur. Dolayısıyla $1_I \otimes f$, $f$'yi belirler. Madde 2 için aynı biçimde $\rho$'yu kullanın.
:::

$I$'nın yerinde bir $X$ nesnesi varsa bu yanlıştır. $K$-uzayları kategorisinde $X = 0$ alın. O zaman bütün $f$'ler için $1_X \otimes f = 0$ olur.

## Kelly teoremi

::: theorem thm:mnct-kelly (Birim üzerine Kelly teoremi)
$A$ ve $B$ bir monoidal kategorinin nesneleri olsun. O zaman şunlar geçerlidir:
$$ \lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B , $$ {#eq:mnct-kelly-left}
$$ \rho_{A \otimes B} = (1_A \otimes \rho_B) \circ \alpha_{A, B, I} , $$ {#eq:mnct-kelly-right}
$$ \lambda_I = \rho_I . $$ {#eq:mnct-kelly-unit}
:::

Üçgen, ortadan bir birim kaldırır; @eq:mnct-kelly-left ise sol uçtan bir birim kaldırır. Bu yüzden birimi ortaya getiririz: @fig:mnct-kelly ile gösterildiği gibi, soldan bir $X$ nesnesiyle daha çarparız ve $X, I, A, B$ için beşgeni kullanırız. Sonra $X = I$ alır ve sadeleştiririz.

::: figure fig:mnct-kelly {fig=f14-mnct-kelly width=0.95}
Kelly teoreminin birinci denkleminin ispatı. Dıştaki oklar $X$, $I$, $A$ ve $B$ için beşgeni oluşturur; burada $X \otimes A$ yerine $XA$ yazılmıştır. İçerideki iki nesnede birim yoktur. “üçgen” ile işaretlenen yüzler üçgen aksiyomu gereğince, “doğ” ile işaretlenenler $\alpha$'nın doğallığı gereğince değişmelidir. Dolayısıyla soru işaretli yüz de değişmelidir. Bu yüz, birinci denklemin $1_X \otimes -$ uygulanmış hâlidir.
:::

::: proof
*Birinci denklem.* $X$ herhangi bir nesne olsun. $X, I, A, B$ için beşgen şudur:
$$ (1_X \otimes \alpha_{I, A, B}) \circ \alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B) = \alpha_{X, I, A \otimes B} \circ \alpha_{X \otimes I, A, B} . $$ {#eq:mnct-kelly-pentagon}
Her iki tarafın $1_X \otimes \lambda_{A \otimes B}$ ile bileşkesini alırız. Sağ tarafta şunu hesaplarız:
$$ \begin{aligned} (1_X \otimes \lambda_{A \otimes B}) \circ \alpha_{X, I, A \otimes B} \circ \alpha_{X \otimes I, A, B} &= (\rho_X \otimes 1_{A \otimes B}) \circ \alpha_{X \otimes I, A, B} \\ &= \alpha_{X, A, B} \circ ((\rho_X \otimes 1_A) \otimes 1_B) \\ &= \alpha_{X, A, B} \circ ((1_X \otimes \lambda_A) \otimes 1_B) \circ (\alpha_{X, I, A} \otimes 1_B) \\ &= (1_X \otimes (\lambda_A \otimes 1_B)) \circ \alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B) . \end{aligned} $$
Birinci adım, $X$ ve $A \otimes B$ için üçgendir. İkinci adım, $1_{A \otimes B} = 1_A \otimes 1_B$ olmak üzere, $\alpha$'nın $\rho_X$, $1_A$ ve $1_B$ için doğallığıdır. Üçüncü adım, $X$ ve $A$ için üçgenin $1_B$ ile çarpılmış hâlidir. Son adım, $\alpha$'nın $1_X$, $\lambda_A$ ve $1_B$ için doğallığıdır.

Yeni denklemin her iki tarafı da artık sağda $\alpha_{X, I \otimes A, B} \circ (\alpha_{X, I, A} \otimes 1_B)$ izomorfizmasıyla biter. Onu sadeleştirir ve şunu elde ederiz:
$$ 1_X \otimes (\lambda_{A \otimes B} \circ \alpha_{I, A, B}) = 1_X \otimes (\lambda_A \otimes 1_B) . $$
Bu, her $X$ için geçerlidir. $X = I$ için @lem:mnct-cancel içindeki madde 1, @eq:mnct-kelly-left eşitliğini verir.

*İkinci denklem.* $A, B, I, X$ için beşgen şudur:
$$ (1_A \otimes \alpha_{B, I, X}) \circ \alpha_{A, B \otimes I, X} \circ (\alpha_{A, B, I} \otimes 1_X) = \alpha_{A, B, I \otimes X} \circ \alpha_{A \otimes B, I, X} . $$
Her iki tarafın $1_A \otimes (1_B \otimes \lambda_X)$ ile bileşkesini alırız. Sağ tarafta $\alpha$'nın doğallığı ile $A \otimes B$ ve $X$ için üçgen şunu verir:
$$ \alpha_{A, B, X} \circ (1_{A \otimes B} \otimes \lambda_X) \circ \alpha_{A \otimes B, I, X} = \alpha_{A, B, X} \circ (\rho_{A \otimes B} \otimes 1_X) . $$
Sol tarafta $B$ ve $X$ için üçgen, ardından $\alpha$'nın doğallığı şunu verir:
$$ (1_A \otimes (\rho_B \otimes 1_X)) \circ \alpha_{A, B \otimes I, X} \circ (\alpha_{A, B, I} \otimes 1_X) = \alpha_{A, B, X} \circ \bigl( ((1_A \otimes \rho_B) \circ \alpha_{A, B, I}) \otimes 1_X \bigr) . $$
Soldaki $\alpha_{A, B, X}$'i sadeleştirir, $X = I$ alır ve @lem:mnct-cancel içindeki madde 2'yi kullanırız. Bu, @eq:mnct-kelly-right eşitliğidir.

*Üçüncü denklem.* $\lambda$'nın $\lambda_I \colon I \otimes I \to I$ morfizması için doğallığı $\lambda_I \circ \lambda_{I \otimes I} = \lambda_I \circ (1_I \otimes \lambda_I)$ olduğunu söyler. $\lambda_I$ bir izomorfizma olduğundan $\lambda_{I \otimes I} = 1_I \otimes \lambda_I$ olur. Şimdi @eq:mnct-kelly-left eşitliğini $A = B = I$ ile, sonra da üçgeni kullanın:
$$ \lambda_I \otimes 1_I = \lambda_{I \otimes I} \circ \alpha_{I, I, I} = (1_I \otimes \lambda_I) \circ \alpha_{I, I, I} = \rho_I \otimes 1_I . $$
@lem:mnct-cancel içindeki madde 2 gereğince $\lambda_I = \rho_I$ olur.
:::

Kelly bunu 1964'te gösterdi [@kelly1964]. Bizim için bu, daha az iş demektir: yeni bir örnekte beşgeni ve üçgeni kontrol etmek gerekir, başka hiçbir şey gerekmez.

*Bir tuzak.* Başka bir $A$ nesnesi için $\lambda_A = \rho_A$ denkleminin anlamı yoktur, çünkü $\lambda_A$ dönüşümü $I \otimes A$'dan, $\rho_A$ ise $A \otimes I$'dan başlar.

## Kaç tane birim vardır?

Bir monoidin yalnız bir etkisiz elemanı vardır, çünkü böyle iki eleman için $e = e e' = e'$ olur. Bir monoidal kategori için aynı argüman bir $I \cong I \otimes I' \cong I'$ izomorfizması verir. Bu türden kaç izomorfizma vardır?

::: proposition prop:mnct-unit-unique (Birim biriciktir)
$\mathcal{C}$, bir $\otimes$ funktörü ve bir $\alpha$ birleştiricisi olan bir kategori olsun. $(I, \lambda, \rho)$ ve $(I', \lambda', \rho')$ üçlülerinin her ikisinin de onu bir monoidal kategori yaptığını varsayalım. O zaman bütün $A$'lar için $\lambda'_A \circ (u \otimes 1_A) = \lambda_A$ koşulunu sağlayan yalnız bir $u \colon I \to I'$ morfizması vardır. Bu morfizma bir izomorfizmadır ve bütün $A$'lar için $\rho'_A \circ (1_A \otimes u) = \rho_A$ koşulunu da sağlar.
:::

::: proof
*Biriciklik.* $A = I$ için koşul $u \otimes 1_I = \lambda_I'^{-1} \circ \lambda_I$ olduğunu söyler. @lem:mnct-cancel gereğince böyle en çok bir $u$ vardır.

*Varlık.* $u = \lambda_{I'} \circ \rho_I'^{-1} \colon I \to I \otimes I' \to I'$ olsun. Bu bir izomorfizmadır. $u$ üzerindeki koşul, $(I \otimes I') \otimes A \to A$ dönüşümleri arasındaki bir denklem olan $\lambda'_A \circ (\lambda_{I'} \otimes 1_A) = \lambda_A \circ (\rho'_I \otimes 1_A)$ koşuluna denktir. Bu denklem şu nedenle geçerlidir:
$$ \begin{aligned} \lambda'_A \circ (\lambda_{I'} \otimes 1_A) &= \lambda'_A \circ \lambda_{I' \otimes A} \circ \alpha_{I, I', A} \\ &= \lambda_A \circ (1_I \otimes \lambda'_A) \circ \alpha_{I, I', A} = \lambda_A \circ (\rho'_I \otimes 1_A) . \end{aligned} $$
Adımlar sırasıyla $I$ birimi için @eq:mnct-kelly-left eşitliği, $\lambda$'nın $\lambda'_A$ için doğallığı ve $I'$ birimi için üçgendir.

İkinci koşul, $A \otimes (I \otimes I')$ üzerinde $\rho'_A \circ (1_A \otimes \lambda_{I'}) = \rho_A \circ (1_A \otimes \rho'_I)$ koşuluna denktir. $\alpha_{A, I, I'}$ izomorfizmasıyla bileşke alırız. Sol taraf, $I$ için üçgen gereğince $\rho'_A \circ (\rho_A \otimes 1_{I'})$ olur. Sağ taraf, $I'$ birimi için @eq:mnct-kelly-right gereğince $\rho_A \circ \rho'_{A \otimes I}$ olur. Bunlar, $\rho'$'nun $\rho_A$ için doğallığı gereğince eşittir.
:::

Birçok $K \to K$ izomorfizması olduğu gibi, birçok $I \to I'$ izomorfizması da olabilir. Bunlardan yalnız biri $\lambda$ ile uyumludur.

::: check chk:mnct-unit
1. @eq:mnct-kelly-left eşitliğinin ispatında $\alpha$'nın bir izomorfizma olduğunu nerede kullanıyoruz?
2. Tek elemanlı bir $I' = \{0\}$ kümesi için, @prop:mnct-unit-unique içindeki $I = \{\ast\}$'dan $I'$'ya giden $u$ dönüşümü nedir?
3. $I = K$ alışılmış dönüşümlerle verilsin; $I' = K$ ise $\lambda'(c \otimes v) = 2cv$ ve $\rho'(v \otimes c) = 2cv$ ile verilsin; burada $K$ içinde $2 \neq 0$ olsun. $I'$ için üçgeni kontrol edin ve $u$'yu bulun.
:::

---
title: Sıralama
source: content/G2-classical-geometry/01-hilbert-axioms/03-hax-betweenness.md
source_hash: "96dee203"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci aksiyom grubu bir tanımsız terim daha hakkındadır: bir $B$ noktası $A$ ile $C$ noktalarının arasındadır. Bundan sonra böyle bir bağıntıyla donatılmış bir geliş geometrisinde çalışırız.

::: definition def:hax-betweenness (Sıralama aksiyomları)
Şu dört önermeye **sıralama aksiyomları** (axioms of order) denir.

- B1: $B$, $A$ ile $C$ arasındaysa, $A$, $B$, $C$ birbirinden farklı üç doğrusal noktadır ve $B$ aynı zamanda $C$ ile $A$ arasındadır.
- B2: birbirinden farklı herhangi iki $A$ ve $B$ noktası için, $B$'nin $A$ ile $C$ arasında olduğu bir $C$ noktası vardır.
- B3: bir doğrunun birbirinden farklı üç noktasından tam olarak biri, öbür ikisinin arasındadır.
- B4: Pasch aksiyomu, aşağıda @def:hax-pasch tanımında.
:::

::: lean def:hax-betweenness
:::

B2, bir doğrunun her noktasından öteye devam ettiğini söyler. Bu, Öklid'in ikinci postulatıdır. B3, çember gibi kendi üzerine kapanan bir doğruyu dışarıda bırakır. Böyle bir doğruda üç noktanın her biri, bir anlamda, öbür ikisinin arasındadır.

::: definition def:hax-segment (Doğru parçaları ve ışınlar)
$A \ne B$ olsun. $AB$ [doğru parçası]{.idx}, $A$'yı, $B$'yi ve $A$ ile $B$ arasındaki bütün noktaları içeren kümedir. $A$'dan çıkıp $B$'den geçen [ışın]{.idx}, $AB$ doğrusunun, $A$'nın $P$ ile $B$ arasında olmadığı $P$ noktalarından oluşan kümedir. $A$ noktası bu ışının köşesidir.
:::

::: lean def:hax-segment
:::

Yani $A$'dan çıkıp $B$'den geçen ışın şunları içerir: $A$'yı, $AB$ doğru parçasının noktalarını ve $B$'nin $A$ ile $P$ arasında olduğu $P$ noktalarını. $A$, $B$, $C$ doğrusal olmayan üç nokta olsun. $ABC$ üçgeni, $AB$, $BC$ ve $CA$ doğru parçalarının birleşimidir; bunlar üçgenin kenarlarıdır, $A$, $B$ ve $C$ de köşeleridir.

::: definition def:hax-pasch (Pasch aksiyomu)
Şu B4 önermesine **Pasch aksiyomu** (Pasch's axiom) denir: $ABC$ bir üçgen ve $\ell$, $A$, $B$, $C$ noktalarının hiçbirinden geçmeyen bir doğru olsun. $\ell$ doğrusu $AB$ doğru parçasıyla kesişiyorsa, $AC$ doğru parçasıyla ya da $BC$ doğru parçasıyla da kesişir.
:::

::: lean def:hax-pasch
:::

@fig:hax-pasch içindeki resim aksiyomu gösterir. Bir üçgene bir kenarından giren doğru, ona başka bir kenarından çıkmak zorundadır. Moritz Pasch bu aksiyomu 1882'de ifade etti [@pasch1882]. Öklid onu hiç söz etmeden pek çok kez kullanır.

::: figure fig:hax-pasch {fig=g2-hax-pasch width=0.55}
Pasch aksiyomu. $\ell$ doğrusu $AB$ kenarıyla $D$ noktasında kesişir ve hiçbir köşeden geçmez, bu yüzden öbür iki kenardan biriyle kesişir. Burada $AC$ ile $E$ noktasında kesişir.
:::

::: lemma lem:hax-pasch-two-sides (Bir doğru sıfır ya da iki kenarla kesişir) {lean="none: the proof is long and is left to a later pass"}
$ABC$ bir üçgen ve $\ell$, köşelerinin hiçbirinden geçmeyen bir doğru olsun. O zaman $\ell$ üç kenardan ya hiçbiriyle ya da tam ikisiyle kesişir.
:::

::: proof
Pasch aksiyomu gereğince $\ell$ bir kenarla kesişiyorsa ikinci bir kenarla da kesişir. $\ell$'nin üçüyle birden kesiştiğini varsayalım: $AB$ üzerindeki $D$ noktasında, $BC$ üzerindeki $E$ noktasında ve $CA$ üzerindeki $F$ noktasında. Bu noktalar birbirinden farklıdır. Örneğin $D = E$ olsaydı, bu nokta $AB$ ve $BC$ doğrularının ortak bir noktası olurdu; oysa bu doğrular yalnızca $B$'de kesişir ve $\ell$, $B$'den geçmez. B3 gereğince $D$, $E$, $F$ noktalarından biri öbür ikisinin arasındadır. Köşeleri, $E$ noktası $D$ ile $F$ arasında olacak biçimde yeniden adlandıralım; öbür durumlar aynıdır.

$A$, $D$, $F$ noktaları doğrusal değildir, çünkü $AB$ ve $AC$ doğruları yalnızca $A$'da kesişir. $BC$ doğrusu $A$, $D$, $F$ noktalarının hiçbirinden geçmez ve $DF$ doğru parçasıyla $E$'de kesişir. $ADF$ üçgeni için Pasch aksiyomu gereğince $BC$ doğrusu $AD$ doğru parçasıyla ya da $AF$ doğru parçasıyla kesişir. $BC$ doğrusu $AB$ doğrusuyla yalnızca $B$'de kesiştiği için birinci durumda $B$, $A$ ile $D$ arasındadır. Oysa $D$, $A$ ile $B$ arasındadır ve B3 bunlardan yalnızca birine izin verir. Aynı biçimde ikinci durum $C$'yi $A$ ile $F$ arasına koyar, oysa $F$, $A$ ile $C$ arasındadır. İki durum da imkânsızdır.
:::

## Bir doğrunun iki tarafı

$\ell$ bir doğru olsun. $\ell$ üzerinde olmayan iki $A$ ve $B$ noktası için $A = B$ ise ya da $AB$ doğru parçası $\ell$ ile kesişmiyorsa, bu noktalar $\ell$'nin aynı tarafındadır.

::: theorem thm:hax-plane-separation (Düzlemin ayrılması) {lean="none: the proof is long and is left to a later pass"}
$\ell$ bir doğru olsun. “$\ell$'nin aynı tarafında olmak”, $\ell$ üzerinde olmayan noktalar üzerinde bir denklik bağıntısıdır ve bu bağıntının tam iki sınıfı vardır.
:::

::: definition def:hax-side (Bir doğrunun tarafları)
@thm:hax-plane-separation teoremindeki iki sınıfa $\ell$ için **doğrunun tarafları** (sides of the line) denir. $\ell$ üzerinde olmayan iki nokta farklı sınıflardaysa, yani aralarındaki doğru parçası $\ell$ ile kesişiyorsa, bu noktalar zıt taraflardadır.
:::

::: proof
$A$ ve $B$ aynı taraftayken $A \sim B$ yazalım. Bağıntı, tanımı gereği yansıyan ve simetriktir.

Geçişkenlik. $A$, $B$, $C$ birbirinden farklı olmak üzere $A \sim B$ ve $B \sim C$ olsun; öbür durumlar açıktır. $A$, $B$, $C$ doğrusal değilse ve $\ell$, $AC$ doğru parçasıyla kesişseydi, Pasch aksiyomu gereğince $\ell$, $AB$ ile ya da $BC$ ile kesişirdi. Dolayısıyla $A \sim C$ olur. Şimdi $A$, $B$, $C$ bir $m$ doğrusu üzerinde olsun. $m$ doğrusu $\ell$ değildir, bu yüzden $\ell$ ile en çok bir noktada kesişir ve I2 gereğince $\ell$ üzerinde, $m$ üzerinde olmayan bir $D$ noktası vardır. B2 gereğince $A$'nın $D$ ile $E$ arasında olduğu bir $E$ noktası vardır. $AE$ doğrusu $\ell$ ile yalnızca $D$'de kesişir, bu yüzden $E$, $\ell$ üzerinde değildir. B3 gereğince $D$, $AE$ doğru parçasında değildir, dolayısıyla $A \sim E$ olur. $E$ noktası $m$ üzerinde değildir, çünkü $AE$ doğrusu $m$ değildir ve $m$ ile yalnızca $A$'da kesişir. Şimdi $A$, $B$, $E$ doğrusal değildir, bu yüzden birinci durum, $E \sim A$ ve $A \sim B$'den $E \sim B$ sonucunu verir. Sonra $B$, $C$, $E$ doğrusal değildir ve birinci durum $E \sim C$ sonucunu verir. Son olarak $A \sim E$ ve $E \sim C$, yine birinci durum gereğince $A \sim C$ sonucunu verir.

En az iki sınıf. I3 gereğince $\ell$ üzerinde olmayan bir $A$ noktası vardır. $D$, $\ell$ üzerinde bir nokta olsun; B2 gereğince $D$'nin $A$ ile $E$ arasında olduğu bir $E$ noktası vardır. $AE$ doğrusu $\ell$ ile yalnızca $D$'de kesişir, bu yüzden $E$, $\ell$ üzerinde değildir. $AE$ doğru parçası $\ell$ ile $D$'de kesişir, dolayısıyla $A$ ve $E$ farklı sınıflardadır.

En çok iki sınıf. $A \not\sim B$ ve $B \not\sim C$ olsun; $A \sim C$ olduğunu gösterelim. $A$, $B$, $C$ doğrusal değilse $\ell$, $ABC$ üçgeninin $AB$ ve $BC$ kenarlarıyla kesişir, bu yüzden @lem:hax-pasch-two-sides gereğince $AC$ ile kesişmez. Doğrusal üç nokta durumu @exr:hax-separation-collinear alıştırmasında ele alınır. Böylece $\ell$ üzerinde olmayan bir nokta $A$'nın sınıfında ya da $E$'nin sınıfındadır ve başka sınıf yoktur.
:::

::: lean def:hax-side
:::

## Açılar ve çapraz çubuk teoremi

Köşeleri ortak olan ve aynı doğru üzerinde yer almayan iki ışının birleşimine [açı]{.idx} denir. Doğrusal olmayan üç $A$, $B$, $C$ noktası için $\angle BAC$, $A$'dan çıkıp $B$'den geçen ışınla $A$'dan çıkıp $C$'den geçen ışının birleşimidir. @fig:hax-crossbar içindeki resimdeki gibi iki koşul sağlandığında bir $D$ noktası $\angle BAC$ açısının iç bölgesindedir: $D$ noktası $AB$ doğrusunun $C$ ile aynı tarafında ve $AC$ doğrusunun $B$ ile aynı tarafındadır.

::: theorem thm:hax-crossbar (Çapraz çubuk teoremi) {lean="none: the proof needs plane separation, which this library has not stated yet"}
$D$, $\angle BAC$ açısının iç bölgesindeyse, $A$'dan çıkıp $D$'den geçen ışın $BC$ doğru parçasıyla $B$ ile $C$ arasındaki bir noktada kesişir.
:::

::: figure fig:hax-crossbar {fig=g2-hax-crossbar width=0.55}
Çapraz çubuk teoremi. $D$ noktası $\angle BAC$ açısının taralı iç bölgesindedir ve $A$'dan çıkıp $D$'den geçen ışın, çapraz çubuk olan $BC$ doğru parçasıyla $F$'de kesişir.
:::

Teoremin **çapraz çubuk teoremi** (crossbar theorem) adı resimden gelir: resimde $BC$ doğru parçası açının iki kolu arasına konmuş bir çubuktur. Resim, teoremi ispat gerektirmeyen bir olgu gibi gösterir. İspatı, bir köşesi $A$'nın öbür yanında olan bir üçgen için Pasch aksiyomunu kullanır; bu ispat @exr:hax-crossbar-proof alıştırmasıdır. @sec:hax-neutral kısmında bir ışının bir doğruyla kesişmesini sağlamak için çapraz çubuk teoremini kullanırız.

::: check chk:hax-betweenness
1. $\mathbb{R}^2$ içinde, $0 < t < 1$ olmak üzere $B = A + t(C - A)$ ise $B$, $A$ ile $C$ arasındadır. $(1, 1)$, $(3, 3)$, $(-1, -1)$ noktalarından hangileri $(0, 0)$ noktasından çıkıp $(2, 2)$ noktasından geçen ışın üzerindedir?
2. Bir üçgen ve onun üç kenarıyla da kesişen bir doğru bulun. Bu neden @lem:hax-pasch-two-sides ile çelişmez?
3. $A$ ve $B$ noktaları $\ell$'nin zıt taraflarındadır, $B$ ve $C$ de öyle. $A$ ve $C$ hakkında ne söyleyebilirsiniz?
:::

---
title: Desargues ve Pappus
source: content/G2-classical-geometry/08-projective-plane/05-rpp-desargues-pappus.md
source_hash: "5ff1c7de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Noktalar ve doğrular hakkında iki teorem her $\mathbf{P}^2(F)$ düzleminde geçerlidir ama her projektif düzlemde geçerli değildir. Bu teoremler hangi düzlemlerin bir cisimden geldiğini söyler.

$AA'$, $BB'$, $CC'$ doğrularının üçü de $O$ noktasından geçiyorsa $ABC$ ve $A'B'C'$ üçgenleri $O$ noktasından perspektiftir. Üçgenler, şu üç nokta bir doğru üzerindeyse bir doğrudan perspektiftir:
$$P = AB \cap A'B', \quad Q = AC \cap A'C', \quad R = BC \cap B'C'$$
Burada $AB \cap A'B'$, iki doğrunun ortak noktasıdır. Üçgen, doğrusal olmayan üç noktadır.

## Desargues teoremi

::: theorem thm:rpp-desargues (Desargues teoremi) {lean="none: the proof is long and is left to a later pass"}
$ABC$ ve $A'B'C'$, $\mathbf{P}^2(F)$ içinde $O$ noktasından perspektif olan üçgenler olsun. $AA'$, $BB'$, $CC'$ doğrularının farklı olduğunu ve $O$ noktasının altı köşeden de farklı olduğunu varsayın. O zaman üçgenler bir doğrudan perspektiftir.
:::

::: proof
Önce $AB \ne A'B'$ olduğunu görelim: aksi hâlde $A$, $A'$, $B$, $B'$ bir doğru üzerinde olurdu ve o zaman $AA' = BB'$ olurdu. Böylece $P$ iyi tanımlıdır, $Q$ ve $R$ de öyle.

$o$, $O$ için bir vektör; $a$, $a'$ de $A$, $A'$ için vektörler olsun. $A'$ noktası $OA$ doğrusu üzerindedir ve $O$ ile $A$'dan farklıdır, bu yüzden $\lambda, \mu \ne 0$ olmak üzere $a' = \lambda a + \mu o$ olur. $a$ yerine $(\lambda / \mu) a$ ve $a'$ yerine $a' / \mu$ alırız. Bu vektörler aynı noktaları verir ve artık $a' = a + o$ olur. Aynı biçimde $b' = b + o$ ve $c' = c + o$ olacak şekilde $b$, $b'$, $c$, $c'$ seçeriz.

O zaman $a - b = a' - b'$ olur. Bu vektör hem $a$ ile $b$'nin germesinde, yani $AB$ doğrusunda, hem de $a'$ ile $b'$'nin germesinde, yani $A'B'$ doğrusunda yer alır. $A \ne B$ olduğundan bu vektör $0$ değildir. Yani $P = [a - b]$ olur; aynı biçimde $Q = [a - c]$ ve $R = [b - c]$ olur. Şimdi
$$(a - c) - (a - b) = b - c,$$
olduğundan üç vektör doğrusal bağımlıdır ve @thm:rpp-collinear-det gereğince $P$, $Q$, $R$ bir doğru üzerindedir.
:::

@fig:rpp-desargues, konfigürasyonun on noktasını ve on doğrusunu gösterir. On noktanın her biri doğrulardan üçünün üzerindedir ve her doğru noktalardan üçünü içerir.

::: figure fig:rpp-desargues {fig=g2-rpp-desargues width=0.6}
Desargues teoremi. $ABC$ ve $A'B'C'$ üçgenleri $O$ noktasından perspektiftir. Karşılıklı kenar çiftleri $P$, $Q$ ve $R$ noktalarında kesişir ve bu noktalar renkli çizilen bir doğru üzerindedir.
:::

Teoremin, bir boyut yukarıda yalnızca geliş ilişkilerini kullanan ikinci bir ispatı vardır. $\mathbf{P}^3(F)$ projektif uzayının noktaları $F^4$ içindeki $1$ boyutlu alt uzaylar, doğruları $2$ boyutlu olanlar, düzlemleri $3$ boyutlu olanlardır.

::: proposition prop:rpp-desargues-space (Uzayda Desargues) {lean="none: the proof is long and is left to a later pass"}
$ABC$ ve $A'B'C'$, $\mathbf{P}^3(F)$ içinde $O$ noktasından perspektif olan üçgenler olsun ve @thm:rpp-desargues teoremindeki koşullar sağlansın. $ABC$'nin düzlemi $\pi$ ile $A'B'C'$'nin düzlemi $\pi'$ farklıysa üçgenler bir doğrudan perspektiftir; bu doğru $\pi \cap \pi'$ doğrusudur.
:::

::: proof
$AA'$ ve $BB'$ doğruları $O$ noktasında kesişir, bu yüzden bir düzlem gerer ve $A$, $B$, $A'$, $B'$ bu düzlemdedir. Bir düzlemdeki iki farklı doğru kesişir, yani $AB$ ve $A'B'$ bir $P$ noktasında kesişir. Bu nokta $AB$ üzerinde olduğundan $\pi$ içindedir, $A'B'$ üzerinde olduğundan $\pi'$ içindedir. Aynı biçimde $Q$ ve $R$ da $\pi \cap \pi'$ içindedir. $F^4$ içindeki $3$ boyutlu iki farklı alt uzay, $3 + 3 - 4 = 2$ boyutlu bir alt uzayda kesişir; bu bir doğrudur.
:::

Düzlemdeki teoremi bu yolla ispatlamak için üçgenlerden birini düzlemin dışına kaldırın, önermeyi uygulayın ve geri izdüşürün. Bu, @exr:rpp-desargues-lift alıştırmasının konusudur. Desargues teoreminin duali, kendi karşıtıdır.

::: corollary cor:rpp-dual-desargues (Desargues teoreminin karşıtı) {lean="none: the proof needs the theorem of Desargues, which this library has not stated yet"}
$\mathbf{P}^2(F)$ içinde iki üçgen bir doğrudan perspektifse, dual koşullar altında bir noktadan perspektiftir.
:::

::: proof
Üçgen, aynı noktadan geçmeyen üç doğru ile bunların üç ortak noktasıdır. Bu yüzden bir üçgenin duali bir üçgendir. “Bir noktadan perspektif” ifadesinin duali “bir doğrudan perspektif” ifadesidir ve tersine. Yani karşıt, @thm:rpp-desargues teoreminin dualidir. @sec:rpp-duality kısmında gösterildiği gibi $\mathbf{P}^2(F)$ düzleminin duali $\mathbf{P}^2(F)$ ile izomorftur, bu yüzden dual teorem $\mathbf{P}^2(F)$ içinde geçerlidir.
:::

::: definition def:rpp-desarguesian (Desargues düzlemi)
Bir projektif düzlemde @thm:rpp-desargues önermesi her üçgen çifti için geçerliyse bu düzleme **Desargues düzlemi** (Desarguesian plane) denir.
:::

::: lean def:rpp-desarguesian
:::

@thm:rpp-desargues önermesinin başka bir düzlemde geçerli olup olmadığını sorduğumuzda da bu önermeye **Desargues teoremi** (Desargues's theorem) deriz. @ex:rpp-moulton-plane örneğindeki Moulton düzlemi, bu önermenin aksiyomlardan çıkmadığını gösterir.

::: theorem thm:rpp-moulton (Moulton düzlemi Desargues düzlemi değildir) {lean="none: the statement uses the Moulton plane, which this library has not defined yet"}
Genişletilmiş Moulton düzlemi, Desargues teoreminin geçerli olmadığı bir projektif düzlemdir. Bu yüzden hiçbir $F$ cismi için $\mathbf{P}^2(F)$ ile izomorf değildir.
:::

Moulton düzleminin bir afin düzlem olduğunun ispatını vermiyoruz [@moulton1902]. @fig:rpp-moulton içindeki resim, teoremin bozulduğu bir konfigürasyonu gösterir; @exr:rpp-moulton-fails alıştırması da böyle bir konfigürasyonu kesin sayılarla kontrol eder. $x$ ekseninin üstünde Moulton düzleminin doğruları olağan doğrulardır, bu yüzden orada teorem bozulamaz. Teoremin bozulması için eğimi negatif olan ve eksenin altında kesişen bir kenar çifti gerekir.

::: figure fig:rpp-moulton {fig=g2-rpp-moulton width=0.85}
Moulton düzleminde Desargues teoreminin bozulduğu bir konfigürasyon. Üçgenler $O$ noktasından perspektiftir. Negatif eğimli kenarlar $x$ ekseninde kırılır. $P$ ve $Q$'dan geçen, kesikli çizilmiş Moulton doğrusu $R$'den geçmez.
:::

## Pappus teoremi

İkinci teorem, her birinde üç nokta bulunan iki doğruyu alır ve @fig:rpp-pappus içindeki resimde olduğu gibi noktaları çapraz biçimde birleştirir.

::: theorem thm:rpp-pappus (Pappus teoremi) {lean="none: the proof is long and is left to a later pass"}
$\ell \ne m$, $\mathbf{P}^2(F)$ içinde $O$ noktasında kesişen doğrular olsun. $A_1$, $A_2$, $A_3$, $\ell$ üzerinde farklı noktalar, $B_1$, $B_2$, $B_3$ de $m$ üzerinde farklı noktalar olsun ve hepsi $O$'dan farklı olsun. $i \ne j$ için $C_{ij}$, $A_i B_j$ ile $A_j B_i$ doğrularının ortak noktası olsun. O zaman $C_{12}$, $C_{13}$, $C_{23}$ bir doğru üzerindedir.
:::

::: proof
$A_1$, $B_1$, $O$ için $a_1$, $b_1$, $o$ vektörleri doğrusal bağımsızdır, çünkü $B_1$ noktası $OA_1 = \ell$ doğrusu üzerinde değildir. Bu tabana göre koordinatları kullanırız. O zaman $\ell$ doğrusu $y = 0$, $m$ doğrusu $x = 0$ olur. $\ell$ üzerinde $O$'dan farklı her nokta $A_i = [1 : 0 : s_i]$, $m$ üzerinde $O$'dan farklı her nokta $B_j = [0 : 1 : t_j]$ biçimindedir. $s_i$'ler farklıdır, $t_j$'ler de farklıdır.

$A_i B_j$ doğrusu $z = s_i x + t_j y$ doğrusudur, çünkü iki nokta da bu denklemi sağlar. $i \ne j$ için şu vektörü tanımlayalım:
$$c_{ij} = (t_i - t_j,\ s_i - s_j,\ s_i t_i - s_j t_j).$$
$s_i \ne s_j$ olduğundan bu vektör $0$ değildir. $A_i B_j$ üzerindedir, çünkü
$$s_i (t_i - t_j) + t_j (s_i - s_j) = s_i t_i - s_j t_j,$$
ve $i$ ile $j$ yer değiştirilerek aynı hesapla $A_j B_i$ üzerindedir. İki doğru farklıdır, yani $C_{ij} = [c_{ij}]$ olur. Şimdi $c_{23} = c_{13} - c_{12}$ olduğundan üç vektör doğrusal bağımlıdır ve noktalar bir doğru üzerindedir.
:::

::: figure fig:rpp-pappus {fig=g2-rpp-pappus width=0.8}
Pappus teoremi. $A_1$, $A_2$, $A_3$ noktaları bir doğru üzerinde, $B_1$, $B_2$, $B_3$ noktaları başka bir doğru üzerindedir. $A_i B_j$ ve $A_j B_i$ doğru parçaları birbirini üç noktada keser ve bu noktalar renkli çizilen bir doğru üzerindedir.
:::

Hesap, ayrı satırda gösterilen özdeşliğin ortasında $s_i t_j = t_j s_i$ eşitliğini kullandı. @thm:rpp-pappus teoremindeki önermeye başka düzlemlerde de **Pappus teoremi** (Pappus's theorem) deriz.

::: definition def:rpp-pappian (Pappus düzlemi)
Bir projektif düzlemde @thm:rpp-pappus önermesi bütün $\ell \ne m$ doğruları ve bu tür bütün noktalar için geçerliyse düzleme Pappus düzlemi denir.
:::

::: lean def:rpp-pappian
:::

::: theorem thm:rpp-hessenberg (Hessenberg teoremi) {lean="none: the proof is long and is left to a later pass"}
Her projektif Pappus düzlemi bir Desargues düzlemidir.
:::

Gerhard Hessenberg bunu 1905'te yalnızca geliş ilişkileriyle ispatladı [@hessenberg1905]. İspatı vermiyoruz. Karşıtı geçersizdir ve nedeni koordinatlardadır.

## Değişmeli olmayan koordinatlar

$\mathbf{P}^2(F)$ düzleminin kurulması bir cisimden daha azını ister. Bölme halkası, $1 \ne 0$ olan ve sıfır olmayan her elemanın tersi bulunan bir halkadır; çarpımın değişmeli olması gerekmez. Kuaterniyonlar, $a, b, c, d$ gerçek olmak üzere $a + bi + cj + dk$ ifadeleridir ve şu kurallarla çarpılır:
$$i^2 = j^2 = k^2 = -1, \quad ij = k = -ji, \quad jk = i = -kj, \quad ki = j = -ik.$$
Bunlar, $ij \ne ji$ olan bir bölme halkası oluşturur.

Bir $D$ bölme halkası için $\mathbf{P}^2(D)$ düzleminin noktaları, $D^3$ içindeki sıfır olmayan $v$ sütunları için $\{ v\lambda : \lambda \in D \}$ kümeleridir; skaler sağdadır. Doğruları, sıfır olmayan bir $(a, b, c)$ satırı için $ax + by + cz = 0$ olan $[x : y : z]$ noktalarının kümeleridir; katsayılar soldadır. Skalerler hep aynı yanda kaldıkça doğrusal cebir $D$ üzerinde de bir cisimdeki gibi işler ve P1'den P3'e kadar aksiyomlar sağlanır. Bunu kabul ediyoruz. @thm:rpp-desargues teoreminin ispatı hiçbir yerde iki çarpanın yerini değiştirmez, bu yüzden $\mathbf{P}^2(D)$ bir Desargues düzlemidir. $z = 1$ haritasında doğrular $x = k$ ve $y = mx + k$ biçimindedir; $m$, $x$'in solundadır.

::: theorem thm:rpp-pappus-commutative (Pappus ve değişmelilik) {lean="none: the proof is long and is left to a later pass"}
$D$ bir bölme halkası olsun. Pappus teoremi $\mathbf{P}^2(D)$ içinde ancak ve ancak $D$ değişmeliyse geçerlidir.
:::

::: proof
$D$ değişmeliyse bir cisimdir ve @thm:rpp-pappus uygulanır. Şimdi $ac \ne ca$ olan $a, c \in D$ alalım. O zaman $a$ ve $c$, $0$ ya da $1$ değildir ve $a \ne c$ olur. $z = 1$ haritasında $\ell$ doğrusunu $x$ ekseni, $m$ doğrusunu $y$ ekseni olarak alın ve şu noktaları seçin:
$$A_1 = (1, 0),\ A_2 = (a, 0),\ A_3 = (c, 0), \qquad B_1 = (0, 1),\ B_2 = (0, a^{-1}),\ B_3 = (0, c^{-1}).$$
$p, q \ne 0$ için $(p, 0)$ ve $(0, q)$ noktalarından geçen doğru $y = -qp^{-1}x + q$ doğrusudur. Eğimi $-qp^{-1}$'dir ve $z = 0$ doğrusunun $[1 : -qp^{-1} : 0]$ noktasından geçer.

$A_1 B_2$ ve $A_2 B_1$ doğrularının ikisinin de eğimi $-a^{-1}$'dir, bu yüzden $C_{12} = [1 : -a^{-1} : 0]$ olur. Aynı biçimde $C_{13} = [1 : -c^{-1} : 0]$ olur. Bunlar $z = 0$ doğrusunun iki farklı noktasıdır, dolayısıyla bunlardan geçen doğru $z = 0$ doğrusudur. $A_2 B_3$ ve $A_3 B_2$ doğrularının eğimleri $-c^{-1}a^{-1} = -(ac)^{-1}$ ve $-a^{-1}c^{-1} = -(ca)^{-1}$'dir. Eğimler farklıdır, bu yüzden iki doğru haritada kesişir ve $C_{23}$ noktası $z = 0$ üzerinde değildir. Pappus teoremi bozulur.
:::

Kuaterniyonlar üzerinde $a = i$ ve $c = j$ alın. Böylece kuaterniyonların $\mathbf{P}^2$ düzlemi, Pappus düzlemi olmayan bir Desargues düzlemidir.

::: remark rem:rpp-coordinatization (Bölme halkalarından gelen düzlemler)
Daha fazlası doğrudur. Her Desargues düzlemi, bir $D$ bölme halkası için $\mathbf{P}^2(D)$ ile izomorftur [@hilbert1902]. Bu yüzden @thm:rpp-hessenberg ve @thm:rpp-pappus-commutative gereğince Pappus düzlemleri, cisimler üzerindeki $\mathbf{P}^2(F)$ düzlemleridir. Joseph Wedderburn 1905'te her sonlu bölme halkasının değişmeli olduğunu ispatladı [@wedderburn1905]. Yani sonlu bir düzlemde Desargues teoremi Pappus teoremini gerektirir ve sonlu Desargues düzlemleri $\mathbf{P}^2(\mathbb{F}_q)$ düzlemleridir.
:::

::: check chk:rpp-desargues-pappus
1. $O$ ve $PQR$ doğrusu da sayılırsa Desargues teoreminin konfigürasyonunda kaç nokta ve kaç doğru vardır?
2. @thm:rpp-desargues ispatında $o = (0, 0, 1)$, $a = (1, 0, 1)$ ve $b = (0, 1, 1)$ olsun. $P$ noktasını bulun.
3. Kuaterniyonların $\mathbf{P}^2$ düzleminde, $a = i$ ve $c = j$ için @thm:rpp-pappus-commutative ispatındaki $A_2 B_3$ ve $A_3 B_2$ doğrularının eğimlerini bulun.
:::

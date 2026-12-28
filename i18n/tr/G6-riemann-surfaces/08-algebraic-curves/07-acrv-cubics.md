---
title: "Pürüzsüz kübikler"
source: content/G6-riemann-surfaces/08-algebraic-curves/07-acrv-cubics.md
source_hash: "e069a85c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cins $1$'de kompakt bir yüzey bir simit, bir düzlem kübiği ve değişmeli bir gruptur.

::: proposition prop:acrv-cubic (Cins 1 ve pürüzsüz kübikler) {lean="none: the proof uses the theorem that a surface of genus 1 is a torus and the cubic model from the Riemann-Roch theorem, which Mathlib does not have"}
Kompakt bir Riemann yüzeyinin cinsi ancak ve ancak yüzey, derecesi $3$ olan pürüzsüz bir projektif düzlem eğrisine biholomorfsa $1$'dir. Bu durumda yüzey bir $\mathbb{C}/\Lambda$ simidine biholomorftur.
:::

::: proof
Cinsi $1$ olan bir yüzey @prop:rroc-genus-one-cubic gereğince pürüzsüz bir düzlem kübiğidir ve @thm:ajac-genus-one gereğince bir simittir. Pürüzsüz bir düzlem kübiğinin cinsi, $d = 3$ ile @eq:acrv-plane-genus gereğince, $1$'dir.
:::

Demek ki pürüzsüz bir $C$ düzlem kübiğinin rasyonel fonksiyonlarla bir parametrelendirmesi yoktur. Derecesi $n \geq 1$ olan bir $\mathbb{P}^1 \to C$ holomorf dönüşümü, @eq:brc-riemann-hurwitz içinde, $r \geq 0$ ile, $-2 = n \cdot 0 + r$ verirdi. @fig:acrv-projection içindeki düğümlü kübiğin $(s^2 - 1, s^3 - s)$ parametrelendirmesi vardır, ama cinsi $0$'dır.

## Grup işlemi

$C$ pürüzsüz bir düzlem kübiği olsun. @prop:acrv-plane-genus gereğince bir doğrunun $C$ üzerindeki böleninin derecesi $3$'tür. Bir doğrunun böleni $P + Q + R$ ise doğrunun $C$ ile $P, Q, R$'de karşılaştığını söyleriz. Doğru bir teğetse noktalardan ikisi eşittir. *Büküm*, $3O$ bir doğrunun böleni olacak biçimde bir $O$ noktasıdır.

::: proposition prop:acrv-group-law (Bir doğru üzerindeki üç nokta) {lean="none: the proof uses the theorem of Abel and the theorem that a surface of genus 1 is a torus, which Mathlib does not have"}
$C$ pürüzsüz bir düzlem kübiği, $O \in C$ olsun ve $A \colon C \to \mathbb{C}/\Lambda$, @thm:ajac-genus-one teoremindeki, başlangıç noktası $O$ olan biholomorf dönüşüm olsun. Bütün $P, Q, R \in C$ için şu denkliği sağlayan bir $s \in \mathbb{C}/\Lambda$ vardır:
$$ P + Q + R \text{ bir doğrunun bölenidir} \iff A(P) + A(Q) + A(R) = s . $$ {#eq:acrv-group-law}
$s = 0$ ancak ve ancak $O$ bir bükümse doğrudur. $C$ kübiğinin tam olarak $9$ bükümü vardır.
:::

::: proof
$H = P_0 + Q_0 + R_0$, $L_0 = 0$ doğrusunun böleni ve $s = A(P_0) + A(Q_0) + A(R_0)$ olsun. $D = P + Q + R$, $L = 0$'ın böleniyse $D - H = \operatorname{div}(L/L_0)$'dır ve @thm:ajac-abel, $A(P) + A(Q) + A(R) = s$ verir. Tersine, bu eşitlik geçerli olsun. O zaman aynı teorem gereğince $D - H = \operatorname{div} f$'dir ve $f \in L(H)$'dir. @prop:rroc-large-degree gereğince $l(H) = 3$'tür. $C$ hiçbir doğruda bulunmadığından, $L$ doğrusal formları için $L/L_0$ fonksiyonları $L(H)$'nin boyutu $3$ olan bir alt uzayını oluşturur. Demek ki bir $L$ için $f = L/L_0$'dır ve $D$, $L = 0$ doğrusunun bölenidir.

Bir $P$ noktası ancak ve ancak $3 A(P) = s$ ise bir bükümdür. $P = O$ için bu, $s = 0$ olduğunu söyler. $3a = s$ denkleminin $\mathbb{C}/\Lambda$'da $9$ tane $a$ çözümü vardır: ötekileri bunlardan birinden, $\frac{1}{3} \Lambda$'nın sınıflarını ekleyerek elde ederiz.
:::

Bir $O$ bükümü seçin ve $\mathbb{C}/\Lambda$'nın toplamasını $A$ ile $C$'ye taşıyın. O zaman $O$ sıfır elemanıdır ve

- $C$'nin üç noktasının toplamı ancak ve ancak bunlar bir doğrunun $C$ ile karşılaştığı noktalarsa $O$'dur;
- $-P$, $O$ ve $P$'den geçen doğru üzerindeki üçüncü noktadır;
- $R$, $P$ ve $Q$'dan geçen doğru üzerindeki üçüncü nokta olmak üzere $P + Q = -R$'dir.

$P = O$ ya da $P = Q$ için doğru teğettir. Bu, kiriş-teğet kuralıdır (@fig:acrv-chord). $\mathbb{C}/\Lambda$'daki toplama birleşmeli olduğundan kural da birleşmelidir. Bir bükümün seçilmesi önemlidir: başka bir başlangıç noktasıyla, bir doğru üzerindeki üç noktanın toplamı $s$ sabitidir ve kural değişir (@exr:acrv-origin). $Y^2 Z = 4 X^3 - g_2 X Z^2 - g_3 Z^3$ üzerinde $(0 : 1 : 0)$ noktası, $Z = 0$, $X^3 = 0$ verdiğinden, bir bükümdür ve @prop:divl-torus-cubic önermesinin kuralını elde ederiz. Koordinatlarda bu @thm:ell-addition teoremidir.

::: figure fig:acrv-chord {fig=g6-acrv-chord width=0.95}
Bir kübik üzerinde ve bir simit üzerinde toplama. (a) $y^2 = x^3 + 1$'in gerçek noktaları ve $P$, $Q$ ve $R$'den geçen doğru. Kesikli düşey doğru sonsuzdaki $O$'dan geçer ve $R$'yi $P + Q$'ya götürür. (b) Kenarları yapıştırılmış bir paralelkenar olarak simit ve mertebesi $6$ olan bir $u$ elemanı için $0, u, \dots, 5u$ noktaları. Üç dolu nokta $P$, $Q$ ve $R$'ye aittir ve toplamları $0$'dır. İçi boş nokta $P + Q$'ya aittir.
:::

::: example ex:acrv-chord (Mertebesi 6 olan bir alt grup)
$O = (0 : 1 : 0)$ ile $y^2 = x^3 + 1$ üzerinde $R = (2, 3)$ olsun. $y = x + 1$ doğrusu eğriyle $x^3 + 1 = (x + 1)^2$, yani $x (x + 1)(x - 2) = 0$ olan yerde karşılaşır. Demek ki $(0, 1) + (-1, 0) + (2, 3) = O$'dur. $R$'deki teğetin eğimi $3 \cdot 4/(2 \cdot 3) = 2$'dir. $y = 2x - 1$ doğrusu $x^3 + 1 = (2x - 1)^2$, yani $x (x - 2)^2 = 0$ verir. Üçüncü nokta $(0, -1)$'dir, dolayısıyla $2R = (0, 1)$'dir. $(0, 1)$'deki teğet, $x^3 = 0$ ile, $y = 1$'dir. Demek ki $(0, 1)$ bir bükümdür ve $3 (0, 1) = O$'dur. $(-1, 0)$ noktasının mertebesi $2$'dir. Buradan $R$'nin mertebesinin $6$ olduğu çıkar ve katları $(2, 3), (0, 1), (-1, 0), (0, -1), (2, -3), O$'dur.
:::

::: check chk:acrv-cubics
1. $O = (0 : 1 : 0)$ ile $y^2 = x^3 + 1$ üzerinde $(0, 1) + (-1, 0)$'ı bulun.
2. $h$'nin derecesi $3$ ve kökleri birbirinden farklı olsun. $O = (0 : 1 : 0)$ için $y^2 = h(x)$'in hangi $P$ noktalarında $2P = O$'dur?
3. $O = (1 : -1 : 0)$'ın $x^3 + y^3 + z^3 = 0$'ın bir bükümü olduğunu gösterin ve $-(x : y : z)$'yi bulun.
:::

---
title: "İlk sonuçlar"
source: content/G7-algebraic-varieties/07-bezout-theorem/05-bzt-consequences.md
source_hash: "6c73455f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pürüzsüz eğriler indirgenemezdir

Bölüm 6 sonraki sonucu boyutla ispatlar (@exr:pcrv-product).

::: corollary cor:bzt-smooth-irreducible (Pürüzsüz eğriler indirgenemezdir) {lean="none: Mathlib has no Bezout's theorem for plane curves, which shows that two components meet in a singular point"}
$F$, derecesi en az $1$ olan ve $V(F)$'nin her $p$ noktasında $m_p(F) = 1$ sağlayan bir form olsun. O zaman $F$ formu indirgenemezdir ve $V(F)$ varyetesi de öyledir. Karakteristik keyfîdir.
:::

::: proof
Dereceleri en az $1$ olan formlarla $F = GH$ olduğunu varsayın. $G$ ve $H$ eğrilerinin ortak bir $p$ noktası vardır: ortak çarpanları yoksa @thm:bzt-bezout gereğince, varsa ortak bir bileşenin her noktası böyledir. O zaman $m_p(F) = m_p(G) + m_p(H) \ge 2$'dir (@exr:pcrv-product) ve bu, varsayımla çelişir. Demek ki $F$ indirgenemezdir ve $V(F)$, @eq:pcrv-ideal gereğince indirgenemezdir.
:::

Afin düzlemde bu yanlıştır: $y(y - 1) = 0$ eğrisi pürüzsüzdür ve iki doğrusu sonsuzda kesişir.

## Tekil noktaların sayısı

Bir $p$ noktasının değeri $\frac{1}{2}m_p(m_p - 1)$'dir: bu, çift katlı bir nokta için $1$, üç katlı bir nokta için $3$'tür.

::: proposition prop:bzt-singular-bound (Tekil noktalar için sınır) {lean="none: Mathlib has no Bezout's theorem and no count of the conditions of multiple points, which this bound needs"}
$F$, herhangi bir karakteristikte, derecesi $d$ olan indirgenemez bir eğri olsun ve $m_p = m_p(F)$ yazın. O zaman
$$ \sum_{p \in V(F)} \tfrac{1}{2}m_p(m_p - 1) \;\le\; \tfrac{1}{2}(d - 1)(d - 2) . $$
:::

::: proof
$d = 1$ için iki taraf da $0$'dır. $d \ge 2$ olsun ve $N$ sol taraf olsun; bu, @prop:pcrv-finite-singular gereğince sonlu bir toplamdır. $F$'yi derecesi $d - 1$ olan iki eğriyle keseriz. Birincisi $N$ için kaba bir sınır verir ve bu sınır ikincisini seçmemizi sağlar.

*Bir türev.* $F$'nin üç birinci türevinden en az biri $0$ değildir. Aksi hâlde $k$'nin $c$ karakteristiği pozitiftir ve $F$'deki bütün üsler $c$'ye bölünür. O zaman $F$ bir $c$'inci kuvvettir, çünkü her katsayının $k$'de bir $c$'inci kökü vardır. Demek ki $F$ indirgenemez değildir. $F' \ne 0$ bir birinci türev olsun. Derecesi $d - 1$'dir, dolayısıyla indirgenemez $F$ onu bölmez ve ortak çarpanları yoktur. Her $p$ noktasında $m_p(F') \ge m_p - 1$'dir. $p = [a : b : 1]$ için bu, $f$'nin $p$'deki Taylor açılımı gereğince $\partial F/\partial x$ ve $\partial F/\partial y$ için geçerlidir. $\partial F/\partial z$ için $z = 1$'deki Euler özdeşliğinden çıkar. @thm:bzt-bezout ve @prop:bzt-multiplicities gereğince
$$ d(d - 1) = \sum_p i_p(F, F') \ge \sum_p m_p(m_p - 1) = 2N . $$

*Daha iyi bir eğri.* $n = \frac{1}{2}(d - 1)(d + 2) - N$ koyun. O zaman $n \ge \frac{1}{2}(d - 1)(d + 2) - \frac{1}{2}d(d - 1) = d - 1 \ge 1$'dir. $F$'nin $n$ tane $q_1, \dots, q_n$ pürüzsüz noktasını seçin. $V(F)$ sonsuz olduğundan ve sonlu sayıda tekil noktası bulunduğundan bu mümkündür. Derecesi $d - 1$ olan ve şunları sağlayan $G$ formlarını ele alın:
$$ m_p(G) \ge m_p - 1 \ \text{ şu tekil noktalarda: } p \text{, eğri: } F , \qquad G(q_1) = \dots = G(q_n) = 0 . $$
@prop:pcrv-conditions gereğince bunlar en çok $N + n = \frac{1}{2}(d - 1)(d + 2)$ doğrusal koşuldur ve $\dim S_{d - 1} = \frac{1}{2}d(d + 1) = N + n + 1$'dir. Demek ki böyle bir $G \ne 0$ formu vardır. Derecesi $d$'den küçüktür, dolayısıyla onun da $F$ ile ortak çarpanı yoktur. Şimdi
$$ d(d - 1) = \sum_p i_p(F, G) \ge \sum_p m_p(m_p - 1) + n = 2N + n = N + \tfrac{1}{2}(d - 1)(d + 2) . $$
Bu nedenle $N \le d(d - 1) - \frac{1}{2}(d - 1)(d + 2) = \frac{1}{2}(d - 1)(d - 2)$'dir.
:::

İspat, $F$'nin indirgenemez olduğunu iki kez kullanır: derecesi daha küçük olan bir eğri $F$'nin bir parçasını içeremez. Genel olarak sınır yanlıştır. İkişer ikişer üç farklı noktada kesişen üç doğru için $N = 3$ ve $\frac{1}{2}(d - 1)(d - 2) = 1$'dir. @exr:bzt-reducible-bound böyle eğriler için doğru sınırı bulur. İndirgenemez eğriler için eşitlik ortaya çıkar, örneğin katlılığı $d - 1$ olan bir nokta için (@prop:pcrv-monoid). Bölüm 9'da iki tarafın farkı, adi katlı noktaları olan bir eğrinin cinsi olacaktır.

## Büküm noktalarını saymak

Bölüm 6 gereğince büküm noktaları, bir eğri ile onun Hesse eğrisinin ortak noktalarıdır. Demek ki onları sayabiliriz.

::: corollary cor:bzt-flexes (Büküm noktalarının sayısı) {lean="none: Mathlib has no Bezout's theorem and no intersection numbers of a curve with its Hessian, so the count of flexes has no statement there"}
$\operatorname{char} k = 0$ ve $F$, derecesi $d \ge 2$ olan pürüzsüz bir eğri olsun. $p \in V(F)$ için $T_p$ teğet doğru olsun. O zaman her $p \in V(F)$ için $i_p(F, h_F) = i_p(F, T_p) - 2$'dir ve
$$ \sum_{p \in V(F)} \bigl(i_p(F, T_p) - 2\bigr) = 3d(d - 2) . $$
Demek ki bir $p$ büküm noktası $i_p(F, T_p) - 2$ kez sayılırsa $F$'nin $3d(d - 2)$ büküm noktası vardır.
:::

$d = 1$ için formül $-3$ verirdi ve tanım gereği bir doğrunun her noktası bir büküm noktasıdır.

::: proof
@cor:bzt-smooth-irreducible gereğince $F$ indirgenemezdir, dolayısıyla $T_p$ bir bileşen değildir ve $n = i_p(F, T_p)$ sonludur. @eq:pcrv-hessian-change gereğince $p = [0 : 0 : 1]$ ve $T_p : y = 0$ olan koordinatlar seçebiliriz. $f = F(x, y, 1)$ koyun ve türevleri için $f_x$, $f_{xy}$ ve benzerlerini yazın.

*Eğri üzerinde Hesse determinantı.* $z = 1$'de $H(F)$'yi alın. Üçüncü satıra birinci satırın $x$ katını ve ikinci satırın $y$ katını ekleyin, sonra aynısını sütunlarla yapın. $F$ ve birinci türevleri için Euler özdeşlikleri gereğince bu şunu verir:
$$ h_F(x, y, 1) = \det \begin{pmatrix} f_{xx} & f_{xy} & (d - 1)f_x \\ f_{xy} & f_{yy} & (d - 1)f_y \\ (d - 1)f_x & (d - 1)f_y & d(d - 1)f \end{pmatrix} . $$
Demek ki $f = 0$ olan eğri üzerinde
$$ h_F(x, y, 1) = -(d - 1)^2\bigl(f_{xx}f_y^2 - 2f_{xy}f_xf_y + f_{yy}f_x^2\bigr) . $$ {#eq:bzt-hessian-affine}

*Mertebe.* $x = 0$ doğrusu teğet değildir, dolayısıyla $x$, $p$'de bir yerel üreteçtir. @prop:tspc-power-series gereğince $\mathcal{O}_{V(F), p}$ yerel halkası $k[[x]]$'e gömülür. $\varphi \in k[[x]]$, $y$'nin görüntüsü olsun. Gömme mertebeleri korur, dolayısıyla $\varphi$'nin mertebesi $n$'dir. Şimdi $f(x, \varphi(x)) = 0$'ın iki kez türevini alın:
$$ f_x + f_y\varphi' = 0 , \qquad f_{xx} + 2f_{xy}\varphi' + f_{yy}\varphi'^2 + f_y\varphi'' = 0 . $$
İkinci denklemi $f_y^2$ ile çarpar ve birincisini kullanırız. @eq:bzt-hessian-affine içindeki parantez $-f_y^3\varphi''$ olur, dolayısıyla $h_F(x, \varphi, 1) = (d - 1)^2f_y^3\varphi''$'dür. $p$, teğeti $y = 0$ olan pürüzsüz bir nokta olduğundan burada $f_y(0, 0) \ne 0$'dır. Karakteristik $0$'da $\varphi''$'nün mertebesi $n - 2$'dir. Demek ki $\operatorname{ord}_p(h_F) = n - 2$'dir ve bu, @prop:bzt-order gereğince $i_p(F, h_F)$'dir.

*Toplam.* Özel olarak $h_F$, $V(F)$ üzerinde özdeş olarak $0$ değildir. $d = 2$ için sıfırdan farklı bir sabittir ve formülün iki tarafı da $0$'dır. $d \ge 3$ için, $F$'nin bölmediği, derecesi $3(d - 2)$ olan bir formdur ve @thm:bzt-bezout, $3d(d - 2)$ toplamını verir.
:::

Bir kübik, teğetiyle $i_p(F, T_p) \le 3$ olarak kesişir. Demek ki karakteristik $0$'da pürüzsüz bir kübiğin, @ex:pcrv-fermat örneğindeki eğri gibi, tam dokuz farklı büküm noktası vardır. Pürüzsüz bir kuartiğin katlılıklarıyla sayıldığında $24$ büküm noktası vardır. $x^4 + y^4 + z^4$ için Hesse determinantı bir sabit çarpı $x^2y^2z^2$'dir. Kuartikle $12$ noktada kesişir ve bunların her biri iki kez sayılır. @fig:bzt-flexes içindeki kuartiğin $24$ farklı büküm noktası vardır.

::: figure fig:bzt-flexes {fig=g7-bzt-flexes width=0.95}
Solda $(x^2 + 4y^2 - 4z^2)(4x^2 + y^2 - 4z^2) = -\frac{1}{2}z^4$ kuartiğinin $z = 1$ parçasındaki gerçek noktaları, gerçek olan $8$ büküm noktasıyla. Sağda $24$ büküm noktasındaki altı $x^2$ değeri; her biri dört $[\pm x : \pm y : 1]$ büküm noktasına aittir. İçi boş dört değer gerçek değildir, dolayısıyla soldaki resim $16$ büküm noktasını dışarıda bırakır.
:::

::: check chk:bzt-consequences
1. İndirgenemez bir kuintiğin üç katlı bir noktası vardır. En çok kaç çift katlı noktası olabilir?
2. @cor:bzt-flexes sonucunun ispatı karakteristik $0$'ı nerede kullanır? Karakteristik $3$'te $yz^3 = x^2z^2 + x^4$'e bakın.
3. $\mathbb{C}$ üzerinde pürüzsüz bir kuintiğin katlılıklarıyla sayıldığında kaç büküm noktası vardır?
:::

---
title: "İdeal ölçütü"
source: content/A7-commutative-algebra/12-flatness/02-flt-ideal-criterion.md
source_hash: "104d93ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlüğün tanımı bütün birebir dönüşümlerden söz eder. Sonlu üreteçli ideallerin $I \subseteq A$ içermelerini test etmek yeter. Bir $I$ ideali ve bir $M$ modülü için şunu koyun:
$$ \mu_I : I \otimes_A M \to M, \qquad a \otimes m \mapsto am . $$ {#eq:flt-mu}
Bu, $I \otimes_A M \to A \otimes_A M$ ile ardından gelen $A \otimes_A M \cong M$ izomorfizmasıdır ve görüntüsü $IM$'dir. Demek ki $\mu_I$ ancak ve ancak $I \otimes_A M \to IM$ bir izomorfizma ise birebirdir (@fig:flt-ideal-criterion).

::: theorem thm:flt-ideal-criterion (İdeal ölçütü)
Bir $A$ halkası üzerindeki bir $M$ modülü için aşağıdakiler denktir.

1. $M$ düzdür.
2. $A$'nın her $I$ ideali için $\mu_I : I \otimes_A M \to M$ birebirdir.
3. $A$'nın her sonlu üreteçli $I$ ideali için $\mu_I$ birebirdir.
:::

::: proof
$I \to A$'ya uygulanan düzlük 2. maddeyi verir ve 2. madde 3. maddeyi içerir.

*3, 2'yi gerektirir.* $z = \sum_i a_i \otimes m_i \in I \otimes_A M$, $\mu_I(z) = 0$ olan bir eleman ve $I_0$, sonlu sayıdaki $a_i$'lerin ürettiği ideal olsun. $I_0 \otimes_A M$'nin $z_0 = \sum_i a_i \otimes m_i$ elemanı için $\mu_{I_0}(z_0) = 0$'dır, dolayısıyla 3. madde gereğince $z_0 = 0$ olur. $I_0 \otimes_A M \to I \otimes_A M$ dönüşümü $z_0$'ı $z$'ye gönderir, dolayısıyla $z = 0$ olur.

*2, 1'i gerektirir.* $M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z})$ karakter modülü olsun (A6, @def:injf-character-module). A6, @prop:injf-lambek gereğince, $M^+$ injektif ise $M$ düzdür. Baer ölçütü (A6, @thm:injf-baer) gereğince her $A$-doğrusal $f : I \to M^+$ dönüşümünü $A$'ya genişletmek yeter. Şunu tanımlayın:
$$ \chi : I \otimes_A M \to \mathbb{Q}/\mathbb{Z}, \qquad \chi(a \otimes m) = f(a)(m) . $$ {#eq:flt-chi}
Sağ taraf $a$'ya göre ve $m$'ye göre toplamsaldır ve $f(ra)(m) = (rf(a))(m) = f(a)(rm)$'dir, dolayısıyla $\chi$, A6, @thm:tnsm-universal gereğince vardır. $\mu_I$ birebir olduğundan $\mu_I^+ : M^+ \to (I \otimes_A M)^+$ örtendir (A6, @prop:injf-character). Demek ki $\chi = \psi \mu_I$, yani $f(a)(m) = \psi(am) = (a\psi)(m)$ olan bir $\psi \in M^+$ vardır. O hâlde her $a \in I$ için $f(a) = a\psi$ olur ve $r \mapsto r\psi$, $f$'yi $A$'ya genişletir.
:::

::: lean thm:flt-ideal-criterion
:::

::: figure fig:flt-ideal-criterion {fig=a7-flt-ideal-criterion width=0.85}
Bir ideal için ölçüt. $\mu_I$ dönüşümü, $I \otimes_A M \to A \otimes_A M$ ile ardından gelen bir izomorfizmadır. Düzlük soldaki çekirdeği sıfır yapar. Aşağıda $A = \mathbb{Z}$, $I = (2)$, $M = \mathbb{Z}/2$ durumu: çekirdek $I \otimes_A M \cong \mathbb{Z}/2$'nin tamamıdır.
:::

$A$ bir esas ideal bölgesi ve $a \ne 0$ olmak üzere $I = (a)$ ise $a \otimes m \mapsto m$ ile $I \otimes_A M \cong M$ olur ve $\mu_I$, $a$ ile çarpmadır. Demek ki $M$ ancak ve ancak burulması yoksa düzdür; bu, yeniden A6, @thm:injf-flat-torsion-free teoremidir. Bir yön her tamlık bölgesi üzerinde geçerlidir. Bir tamlık bölgesi üzerinde düz bir modülün, $(a)$ idealleri gereğince, burulması yoktur. Karşıtı geçersiz olabilir.

::: example ex:flt-maximal-ideal (Düz olmayan burulmasız bir modül)
$A = k[x, y]$ ve $M = \mathfrak{m} = (x, y)$ olsun; $M$, $A$'nın bir alt modülüdür, dolayısıyla burulmasızdır. $\mathfrak{m} \otimes_A \mathfrak{m}$ içinde $z = x \otimes y - y \otimes x$'i alın. O zaman $\mu_{\mathfrak{m}}(z) = xy - yx = 0$ olur. $z \ne 0$ olduğunu görmek için, $f_x$, $f$ içindeki $x$'in katsayısı ve $g_y$, $g$ içindeki $y$'nin katsayısı olmak üzere, $(f, g)$'yi $f_x g_y$'ye gönderen çift doğrusal $\mathfrak{m} \times \mathfrak{m} \to k$ dönüşümünü kullanın. $x$ ve $y$, $k$ üzerinde $0$ olarak etki ettiğinde bu dönüşüm $A$-çift doğrusaldır, çünkü $xf$ ve $yf$'nin doğrusal kısmı yoktur. İndüklenen dönüşüm $z$'yi $1 \cdot 1 - 0 \cdot 0 = 1$'e gönderir. Demek ki $\mu_{\mathfrak{m}}$ birebir değildir ve $\mathfrak{m}$ düz değildir.
:::

Bir Dedekind bölgesi, yani boyutu en çok $1$ olan tam kapalı bir Noether bölgesi (@def:dede-dedekind) üzerinde iki kavram çakışır. Halkanın bir esas ideal bölgesi olması gerekmez.

::: proposition prop:flt-dedekind (Dedekind bölgesi üzerinde düz olmak burulmasız olmaktır)
$A$ bir Dedekind bölgesi olsun. Bir $M$ $A$-modülü ancak ve ancak $0$ dışında burulma elemanı yoksa düzdür.
:::

::: lean prop:flt-dedekind
:::

İspat @exr:flt-dedekind alıştırmasındadır. $A_{\mathfrak{m}}$ yerel halkaları cisim ya da ayrık değerleme halkasıdır (@prop:dede-local), dolayısıyla esas ideal bölgeleridir. Orada burulmasız modüller düzdür ve düzlük maksimal ideallerde test edilebilir (@prop:flt-local; onun ispatı bu önermeyi kullanmaz). Özel olarak $\mathbb{Z}[\sqrt{-5}]$'in her ideali, serbest olmayan $(2, 1 + \sqrt{-5})$ ideali de, düzdür.

::: check chk:flt-ideal-criterion
1. $A = k[x]/(x^2)$ ve $M = k = A/(x)$ olsun. $I = (x)$ için $\mu_I$'yı bulun. $M$ düz müdür?
2. $\mu_I$, $I = 0$ ve $I = A$ için neden birebirdir?
3. $\mathbb{Z}[x]$'in $(2, x)$ ideali düz bir modül müdür?
:::

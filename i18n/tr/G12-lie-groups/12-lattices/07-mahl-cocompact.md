---
title: "Kuadratik formlar ve kompakt bölümler"
source: content/G12-lie-groups/12-lattices/07-mahl-cocompact.md
source_hash: "ce4aa8b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SL(n, \mathbb{Z})$ kafesi kokompakt değildir. Aritmetik, kokompakt kafesler de verir ve Mahler ölçütü kompaktlığı birkaç satırda gösterir. Girdi, çözümü olmayan bir denklemdir.

::: lemma lem:mahl-no-zero (Çözümü olmayan bir denklem)
$x, y, z$, $x^2 + y^2 = 3z^2$ olan tam sayılarsa $x = y = z = 0$'dır.
:::

::: proof
$(0, 0, 0)$'dan başka bir çözüm olsun ve $\max(|x|, |y|, |z|)$'si olabildiğince küçük olan bir çözüm alın. Bir karenin $3$ ile bölümünden kalan $0$ ya da $1$'dir. Demek ki $3 \mid x^2 + y^2$ yalnızca $3 \mid x$ ve $3 \mid y$ ise olabilir. O zaman $9 \mid 3z^2$, dolayısıyla $3 \mid z$'dir. Şimdi $(x/3, y/3, z/3)$ daha küçük bir çözümdür; bu bir çelişkidir.
:::

::: lean lem:mahl-no-zero
:::

$Q$, $n$ değişkenli, katsayıları tam sayı olan bir kuadratik form olsun ve $H$ şu grup olsun:
$$ H = \{ h \in SL(n, \mathbb{R}) : Q(hx) = Q(x) \text{ şu vektörlerin her biri için: } x \} . $$ {#eq:mahl-form-group}
Bu kapalı bir alt gruptur, dolayısıyla bir Lie grubudur (@thm:gsub-closed-subgroup). $X_n$ üzerinde etki eder ve $\mathbb{Z}^n$'nin sabitleyeni $H_{\mathbb{Z}} = H \cap SL(n, \mathbb{Z})$, yani $H$'nin *tam sayı noktalarıdır*. $Q$ belirsizse ve dejenere değilse $H$'nin $X_n$'deki yörüngelerinin çoğu karmaşıktır, ama bu yörünge öyle değildir.

::: lemma lem:mahl-closed-orbit (Kapalı bir yörünge) {lean="none: not in Mathlib"}
$H\mathbb{Z}^n = \{ h\mathbb{Z}^n : h \in H \}$ yörüngesi $X_n$'nin kapalı bir alt kümesidir.
:::

::: proof
$h_k \in H$ ve $X_n$'de $h_k\mathbb{Z}^n \to g\mathbb{Z}^n$ olsun. O zaman $h_k\gamma_k \to g$ olan $\gamma_k \in SL(n, \mathbb{Z})$'ler vardır. $Q \circ h_k = Q$ olduğundan
$$ Q \circ \gamma_k = Q \circ (h_k\gamma_k) \to Q \circ g . $$ {#eq:mahl-integral-forms}
$Q \circ \gamma_k$ formlarının katsayıları tam sayıdır. Yakınsayan bir tam sayı dizisi sonunda sabittir, dolayısıyla bir $k$ için $Q \circ \gamma_k = Q \circ g$'dir. $h = g\gamma_k^{-1}$ olsun. O zaman $\det h = 1$ ve $Q \circ h = Q$'dur, dolayısıyla $h \in H$'dir ve $g\mathbb{Z}^n = h\mathbb{Z}^n$ yörüngededir.
:::

::: theorem thm:mahl-anisotropic (Sıfırı olmayan formlar kokompakt kafesler verir) {lean="none: not in Mathlib"}
$Q$, katsayıları tam sayı olan bir kuadratik form olsun ve $v \ne 0$ olan her $v \in \mathbb{Z}^n$ için $Q(v) \ne 0$ olsun. O zaman $H/H_{\mathbb{Z}}$ kompakttır ve $H_{\mathbb{Z}}$, $H$'de kokompakt bir kafestir.
:::

::: proof
Öyle bir $C > 0$ sayısı vardır ki bütün $w \in \mathbb{R}^n$ için $|Q(w)| \le C|w|^2$'dir. $h \in H$ ve $v \in \mathbb{Z}^n \setminus \{0\}$ olsun. $Q(v)$ tam sayısı $0$ değildir, dolayısıyla
$$ 1 \le |Q(v)| = |Q(hv)| \le C|hv|^2 . $$ {#eq:mahl-gap}
Dolayısıyla yörüngenin tamamında $\ell(h\mathbb{Z}^n) \ge C^{-1/2}$'dir. @thm:mahl-mahler gereğince yörüngenin kapanışı kompakttır. @lem:mahl-closed-orbit gereğince yörünge kapalıdır, dolayısıyla kompakttır. @prop:gsub-orbit önermesinin 2. maddesi gereğince $hH_{\mathbb{Z}} \mapsto h\mathbb{Z}^n$ dönüşümü $H/H_{\mathbb{Z}}$'den yörüngeye bir homeomorfizmadır. Demek ki $H/H_{\mathbb{Z}}$ kompakttır. @exr:mahl-cocompact gereğince ayrık $H_{\mathbb{Z}}$ alt grubu $H$'de bir kafestir.
:::

::: example ex:mahl-anisotropic ($x^2 + y^2 - 3z^2$ formu)
@lem:mahl-no-zero gereğince teorem $Q = x^2 + y^2 - 3z^2$'ye uygulanır. $C = 3$ alabiliriz, dolayısıyla her $h\mathbb{Z}^3$ kafesi için $\ell \ge 1/\sqrt3$'tür. $H = SO(Q)$ grubu $SO(2, 1)$'e eşleniktir ve kompakt değildir, ama $H/H_{\mathbb{Z}}$ kompakttır.

Bu bölüm uzayını görebiliriz. $0$'dan geçen ve üzerinde $Q$'nun negatif olduğu doğrular, $x^2 + y^2 < 3$ olan $(x, y, 1)$ noktalarıdır. Bu disk hiperbolik düzlemin bir modelidir ve $H$ onun üzerinde izometrilerle etki eder. $Q(e) > 0$ olan bir $e$ vektörü için
$$ s_e(v) = v - \frac{2B(v, e)}{Q(e)}e , \qquad B(v, w) = v_1w_1 + v_2w_2 - 3v_3w_3 , $$ {#eq:mahl-reflection}
yansıması $Q$'yu korur ve $-s_e$, $H$'dedir. $e = (1, -1, 0)$, $(0, 1, 0)$ ve $(3, 0, 1)$ için $s_e$'nin matrisinin elemanları tam sayıdır. Üç ayna, diskteki $x = y$, $y = 0$ ve $x = 1$ doğrularıdır. Açıları $\frac\pi4$, $\frac\pi6$ ve $\frac\pi2$ olan bir üçgeni sınırlarlar (@fig:mahl-anisotropic). Üçgenin $H_{\mathbb{Z}}$ altındaki görüntüleri diski örtüşmeden örter ve bunu şimdi ispatlıyoruz. Üçgen diskin sınırından uzak durur; teoremin kompaktlığı budur.

$o = (0, 0, 1)$ olsun ve $V$, $h \in H_{\mathbb{Z}}$ olmak üzere, son koordinatı pozitif olan $\pm ho$ vektörlerinin kümesi olsun. Diskteki $p = (x, y, 1)$ ve $V$'deki $v = (a, b, c)$ için $-B(p, v) = 3c - ax - by$'dir. $a^2 + b^2 = 3c^2 - 3$ ve $x^2 + y^2 < 3$ olduğundan bu pozitiftir ve yalnızca sonlu sayıda $v \in V$, verilen bir sınırın altında bir değer verir. Demek ki bir $v \in V$ en küçük değeri verir.

*Görüntüler diski örter.* $H_{\mathbb{Z}}$'nin bir elemanı bu $v$'yi $\pm o$'ya götürür. Demek ki $p$'yi, yörüngesi içinde, en küçük değeri $o$ verecek biçimde alabiliriz; bu değer $3$'tür. Köşeleri $(\pm1, \pm1)$ olan karenin simetrileri $o$'yu ve $V$'yi korur, dolayısıyla ayrıca $0 \le y \le x$ alabiliriz. $e = (3, 0, 1)$ için $s_e(o) = (3, 0, 2)$ vektörü $V$'dedir. Dolayısıyla $6 - 3x \ge 3$'tür, demek ki $x \le 1$'dir ve $p$ üçgendedir.

*Görüntüler örtüşmez.* $v \ne o$ olan $v = (a, b, c) \in V$ alın. O zaman $c \ge 2$ ve $|a| + |b| \le 3c - 3$'tür. $c \ge 5$ için bu, $(|a| + |b|)^2 \le 2(a^2 + b^2) = 6(c^2 - 1) \le 9(c - 1)^2$'den çıkar. $c = 2$ ve $c = 4$ için $a^2 + b^2$ toplamı, başka karelerle yazılamayan $9 = 3^2 + 0^2$ ve $45 = 6^2 + 3^2$'dir; $c = 3$ için ise $24$'tür ve bu, iki karenin toplamı değildir. Üçgenin içindeki $p$ için $0 < y < x < 1$'dir, dolayısıyla $ax + by < |a| + |b| \le 3c - 3$'tür. Dolayısıyla $V$'nin, en küçük değer olan $3$'ü veren biricik vektörü $o$'dur. $h \in H_{\mathbb{Z}}$, $p$'yi üçgenin içindeki başka bir noktaya götürürse $ho = \pm o$'dur. Demek ki $h$ disk üzerinde karenin bir simetrisi olarak etki eder ve $0 < y < x$ olan bir noktayı böyle bir noktaya yalnızca birim dönüşüm götürür.
:::

::: figure fig:mahl-anisotropic {fig=g12-mahl-anisotropic width=0.62}
Hiperbolik düzlemin bir modeli olarak $x^2 + y^2 < 3$ diski ve bir üçgenin, $Q = x^2 + y^2 - 3z^2$ olmak üzere, $SO(Q)$'nun tam sayı noktaları altındaki görüntüleri. Bu modelde aynalar doğrudur. Koyu üçgenin köşeleri $(0, 0)$, $(1, 0)$ ve $(1, 1)$'dir.
:::

Bunu, bir sivri ucu olan $\mathcal{F}$ ile karşılaştırın. $x^2 + y^2 - z^2$ formu için teorem hiçbir şey söylemez, çünkü $3^2 + 4^2 = 5^2$'dir. O durumda tam sayı noktaları kokompakt olmayan bir kafestir ve $x^2 + y^2 = z^2$ olan, sıfırdan farklı $(x, y, z)$ tam sayı üçlüleri, sivri uçlarının yönleridir.

Teorem, genel bir sonucun özel bir durumudur. $G$, rasyonel katsayılı polinomlarla tanımlanan yarı basit bir matris grubu olsun. O zaman $G$'nin, elemanları tam sayı olan ve tersi de tam sayılı olan matrislerinin $G_{\mathbb{Z}}$ grubu $G_{\mathbb{R}}$'de bir kafestir [@borelharishchandra1962]. Bu kafes ancak ve ancak $G$'deki bütün rasyonel matrisler yarı basitse, yani $\mathbb{C}$ üzerinde köşegenleştirilebilirse kokompakttır. Bu *kompaktlık ölçütünü* Godement sanı olarak ileri sürdü ve iki ispatı vardır; bunlar [@borelharishchandra1962] ve [@mostowtamagawa1962] içindedir. $SO(Q)$ için koşul, $n \ge 3$ ise, $Q$'nun $0$ dışında rasyonel bir sıfırı olmadığını söyler.

::: check chk:mahl-cocompact
1. $e = (3, 0, 1)$ için $s_e$'nin elemanlarının tam sayı olduğunu doğrulayın.
2. @lem:mahl-closed-orbit lemmasının ispatı, $Q$'nun katsayılarının tam sayı olduğunu nerede kullanır? Lemma, $Q = x^2 - \sqrt2y^2$ için aynı ispatla doğru mudur?
3. @thm:mahl-anisotropic, $Q = x_1^2 + \dots + x_n^2$ için ne söyler?
:::

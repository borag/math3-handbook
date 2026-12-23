---
title: "Varlık"
source: content/N11-elliptic-equations/03-weak-solutions/04-ewk-existence.md
source_hash: "5f1bd5ad"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Enerji kestirimi

Lax-Milgram teoremi koersif bir form gerektirir. @eq:ewk-form içinde $v = u$ alın. Ana kısım $\int_U A \nabla u \cdot \nabla u \, dx \ge a_0 \lVert \nabla u \rVert^2$ verir. $b$'li terim negatif olabilir, ama $\lVert u \rVert^2$'nin bir katı farkıyla, $\lVert \nabla u \rVert^2$'ye göre küçüktür. Araç şu eşitsizliktir:
$$ st \le \frac{\varepsilon}{2} s^2 + \frac{1}{2\varepsilon} t^2 \qquad (s, t \ge 0, \ \varepsilon > 0) , $$ {#eq:ewk-young}
bu, $(\varepsilon s - t)^2 \ge 0$'ın başka bir biçimidir.

::: lemma lem:ewk-energy (Enerji kestirimi)
$\beta = \frac{1}{2a_0} \lVert b \rVert_{L^\infty(U)}^2 + \lVert c_- \rVert_{L^\infty(U)}$ olsun. Her $u \in H^1(U)$ için şu geçerlidir:
$$ a(u, u) + \beta \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2 . $$ {#eq:ewk-energy}
:::

::: proof
$\varepsilon = a_0$, $s = |\nabla u|$ ve $t = |b| |u|$ ile @eq:ewk-young gereğince
$$ \Big| \int_U (b \cdot \nabla u) \, u \, dx \Big| \le \frac{a_0}{2} \lVert \nabla u \rVert^2 + \frac{1}{2a_0} \lVert b \rVert_{L^\infty(U)}^2 \lVert u \rVert^2 . $$
Ayrıca $\int_U c u^2 \, dx \ge -\lVert c_- \rVert_{L^\infty(U)} \lVert u \rVert^2$'dir. Bunları $\int_U A \nabla u \cdot \nabla u \, dx \ge a_0 \lVert \nabla u \rVert^2$ ile toplayın.
:::

Demek ki $a$ formu, $\lVert u \rVert^2$'nin bir katı farkıyla, $H_0^1(U)$ üzerinde koersiftir. Bu katı operatöre ekleyebiliriz.

::: theorem thm:ewk-existence (Varlık ve teklik)
$L$, sınırlı katsayılı ve düzgün eliptik olsun.

1. $U$ boştan farklı herhangi bir açık küme olsun ve $\beta$, @lem:ewk-energy içindeki sayı olmak üzere $\mu \ge \beta + \frac{a_0}{2}$ olsun. Her $\ell \in H^{-1}(U)$ için $Lu + \mu u = \ell$'nin yalnız bir $u \in H_0^1(U)$ zayıf çözümü vardır ve şu geçerlidir:
$$ \lVert u \rVert_{H^1(U)} \le \frac{2}{a_0} \lVert \ell \rVert_{H^{-1}(U)} . $$ {#eq:ewk-estimate}
2. $U$ sınırlı, $b = 0$ ve $c \ge 0$ olsun. Her $\ell \in H^{-1}(U)$ için $Lu = \ell$'nin yalnız bir $u \in H_0^1(U)$ zayıf çözümü vardır ve şu geçerlidir:
$$ \lVert u \rVert_{H^1(U)} \le \frac{1}{a_0} \Big( 1 + \frac{d^2}{\pi^2} \Big) \lVert \ell \rVert_{H^{-1}(U)} . $$ {#eq:ewk-estimate-zero}
:::

::: proof
*Madde 1.* $a(u, v) + \mu \int_U uv \, dx$ formu $L + \mu$'ye aittir. @eq:ewk-bounded gereğince sınırlıdır ve @eq:ewk-energy gereğince
$$ a(u, u) + \mu \lVert u \rVert^2 \ge \frac{a_0}{2} \lVert \nabla u \rVert^2 + \frac{a_0}{2} \lVert u \rVert^2 = \frac{a_0}{2} \lVert u \rVert_{H^1(U)}^2 . $$
$H_0^1(U)$ Hilbert uzayında @thm:hilb-lax-milgram iddiayı verir.

*Madde 2.* Şimdi @eq:ewk-poincare gereğince $a(u, u) \ge a_0 \lVert \nabla u \rVert^2 \ge a_0 \big( 1 + \frac{d^2}{\pi^2} \big)^{-1} \lVert u \rVert_{H^1(U)}^2$'dir. Yine @thm:hilb-lax-milgram teoremini kullanın.
:::

Teoremin neleri istemediğine bakın. $U$'nun sınırı herhangi bir şey olabilir. Katsayılar her noktada sıçrayabilir. Sağ taraf bir yüzey yükü olabilir. Buna karşılık çözüm yalnızca $H^1$'dedir ve sınır koşulu $u \in H_0^1(U)$ olduğunu söyler, daha fazlasını değil.

::: example ex:ewk-small-domain (Küçük bölgeler kaydırma gerektirmez)
$c$ sınırlı olmak üzere $L = -\Delta + c$ olsun ve $U$, uzaklıkları $d$ olan iki düzlemin arasında bulunsun. O zaman
$$ a(u, u) \ge \lVert \nabla u \rVert^2 - \lVert c_- \rVert_{L^\infty(U)} \lVert u \rVert^2 \ge \Big( 1 - \frac{d^2}{\pi^2} \lVert c_- \rVert_{L^\infty(U)} \Big) \lVert \nabla u \rVert^2 . $$
Demek ki form, $\lVert c_- \rVert_{L^\infty(U)} < \frac{\pi^2}{d^2}$ olduğu sürece koersiftir. $U = (0, 1)$ ve sabit bir $c$ için bu, $c > -\pi^2$ demektir. $c = -\pi^2$'de varlık bozulur; bunu @ex:ewk-resonance gösterir.
:::

$f \in L^2(U)$ ve $\ell(v) = \int_U f v \, dx$ ise $\lVert \ell \rVert_{H^{-1}(U)} \le \lVert f \rVert$'dir. Demek ki $f \mapsto u$ dönüşümü $L^2(U)$'dan $H_0^1(U)$'ya sınırlıdır. Verilerdeki küçük bir hata, enerjiyle ölçüldüğünde, çözümde küçük bir hata verir.

::: pitfall pit:ewk-estimate-first (Kestirim ve çözüm)
Her çözüm için $\lVert u \rVert_{H^1(U)} \le C \lVert \ell \rVert_{H^{-1}(U)}$ eşitsizliği tekliği ispatlar, ama varlığı ispatlamaz. Alttan sınırlı olan sınırlı bir operatör birebirdir ve görüntü kümesi kapalıdır. Görüntü kümesi yine de bir has alt uzay olabilir. Koersif form daha fazlasını yapar: $a(v, u)$ eşlenik formu için aynı alt sınırı verir ve bu, boşluğu kapatır. Sınırlı bir küme üzerindeki genel $L$ için bu işi, sonraki kısımda, kompaktlık yapar.
:::

::: check chk:ewk-existence
1. $U = (0, 1)$ ve $Lu = -u'' + 3u'$ olsun. $\beta$'yı bulun. @thm:ewk-existence teoremindeki kaydırma bu operatör için gerekli midir? Önce $a(u, u)$'yu hesaplayın.
2. $U = \mathbb{R}^n$ ve $L = -\Delta$ olsun. Hiçbir $C$ sabitinin her $u \in C_c^\infty(\mathbb{R}^n)$ için $\lVert u \rVert_{H^1} \le C \lVert Lu \rVert_{H^{-1}}$ eşitsizliğini sağlamadığını gösterin. Demek ki @thm:ewk-existence teoreminin 2. maddesi $U$ üzerine bir koşul gerektirir.
3. $u_1, u_2$, $b = 0$, $c \ge 0$ ile $H_0^1(U)$'da $Lu_i = f_i$'yi çözsün. $\lVert \nabla (u_1 - u_2) \rVert$'yi $\lVert f_1 - f_2 \rVert$ ile kestirin.
:::

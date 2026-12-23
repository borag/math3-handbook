---
title: "Hilbert'in sorusunun cevabı"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/06-edg-hilbert.md
source_hash: "b7f6ea8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınırlı bir matristen pürüzsüz bir fonksiyona

@sec:edg-opening kısmına dönüyoruz. $G$ enerji yoğunluğu pürüzsüzdür ve @eq:edg-convex koşulunu sağlar. Ortalama değer teoremi gereğince $|\nabla G(p)| \le |\nabla G(0)| + a_1 |p|$'dir. Demek ki sınırlı bir $U$ üzerinde $u \in H^1(U)$ için $\nabla G(\nabla u)$ alanı $L^2(U)$'dadır ve @eq:edg-euler denkleminin zayıf bir anlamı vardır: bütün $\varphi \in H_0^1(U)$ için $\int_U \nabla G(\nabla u) \cdot \nabla \varphi \, dx = 0$.

::: theorem thm:edg-smooth (Varyasyonel problemlerin zayıf çözümleri pürüzsüzdür)
$U \subset \mathbb{R}^n$ açık ve sınırlı olsun ve $G \in C^\infty(\mathbb{R}^n)$, @eq:edg-convex koşulunu sağlasın. $u \in H^1(U)$, $U$'da $\operatorname{div} \nabla G(\nabla u) = 0$'ın bir zayıf çözümüyse $u \in C^\infty(U)$'dur.
:::

::: proof
*Plan.* Denklemin türevini henüz alamayız. Bu yüzden fark bölümlerini alırız. Bunlar $a_0$ ve $a_1$ sabitli doğrusal denklemleri çözer ve @thm:edg-holder onları, $h$ adımına bağlı olmayan sabitlerle Hölder sürekli yapar. Limitte $\nabla u$ Hölder süreklidir. O zaman @eq:edg-linearized Hölder sürekli katsayılı bir denklemdir ve gerisini Bölüm 6 yapar.

*Bir fark bölümünün denklemi.* $B_{4\rho} \Subset U$ bir yuvar, $h \ne 0$ küçük ve $v_h = D_k^h u$ olsun. Hemen her $x \in B_{4\rho}$ için şu olsun:
$$ A_h(x) = \int_0^1 D^2 G \big( (1 - s) \nabla u(x) + s \nabla u(x + h e_k) \big) \, ds . $$
Analizin temel teoremi gereğince $\nabla G(\nabla u(x + h e_k)) - \nabla G(\nabla u(x)) = h \, A_h(x) \nabla v_h(x)$'tir. $u(\cdot + h e_k)$ fonksiyonu $u$ ile aynı denklemi çözer. İki denklemi çıkarır ve $h$'ye böleriz:
$$ \operatorname{div} (A_h \nabla v_h) = 0 \quad \text{şurada: } B_{4\rho} . $$ {#eq:edg-quotient-equation}
$A_h$ matrisi simetrik ve ölçülebilirdir ve her $h$ için @eq:ewk-elliptic koşulunu $a_0$ ve $a_1$ ile sağlar.

*Hölder süreklilik.* @prop:edq-quotients gereğince $\lVert v_h \rVert_{L^2(B_{4\rho})} \le \lVert \nabla u \rVert$'dir. Demek ki @thm:edg-bounded ve @thm:edg-holder, $B_{2\rho}$'da $|v_h|$ için ve onun $\gamma$ üslü Hölder yarı normu için bir sınır verir ve ikisi de $h$'ye bağlı değildir. @thm:asc-arzela-ascoli gereğince $h_j \to 0$ olan bir $v_{h_j}$ dizisi $B_\rho$'da düzgün yakınsar. $\varphi \in C_c^\infty(B_\rho)$ için $\int v_h \varphi \, dx = - \int u \, D_k^{-h} \varphi \, dx \to - \int u \, \partial_k \varphi \, dx$'tir. Demek ki limit $\partial_k u$'dur ve $\nabla u \in C^{0,\gamma}(\bar B_\rho)$'dur.

*Doğrusal denklem.* @eq:edg-quotient-equation için @prop:edq-caccioppoli gereğince $\nabla v_h$ gradyanları $L^2(B_\rho)$'da sınırlıdır. Demek ki $v = \partial_k u$, $H^1(B_\rho)$'dadır ve bir alt dizi için $L^2(B_\rho)$'da zayıf olarak $\nabla v_h \rightharpoonup \nabla v$'dir. $\nabla u$ fonksiyonu süreklidir, dolayısıyla $B_\rho$'da düzgün olarak $A_h \to A = D^2 G(\nabla u)$'dur. @eq:edg-quotient-equation denkleminin limiti, $B_\rho$'da $\operatorname{div} (A \nabla v) = 0$'dır.

*Daha yüksek türevler.* $A = D^2 G(\nabla u)$ matrisi Hölder süreklidir, çünkü $D^2 G$ pürüzsüzdür ve $\nabla u$, $B_\rho$'da sınırlı ve Hölder süreklidir. $B_\rho$'ya ölçeklenmiş @thm:esc-divergence gereğince $v \in C^{1,\gamma}(\bar B_{\rho/2})$'dir. Bu, her $k$ ve her yuvar için geçerlidir, dolayısıyla $u \in C^2(U)$'dur ve her noktanın yakınında $D^2 u$ Hölder süreklidir. Artık @eq:edg-euler içinde türev alabiliriz:
$$ \sum_{i,j=1}^n \partial_{ij} G(\nabla u) \, \partial_{ij} u = 0 \quad \text{şurada: } U . $$ {#eq:edg-nondivergence}
$m \ge 1$ olsun ve $\nabla u$'nun her açık $V \Subset U$ için $C^{m,\gamma}(\bar V)$'de olduğunu varsayın. $m = 1$ için bunu biliyoruz. O zaman @eq:edg-nondivergence içindeki katsayıların aynı özelliği vardır. $k = m$ ile @thm:esc-higher, $u \in C^{m+2,\gamma}(\bar V)$ verir, dolayısıyla $\nabla u$, $C^{m+1,\gamma}(\bar V)$'dedir. Tümevarımla $u \in C^\infty(U)$'dur.
:::

Hilbert analitik çözümleri sormuştu. $G$ analitikse $u$ da analitiktir. Bernstein bunu 1904'te, düzlemde üç sürekli türevi olan çözümler için ispatladı [@bernstein1904]. Bütün boyutlarda son boşluk, $\nabla u \in L^2$ ile $\nabla u \in C^{0,\gamma}$ arasındaki boşluktu. Bu hikâyeyi bölümün sonundaki notlar anlatır.

::: example ex:edg-material (Doyuma ulaşan bir iletken)
$G(p) = \frac12 |p|^2 + \frac12 \sqrt{1 + |p|^2}$ olsun. $p$ sıcaklık gradyanı için akı şudur:
$$ \nabla G(p) = \Big( 1 + \frac{1}{2 \sqrt{1 + |p|^2}} \Big) \, p . $$
Gradyan büyüdüğünde iletkenlik $1.5$'ten $1$'e düşer. $D^2 G(p)$ matrisinin $p$ yönündeki özdeğeri $1 + \frac12 (1 + |p|^2)^{-3/2}$, dik yönlerdeki özdeğeri $1 + \frac12 (1 + |p|^2)^{-1/2}$'dir. Demek ki @eq:edg-convex, $a_0 = 1$ ve $a_1 = \frac32$ ile geçerlidir ve her zayıf çözüm pürüzsüzdür.
:::

::: example ex:edg-area (Alan)
$G(p) = \sqrt{1 + |p|^2}$ olsun; o zaman $\int_U G(\nabla u) \, dx$, $u$'nun grafiğinin alanıdır. $D^2 G(p)$'nin özdeğerleri $(1 + |p|^2)^{-3/2}$ ve $(1 + |p|^2)^{-1/2}$'dir. Pozitif bir alt sınırları yoktur ve @thm:edg-smooth uygulanmaz. $|\nabla u| \le M$ olduğunu bildiğimizi varsayın. $G$'yi yalnızca $|p| > M$ için değiştiririz. $\tilde G(p) = h(|p|)$ olsun; burada $h(0) = 1$, $h'(0) = 0$ ve $r \le M$ için $h''(r) = (1 + r^2)^{-3/2}$'dir. $r \ge M$ için $h''$'yü, değerleri iki pozitif sabit arasında olan pürüzsüz bir fonksiyon olarak sürdürün. $D^2 \tilde G$'nin özdeğerleri $h''(r)$ ve $h''$'nün bir ortalaması olan $\frac{h'(r)}{r}$'dir. Demek ki $\tilde G$, @eq:edg-convex koşulunu sağlar ve $u$, $\tilde G$ için olan denklemi çözer. Minimal yüzey denkleminin bir Lipschitz çözümü pürüzsüzdür. $M$ sınırını Bölüm 11 bulur.
:::

Burada tek bir denklem olması esastır. Birkaç bilinmeyen fonksiyonlu bir denklem sistemi için @thm:edg-holder teoreminin benzeri $n \ge 3$ için yanlıştır. Bölüm 12'de, De Giorgi'nin kendisinin bulduğu bir örnek vardır.

::: check chk:edg-hilbert
1. @thm:edg-smooth teoreminin ispatı neden baştan $\partial_k u$'yu kullanmaz?
2. $A_h$'nin eliptiklik sabitleri $h$'ye bağlı olsaydı @thm:edg-smooth hangi yerde bozulurdu?
3. $B_1$'de $u = |x|$, @eq:edg-convex koşulunu sağlayan bir $G$ için @eq:edg-euler denkleminin bir zayıf çözümü müdür?
4. Yalnızca $G \in C^{2}$ olsun. İspat yine de ne verir?
:::

## Denklemi olmayan en küçük yapan fonksiyonlar {#sec:edg-minimizers}

Bu parça isteğe bağlıdır ve kitabın geri kalanı ona bağlı değildir. Varyasyonlar hesabı üzerine olan N17'ye götürür.

N17 bir $\int_U G(x, u, \nabla u) \, dx$ enerjisinden yola çıkar ve onu en küçük yapan fonksiyonları sorar. $G$ son değişkenine göre dışbükeyse, $W^{1,p}(U)$'da en küçük yapan bir fonksiyonun varlığı zayıf kompaktlıktan çıkar. En küçük yapan fonksiyon bir Sobolev uzayındaki bir fonksiyondur ve @thm:edg-smooth ondan, türevi alınabilen bir fonksiyona giden köprüdür.

De Giorgi'nin yöntemi yukarıdaki ispatın gösterdiğinden daha çoğunu yapabilir. @thm:edg-bounded ve @thm:edg-holder için olan ispatlarımız yalnızca $u$ ve $-u$ için düzey eşitsizliklerini kullandı. En küçük yapan bir fonksiyon bunları doğrudan sağlar. $B_\rho$ üzerinde $\eta = 1$ ve $B_r$'nin dışında $\eta = 0$ olan bir $\eta$ fonksiyonu için $u$'nun enerjisini $u - \eta (u - k)_+$'nınkiyle karşılaştırın. $a_0 |p|^2 \le G \le a_1 |p|^2$ ise karşılaştırma şunu verir:
$$ \int_{B_\rho} |\nabla (u - k)_+|^2 \, dx \le C \int_{B_r \setminus B_\rho} |\nabla (u - k)_+|^2 \, dx + \frac{C}{(r - \rho)^2} \int_{B_r} (u - k)_+^2 \, dx , $$ {#eq:edg-minimizer}
ve @exr:edq-hole alıştırmasındaki gibi deliği doldurmak @eq:edg-levels türünden bir eşitsizlik verir. Demek ki en küçük yapan bir fonksiyon, $G$ türevlenebilir olmasa, dolayısıyla bir denklem olmasa bile, Hölder süreklidir. N17, $|p|^2$ yerine $|p|^m$ olan enerjileri de ele alır; bunlar için denklem, $\nabla u = 0$ olan yerde dejenere olur.

---
title: Limit kümeleri
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/02-pbt-limit-sets.md
source_hash: "9b0154ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pbt-cycles kısmındaki örnekler bu bölümün sorusunu akla getirir: $t \to \infty$ iken bir çözüm nereye gider? Düzlemde, çözüm sınırlı kaldığında cevap kısadır. Çözüm bir denge noktasına, bir kapalı yörüngeye ya da yörüngelerle birbirine bağlanan denge noktalarından oluşan bir zincire gider. Soruyu kesinleştiren araç, çözümün istenildiği kadar geç zamanlarda yakınına geri döndüğü noktaların kümesidir.

## $\omega$-limit kümesi

::: definition def:pbt-omega-limit (Limit kümeleri)
$\boldsymbol{\xi} \in W$, çözümü her $t \ge 0$ için var olan bir nokta olsun. **$\omega$-limit kümesi** (omega-limit set) $\omega(\boldsymbol{\xi})$, $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ olacak şekilde $t_k \to \infty$ zamanlarının bulunduğu $\mathbf{q}$ noktalarının kümesidir. Çözüm her $t \le 0$ için var olduğunda, **$\alpha$-limit kümesi** (alpha-limit set) $\alpha(\boldsymbol{\xi})$, bazı $t_k \to -\infty$ zamanları için $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ olan $\mathbf{q}$ noktalarının kümesidir.
:::

::: lean def:pbt-omega-limit
:::

Bölüm 10, LaSalle ilkesini ispatlamak için $\omega$-limit kümesini kullandı. Adlar Yunan alfabesinin ilk ve son harflerinden gelir: uzak geçmiş için $\alpha$, uzak gelecek için $\omega$. $\boldsymbol{\xi}$ noktasının $\mathbf{f}$ için $\alpha$-limit kümesi, akışı $\varphi_{-t}$ olan ters alan $-\mathbf{f}$ için $\omega$-limit kümesidir. Bu yüzden $\omega$ hakkındaki her olgu $\alpha$ hakkında da bir olgu verir.

Denk bir biçim şudur:
$$ \omega(\boldsymbol{\xi}) = \bigcap_{s \ge 0} \overline{ \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \} } , $$ {#eq:pbt-omega-intersection}
çünkü bir nokta, ancak ve ancak çözüm ona istenildiği kadar geç zamanlarda istenildiği kadar yaklaşıyorsa her kuyruğun kapanışındadır. Mathlib'de kullanılan tanım budur: `omegaLimit atTop ϕ s`, `atTop` filtresinin kümeleri üzerinden görüntülerin kapanışlarının kesişimidir.

Limit kümesi yalnızca yörüngeye bağlıdır: her $s$ için $\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$, çünkü $t_k$ zamanlarını $s$ kadar kaydırmak yine sonsuza ıraksayan zamanlar verir. Üç tür örneği hesaplamak kolaydır.

- $\boldsymbol{\xi}$ bir denge noktasıysa $\omega(\boldsymbol{\xi}) = \{ \boldsymbol{\xi} \}$. $\varphi_t(\boldsymbol{\xi}) \to \mathbf{p}$ ise $\omega(\boldsymbol{\xi}) = \{ \mathbf{p} \}$.
- $\boldsymbol{\xi}$ bir periyodik yörünge $\Gamma$ üzerindeyse $\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi}) = \Gamma$: her $\varphi_s(\boldsymbol{\xi})$ noktası $\varphi_{s + kT}(\boldsymbol{\xi})$ noktalarının limitidir.
- @ex:pbt-polar örneğinde her $\boldsymbol{\xi} \ne \mathbf{0}$ için $\omega(\boldsymbol{\xi}) = \Gamma$, yani birim çemberdir. Yarıçap $1$'e yakınsarken açı bütün değerleri sonsuz kez dolaşır. $0 < |\boldsymbol{\xi}| < 1$ için ayrıca $\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ olur. $|\boldsymbol{\xi}| > 1$ için çözüm sonlu negatif zamanda her sınırlı kümeyi terk eder, bu yüzden $\alpha(\boldsymbol{\xi})$ tanımsızdır.

Çözüm sınırlı olmadığında $\omega(\boldsymbol{\xi})$ boş olabilir: $x' = 1$ için her çözüm sonsuza ıraksar. @lem:lyap-limit-set gereğince $t \ge 0$ için bir kompakt $K \subseteq W$ kümesinde kalan bir çözümün limit kümesi boş değildir, kompakttır, $K$ içindedir ve değişmezdir; çözüm de ona yakınsar. Bu olguların hiçbiri için düzleme gerek yoktur. Bir özellik daha her boyutta geçerlidir.

::: theorem thm:pbt-limit-set (Limit kümeleri bağlantılıdır) {lean="none: this library has only that the limit set is nonempty and lies in `K`, not that it is connected"}
$\boldsymbol{\xi}$ noktasının çözümü her $t \ge 0$ için bir kompakt $K \subseteq W$ kümesinde olsun. O zaman $\omega(\boldsymbol{\xi})$, $K$'nin boş olmayan, kompakt, bağlantılı ve değişmez bir alt kümesidir ve $t \to \infty$ iken $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \omega(\boldsymbol{\xi})) \to 0$ olur.
:::

::: proof
Bağlantılılık dışındaki her şey @lem:lyap-limit-set ile verilir. $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ ve $\Omega = \omega(\boldsymbol{\xi})$ yazalım. $\Omega = A \cup B$ olsun; $A$, $B$ boş olmayan, kapalı ve ayrık olsun. İkisi de kompakttır, bu yüzden $d = \operatorname{dist}(A, B) > 0$ olur. $g(\mathbf{y}) = \operatorname{dist}(\mathbf{y}, A)$ olsun. Bu, $A$ üzerinde $g = 0$ ve $B$ üzerinde $g \ge d$ olan sürekli bir fonksiyondur.

Çözüm, istenildiği kadar geç zamanlarda hem $A$'nın hem $B$'nin yakınına gelir. Bu yüzden $g(\mathbf{x}(s_k)) < d/2$ ve $g(\mathbf{x}(t_k)) > d/2$ olacak şekilde $s_1 < t_1 < s_2 < t_2 < \cdots \to \infty$ zamanları vardır. Ara değer teoremi gereğince $g(\mathbf{x}(\tau_k)) = d/2$ olan bir $\tau_k \in (s_k, t_k)$ vardır. $\mathbf{x}(\tau_k)$ noktaları $K$ içindedir, bu yüzden bir alt dizi bir $\mathbf{q}$ noktasına yakınsar. O zaman $\mathbf{q} \in \Omega$ ve $g(\mathbf{q}) = d/2$ olur. Ama $A$ üzerinde $g = 0$, $B$ üzerinde $g \ge d$ olduğundan $\mathbf{q} \notin A \cup B = \Omega$ olur. Bu bir çelişkidir.
:::

Kompaktlık önemlidir. @exr:pbt-connected alıştırmasında $|x| < 1$ şeridindeki bir çözüm, şeridin yukarısına ve aşağısına daha da uzanan giderek daha uzun halkalar çizerek dolanır. Onun $\omega$-limit kümesi $x = \pm 1$ doğru çiftidir ve bağlantılı değildir. Oradaki çözüm sınırlı değildir.

## Üç resim

@fig:pbt-omega, düzlemde ortaya çıkan üç tür limit kümesini gösteriyor. Solda çözüm kararlı bir odağa doğru spiral çizer ve $\omega(\boldsymbol{\xi})$ bir noktadır. Ortada bir limit çevrime doğru spiral çizer. Sağda ise $Q = [0, \pi]^2$ karesinin sınırına doğru dışa spiral çizer ve limit kümesi sınırın tamamıdır: köşelerdeki dört eyer ve onları birleştiren dört kenar.

::: figure fig:pbt-omega {fig=n4-pbt-omega panels=3 width=1.0}
Üç $\omega$-limit kümesi (vurgu renginde). (a) Kararlı bir odak: bir nokta. (b) @ex:pbt-polar içindeki limit çevrim. (c) $\varepsilon = 0.1$ için @eq:pbt-saddle-cycle sisteminde $(\pi/2, 1.2)$ noktasından başlayan çözüm karenin sınırına doğru dışa dolanır; sınır dört eyerden ve dört yörüngeden oluşan bir çevrimdir.
:::

\(c) panelindeki sistem şudur:
$$ \mathbf{x}' = J \nabla H - \varepsilon H \nabla H , \qquad H(x, y) = \sin x \sin y , \qquad J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , $$ {#eq:pbt-saddle-cycle}
Burada $\varepsilon > 0$'dır. İlk kısmı $H$'yi sabit tutan bir Hamilton sistemidir. İkinci kısmı $H > 0$ olan yerlerde $H$'yi aşağı iter:
$$ \frac{d}{dt} H(\mathbf{x}) = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2 , $$
çünkü $\mathbf{v} \cdot J \mathbf{v} = 0$'dır. $Q$'nun kenarları değişmezdir. Örneğin $x = 0$ kenarında $H = 0$ ve $\nabla H = (\sin y, 0)$ olur, bu yüzden $\mathbf{x}' = (0, -\sin y)$ çıkar ve bu kenara teğettir. $Q$'nun içinde $H$ pozitiftir ve tek kritik noktası, $H = 1$ olan $\mathbf{c} = (\pi/2, \pi/2)$ merkezindedir.

$\boldsymbol{\xi}$, $Q$'nun iç kısmında bir nokta olsun ve $\boldsymbol{\xi} \ne \mathbf{c}$ olsun. Çözüm değişmez kenarları geçemediği için kompakt $Q$ kümesinde kalır ve $H$ onun boyunca azalarak bir $L \ge 0$ limitine yakınsar. @thm:lyap-lasalle ispatındaki gibi $\omega(\boldsymbol{\xi})$ üzerinde $H = L$ olur. Bu küme değişmez olduğundan, $\omega(\boldsymbol{\xi})$ içindeki çözümler boyunca $\frac{d}{dt} H = 0$ olur. Yani $\omega(\boldsymbol{\xi})$'nin her noktasında $H \lVert \nabla H \rVert^2 = 0$ olur. $L > 0$ olsaydı limit kümesi $\{ \nabla H = 0 \} \cap Q^\circ = \{ \mathbf{c} \}$ içinde olurdu ve orada $H = 1 > H(\boldsymbol{\xi})$ olurdu; bu imkânsızdır. Demek ki $L = 0$ ve $\omega(\boldsymbol{\xi}) \subseteq \partial Q$. @fig:pbt-omega içindeki hesap, bunun $\partial Q$'nun tamamı olduğunu gösterir. Çözüm her kenarı ayırıcı eğrilere yakın izler, her köşeyi geçer ve her turda sınırın her noktasının yakınına bir kez geri gelir. Limit kümesi $(0,0)$, $(\pi, 0)$, $(\pi, \pi)$, $(0, \pi)$ eyerlerini içerir ve periyodik bir yörünge değildir. @sec:pbt-theorem kısmındaki Poincaré-Bendixson teoreminin denge noktalarını dışlamak zorunda olmasının nedeni budur.

::: check chk:pbt-limit-sets
1. $x' = -y$, $y' = x$ doğrusal sistemi için $\boldsymbol{\xi} = (1, 0)$ için $\omega(\boldsymbol{\xi})$ nedir?
2. $x' = -x$, $y' = y$ için hangi noktaların bir $\omega$-limit kümesi vardır ve bu küme nedir?
3. Sınırlı bir çözümün $\omega$-limit kümesi, iki farklı denge noktasının birleşiminden ve başka hiçbir şeyden oluşabilir mi?
:::

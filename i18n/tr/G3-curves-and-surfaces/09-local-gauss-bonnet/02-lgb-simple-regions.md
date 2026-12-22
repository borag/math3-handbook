---
title: Basit bölgeler
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/02-lgb-simple-regions.md
source_hash: "234a485f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel Gauss-Bonnet teoremi, bir yüzeyin, köşeli kapalı bir eğriyle sınırlanan bir bölgesi hakkındadır. Bu kısım bölgenin türünü ve köşelerdeki açıları belirler. Ayrıca köşeli dönen teğetler teoremini (@thm:gpc-hopf-piecewise) düzlemden bir haritaya taşır.

## Eğrisel çokgenler

::: definition def:lgb-curvilinear-polygon (Eğrisel çokgen)
$S$ yönlendirilmiş bir yüzey olsun. $S$ üzerinde bir **eğrisel çokgen** (curvilinear polygon), $0 \le s < s' < \ell$ için $\boldsymbol{\alpha}(s) \ne \boldsymbol{\alpha}(s')$ olan sürekli bir kapalı $\boldsymbol{\alpha} \colon [0, \ell] \to S$ eğrisi ile bir $0 = s_0 < s_1 < \dots < s_k = \ell$ bölüntüsünden oluşur. Her $i$ için $\boldsymbol{\alpha}$'nın $[s_{i-1}, s_i]$ üzerindeki $\boldsymbol{\alpha}_i$ kısıtlaması $C^2$ sınıfından olmalı ve $\lVert \boldsymbol{\alpha}_i' \rVert = 1$ olmalıdır. $\boldsymbol{\alpha}(s_i)$ noktaları eğrisel çokgenin [köşeleri]{.idx}, $\boldsymbol{\alpha}_i$ eğrileri ise [kenarlarıdır]{.idx}.
:::

::: lean def:lgb-curvilinear-polygon
:::

Yani parametre, her kenarda yay uzunluğudur. $\boldsymbol{\alpha}(s_i)$ köşesine eğri $\mathbf{T}_i^- = \boldsymbol{\alpha}_i'(s_i)$ birim teğetiyle gelir ve $\mathbf{T}_i^+ = \boldsymbol{\alpha}_{i+1}'(s_i)$ ile ayrılır. Burada son kenardan sonraki kenar birinci kenardır ve $s_k$, $s_0$ yerine geçer. $\mathbf{T}_i^+ = -\mathbf{T}_i^-$ olduğunda köşe bir sivri uçtur.

::: definition def:lgb-exterior-angle (Dış açı)
$\boldsymbol{\alpha}(s_i)$, sivri uç olmayan bir eğrisel çokgen köşesi olsun. Bu köşedeki **eğrisel çokgenin dış açısı** (exterior angle of a curvilinear polygon), şu eşitliği sağlayan $\theta_i \in (-\pi, \pi)$ sayısıdır:
$$ \mathbf{T}_i^+ = \cos\theta_i \, \mathbf{T}_i^- + \sin\theta_i \, (\mathbf{N} \times \mathbf{T}_i^-) . $$ {#eq:lgb-exterior-angle}
:::

::: lean def:lgb-exterior-angle
:::

$\lvert \theta_i \rvert$ sayısı $\mathbf{T}_i^-$ ile $\mathbf{T}_i^+$ arasındaki açıdır. Eğri köşede sola, yani $\mathbf{N} \times \mathbf{T}_i^-$ yönüne dönüyorsa $\theta_i > 0$ olur. Düzlemde $\mathbf{N} = (0, 0, 1)$ alınırsa $\mathbf{N} \times \mathbf{T}$ vektörü, $\mathbf{T}$'nin saat yönünün tersine $\pi/2$ döndürülmüşüdür ve $\theta_i$, @sec:gpc-turning-tangents kısmındaki $\varepsilon_i$ dış açısıdır. Eğrinin dönmediği bir köşede $\theta_i = 0$ olur. Bu yüzden bir çokgene köşe eklemek aşağıdaki toplamları değiştirmez. $\pi - \theta_i \in (0, 2\pi)$ sayısı, köşedeki [iç açıdır]{.idx}.

## Bir haritada basit bölgeler

::: definition def:lgb-simple-region (Basit bölge)
$\mathbf{x} \colon U \to S$ pozitif bir harita olsun. $\boldsymbol{\beta}$, $U$ içinde öyle bir kapalı eğri olsun ki $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ sivri ucu olmayan bir eğrisel çokgen olsun. $D$, $\boldsymbol{\beta}$ ile iç bölgesinin birleşimi olsun (@thm:jordan-curve) ve $D \subseteq U$ olsun. O zaman $R = \mathbf{x}(D)$ kümesine $S$'nin bir **basit bölge**si (simple region) denir. $\boldsymbol{\beta}$ saat yönünün tersine, yani $D$ solunda kalacak biçimde dönüyorsa $\boldsymbol{\alpha}$, $R$'nin [pozitif yönlendirilmiş sınırı]{.idx}dır.
:::

$D \subseteq U$ koşulu önemlidir. Kürenin bir enlem çembersi, @ex:lgb-latitude içindeki haritada kapalı bir eğridir. Ama onun kuzeyindeki kalot, bu haritanın kaçırdığı kuzey kutbunu içerir. Yine de kalot başka bir haritada basit bir bölgedir. Güney kutbundan alınan @prop:rsf-stereographic içindeki stereografik harita kalotun tamamını içerir ve enlem çembersinin bu haritadaki iç bölgesi bir dairedir.

$\mathbf{x}$ pozitif olduğundan diferansiyeli, $\mathbb{R}^2$'nin pozitif bir tabanını, $(\mathbf{w}_1 \times \mathbf{w}_2) \cdot \mathbf{N} > 0$ olan bir $\mathbf{w}_1, \mathbf{w}_2$ teğet düzlem tabanına götürür. Yani $\boldsymbol{\alpha}$, $R$'nin pozitif yönlendirilmiş sınırıysa $\mathbf{N} \times \boldsymbol{\alpha}'$ vektörü $R$'nin içine bakar: $\mathbf{N}$'nin gösterdiği taraftan bakıldığında bölge sınırının solunda kalır. @fig:lgb-polygon içindeki resim dört köşeli bir basit bölgeyi gösteriyor.

::: figure fig:lgb-polygon {fig=g3-lgb-polygon width=1.0}
(a) Bir haritanın $U$ tanım kümesinde, saat yönünün tersine dönülen dört köşeli bir $\boldsymbol{\beta}$ kapalı eğrisi. (b) Bunun $z = \frac14(u^2 - v^2)$ yüzeyi üzerindeki $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ görüntüsü; basit bir bölgeyi sınırlayan bir eğrisel çokgendir. Her köşede oklar $\mathbf{T}_i^-$ ve $\mathbf{T}_i^+$ vektörlerini verir, yay ise $\theta_i$ dış açısını işaretler.
:::

## Bir haritada dönen teğetler

$\boldsymbol{\alpha}$, bir basit bölgenin pozitif yönlendirilmiş sınırı olsun ve haritanın $\mathbf{e}_1$, $\mathbf{e}_2$ çatısı verilsin. Her $\boldsymbol{\alpha}_i$ kenarında, @sec:lgb-angles kısmındaki gibi $\varphi_i$, $\boldsymbol{\alpha}_i'$'nın $\mathbf{e}_1$'e göre bir açısı olsun. O zaman $\varphi_i(s_i) - \varphi_i(s_{i-1})$, teğetin kenar boyunca çatıya göre döndüğü açıdır.

::: theorem thm:lgb-turning-tangents-patch (Bir haritada dönen teğetler)
$\boldsymbol{\alpha}$, pozitif bir haritada bir basit bölgenin pozitif yönlendirilmiş sınırı olsun; dış açıları $\theta_1, \dots, \theta_k$ ve kenarlarının $\mathbf{e}_1$'e göre açıları $\varphi_i$ olsun. O zaman
$$ \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-turning}
:::

::: proof
Fikir şudur: haritanın birinci temel formunu düzlemin standart iç çarpımına dönüştürürüz. Orada @thm:gpc-hopf-piecewise uygulanır. Yol boyunca @eq:lgb-turning eşitliğinin sol tarafını izleriz.

$0 \le \tau \le 1$ ve $(u, v) \in U$ için $g_\tau$, $\mathbb{R}^2$ üzerinde matrisi şu olan iç çarpım olsun:
$$ (1 - \tau) \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + \tau \begin{pmatrix} E & F \\ F & G \end{pmatrix} . $$
İki matris de pozitif tanımlı olduğundan bu iç çarpım da pozitif tanımlıdır. $\mathbf{f}_1$, $(1, 0)$'ın $g_\tau$ için uzunluğu $1$ olan katı olsun. $\mathbf{f}_2$ ise $g_\tau$ için uzunluğu $1$ olan, $\mathbf{f}_1$'e $g_\tau$ için ortogonal olan ve $\mathbf{f}_1$, $\mathbf{f}_2$'yi $\mathbb{R}^2$'nin pozitif bir tabanı yapan vektör olsun. Bu vektörler $\tau$ ve $(u, v)$'ye sürekli olarak bağlıdır. $\boldsymbol{\beta}$'nın hızını bu çatıda ölçün: $i$ kenarında şu olsun:
$$ \mathbf{c}_i(\tau, s) = \frac{\big( g_\tau(\boldsymbol{\beta}', \mathbf{f}_1), \ g_\tau(\boldsymbol{\beta}', \mathbf{f}_2) \big)}{\sqrt{g_\tau(\boldsymbol{\beta}', \boldsymbol{\beta}')}} \in S^1 , $$
Burada $\mathbf{f}_1$, $\mathbf{f}_2$ ve $g_\tau$, $\boldsymbol{\beta}(s)$ noktasında alınır ve $\boldsymbol{\beta}' = \boldsymbol{\beta}_i'(s)$'dir. Bu, kompakt ve dışbükey olan $[0, 1] \times [s_{i-1}, s_i]$ dikdörtgeni üzerinde süreklidir. @thm:gpc-lifting gereğince bunun sürekli bir $\varphi_i(\tau, s)$ açı fonksiyonu vardır. Bir köşede $\theta_i(\tau) \in (-\pi, \pi)$, $\mathbf{c}_i(\tau, s_i)$'den $\mathbf{c}_{i+1}(\tau, s_i)$'ye olan açı olsun. Bu iyi tanımlıdır, çünkü iki vektör hiçbir zaman zıt yönlü değildir. Gerçekten de iki vektör ancak ve ancak $\boldsymbol{\beta}_{i+1}'(s_i)$, $\boldsymbol{\beta}_i'(s_i)$'nın negatif bir katı ise zıt yönlüdür. Bu koşul $\tau$'ya bağlı değildir ve $\tau = 1$ için köşeyi bir sivri uç yapardı. Zıt yönlü olmayan iki birim vektörün açısı onlara sürekli olarak bağlıdır, bu yüzden $\theta_i$ süreklidir. Şunu tanımlayın:
$$ I(\tau) = \sum_{i=1}^{k} \big( \varphi_i(\tau, s_i) - \varphi_i(\tau, s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i(\tau) . $$
Bu, $\tau$'nun sürekli bir fonksiyonudur. Her $\tau$ için $2\pi$'nin bir katıdır. Gerçekten de $\varphi_i(\tau, s_i) + \theta_i(\tau)$ sayısı $\mathbf{c}_{i+1}(\tau, s_i)$'nin bir açısıdır, bu yüzden $\varphi_{i+1}(\tau, s_i)$'den $2\pi$'nin bir katı kadar farklıdır. Toplam, $\mathbf{c}_1(\tau, 0)$'ın bir açısından aynı vektörün başka bir açısına kadar sadeleşir. Bir aralık üzerinde değerleri $2\pi\mathbb{Z}$ içinde olan sürekli bir fonksiyon sabittir, yani $I(0) = I(1)$.

$\tau = 0$ için çatı standart tabandır, $\mathbf{c}_i$ düzlemde $\boldsymbol{\beta}$'nın birim teğetidir ve $\theta_i(0)$ onun dış açısıdır. Yani $I(0)$, $\boldsymbol{\beta}$ için @eq:gpc-hopf-piecewise eşitliğinin sol tarafıdır. $\boldsymbol{\beta}$ saat yönünün tersine döndüğü için bu değer $2\pi$'dir.

$\tau = 1$ için $g_1$ iç çarpımı birinci temel formdur. Bu yüzden $d\mathbf{x}$, $(\mathbb{R}^2, g_1)$ uzayını standart iç çarpımlı teğet düzlemin üzerine götürür ve uzunlukları ile açıları korur. $(1, 0)$'ı $\mathbf{x}_u$'ya götürür, yani $\mathbf{f}_1$'i $\mathbf{e}_1$'e götürür. $\mathbf{f}_2$'yi, $\mathbf{e}_1$'e dik bir birim vektöre götürür. Harita pozitif olduğundan bu vektör $\mathbf{e}_1 \times d\mathbf{x}(\mathbf{f}_2) = \mathbf{N}$ olan vektördür, yani $\mathbf{e}_2$'dir. Böylece $\mathbf{c}_i(1, s) = (\boldsymbol{\alpha}' \cdot \mathbf{e}_1, \ \boldsymbol{\alpha}' \cdot \mathbf{e}_2)$ olur ve açı fonksiyonları teoremdeki $\varphi_i$ açılarıdır. $\mathbf{e}_1$, $\mathbf{e}_2$ çatısında $\mathbf{T} \mapsto \mathbf{N} \times \mathbf{T}$ dönüşümü $\pi/2$ kadar döndürmedir, bu yüzden $\theta_i(1)$, @def:lgb-exterior-angle içindeki dış açıdır. Yani $I(1)$, @eq:lgb-turning eşitliğinin sol tarafıdır ve $I(0) = 2\pi$'ye eşittir.
:::

İspat yalnızca birinci temel formu, $g_\tau$ iç çarpımları aracılığıyla kullanır. Dolayısıyla teorem, yüzeyin açıları hakkında bir ifadedir: teğetin bir çatıya göre dönmesi ile dış açılar, yüzey nasıl bükülürse bükülsün, toplamda $2\pi$ eder.

::: check chk:lgb-simple-regions
1. Düzlemde bir kare saat yönünde dolaşılıyor. Dış açıları nedir ve @eq:lgb-turning eşitliğinin sol tarafı kaçtır?
2. Kürenin ekvatoru, @ex:lgb-latitude içindeki haritayla, o haritada neden bir basit bölgenin sınırı değildir?
3. Bir eğrisel çokgenin üç köşesi var ve iç açıları $\frac{\pi}{2}$, $\frac{\pi}{2}$ ve $\frac{\pi}{3}$'tür. Dış açılarını bulun.
:::

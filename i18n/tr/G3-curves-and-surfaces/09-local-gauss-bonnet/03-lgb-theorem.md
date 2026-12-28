---
title: Yerel Gauss-Bonnet teoremi
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/03-lgb-theorem.md
source_hash: "99d73f8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi parçaları birleştiriyoruz. Basit bir bölgenin sınırı boyunca jeodezik eğrilik, teğetin çatıya göre dönmesi ile $a u' + b v'$ teriminin toplamıdır (@eq:lgb-kappa-g). Dönme, $2\pi$ eksi dış açılar kadar toplanır (@thm:lgb-turning-tangents-patch) ve Green teoremi $a\,du + b\,dv$ integralini Gauss eğriliğinin integraline çevirir (@eq:lgb-frame-curvature).

## Teorem

::: theorem thm:lgb-gauss-bonnet (Yerel Gauss-Bonnet teoremi)
$R$, yönlendirilmiş bir $S$ yüzeyinin basit bir bölgesi olsun. $\boldsymbol{\alpha}$ da onun pozitif yönlendirilmiş sınırı olsun; kenarları $[s_{i-1}, s_i]$ üzerindeki $\boldsymbol{\alpha}_i$ eğrileri, jeodezik eğriliği $\kappa_g$, dış açıları $\theta_1, \dots, \theta_k$ olsun. O zaman
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g(s)\,ds + \iint_R K\,dA + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-gauss-bonnet}
:::

::: proof
$\mathbf{x} \colon U \to S$ pozitif harita ve $D \subseteq U$, @def:lgb-simple-region içindeki bölge olsun. $R = \mathbf{x}(D)$ ve $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$ olsun. $i$ kenarında $\varphi_i$, $\boldsymbol{\alpha}_i'$ vektörünün $\mathbf{e}_1$'e göre bir açısı olsun. @eq:lgb-kappa-g gereğince şu eşitlik geçerlidir:
$$ \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \varphi_i(s_i) - \varphi_i(s_{i-1}) + \int_{s_{i-1}}^{s_i} \Big( a\frac{du}{ds} + b\frac{dv}{ds} \Big) ds . $$
Son integrallerin bütün kenarlar üzerindeki toplamı, $(a, b)$ alanının $D$ çevresinde saat yönünün tersine dolanan kapalı $\boldsymbol{\beta} = (u, v)$ eğrisi boyunca eğrisel integralidir. $a$ ve $b$ fonksiyonları $D$'yi içeren $U$ üzerinde pürüzsüzdür. Bu yüzden Green teoremi (@thm:green-general) ve @eq:lgb-frame-curvature şunu verir:
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_D K\sqrt{EG - F^2}\,du\,dv = -\iint_R K\,dA , $$
burada son adım, bir yüzey bölgesi üzerindeki integralin tanımıdır (@def:ffm-area). Böylece şunu elde ederiz:
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) - \iint_R K\,dA , $$
@thm:lgb-turning-tangents-patch ise sağdaki ilk toplamın yerine $2\pi - \sum \theta_i$ koyar.
:::

@eq:lgb-gauss-bonnet ile verilen önermeye **yerel Gauss-Bonnet teoremi** (local Gauss-Bonnet theorem) denir. Üç teriminin her biri yalnızca birinci temel forma bağlıdır: jeodezik eğrilik (Bölüm 8), Gauss eğriliği (Theorema Egregium) ve açılar. Bu yüzden teorem içseldir ve bir yüzey parçası esnetilmeden bükülse de değişmeden geçerlidir. Köşesi olmayan pürüzsüz bir sınır için teorem şöyle yazılır:
$$ \oint \kappa_g\,ds + \iint_R K\,dA = 2\pi . $$
Düzlemde $K = 0$ ve $\kappa_g$ işaretli eğriliktir. Teorem, $C^2$ sınıfından eğriler için köşeli dönen teğetler teoremidir (@thm:gpc-hopf-piecewise). Bir yüzeyde, bölgede $K > 0$ ise bölgenin sınırı düzlemdekinden daha az döner, $K < 0$ ise daha çok döner. Aradaki farkı bölgedeki Gauss eğriliği tamamlar.

İspatta iki noktaya yeniden bakmaya değer. $\mathbf{e}_1$, $\mathbf{e}_2$ çatısı ile $a$ ve $b$ fonksiyonları haritaya bağlıdır ama birbirini götürür: ilk toplamda ve eğrisel integralde zıt işaretlerle görünürler. Dönme sayısı $2\pi$ ise düzlemden gelir. Orada Hopf teoremi (@thm:gpc-hopf) onu verir ve @thm:lgb-turning-tangents-patch içindeki deformasyon onu yüzeye taşır. $R$'nin tek bir haritada yer alması koşulu iki yerde kullanılır: çatı için ve Green teoremi için. Bölüm 10 bu koşulu kaldırır.

## Yarım küre

::: proposition prop:lgb-hemisphere (Yarım küre) {lean="none: Lean checks only that the geodesic curvature of the equator is 0, not the region x(D), the turning of the tangent, the line integral or the integral of K over the hemisphere"}
$R$, dışa bakan normalli birim küre $S^2$'nin üst yarısı $z \ge 0$ olsun. $\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$, @prop:rsf-stereographic içindeki güney kutbundan alınan harita olsun. O zaman $R$, birim disk $D$ için $\mathbf{x}(D)$ basit bölgesidir. Sınırı boyunca, yani yukarıdan bakıldığında saat yönünün tersine dolanılan ekvator boyunca:

1. teğetin $\mathbf{e}_1$'e göre açısı $2\pi$ kadar döner ve $\oint a\,du + b\,dv = -2\pi$ olur;
2. jeodezik eğrilik $0$'dır ve $\iint_R K\,dA = 2\pi$ olur.

Böylece @eq:lgb-gauss-bonnet içindeki üç terim $0$, $2\pi$ ve $0$'dır.
:::

::: proof
$\mathbf{x}(0, 0) = (0, 0, 1)$ noktasında harita normali $(0, 0, 1)$'dir, yani dışa bakan normaldir. Harita bağlantılı olduğundan pozitiftir. Üçüncü koordinat ancak ve ancak $u^2 + v^2 \le 1$ ise $\ge 0$ olur. Dolayısıyla $R = \mathbf{x}(D)$ ve birim çember ekvatora gider. @eq:rsf-stereo-metric gereğince harita, $r^2 = u^2 + v^2$ olmak üzere $\lambda = 2/(1 + r^2)$ ile izotermaldir. Yani $\mathbf{e}_1 = \mathbf{x}_u/\lambda$ ve $d\mathbf{x}$, $\lambda$ ile bir dönmenin çarpımıdır. Bu da düzlem vektörleri arasındaki açıları korur. Teğetin $\mathbf{e}_1$'e göre açısı, birim çemberin teğetinin $(1, 0)$'a göre açısıdır ve $2\pi$ kadar döner.

@eq:lgb-isothermal eşitliğinden önceki açıklamaya göre $a\,du + b\,dv = -(\log\lambda)_v\,du + (\log\lambda)_u\,dv$ olur. Birim çember üzerinde, $u = \cos t$, $v = \sin t$ ile bu, $\log\lambda$'nın dışa doğru yarıçap boyunca türevinin $dt$ ile çarpımıdır. $\log\lambda = \log 2 - \log(1 + r^2)$ olduğundan bu türev $r = 1$ için $-2r/(1 + r^2) = -1$'dir. Böylece $\oint a\,du + b\,dv = -2\pi$.

@eq:lgb-kappa-g gereğince $\kappa_g$'nin integrali $2\pi - 2\pi = 0$'dır. Ekvator bir büyük çemberdir, dolayısıyla jeodeziktir. Gerçekten de $z = 0$ düzlemine göre simetri $R$'yi alt yarıya götürür ve ekvatoru korur, bu yüzden her noktada $\kappa_g = 0$'dır. Birim kürede $K = 1$'dir ve $\iint_R K\,dA$, yarım kürenin alanı olan $2\pi$'dir.
:::

Aynı hesap her $z \ge \sin v_0$ kalotu için de işler. Sınırının jeodezik eğriliği @ex:lgb-latitude içindeki sabit $\tan v_0$, uzunluğu $2\pi\cos v_0$'dır. Böylece $\oint \kappa_g\,ds = 2\pi\sin v_0$ olur ve kalotun alanı $2\pi(1 - \sin v_0)$'dır. Toplam $2\pi$'dir. @exr:lgb-latitude-region alıştırması ayrıntıları istiyor. @fig:lgb-opening içindeki resim üç köşeli bir bölgeyi gösteriyor ve bir sonraki kısım bu tür bölgeleri ele alır.

::: check chk:lgb-theorem
1. Birim kürenin basit bir bölgesinin pürüzsüz bir sınırı var ve $\oint \kappa_g\,ds = \pi$. Alanı kaçtır?
2. Düzlemde yarıçapı $r$ olan bir diskin sınırının eğriliği sabit $1/r$'dir. @eq:lgb-gauss-bonnet eşitliğini kontrol edin.
3. Pürüzsüz sınırlı basit bir bölge, $K \le 0$ olan bir yüzey üzerinde yer alıyor. $\oint \kappa_g\,ds \ge 2\pi$ olduğunu gösterin.
:::

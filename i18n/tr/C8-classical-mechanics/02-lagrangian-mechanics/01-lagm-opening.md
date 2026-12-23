---
title: "Kısıtlar ve konfigürasyonlar"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/01-lagm-opening.md
source_hash: "8c1e180b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzaydaki $N$ noktanın oluşturduğu bir sistemin konumu $\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N) \in \mathbb{R}^d$'dir; burada $d = 3N$'dir, bir düzlemdeki noktalar için ise $d = 2N$'dir. Çubuklar, raylar ve yüzeyler noktaların her yere gitmesine izin vermez. Bu kısım geriye kalan konumları betimler [@arnold1989, §§17-18].

## Holonom kısıtlar

Uzunluğu $\ell$ olan bir sarkacın topu $x^2 + y^2 = \ell^2$ denklemini korur. Bu, konumlar arasında bir denklemdir ve içinde hız vektörleri geçmez.

::: definition def:lagm-holonomic-constraint (Holonom kısıt)
$W \subseteq \mathbb{R}^d$ açık, $\mathbf{g} = (g_1, \dots, g_k) \colon W \to \mathbb{R}^k$ pürüzsüz ve $\mathbf{c}$, $\mathbf{g}^{-1}(\mathbf{c})$ boş olmamak üzere, $\mathbf{g}$'nin bir [[regular-value|regüler değeri]] olsun. $\mathbf{g}$ ve $\mathbf{c}$ ile verilen **holonom kısıt** (holonomic constraint), konumun şunu sağlaması koşuludur:
$$ \mathbf{g}(\mathbf{x}(t)) = \mathbf{c} \qquad \text{şu anların her birinde: } t . $$ {#eq:lagm-constraint}
:::

::: lean def:lagm-holonomic-constraint
:::

Bir regüler değerde $\nabla g_1(\mathbf{x}), \dots, \nabla g_k(\mathbf{x})$ gradyanları seviye kümesinin her noktasında doğrusal bağımsızdır. Demek ki kısıtın hiçbir denklemi, birinci mertebeden bile, bir başkasını yinelemez.

::: definition def:lagm-configuration-space (Konfigürasyon uzayı)
@eq:lagm-constraint kısıtlı bir sistemin **konfigürasyon uzayı** (configuration space) $Q = \mathbf{g}^{-1}(\mathbf{c})$'dir. @thm:sie-regular-level-set gereğince bu, $\mathbb{R}^d$'nin, boyutu $n = d - k$ olan bir [[embedded-submanifold|gömülü altmanifoldudur]] ve teğet uzayları şunlardır:
$$ T_{\mathbf{x}}Q = \{ \mathbf{v} \in \mathbb{R}^d : \nabla g_j(\mathbf{x}) \cdot \mathbf{v} = 0 \text{, şunlar için: } j = 1, \dots, k \} . $$ {#eq:lagm-tangent}
Kısıt yoksa $Q$, $\mathbb{R}^d$'nin bir açık kümesidir. $n$ sayısı sistemin serbestlik derecelerinin sayısıdır.
:::

::: lean def:lagm-configuration-space
:::

::: example ex:lagm-spaces (Dört konfigürasyon uzayı)
1. Düzlem sarkacı: $\mathbb{R}^2$'de $\lvert\mathbf{x}\rvert^2 = \ell^2$. $2\mathbf{x}$ gradyanı orada $\mathbf{0}$ değildir. Demek ki $Q$ bir çemberdir ve $n = 1$'dir.
2. Çubuğu her yöne dönen küresel sarkaç: $\mathbb{R}^3$'te $\lvert\mathbf{x}\rvert^2 = \ell^2$. Demek ki $Q$ bir küredir (@thm:smf-sphere) ve $n = 2$'dir.
3. Bir düzlemdeki çift sarkaç: $\mathbb{R}^4$'te $\lvert\mathbf{x}_1\rvert^2 = \ell_1^2$ ve $\lvert\mathbf{x}_2 - \mathbf{x}_1\rvert^2 = \ell_2^2$. $\mathbf{x}_1 \ne \mathbf{0}$ ve $\mathbf{x}_2 \ne \mathbf{x}_1$ olduğundan $(2\mathbf{x}_1, \mathbf{0})$ ve $2(\mathbf{x}_1 - \mathbf{x}_2, \mathbf{x}_2 - \mathbf{x}_1)$ gradyanları bağımsızdır. Demek ki $n = 2$'dir. @exr:lagm-torus alıştırmasında $Q$'nun @ex:smf-torus örneğindeki $T^2$ simidi olduğunu gösterirsiniz.
4. $\mathbf{0}$ noktası sabit olan bir katı cisim: cismin ilk konumunda noktaları $\mathbf{b}_1, \dots, \mathbf{b}_N$'de olsun ve bunlar hep birlikte $\mathbf{0}$'dan geçen tek bir doğru üzerinde bulunmasın. Başka her konum, tam olarak bir $A$ dönmesiyle $\mathbf{x}_i = A\mathbf{b}_i$'dir. Demek ki $Q = SO(3)$'tür; bu, $3$ boyutlu kompakt bir manifolddur (@thm:smf-so3). Serbest bir cismin ayrıca kütle merkezinin konumu vardır ve $Q = \mathbb{R}^3 \times SO(3)$'ün boyutu $6$'dır.
:::

Madde 4'te konumlar arasındaki denklemleri yazmadık. Önemli olan manifolddur, onu kesip çıkaran $\mathbf{g}$ fonksiyonları değil.

## Genelleştirilmiş koordinatlar

::: definition def:lagm-generalized-coordinates (Genelleştirilmiş koordinatlar)
Konfigürasyon uzayı $Q$ olan bir sistem için, $Q$'nun bir [[smooth-chart|pürüzsüz haritasının]] $q = (q^1, \dots, q^n)$ koordinatlarına **genelleştirilmiş koordinatlar** (generalized coordinates) denir. Haritadaki bir hareket için $q(t)$, genelleştirilmiş hızlar için $q'(t)$ yazarız. Haritanın tersi, $\mathbb{R}^d$'ye giden bir $\mathbf{x} = \mathbf{X}(q)$ dönüşümüdür ve $\partial \mathbf{X}/\partial q^i$ vektörleri $T_{\mathbf{x}}Q$'nun bir tabanını oluşturur.
:::

::: lean def:lagm-generalized-coordinates
:::

Son ifade geçerlidir, çünkü $\mathbf{X}$, $Q$'nun içerme dönüşümünün bir haritadaki yazılışıdır. İçerme bir daldırmadır ve diferansiyeli koordinat vektörlerini $\partial\mathbf{X}/\partial q^i$'ye götürür. @fig:lagm-pendulums üç sarkacın koordinatlarını gösteriyor. Açıları en alçak konumdan ölçeriz ve üçüncü eksen yukarı yönelir:
$$ \begin{aligned} \text{sarkaç:} \quad & \mathbf{X}(q) = \ell(\sin q, -\cos q) , \\ \text{çift sarkaç:} \quad & \mathbf{X}_1 = \ell(\sin\theta_1, -\cos\theta_1) , \quad \mathbf{X}_2 = \mathbf{X}_1 + \ell(\sin\theta_2, -\cos\theta_2) , \\ \text{küresel sarkaç:} \quad & \mathbf{X}(\theta, \varphi) = \ell(\sin\theta\cos\varphi, \sin\theta\sin\varphi, -\cos\theta) . \end{aligned} $$ {#eq:lagm-pendulum-charts}
Burada çift sarkacın iki eşit çubuğu vardır. Açılarının ikisi de düşeyden ölçülür; $\theta_2$ üst çubuktan ölçülmez.

::: figure fig:lagm-pendulums {fig=c8-lagm-pendulums width=1.0}
Üç sarkaç ve genelleştirilmiş koordinatları. (a) Bir $q$ açısı. (b) Her biri düşeyden ölçülen iki açı. (c) Düşeyden ölçülen $\theta$ açısı ve düşeyin etrafındaki $\varphi$ açısı. Kesikli çember, aynı $\theta$'lı konumların çemberidir.
:::

::: pitfall pit:lagm-one-chart (Bir harita nadiren yeter)
$(-\pi, \pi)$'deki $q$ açısı dik konumu dışarıda bırakır ve tek başına hiçbir harita bir çemberi, bir simidi ya da bir küreyi örtmez. $\theta, \varphi$ koordinatları da $\partial\mathbf{X}/\partial\varphi = \mathbf{0}$ olan iki kutupta başarısız olur. Koordinatların başarısızlığı mekaniğin başarısızlığı değildir: bir kutbun yakınında $(x, y)$ gibi başka bir harita kullanırsınız.
:::

Bazı kısıtlar holonom değildir. Bir masa üzerinde yuvarlanan bir disk, hızları arasındaki bir denklemi korur. @exr:lagm-rolling-disk alıştırmasında, konumlar arasındaki hiçbir denklemin onun yerini alamayacağını ispatlarsınız.

::: check chk:lagm-opening
1. İki nokta uzayda hareket ediyor ve uzunluğu $1$ olan bir çubukla birleştirilmiş. $Q$'nun boyutunu bulun. Bu hangi manifolddur?
2. $\mathbb{R}^2$ üzerinde $g(x, y) = x^2 - y^2$ için $g = 0$, @def:lagm-holonomic-constraint anlamında bir holonom kısıt mıdır? Peki $g = 1$?
3. Küresel sarkaç için $\partial\mathbf{X}/\partial\theta$ ve $\partial\mathbf{X}/\partial\varphi$'yi hesaplayın ve küreye teğet olduklarını kontrol edin.
:::

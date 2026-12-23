---
title: "D'Alembert ilkesi"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/02-lagm-dalembert.md
source_hash: "ff155364"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çubuk topu, hiçbir formülün önceden vermediği bir kuvvetle çeker: kuvvet harekete bağlıdır. Onun için bir yasa gerekir. Yasa, böyle bir kuvvetin hangi yöne yönelebileceğini söyler [@arnold1989, §21].

## Kuvvetler ve yer değiştirmeler

Bütün konumlar için birlikte $\mathbf{x} \in \mathbb{R}^d$ yazarız; $m$ ise her noktanın kütlesini onun yerlerinde taşıyan köşegen matristir. Nokta, $\mathbb{R}^d$'nin iç çarpımıdır. O zaman $m\mathbf{x}''$'nün elemanları $m_i \mathbf{x}_i''$'dür ve kinetik enerji $T = \frac12 \mathbf{x}' \cdot m\mathbf{x}'$'dür. Yer çekimi gibi bilinen kuvvetler $\mathbf{F}(\mathbf{x}, \mathbf{x}', t)$ vektörünü oluşturur.

::: definition def:lagm-virtual-displacement (Sanal yer değiştirme)
$Q \subseteq \mathbb{R}^d$ bir sistemin konfigürasyon uzayı olsun. $\mathbf{x} \in Q$ konumundaki bir $\mathbf{w} \in T_{\mathbf{x}}Q$ [[tangent-vector-manifold|teğet vektörüne]] **sanal yer değiştirme** (virtual displacement) denir.
:::

::: lean def:lagm-virtual-displacement
:::

Bir sanal yer değiştirme, $Q$'da $\mathbf{x}$'ten geçen bir eğrinin hız vektörüdür (@prop:sie-tangent-subspace). Hareketin hız vektörü olmak zorunda değildir. Sistemin şimdi hareket etseydi nasıl hareket edebileceğini söyler; eski kitaplar onun için $\delta\mathbf{x}$ yazar.

::: definition def:lagm-ideal-constraint (İdeal kısıt)
$\mathbf{x}(t)$, $Q$'da pürüzsüz bir eğri olsun. Eğri boyunca **kısıt kuvveti** (constraint force) şudur:
$$ \mathbf{R}(t) = m\mathbf{x}''(t) - \mathbf{F}(\mathbf{x}(t), \mathbf{x}'(t), t) . $$ {#eq:lagm-constraint-force}
$\mathbf{R}(t)$ sanal yer değiştirmeler üzerinde iş yapmıyorsa, yani bütün $t$'ler ve bütün $\mathbf{w} \in T_{\mathbf{x}(t)}Q$'lar için $\mathbf{R}(t) \cdot \mathbf{w} = 0$ ise, kısıta eğri boyunca ideal kısıt denir. O zaman eğri, ideal kısıtlı sistemin bir hareketidir.
:::

::: lean def:lagm-ideal-constraint
:::

$\mathbf{R}$ kuvveti, $m\mathbf{x}'' = \mathbf{F} + \mathbf{R}$ Newton denklemlerinin geçerli olması için $\mathbf{F}$'ye eklenmesi gerekendir. Eklemleri serbest bir çubuk ve sürtünmesiz bir ray idealdir. Sürtünmeli bir ray ideal değildir, çünkü sürtünme, $Q$'ya teğet olan hız vektörüne zıt yönelir. Bir kısıt, sistemi $Q$'nun yakınında tutan güçlü yaylarla da yapılabilir. Sonsuz güçlü yayların limitinde, $Q$ üzerinde $Q$'ya teğet bir hız vektörüyle başlayan bir hareket ideal bir kısıta uyar [@arnold1989, §17].

## İlke

::: theorem thm:lagm-dalembert (D'Alembert ilkesi)
$\mathbf{x}(t)$, $Q \subseteq \mathbb{R}^d$ konfigürasyon uzayında pürüzsüz bir eğri olsun. Aşağıdakiler denktir.

1. Eğri, ideal kısıtlı sistemin bir hareketidir.
2. Her $t$ anında $m\mathbf{x}'' - \mathbf{F}$ vektörü $\mathbf{x}(t)$'de $Q$'ya normaldir:
$$ (m\mathbf{x}'' - \mathbf{F}) \cdot \mathbf{w} = 0 \qquad \text{şu sanal yer değiştirmelerin her biri için: } \mathbf{w} \in T_{\mathbf{x}(t)}Q . $$ {#eq:lagm-dalembert}
3. Her $t$ anında, $\mathbf{x}(t)$'deki, tersi $\mathbf{X}$ olan bir haritada, $i = 1, \dots, n$ için $n$ tane $(m\mathbf{x}'' - \mathbf{F}) \cdot \partial\mathbf{X}/\partial q^i = 0$ denklemi geçerlidir.
:::

::: proof
Eğri 1'i sağlasın. @eq:lagm-constraint-force gereğince $m\mathbf{x}'' - \mathbf{F} = \mathbf{R}$'dir ve @def:lagm-ideal-constraint gereğince her $\mathbf{w} \in T_{\mathbf{x}(t)}Q$ için $\mathbf{R} \cdot \mathbf{w} = 0$'dır. Bu 2'dir. Tersine, 2 geçerli olsun ve $\mathbf{R} = m\mathbf{x}'' - \mathbf{F}$ koyun. O zaman Newton denklemleri $\mathbf{F} + \mathbf{R}$ kuvvetiyle geçerlidir ve $\mathbf{R}$ sanal yer değiştirmeler üzerinde iş yapmaz. Bu 1'dir.

$\partial\mathbf{X}/\partial q^i$ vektörleri $T_{\mathbf{x}(t)}Q$'dadır, dolayısıyla 2, 3'ü verir. @def:lagm-generalized-coordinates gereğince bir taban oluştururlar ve @eq:lagm-dalembert eşitliğinin sol tarafı $\mathbf{w}$'ye göre doğrusaldır. Demek ki 3, 2'yi verir.
:::

::: lean thm:lagm-dalembert
:::

Teoremin 2. maddesine **d'Alembert ilkesi** (d'Alembert's principle) denir. İçinde bilinmeyen kuvvet yoktur. @fig:lagm-dalembert içindeki resimde $\mathbf{F}$ ve $m\mathbf{x}''$, $Q$'ya teğet ya da normal olmak zorunda değildir, ama farkları normaldir. $m\mathbf{x}'' = \mathbf{0}$ için ilke dengeyi betimler: bilinen kuvvetler hiçbir sanal yer değiştirme üzerinde iş yapmaz.

::: figure fig:lagm-dalembert {fig=c8-lagm-dalembert width=0.8}
Bir küre üzerindeki bir nokta için d'Alembert ilkesi. $\mathbf{w}$ sanal yer değiştirmesi $\mathbf{x}$'teki teğet düzlemdedir. $\mathbf{F}$ kuvveti aşağı, $m\mathbf{x}''$ ise kürenin içine yönelir. $m\mathbf{x}'' - \mathbf{F}$ farkı düzleme normaldir.
:::

## Kuvvetin büyüklüğü

İlke, kısıt kuvvetini denklemlerden kaldırır. Onu bilmek istediğimizde, örneğin kopmayacak bir ip seçmek için, kısıtın gradyanları onu geri verir.

::: proposition prop:lagm-constraint-force (Çarpanlarla kısıt kuvveti)
$Q = \mathbf{g}^{-1}(\mathbf{c})$, @def:lagm-configuration-space içindeki gibi ve $\mathbf{x}(t)$, ideal kısıtlı bir hareket olsun. Her anda şu eşitliği sağlayan biricik $\lambda_1, \dots, \lambda_k$ sayıları vardır:
$$ m\mathbf{x}'' - \mathbf{F} = \mathbf{R} = \lambda_1 \nabla g_1(\mathbf{x}) + \dots + \lambda_k \nabla g_k(\mathbf{x}) . $$ {#eq:lagm-multipliers}
Bunlar, $i = 1, \dots, k$ için, şu doğrusal sistemi çözer:
$$ \sum_{j=1}^k \bigl( \nabla g_i \cdot m^{-1} \nabla g_j \bigr) \lambda_j = -\mathbf{x}' \cdot D^2 g_i(\mathbf{x}) \, \mathbf{x}' - \nabla g_i \cdot m^{-1}\mathbf{F} , $$ {#eq:lagm-multiplier-system}
burada $D^2 g_i$, ikinci kısmi türevlerin matrisidir. Bu sistemin matrisi pozitif tanımlıdır.
:::

::: proof
$t$'yi sabit tutun ve $\mathbf{a} = \mathbf{x}(t)$, $\mathbf{R} = \mathbf{R}(t)$ olsun. $\mathbf{a} = \mathbf{X}(q_0)$'daki bir haritada Taylor formülü, $\mathbf{w} \in T_{\mathbf{a}}Q$ ile $\mathbf{X}(q) - \mathbf{a} = \mathbf{w} + O(\lvert q - q_0\rvert^2)$ verir. $\mathbf{R} \cdot \mathbf{w} = 0$ ve $\mathbf{X}$ bir daldırma olduğundan, $\mathbf{a}$'ya yakın $\mathbf{y} \in Q$ için $\lvert \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) \rvert \le K\lvert \mathbf{y} - \mathbf{a}\rvert^2$ olan bir $K$ sabiti vardır. Demek ki
$$ f(\mathbf{y}) = \mathbf{R} \cdot (\mathbf{y} - \mathbf{a}) - (K + 1)\lvert \mathbf{y} - \mathbf{a}\rvert^2 $$
fonksiyonunun $Q$ üzerinde $\mathbf{a}$'da bir yerel maksimumu vardır ve $\nabla f(\mathbf{a}) = \mathbf{R}$'dir. @thm:lagrange-several-constraints gereğince, biricik $\lambda_j$'lerle $\mathbf{R} = \sum_j \lambda_j \nabla g_j(\mathbf{a})$'dır.

$g_i(\mathbf{x}(t)) = c_i$'nin iki kez türevini alın: $\nabla g_i \cdot \mathbf{x}'' + \mathbf{x}' \cdot D^2 g_i \, \mathbf{x}' = 0$. $\mathbf{x}'' = m^{-1}(\mathbf{F} + \sum_j \lambda_j \nabla g_j)$ koyun. Bu, @eq:lagm-multiplier-system eşitliğidir. En az biri $0$'dan farklı olan $z_i$ sayıları için $\mathbf{n} = \sum_i z_i \nabla g_i \ne \mathbf{0}$ olsun. O zaman $\sum_{i,j} z_i z_j \nabla g_i \cdot m^{-1}\nabla g_j = \mathbf{n} \cdot m^{-1}\mathbf{n} > 0$'dır, dolayısıyla matris pozitif tanımlıdır.
:::

::: lean prop:lagm-constraint-force
:::

::: example ex:lagm-tension (Bir sarkaçtaki gerilme)
Kütlesi $m$ olan bir top, düzlemde ya da uzayda, uzunluğu $\ell$ olan bir çubukta asılıdır; kuvvet, $\mathbf{e}$ yukarı yönelmek üzere, $\mathbf{F} = -mg\mathbf{e}$'dir. $g_1(\mathbf{x}) = \lvert\mathbf{x}\rvert^2$ alın; böylece $\nabla g_1 = 2\mathbf{x}$ ve $D^2 g_1 = 2I$ olur. @eq:lagm-multiplier-system sistemi yalnız bir denklemdir: $(4\ell^2/m)\lambda = -2\lvert\mathbf{x}'\rvert^2 + 2g\,\mathbf{x} \cdot \mathbf{e}$. $\mathbf{x} \cdot \mathbf{e} = -\ell\cos\theta$ ile
$$ \mathbf{R} = 2\lambda\mathbf{x} = -m\Bigl( \frac{\lvert\mathbf{x}'\rvert^2}{\ell} + g\cos\theta \Bigr) \frac{\mathbf{x}}{\ell} . $$ {#eq:lagm-tension}
En altta durgunken çubuk $mg$ kuvvetiyle yukarı çeker. Çubuk yatayken durgun hâlden başlayan bir top için, enerji gereğince, en altta $\lvert\mathbf{x}'\rvert^2 = 2g\ell$'dir ve orada çubuk $3mg$ ile çeker. @fig:lagm-constraint, $\mathbf{R}$'yi küresel sarkacın bir hareketi boyunca gösteriyor.
:::

::: figure fig:lagm-constraint {fig=c8-lagm-constraint width=0.75}
Küresel sarkacın bir hareketinin beş noktasında $\mathbf{R}$ kısıt kuvveti. Oklar çubuk boyuncadır, küreye normaldir ve en uzun oldukları yerler, topun hızlı olduğu alçak noktalardır. Hesaplanan hareket boyunca $\mathbf{R}$, $10^{-10}$ duyarlıkla hız vektörüne normaldir.
:::

::: pitfall pit:lagm-moving-constraint (Hareketli bir kısıt iş yapabilir)
Kısıt, bir motorun döndürdüğü halkadaki boncukta olduğu gibi, zamanla değişsin. Her $t$ anında konumlar bir $Q_t$ manifoldu oluşturur ve sanal yer değiştirmeler, o sabit tutulan andaki $Q_t$'nin teğet vektörleridir. Boncuğun hız vektörünün, halkanın hareketi boyunca da bir bileşeni vardır. Demek ki hız vektörü bir sanal yer değiştirme olmak zorunda değildir ve kısıt kuvveti boncuk üzerinde iş yapabilir.
:::

::: check chk:lagm-dalembert
1. Bir blok, yatayla $\alpha$ açısı yapan sürtünmesiz bir düzlemden aşağı kayıyor. Kısıt kuvvetinin büyüklüğünü bulun.
2. Kütlesi $m$ olan bir nokta, yarıçapı $\ell$ olan bir çember üzerinde $v$ hızıyla hareket ediyor ve bilinen hiçbir kuvvet etki etmiyor. $g_1 = \lvert\mathbf{x}\rvert^2$ için $\lambda$'yı ve $\mathbf{R}$'yi bulun.
3. Soru 1'deki blok için, hız vektörünün bir katı olmayan bir sanal yer değiştirme verin.
:::

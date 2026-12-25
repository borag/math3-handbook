---
title: "Bir katı cismin konumları"
source: content/C8-classical-mechanics/06-rigid-bodies/01-rigb-opening.md
source_hash: "45fe6071"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kitabın atomları tek tek izlenemeyecek kadar çoktur, ama konumu için birkaç sayı yeter. Bu kısım kitabın yerine bir dönme koyar [@arnold1989, §28].

## Bütün cisim için bir dönme

::: definition def:rigb-rigid-body (Sabit noktası olan katı cisim)
$\mathbf{0}$ sabit noktalı bir **katı cisim** (rigid body), kütleleri $m_i > 0$ ve vektörleri $\mathbf{b}_i \in \mathbb{R}^3$ olan noktaların, hep birlikte $\mathbf{0}$'dan geçen tek bir doğru üzerinde bulunmayan sonlu bir sistemidir. Konumları şunlardır:
$$ \mathbf{x}_i = R\,\mathbf{b}_i \qquad \text{her indis için: } i, \text{ ortak bir dönmeyle: } R \in SO(3) . $$ {#eq:rigb-position}
$\mathbf{b}_i$ vektörü zamana bağlı değildir.
:::

::: lean def:rigb-rigid-body
:::

Bir $D$ bölgesi üzerinde sürekli bir $\rho$ yoğunluğu olan bir cisim de aynı yolla ele alınır. $\sum_i m_i(\dots)$ toplamları $\int_D (\dots)\,\rho\,d\mathbf{b}$ integralleri olur ve her ikisi için de toplam yazarız.

@ex:lagm-spaces örneğinin 4. maddesi gereğince konfigürasyon uzayı $Q = SO(3)$'tür. Doğru hakkındaki koşul orada gereklidir. Bütün $\mathbf{b}_i$'ler bir doğru üzerindeyse, bu doğru etrafındaki bir dönüş hiçbir noktayı oynatmaz ve farklı $R$'ler aynı konumu verir. Öbür durumda $\mathbf{b}_i$ vektörlerinden ikisi bağımsızdır ve görüntüleri $R$'yi belirler. Üstelik $R \mapsto (R\mathbf{b}_i)_i$, @thm:smf-so3 teoremindeki $SO(3)$ kompakt manifoldunun bir gömmesidir. Diferansiyeli birebirdir, çünkü her $i$ için $\mathbf{w} \times \mathbf{b}_i = \mathbf{0}$ olması $\mathbf{w} = \mathbf{0}$ olmasını gerektirir. Demek ki $Q$'nun boyutu $3$'tür.

Havadaki bir kitabın sabit bir noktası yoktur. Kütle merkezi, kütlesi $m$ olan bir nokta gibi hareket eder ve kütle merkezi etrafındaki dönme başlı başına bir problemdir: @exr:rigb-konig Lagranjiyeni iki parçaya ayırır. Bu yüzden serbest bir cisim için $\mathbf{0}$'ı kütle merkezine koyarız.

## İki çatı

::: definition def:rigb-frames (Cisim çatısı ve uzay çatısı)
$\mathbb{R}^3$'ün sabit $\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$ ortonormal tabanına **uzay çatısı** (space frame) denir. $R$ konumundaki **cisim çatısı** (body frame), cisimle birlikte dönen $R\mathbf{e}_1, R\mathbf{e}_2, R\mathbf{e}_3$ tabanıdır. Bir vektörün uzay çatısındaki bileşenleri $\mathbf{v}$ ise cisim çatısındaki bileşenleri $R^{\mathsf T}\mathbf{v}$'dir.
:::

::: lean def:rigb-frames
:::

Demek ki cismin bir noktasının cisim çatısında sabit $\mathbf{b}$ bileşenleri, uzay çatısında ise hareketli $\mathbf{x} = R\mathbf{b}$ bileşenleri vardır; @fig:rigb-frames içindeki resme bakın. $R$ matrisi cisim bileşenlerini uzay bileşenlerine götürür. Bu bölümde $s$ indisli bir vektör uzay bileşenlerini, $\boldsymbol{\Omega}$, $\mathbf{M}$ ve $\boldsymbol{\gamma}$ ise cisim bileşenlerini tutar.

::: figure fig:rigb-frames {fig=c8-rigb-frames width=0.7}
Bir $R$ konumunda uzay çatısı (ince) ve cisim çatısı (kalın). Noktanın cisim çatısındaki bileşenleri $\mathbf{b} = (0.7, 0.5, 0.6)$'dır; bunlar $R\mathbf{e}_1$ boyunca, sonra da kesikli yol boyunca okunur. Uzay çatısındaki bileşenleri $\mathbf{x} = R\mathbf{b}$'dir.
:::

## Euler açıları

$R$'yi yazmanın yaygın bir yolu üç açıdır.

::: definition def:rigb-euler-angles (Euler açıları)
Bir dönmenin **Euler açıları** (Euler angles) olan $\varphi, \theta, \psi$, $0 \le \theta \le \pi$ koşulunu ve şu eşitliği sağlayan sayılardır:
$$ R = R(\mathbf{e}_3, \varphi)\,R(\mathbf{e}_1, \theta)\,R(\mathbf{e}_3, \psi) . $$ {#eq:rigb-euler-angles}
:::

::: lean def:rigb-euler-angles
:::

Sağdan okuyun: üçüncü eksen etrafında $\psi$ kadar döndürün, birinci eksen etrafında $\theta$ kadar eğin ve üçüncü eksen etrafında $\varphi$ kadar döndürün; eksenler her zaman uzay çatısının eksenleridir. @fig:rigb-euler-angles sonucu gösteriyor. Başka kitaplar başka eksen üçlüleri kullanır, bu yüzden bir tablo kullanmadan önce formüle bakın. Cismin üçüncü ekseninin yönü şudur:
$$ R\mathbf{e}_3 = (\sin\theta\sin\varphi, \; -\sin\theta\cos\varphi, \; \cos\theta) . $$ {#eq:rigb-axis}
Demek ki $\theta$, bu eksenin düşeyle yaptığı açıdır.

::: figure fig:rigb-euler-angles {fig=c8-rigb-euler-angles width=0.65}
$\varphi = 50°$, $\theta = 40°$, $\psi = 60°$ Euler açıları. $\varphi$ açısı $\mathbf{e}_1$'i, yatay disk ile eğik diskin kesiştiği kesikli doğruya döndürür; $\theta$ ekseni bu doğru etrafında eğer; $\psi$ ise cismi kendi ekseni etrafında döndürür.
:::

::: proposition prop:rigb-euler-chart (Euler açılarının koordinat olduğu yer)
$C_+$ ve $C_-$, sırasıyla $R\mathbf{e}_3 = \mathbf{e}_3$ ve $R\mathbf{e}_3 = -\mathbf{e}_3$ olan bütün $R \in SO(3)$'lerin kümeleri olsun. Bunlar iki çemberdir. @eq:rigb-euler-angles formülü, $S^1 \times (0, \pi) \times S^1$'den, $C_+$ ve $C_-$ çıkarılmış $SO(3)$ üzerine bir difeomorfizma verir.
:::

::: proof
$\mathbf{e}_3$'ü sabit bırakan bir dönme, $2\pi$ modülünde biricik bir $\alpha$ ile $R(\mathbf{e}_3, \alpha)$'dır. Demek ki $C_+$ bir çemberdir ve $C_- = R(\mathbf{e}_1, \pi)\,C_+$ da bir çemberdir.

$R \notin C_+ \cup C_-$ olsun. @eq:rigb-axis gereğince $R\mathbf{e}_3 \ne \pm\mathbf{e}_3$ vektörü $\theta \in (0, \pi)$'yi, sonra da $2\pi$ modülünde $\varphi$'yi belirler. $R(\mathbf{e}_1, \theta)^{\mathsf T}R(\mathbf{e}_3, \varphi)^{\mathsf T}R$ dönmesi $\mathbf{e}_3$'ü sabit bırakır, dolayısıyla $2\pi$ modülünde biricik bir $\psi$ ile $R(\mathbf{e}_3, \psi)$'dir. Demek ki pürüzsüz dönüşüm birebir örtendir. Diferansiyeli, aşağıdaki @eq:rigb-euler-omega gereğince tersinirdir: $\varphi', \theta', \psi'$'nün katsayılarından oluşan üç sütunun determinantı $-\sin\theta \ne 0$'dır. Ters fonksiyon teoremi gereğince ters dönüşüm de pürüzsüzdür.
:::

::: lean prop:rigb-euler-chart
:::

$\theta = 0$'da dönme $R(\mathbf{e}_3, \varphi + \psi)$'dir ve yalnızca iki açının toplamı belirlidir. $\theta = \pi$'de yalnızca $\varphi - \psi$ belirlidir. Üçüncü ekseni düşeyin yakınından geçen bir cismin hareketi pürüzsüzdür, ama $\varphi$ ve $\psi$ açıları hızlı değişir. Bu, koordinatların bir başarısızlığıdır, cismin değil.

::: check chk:rigb-opening
1. Bir çubuk incedir ve ucu etrafında her yöne dönebilir. Konfigürasyon uzayı nedir?
2. Bir konumda cisim çatısı $R\mathbf{e}_1 = \mathbf{e}_2$, $R\mathbf{e}_2 = -\mathbf{e}_1$, $R\mathbf{e}_3 = \mathbf{e}_3$'tür. $\mathbf{b} = (1, 0, 2)$ cisim noktasının uzay bileşenleri nelerdir? $\mathbf{e}_1$ uzay vektörünün cisim bileşenleri nelerdir?
3. 2\. sorudaki dönme için $\theta$'yı ve bütün $(\varphi, \psi)$ çiftlerini bulun.
:::

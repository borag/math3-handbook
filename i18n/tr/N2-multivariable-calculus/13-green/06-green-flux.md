---
title: Dolaşım ve akı
source: content/N2-multivariable-calculus/13-green/06-green-flux.md
source_hash: "b1819959"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki bir $\mathbf{F}$ vektör alanını ince bir akışkan tabakasının hız alanı olarak düşünün. Akışkan içindeki kapalı bir eğri iki sayı verir. Birincisi akışkanın eğri boyunca ne kadar aktığını, ikincisi eğriden ne kadar akışkanın geçtiğini ölçer. Green teoremi bunların her biri için bir çift katlı integral verir.

## Dolaşım

$\boldsymbol{\gamma}$, birim teğet vektörü $\mathbf{T}$ olan regüler bir kapalı eğri olsun ve $ds$ yay uzunluğu elemanı olsun. O zaman $d\mathbf{r} = \mathbf{T} \, ds$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{T} \, ds . $$
İntegrand, vektör alanının eğri boyunca olan bileşenidir. İntegral, $\mathbf{F}$ alanının $\boldsymbol{\gamma}$ etrafındaki [dolaşım]{.idx}ıdır. Bu dilde Green teoremi, $\partial D$ etrafındaki dolaşımın skaler rotasyonelin $D$ üzerindeki integraline eşit olduğunu söyler:
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{T} \, ds = \iint_D \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-circulation}

Bunu, merkezi $\mathbf{p}$ olan ve kenarı $h$ olan küçük bir $R_h$ karesine uygulayın. Skaler rotasyonel süreklidir, bu yüzden $h$ küçükken $R_h$ üzerinde $\operatorname{curl} \mathbf{F}(\mathbf{p})$ değerinden küçük bir miktar kadar farklıdır. Böylece şu eşitlik elde edilir:
$$ \operatorname{curl} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{T} \, ds . $$ {#eq:green-curl-limit}
Bir noktadaki skaler rotasyonel, o noktanın etrafındaki birim alan başına dolaşımdır. Akışkana $\mathbf{p}$ noktasında konan küçük bir kanatlı çark, $\operatorname{curl} \mathbf{F}(\mathbf{p}) > 0$ ise saat yönünün tersine, negatifse saat yönünde döner. @fig:green-circulation-cells içindeki resim, küçük karelerin dolaşımlarının sınır etrafındaki dolaşımda nasıl toplandığını gösteriyor.

Bir vektör alanı, daireler çizerek akmadan da kanatlı çarkı döndürebilir. $\mathbf{F} = (y, 0)$ kayma akışı, akışkanı $x$ ekseninin üstünde sağa, altında sola doğru hareket ettirir. Akış çizgileri doğrudur ama $\operatorname{curl} \mathbf{F} = 0 - 1 = -1$ olur. Kanatlı çark üst tarafında alt tarafından daha hızlı bir akış hisseder, bu yüzden saat yönünde döner. Tersine, @eq:green-angle-field ile verilen açı alanı daireler çizerek akar ama skaler rotasyoneli orijinden uzakta 0'dır.

## Akı

Bir eğriden geçen akışkanı ölçmek için eğrinin normal vektörüne ihtiyacımız vardır. Bir bölgenin etrafında saat yönünün tersine dolaşan bir eğri için bölgeden dışarı bakan birim normal, $\mathbf{T}$ vektörünün saat yönünde çeyrek tur döndürülmüş hâlidir:
$$ \mathbf{n} = (T_2, -T_1) . $$
Gerçekten de @def:positively-oriented-boundary gereğince, $\mathbf{T}$ vektörünün saat yönünün tersine döndürülmüş hâli bölgenin içine bakar, dolayısıyla $\mathbf{n}$ bu vektörün tersidir.

::: definition def:flux-plane (Bir eğriden geçen akı)
$\boldsymbol{\gamma}$, birim teğet vektörü $\mathbf{T}$ ve normali $\mathbf{n} = (T_2, -T_1)$ olan regüler bir kapalı eğri olsun ve $\mathbf{F} = (P, Q)$ onun izi üzerinde sürekli olsun. $\mathbf{F}$ alanının $\boldsymbol{\gamma}$ eğrisinden geçen **akı**sı (flux) şudur:
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot \mathbf{n} \, ds = \int_{\boldsymbol{\gamma}} P \, dy - Q \, dx . $$
:::

İki biçim birbiriyle uyuşur: $\mathbf{T} \, ds = (dx, dy)$ olduğundan $\mathbf{n} \, ds = (dy, -dx)$ olur ve $\mathbf{F} \cdot \mathbf{n} \, ds = P \, dy - Q \, dx$ elde edilir. $\mathbf{F}$ akışkanın hızıysa $\mathbf{F} \cdot \mathbf{n} \, ds$, eğrinin $ds$ uzunluğundaki bir elemanından birim zamanda geçen akışkanın alanıdır. Dışarı akıyorsa pozitif sayılır.

::: definition def:divergence-plane (Düzlemde diverjans)
$\mathbf{F} = (P, Q)$, $U \subseteq \mathbb{R}^2$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanı olsun. $\mathbf{F}$ alanının **diverjans**ı (divergence) şu fonksiyondur:
$$ \operatorname{div} \mathbf{F} = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} \quad \text{şu küme üzerinde: } U . $$
:::

::: proposition prop:green-flux-form (Akı biçiminde Green teoremi)
$D$ ve $\mathbf{F} = (P, Q)$, @thm:green-general içindeki gibi olsun ve $\mathbf{n}$, $\partial D$ eğrisinin $D$ bölgesinden dışarı bakan birim normali olsun. O zaman şu eşitlik sağlanır:
$$ \int_{\partial D} \mathbf{F} \cdot \mathbf{n} \, ds = \iint_D \operatorname{div} \mathbf{F} \, dA . $$ {#eq:green-flux}
:::

::: proof
Green teoremini, $\mathbf{F}$ alanının saat yönünün tersine çeyrek tur döndürülmüş hâli olan $\mathbf{G} = (-Q, P)$ alanına uygulayın. Skaler rotasyoneli $\partial P / \partial x - \partial (-Q) / \partial y = \operatorname{div} \mathbf{F}$ olur ve eğrisel integrali $\int_{\partial D} -Q \, dx + P \, dy$ ifadesidir. Bu da $\mathbf{F}$ alanının $\partial D$ eğrisinden geçen akısıdır.
:::

::: lean prop:green-flux-form
:::

@fig:green-flux-boundary içindeki resimde $\mathbf{F}(x, y) = (x, y)/2$ vektör alanı bir dairenin sınırından geçiyor. Diverjansı $1/2 + 1/2 = 1$ olduğundan akı, dairenin alanına eşittir.

::: figure fig:green-flux-boundary {fig=n2-flux-boundary width=0.7}
$\mathbf{F}(x, y) = (x, y)/2$ alanı ve yarıçapı 1.5 olan daire. Sınır çemberinin sekiz noktasında vektör alanı renkli çizilmiştir. Orada vektör alanı $0.75 \, \mathbf{n}$ değerine eşittir. Burada $\mathbf{n}$, dışarı bakan birim normaldir. Vektör alanı her yerde daireden dışarı akar ve diverjansı her noktada 1'dir, bu yüzden akı dairenin alanı olan $2.25\pi$ değerine eşittir.
:::

Rotasyonel için kullanılan aynı akıl yürütme diverjansın anlamını verir. Diverjans, küçük bir kareden dışarı çıkan akının birim alan başına değeridir:
$$ \operatorname{div} \mathbf{F}(\mathbf{p}) = \lim_{h \to 0} \frac{1}{h^2} \int_{\partial R_h} \mathbf{F} \cdot \mathbf{n} \, ds . $$
$\operatorname{div} \mathbf{F} > 0$ olan yerde akışkan bir kaynaktan dışarı yayılır, $\operatorname{div} \mathbf{F} < 0$ olan yerde bir kuyuda toplanır. Sıkıştırılmayan ve kaynağı olmayan bir akışkanda $\operatorname{div} \mathbf{F} = 0$ olur. O zaman $U$ içinde bir bölgeyi sınırlayan her kapalı eğriden geçen akı 0'dır.

::: example ex:green-radial-rotation (Radyal alan ve dönme alanı)
$\mathbf{F} = (x, y)$ radyal alanı için $\operatorname{div} \mathbf{F} = 2$ ve $\operatorname{curl} \mathbf{F} = 0$ elde ederiz. Yarıçapı $r$ olan çember üzerinde vektör alanı $r\mathbf{n}$ olur, bu yüzden akı $r \cdot 2\pi r = 2\pi r^2$ olur ve bu, dairenin alanının iki katıdır. Dolaşım 0'dır, çünkü $\mathbf{F} \cdot \mathbf{T} = 0$.

$\mathbf{G} = (-y, x)$ dönme alanı için roller değişir: $\operatorname{div} \mathbf{G} = 0$ ve $\operatorname{curl} \mathbf{G} = 2$. Çember üzerinde vektör alanı $r\mathbf{T}$ olur, bu yüzden akı 0, dolaşım $2\pi r^2$ olur.
:::

Bölüm 15'te Green teoreminin iki biçimi de uzayda birer teorem olur. Dolaşım biçimi, bir yüzey ve onun sınır eğrisi için Stokes teoremi olur. Akı biçimi ise bir cisim ve onun sınır yüzeyi için Gauss teoremi olur.

::: check chk:green-flux
1. $\mathbf{F} = (x^2 - y, \ xy)$ için $\operatorname{div} \mathbf{F}$ ve $\operatorname{curl} \mathbf{F}$ değerlerini hesaplayın.
2. @prop:green-flux-form ile $\mathbf{F} = (x^3, y^3)$ alanının $[0, 1]^2$ karesinin sınırından geçen akısını hesaplayın.
:::

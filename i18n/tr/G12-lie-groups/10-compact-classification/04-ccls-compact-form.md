---
title: "İzomorfizmalar ve kompakt gerçek form"
source: content/G12-lie-groups/10-compact-classification/04-ccls-compact-form.md
source_hash: "a9a0f106"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}(2, \mathbb{C})$ karmaşık Lie cebiri $\mathfrak{su}(2)$'nin karmaşıklaştırmasıdır, $\mathfrak{sl}(2, \mathbb{R})$'nin de karmaşıklaştırmasıdır. Birinci gerçek cebir kompakt bir gruba aittir, ikincisi ait değildir. Her yarı basit karmaşık Lie cebiri kompakt bir gruptan gelir mi? Kısım 10.6'daki @cor:ccls-compact-group gereğince gelir. Burada kompakt formu köklerden, her kökün bir kök vektörünü karşıt kökün bir kök vektörünün negatifine götüren bir dönüşümle kurarız. Bu dönüşümü tanımlamak için, kök sistemlerinin bir izomorfizmasını cebirlerin bir izomorfizmasına dönüştüren bir teoreme ihtiyacımız vardır.

Bu kısımda $L$, maksimal toral alt cebiri $H$, kök sistemi $\Phi$ ve bir tabanı $\{\alpha_1, \dots, \alpha_\ell\}$ olan yarı basit bir karmaşık Lie cebiridir. $[e_i, f_i] = h_i$ olan $e_i \in L_{\alpha_i}$ ve $f_i \in L_{-\alpha_i}$ seçeriz; burada $h_i$, $\alpha_i$'nin [[coroot|eş köküdür]] (@thm:rtsp-sl2-of-root).

## İzomorfizma teoremi

A9 sonraki teoremi ifade eder ve onu, ispatlamadığı Serre teoreminden çıkarır (@thm:dynk-isomorphism). Biz Serre teoremini kullanmayan bir ispat veririz.

::: theorem thm:ccls-isomorphism (İzomorfizma teoremi) {lean="none: Mathlib has semisimple Lie algebras and root systems, but not the isomorphism theorem"}
$L'$, $H'$ ve $\Phi'$ ile ikinci bir yarı basit karmaşık Lie cebiri, $\varphi \colon \Phi \to \Phi'$ de kök sistemlerinin bir izomorfizması olsun. O zaman $\alpha'_i = \varphi(\alpha_i)$, $\Phi'$'nün bir tabanıdır. Bunun için $e'_i$, $f'_i$ ve $h'_i$'yi aynı biçimde seçin. O zaman bütün $i$'ler için $g(e_i) = e'_i$ ve $g(f_i) = f'_i$ olan tam olarak bir $g \colon L \to L'$ izomorfizması vardır. Bu izomorfizma $g(h_i) = h'_i$'yi, $g(H) = H'$'yü ve her $\beta \in \Phi$ için $g(L_\beta) = L'_{\varphi(\beta)}$'yı sağlar.
:::

::: proof
Plan şudur. $(e_i, e'_i)$ ve $(f_i, f'_i)$ çiftleri $L \oplus L'$'nün bir $D$ alt cebirini üretir. $D$'nin, $L$'den $L'$'ye bir dönüşümün grafiği olduğunu gösteririz. Bu dönüşüm $g$'dir.

*Teklik ve son iddia.* $e_i$'ler ve $f_i$'ler $L$'yi üretir (@prop:dynk-serre-hold), dolayısıyla en çok bir $g$ vardır. $g$, $h_i = [e_i, f_i]$'yi $h'_i$'ye götürür. $h_i$'ler $H$'nin bir tabanıdır, dolayısıyla $g(H) = H'$'dür. $x \in L_\beta$ için $[h'_i, g(x)] = \beta(h_i)g(x)$ elde ederiz ve $\varphi$ bu tam sayıları koruduğundan $\beta(h_i) = \varphi(\beta)(h'_i)$'dir. Demek ki $g(x) \in L'_{\varphi(\beta)}$'dır ve kök uzaylarının boyutu $1$'dir.

*Basit bir $L$ için varlık.* O zaman $\Phi$ indirgenemezdir (@thm:rsys-simple-irreducible), dolayısıyla $\Phi'$ de indirgenemezdir ve $L'$ basittir. $\theta$, $\Phi$'nin en yüksek kökü olsun (@prop:dynk-highest). O zaman $\theta' = \varphi(\theta)$, $\Phi'$'nün en yüksek köküdür. $M = L \oplus L'$ olsun ve sıfırdan farklı $x \in L_\theta$ ve $x' \in L'_{\theta'}$ seçin. $M$'de
$$ \bar x = (x, x') , \quad \bar e_i = (e_i, e'_i) , \quad \bar f_i = (f_i, f'_i) , \quad \bar h_i = [\bar e_i, \bar f_i] = (h_i, h'_i) , $$
olsun ve $D$, $\bar e_i$'lerin ve $\bar f_i$'lerin ürettiği alt cebir olsun. Önce $D \ne M$ olduğunu gösteririz. $V$, şu biçimdeki bütün elemanların germesi olsun:
$$ y = \operatorname{ad}\bar f_{i_1} \cdots \operatorname{ad}\bar f_{i_k}\,\bar x , \qquad k \ge 0 . $$
$D$ cebiri $V$'yi kendisine götürür. $\bar f_i$'ler için bu, tanım gereği geçerlidir. $\bar h_j$ elemanı $y$'yi $(\theta - \alpha_{i_1} - \dots - \alpha_{i_k})(h_j)$ ile çarpar ve bu çarpan iki bileşende de aynıdır. $\bar e_j$'ler için $k$ üzerinde tümevarım kullanırız. $\theta + \alpha_j$ bir kök olmadığından $[\bar e_j, \bar x] = 0$'dır. $i \ne j$ için $\alpha_j - \alpha_i$ bir kök olmadığından da $[\bar e_j, \bar f_i] = \delta_{ij}\bar h_i$'dir. Demek ki $[\bar e_j, y]$, $V$'de ise $[\bar e_j, [\bar f_i, y]] = \delta_{ij}[\bar h_i, y] + [\bar f_i, [\bar e_j, y]]$ de $V$'dedir.

$k \ge 1$ için $\beta = \theta - \alpha_{i_1} - \dots - \alpha_{i_k} \ne \theta$ olsun. $\beta$ bir kök ise $y$, $L_\beta \oplus L'_{\varphi(\beta)}$'dadır. $\beta = 0$ ise $y$, $H \oplus H'$'dedir. Öteki bütün durumlarda $y = 0$'dır. Demek ki $V$, $L_\theta \oplus L'_{\theta'}$ düzlemiyle yalnızca $\bar x$'in doğrusunda kesişir ve $V \ne M$'dir. $D$, $M$ olsaydı $V$, $M$'nin bir ideali olurdu. $M$'nin idealleri $0$, $L$, $L'$ ve $M$'dir (@cor:kill-ideals). Ama $V \ne M$, ne $L$'de ne $L'$'de olan $\bar x$'i içerir. Demek ki $D \ne M$'dir.

$D$'nin $L$'ye ve $L'$'ye izdüşümleri örtendir, çünkü görüntüler üreteçleri içerir. $y \in D \cap L$ ve $z \in L$ olsun. Bir $(z, z') \in D$ çifti vardır ve $[(z, z'), y] = [z, y]$'dir. Demek ki $D \cap L$, $L$'nin bir idealidir. $L$ olsaydı $D$, $L$'yi ve, $L'$ üzerine izdüştüğünden, $M$'nin tamamını içerirdi. Demek ki $D \cap L = 0$'dır ve aynı biçimde $D \cap L' = 0$'dır. Demek ki $D$, birebir örten doğrusal bir $g \colon L \to L'$ dönüşümünün grafiğidir. $D$ bir alt cebir olduğundan $g$, Lie cebirlerinin bir izomorfizmasıdır.

*Genel durumda varlık.* $\Phi_1, \dots, \Phi_m$, $\Phi$'nin indirgenemez parçaları olsun (@prop:rsys-decomposition) ve $L_j$, $\beta \in \Phi_j$ olan bütün $h_\beta$'ların ve $L_\beta$'ların germesi olsun. $\beta$ ve $\gamma$ farklı parçalarda olsun. O zaman $\gamma(h_\beta) = 0$'dır. Ayrıca $\beta + \gamma$, $0$ değildir ve bir kök değildir, çünkü ne $\beta$'ya ne de $\gamma$'ya ortogonaldir ve bir kök yalnızca bir parçadadır. Demek ki $j \ne k$ için $[L_j, L_k] = 0$'dır. $\beta$ ve $\gamma$, $\Phi_j$'de ise ve $\beta + \gamma$ bir kök ise bu kök $\Phi_j$'nin germesindedir, dolayısıyla $\Phi_j$'dedir. Demek ki her $L_j$ bir alt cebirdir ve $L$, $L_j$ ideallerinin direkt toplamıdır. Her $L_j$, indirgenemez kök sistemi $\Phi_j$ olan yarı basit bir cebirdir, dolayısıyla basittir. $\varphi$ dönüşümü $\Phi$'nin parçalarını $\Phi'$'nün parçalarına götürür. $g$'yi basit parçaların izomorfizmalarından elde ederiz.
:::

## Kompakt form

::: definition def:ccls-compact-form (Kompakt gerçek form)
$L$ sonlu boyutlu bir karmaşık Lie cebiri olsun. $L$'nin, bir kompakt Lie cebiri olan (@def:lhaa-compact-algebra) bir [[real-form|gerçek formuna]] $L$'nin bir **kompakt gerçek form**u (compact real form) denir.
:::

::: lean def:ccls-compact-form
:::

Demek ki $\mathfrak{su}(n)$, $\mathfrak{sl}(n, \mathbb{C})$'nin bir kompakt gerçek formudur. Onda $\sigma X = -X^*$ dönüşümü birim dönüşümdür. $\mathfrak{sl}(n, \mathbb{C})$ üzerinde bu dönüşüm eşlenik doğrusaldır, gerçek Lie cebirinin bir otomorfizmasıdır ve $E_{jk}$ kök vektörünü $-E_{kj}$'ye götürür. Genel durumda böyle bir dönüşüm ararız.

::: theorem thm:ccls-compact-form (Kompakt gerçek form) {lean="none: Mathlib has no compact real form of a semisimple complex Lie algebra"}
$L$, yukarıdaki gibi $H$, $\Phi$ ve $e_i, f_i, h_i$ ile ve $\kappa$ Killing formuyla yarı basit bir karmaşık Lie cebiri olsun.

1. Bütün $x, y$ için $\sigma[x, y] = [\sigma x, \sigma y]$ olan ve şunu sağlayan tam olarak bir eşlenik doğrusal $\sigma \colon L \to L$ dönüşümü vardır:
$$ \sigma(e_i) = -f_i , \qquad \sigma(f_i) = -e_i \qquad \text{şunlar için: } i = 1, \dots, \ell . $$ {#eq:ccls-sigma}
   Bu dönüşüm $\sigma^2 = 1$'i, $\sigma(h_i) = -h_i$'yi ve $\beta \in \Phi$ için $\sigma(L_\beta) = L_{-\beta}$'yı sağlar.
2. $(x, y) \mapsto -\kappa(x, \sigma y)$, $L$ üzerinde pozitif tanımlı bir Hermitsel formdur.
3. $\mathfrak{u} = \{x \in L : \sigma x = x\}$, $L$'nin bir kompakt gerçek formudur ve Killing formu negatif tanımlıdır. $ih_1, \dots, ih_\ell$'nin gerçek germesi olan $\mathfrak{t}$, $\mathfrak{u}$'nun maksimal değişmeli bir alt cebiridir ve $\mathfrak{t} \oplus i\mathfrak{t} = H$'dir.
:::

::: proof
Plan şudur. 1. madde, $L$ ve onun karmaşık eşleniği için izomorfizma teoremidir. 2. maddede işareti $H$ üzerinde ve $e_i$'ler üzerinde kontrol eder ve onu, $\sigma$ ile değişmeli olan otomorfizmalarla bütün kök uzaylarına taşırız. 3. madde bundan çıkar.

*Madde 1.* $\overline L$, skalerlerle yeni $c \cdot x = \bar cx$ çarpmasıyla $L$ gerçek Lie cebiri olsun. Bu, maksimal toral alt cebiri $H$ olan yarı basit bir karmaşık Lie cebiridir. $x \in L_\beta$ ve $h \in H$ için $[h, x] = \beta(h)x = \overline{\beta(h)} \cdot x$'tir. Demek ki $\overline L$'nin kökleri, aynı kök uzayları ve aynı eş köklerle, değerleri $\overline{\beta(h)}$ olan $\bar\beta$ fonksiyonlarıdır. Burada $\bar\beta(h_\gamma) = \beta(h_\gamma)$'dır, çünkü bu bir tam sayıdır. Demek ki $\beta \mapsto -\bar\beta$, $\Phi$'den $\overline L$'nin kök sistemine bir izomorfizmadır. $-\bar\alpha_i$ kökü için $e'_i = -f_i$ ve $f'_i = -e_i$ kök vektörlerini seçebiliriz, çünkü $[e'_i, f'_i] = [f_i, e_i] = -h_i$ onun eş köküdür. @thm:ccls-isomorphism gereğince $e_i \mapsto -f_i$ ve $f_i \mapsto -e_i$ olan tam olarak bir $L \to \overline L$ izomorfizması vardır. Bu $\sigma$'dır. $h_i$'yi $-h_i$'ye ve $L_\beta$'yı $L_{-\beta}$'ya götürür. $\sigma^2$ dönüşümü, bütün $e_i$'leri ve $f_i$'leri sabit bırakan karmaşık doğrusal bir otomorfizmadır ve bunlar $L$'yi üretir. Demek ki $\sigma^2 = 1$'dir.

*Madde 2.* $\operatorname{ad}(\sigma x) = \sigma\operatorname{ad}(x)\sigma^{-1}$ olduğundan ve $\sigma$ eşlenik doğrusal olduğundan $\kappa(\sigma x, \sigma y) = \overline{\kappa(x, y)}$'dir. Demek ki $(x, y) = -\kappa(x, \sigma y)$ Hermitseldir. $H$ ile $\beta \in \Phi$ olan $L_\beta$ uzayları, $\sigma(L_\beta) = L_{-\beta}$ ve @prop:rtsp-orthogonality gereğince, bu formda birbirine ortogonaldir. Demek ki her birini ayrı ayrı kontrol edebiliriz.

$x \in H$ ve $\beta \in \Phi$ için $\beta(\sigma x) = -\overline{\beta(x)}$'tir, çünkü $\beta(h_i)$ gerçektir. @prop:rtsp-form-sum gereğince $-\kappa(x, \sigma x) = \sum_{\beta \in \Phi}|\beta(x)|^2$'dir ve bu, $x \ne 0$ için pozitiftir, çünkü kökler $H^*$'ı gerer. $e_i$ kök vektörü için $-\kappa(e_i, \sigma e_i) = \kappa(e_i, f_i) = \tfrac{1}{2}\kappa([h_i, e_i], f_i) = \tfrac{1}{2}\kappa(h_i, [e_i, f_i]) = \tfrac{1}{2}\kappa(h_i, h_i) > 0$ elde ederiz.

Şimdi $\tau_i = \exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)$ olsun. Bu, $L$'nin bir otomorfizmasıdır. $e_i, h_i, f_i$'nin, $\mathfrak{sl}(2, \mathbb{C})$'nin bir kopyası olan germesi üzerinde $\tau_i$, şu matrisle eşlemedir:
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
Demek ki $\tau_ie_i = -f_i$, $\tau_if_i = -e_i$ ve $\tau_ih_i = -h_i$'dir. $h \in H$ için $\alpha_i(h) = 0$ ise $h$, $e_i$ ve $f_i$ ile değişmelidir ve $\tau_ih = h$'dir. Demek ki $\tau_i$, $H$ üzerinde $\alpha_i$'nin yansıması olarak etki eder ve $\tau_i(L_\beta) = L_{s_i\beta}$'dır. $\tau_i = \tau_i\tau_i\tau_i^{-1}$'den
$$ \tau_i = \exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i) = \sigma\tau_i\sigma^{-1} , $$
içindeki birinci eşitliği elde ederiz; ikincisi ise @eq:ccls-sigma eşitliğidir. Demek ki $\tau_i$, $\sigma$ ile değişmelidir. $\kappa$'yı korur, dolayısıyla $(x, y)$ formunu korur. Her kök, $w$, $s_j$ yansımalarının bir çarpımı olmak üzere $w\alpha_i$'dir (@thm:wgrp-generated). Demek ki $\tau_j$ dönüşümlerinin bir çarpımı $L_{\alpha_i}$'yi $L_\beta$ üzerine götürür ve form $L_\beta$ üzerinde de pozitiftir.

*Madde 3.* $\sigma$ eşlenik doğrusal ve $\sigma^2 = 1$ olduğundan her $x$, $\tfrac{1}{2}(x + \sigma x) \in \mathfrak{u}$ ile $\tfrac{1}{2}(x - \sigma x) \in i\mathfrak{u}$'nun toplamıdır. Demek ki $\mathfrak{u}$ bir gerçek formdur ve Killing formu $\kappa$'nın kısıtlamasıdır. $\mathfrak{u}$'daki $x \ne 0$ için $\kappa(x, x) = \kappa(x, \sigma x) < 0$'dır. Demek ki $-\kappa$ değişmez bir iç çarpımdır ve $\mathfrak{u}$ bir kompakt Lie cebiridir. Ayrıca $\sigma(ih_i) = -i\sigma(h_i) = ih_i$'dir, dolayısıyla $\mathfrak{t} \subseteq \mathfrak{u}$ ve $\mathfrak{t} \oplus i\mathfrak{t} = H$'dir. $\mathfrak{u}$'nun $\mathfrak{t}$ ile değişmeli olan bir elemanı $C_L(H) = H$'dedir (@thm:rtsp-centralizer) ve $H \cap \mathfrak{u} = \mathfrak{t}$'dir.
:::

$\mathfrak{sl}(3, \mathbb{C})$ durumu @fig:ccls-compact-form içindedir.

::: figure fig:ccls-compact-form {fig=g12-ccls-compact-form width=0.9}
$\mathfrak{sl}(3, \mathbb{C})$'nin kökleri üzerinde $\sigma$ dönüşümü. $\beta$ ile $-\beta$'nın kök uzaylarının yerlerini değiştirir. Kompakt form her çift için, $x_\beta + \sigma x_\beta$ ve $i(x_\beta - \sigma x_\beta)$ ile gerilen gerçek bir düzlem içerir. Üç düzlem ve $\mathfrak{t}$ düzlemi $\dim\mathfrak{su}(3) = 8$ verir.
:::

::: example ex:ccls-sl3 ($\mathfrak{sl}(3, \mathbb{C})$ üzerindeki form)
$e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$ ve $f_2 = E_{32}$ alın. $x \mapsto -x^*$ dönüşümü @eq:ccls-sigma eşitliğini sağlar, dolayısıyla $\sigma$'dır ve $\mathfrak{u} = \mathfrak{su}(3)$'tür. Üçüncü pozitif kök için $E_{13} = [e_1, e_2]$ ve $\sigma E_{13} = [f_1, f_2] = E_{21}E_{32} - E_{32}E_{21} = -E_{31}$'dir. Killing formu $\kappa(x, y) = 6\operatorname{tr}(xy)$'dir (@prop:kill-sl-n). Demek ki $-\kappa(E_{13}, \sigma E_{13}) = 6\operatorname{tr}(E_{13}E_{31}) = 6 > 0$'dır.
:::

::: pitfall pit:ccls-signs (İşaretler önemlidir)
$e_i \mapsto f_i$ ve $f_i \mapsto e_i$ olan bir eşlenik doğrusal otomorfizma da vardır. $\mathfrak{sl}(2, \mathbb{C})$ için sabit bıraktığı cebirin tabanı $e + f$, $i(e - f)$ ve $ih$'dir. Burada $\operatorname{tr}\big((e + f)^2\big) = 2 > 0$'dır, dolayısıyla Killing formu negatif tanımlı değildir. Bu gerçek form $\mathfrak{su}(2)$'ye değil, $\mathfrak{sl}(2, \mathbb{R})$'ye izomorftur.
:::

$\mathfrak{u}$ formu $H$'nin ve $e_i$'lerin seçimine bağlıdır. Bölüm 11, $L$'nin iki kompakt gerçek formunun birbirinden her zaman $L$'nin bir iç otomorfizmasıyla ayrıldığını ispatlar. Burada buna ihtiyacımız yoktur.

::: check chk:ccls-compact-form
1. @thm:ccls-isomorphism teoreminin ispatında $L$'nin basit olmasını nerede kullanıyoruz?
2. $\mathfrak{sl}(2, \mathbb{C})$'nin kompakt gerçek formunun, $e, f, h$ cinsinden bir tabanını verin.
3. $L$'nin tipi $G_2$ ise $\dim_{\mathbb{R}}\mathfrak{u}$ nedir?
:::

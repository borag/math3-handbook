---
title: Çarpma biçimi
source: content/N12-spectral-theory/03-bounded-spectral-theorem/05-spbd-multiplication.md
source_hash: "f28bb417"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan itibaren $\mathcal{H}$ ayrılabilirdir. Amaç, izdüşüm değerli ölçüyü @eq:spbd-laplacian-symbol içindeki üniter denkliğe dönüştürmektir. İlk adım, $A$'nın tamamını gören bir vektördür.

::: definition def:spbd-cyclic (Devirli vektör)
$A \in B(\mathcal{H})$ öz-eşlenik ve $x \in \mathcal{H}$ olsun. $x, A x, A^2 x, \dots$ vektörlerinin $\mathcal{H}_x$ kapalı gereni, $x$'in devirli alt uzayıdır. $\mathcal{H}_x = \mathcal{H}$ ise $x$ vektörüne $A$ için bir **devirli vektör** (cyclic vector) denir.
:::

$\mathcal{H}_x$, $A$'yı indirger. Değişmezdir ve $y \perp \mathcal{H}_x$ ise $\langle A^k x, A y \rangle = \langle A^{k+1} x, y \rangle = 0$ olur, dolayısıyla $\mathcal{H}_x^\perp$ de değişmezdir. Demek ki $\mathcal{H}_x$ üzerine $P$ izdüşümü $A$ ile değişmelidir ve @thm:spbd-borel-calculus teoreminin 4. maddesi gereğince her $f \in B_b(K)$ için $f(A) x = f(A) P x = P f(A) x \in \mathcal{H}_x$ olur.

::: lemma lem:spbd-cyclic-decomposition (Devirli ayrışım)
$A \in B(\mathcal{H})$ öz-eşlenik olsun. Sonlu ya da sayılabilir çoklukta, sıfırdan farklı öyle $x_1, x_2, \dots$ vektörleri vardır ki
$$ \mathcal{H} = \bigoplus_n \mathcal{H}_{x_n} , $$
olur ve bu toplam ortogonaldir.
:::

::: proof
$z_1, z_2, \dots$, $\mathcal{H}$ içinde yoğun olsun. $x_1, \dots, x_n$'nin, $\mathcal{H}_{x_1}, \dots, \mathcal{H}_{x_n}$ ortogonal olacak biçimde seçildiğini varsayalım ve $P_n$, bunların kapalı olan toplamı üzerine izdüşüm olsun. Her $\mathcal{H}_{x_j}$, $A$'yı indirger, dolayısıyla $P_n$, $A$ ile değişmelidir. Her $z_k$, $\operatorname{ran} P_n$ içindeyse durun. Değilse $k$, $z_k \notin \operatorname{ran} P_n$ olan en küçük indis olsun ve $x_{n+1} = (I - P_n) z_k$ alın. $I - P_n$'nin görüntüsü kapalıdır ve $A$ altında değişmezdir, dolayısıyla $\mathcal{H}_{x_{n+1}}$ onun içindedir ve öncekilere ortogonaldir. Şimdi $z_k = P_n z_k + x_{n+1}$, $\operatorname{ran} P_{n+1}$ içindedir; $z_1, \dots, z_{k-1}$ de öyledir. Demek ki her $z_k$, bütün $\mathcal{H}_{x_n}$'lerin kapalı toplamının içindedir ve bu yüzden bu toplam $\mathcal{H}$'dir.
:::

Devirli bir alt uzay üzerinde $A$ bir çarpmadır. $x$ devirli bir vektör ve $\mu = \mu_x$ olsun. $f \in B_b(K)$ için $V f = f(A) x$ diyelim. @thm:spbd-borel-calculus teoreminin 2. maddesi gereğince $\lVert V f \rVert^2 = \int |f|^2 \, d\mu$'dür, dolayısıyla $V$, $L^2(\mu)$ normunu korur ve sınırlı fonksiyonlar $L^2(\mu)$ içinde yoğun olduğundan $L^2(\mu)$'den $\mathcal{H}$ içine bir izometriye genişler. Görüntüsü kapalıdır ve her $p(A) x$'i içerir, dolayısıyla $\mathcal{H}_x = \mathcal{H}$'dir ve $V$ üniterdir. $A f(A) x = (\lambda f)(A) x$ olduğundan $V^{-1} A V$, $L^2(\mu)$ üzerinde $\lambda$ ile çarpmadır.

::: theorem thm:spbd-multiplication-form (Spektral teoremin çarpma biçimi)
$\mathcal{H}$ ayrılabilir ve $A \in B(\mathcal{H})$ öz-eşlenik olsun.

1. $\sigma(A)$ üzerinde öyle sonlu $\mu_1, \mu_2, \dots$ Borel ölçüleri ve üniter bir $V \colon \bigoplus_n L^2(\mu_n) \to \mathcal{H}$ vardır ki $V^{-1} A V$, her toplanan üzerinde $\lambda$ ile çarpmadır.
2. Sonlu bir $(X, \mu)$ ölçü uzayı, $X$ üzerinde sınırlı, gerçek, ölçülebilir bir $g$ ve $W^{-1} A W = M_g$ olan üniter bir $W \colon L^2(X, \mu) \to \mathcal{H}$ vardır.
:::

::: proof
$x_n$'leri @lem:spbd-cyclic-decomposition lemmasından alın ve her birinin yerine, devirli alt uzayı aynı olan $2^{-n} x_n / \lVert x_n \rVert$'yi koyun. Yukarıdaki yapıyı $\mathcal{H}_{x_n}$ üzerinde $A$'ya $\mu_n = \mu_{x_n}$ ile uygulayın ve $V_n$ üniter dönüşümlerini $n$ üzerinden toplayın. Bu, 1. maddedir. Madde 2 için $X$, $\sigma(A) \times \{n\}$ kopyalarının ayrık birleşimi, $\mu(\Omega \times \{n\}) = \mu_n(\Omega)$ ve $g(\lambda, n) = \lambda$ olsun. O zaman $\mu(X) = \sum_n 4^{-n} \le \frac13$'tür, $L^2(X, \mu)$, $\bigoplus_n L^2(\mu_n)$'dir ve $M_g$, her toplanan üzerinde $\lambda$ ile çarpmadır.
:::

@thm:ubd-multiplication-spectrum gereğince $\sigma(A)$, $g$'nin esas görüntüsüdür. 1\. maddedeki ölçüler tek türlü belirli değildir: devirli bir vektörün yerine, $f$ ve $1/f$ sınırlı olmak üzere $f(A) x$ konabilir; bu, $\mu_x$'i $|f|^2 \mu_x$'e çevirir.

::: example ex:spbd-laplacian-form
$\ell^2(\mathbb{Z})$ üzerindeki $A = -\Delta$ için @eq:spbd-laplacian-symbol, $X = \mathbb{T}$ ve $g = 2 - 2 \cos \theta$ ile 2. maddedir. Madde 1 için, $A$'nın $u(n) \mapsto u(-n)$ yansımasıyla değişmeli olduğuna, dolayısıyla çift ve tek dizilerin $A$'yı indirgediğine dikkat edin. $A^k \delta_0$ vektörü çift bir dizidir, desteği $[-k, k]$ içindedir ve $\pm k$'deki elemanları $(-1)^k$'dir. Demek ki $\delta_0, \dots, A^m \delta_0$'ın gereni, desteği $[-m, m]$ içinde olan çift dizilerdir ve $\mathcal{H}_{\delta_0}$, $\ell^2(\mathbb{Z})$'nin çift kısmıdır. Aynı biçimde $y = \delta_1 - \delta_{-1}$, tek kısım için devirlidir. $U y = 2i \sin \theta$ olduğundan @eq:spbd-arcsine içindeki değişken değişimi $[0, 4]$ üzerinde $d\mu_y = \pi^{-1} \sqrt{\lambda (4 - \lambda)} \, d\lambda$ verir. Demek ki $A$, $L^2(\mu_{\delta_0}) \oplus L^2(\mu_y)$ üzerinde $\lambda$ ile çarpmadır (@fig:spbd-multiplication). Her $\lambda \in (0, 4)$, $g$'nin iki noktadaki, $\pm \theta$'daki değeridir ve iki toplananda da ortaya çıkar.
:::

::: figure fig:spbd-multiplication {fig=n12-spbd-multiplication width=0.95}
$\ell^2(\mathbb{Z})$ üzerinde $-\Delta$'nın çarpma biçimi. (a) $\mathbb{T}$ üzerinde $g(\theta) = 2 - 2 \cos \theta$ fonksiyonu; her $\lambda \in (0, 4)$ düzeyine $\pm \theta$'da ulaşılır. (b) Çift ve tek diziler üzerinde, arksinüs yasası olan $\mu_{\delta_0}$'ın ve $y = \delta_1 - \delta_{-1}$ için $\mu_y$'nin yoğunlukları.
:::

::: example ex:spbd-no-cyclic
$\mathbb{C}^3$ üzerinde $A = \operatorname{diag}(1, 1, 2)$'nin devirli vektörü yoktur. $(A - 1)(A - 2) = 0$ olduğundan $A^2 x$, $x$ ile $A x$'in bir bileşimidir, dolayısıyla her $x$ için $\dim \mathcal{H}_x \le 2$'dir. İki devirli alt uzay yeter: $x_1 = e_1 + e_3$, $\mathcal{H}_{x_1} = \operatorname{span} \{e_1, e_3\}$ verir ve $\mathcal{H}_{e_2} = \mathbb{C} e_2$'dir (@fig:spbd-cyclic).
:::

::: figure fig:spbd-cyclic {fig=n12-spbd-cyclic width=0.8}
$\mathbb{C}^3$ üzerinde $\operatorname{diag}(1, 1, 2)$. $1$ özdeğerinin özuzayı $e_1, e_2$ düzlemidir. $e_1 + e_3$'ün devirli alt uzayı $e_1, e_3$ düzlemidir ve $e_2$ doğrusu ikinci devirli alt uzaydır.
:::

::: pitfall
Devirli ayrışım seçimlere bağlıdır ve toplananların sayısı bir değişmez değildir. $-\Delta$ için bu sayı iki olabilir, sonsuz da olabilir: $[0, 4]$'ü örten ayrık $\Delta_j$ aralıklarıyla her $E(\Delta_j) \delta_0$ ve her $E(\Delta_j) y$ için bir toplanan. Değişmez olan, spektrumun kaç kez örtüldüğü, yani katlılığıdır; $-\Delta$ için bu, $(0, 4)$ üzerinde $2$'dir (@exr:spbd-multiplicity).
:::

::: check chk:spbd-multiplication
1. $x = (1, 1, 1)$'in $\operatorname{diag}(1, 2, 3)$'ün devirli bir vektörü olduğunu gösterin ve $\mu_x$'i bulun.
2. Bir özvektörün devirli alt uzayını ve $\operatorname{diag}(1, 1, 2)$ için $e_1 + e_2$'ninkini bulun.
:::

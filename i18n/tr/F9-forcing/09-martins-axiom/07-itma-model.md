---
title: Martin aksiyomunun bir modeli
source: content/F9-forcing/09-martins-axiom/07-itma-model.md
source_hash: "bac8d7df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi aksiyomun doğru, CH'nin yanlış olduğu bir genişleme kuruyoruz. $\kappa$ adımdan geçeriz ve her adımda küçük bir ccc kısmi sıralı küme alıp onun için bir jenerik filtre ekleriz. Sonunda her küçük ccc kısmi sıralı kümeye sıra gelmiş olur. Zorluk şudur: bu kısmi sıralı kümelerin büyük bölümü, başladığımızda henüz yoktur.

## Herkese sıra verin

$\alpha$ adımında $M[G_\alpha]$ modelinin bütün kısmi sıralı kümelerini görebiliriz ve bunların sayısı $\kappa$ olabilir. Birini ele alırız ve ötekiler için geri dönmemiz gerekir. Bu arada her adımda yenileri gelir. Bu yüzden bir görevin iki koordinatı vardır: ortaya çıktığı $\beta$ adımı ve o adımda yaptığımız listedeki $\gamma$ numarası.

::: lemma lem:itma-bookkeeping (Defter tutma)
$\kappa$ sonsuz bir kardinal olsun. Öyle bir $\pi: \kappa \to \kappa \times \kappa$ fonksiyonu vardır ki

1. $\pi(\alpha) = (\beta, \gamma)$ ise $\beta \le \alpha$ olur;
2. her $(\beta, \gamma) \in \kappa \times \kappa$ için $\pi(\alpha) = (\beta, \gamma)$ olan bir $\alpha$ vardır.
:::

::: proof
@thm:crd-hessenberg gereğince $\kappa$'dan $\kappa \times \kappa \times \kappa$ üzerine birebir örten bir $f$ fonksiyonu vardır. $f(\alpha) = (\beta, \gamma, \delta)$ olsun. $\beta \le \alpha$ ise $\pi(\alpha) = (\beta, \gamma)$, değilse $\pi(\alpha) = (0, 0)$ olsun. Bu, kural 1'i verir. Verilen $\beta$ ve $\gamma$ için, $f(\alpha)$'nın $(\beta, \gamma, \delta)$ biçiminde olduğu $\kappa$ tane $\alpha$ ordinali vardır. Bunların $\kappa$'dan az sayıda olanı $\beta$'dan küçüktür. Demek ki $\alpha \ge \beta$ olan bir tanesi vardır ve o zaman $\pi(\alpha) = (\beta, \gamma)$ olur.
:::

Kural 1, hiçbir görevin ortaya çıkmadan önce ele alınmadığını söyler. Kural 2, her göreve sıra geldiğini söyler. $\kappa = \omega$ için @fig:itma-bookkeeping, bir programın kullanabileceği bir kuralla verilen bu türden bir fonksiyonu gösterir. Kısım 9.9 onu inceler.

::: figure fig:itma-bookkeeping {fig=f9-itma-bookkeeping width=0.8}
$\omega \times \omega$ üzerinde bir defter tutma fonksiyonunun ilk 25 sırası. $(\beta, \gamma)$ hücresindeki sayı, görevin ele alındığı sıradır. Bu sayı hiçbir zaman $\beta$'dan küçük değildir.
:::

## Kuruluş

::: theorem thm:itma-solovay-tennenbaum (Solovay ve Tennenbaum)
$M$, ZFC'nin sayılabilir geçişken bir modeli olsun ve $\kappa$, $M$'nin, $M$ içinde $2^{<\kappa} = \kappa$ koşulunu sağlayan sayılamaz düzenli bir kardinali olsun. O zaman $M$ içinde ccc'ye sahip öyle bir $\mathbb{P} \in M$ kısmi sıralı kümesi vardır ki $\mathbb{P}$ üzerindeki, $M$ üzerinde jenerik her $G$ filtresi için $M[G]$ modelinin kardinalleri $M$'ninkilerle aynıdır ve şunlar geçerlidir:
$$ \mathrm{MA} \quad \text{ve} \quad 2^{\aleph_0} = \kappa \quad \text{şu modelde doğrudur: } M[G] . $$
:::

İspatın üç parçası vardır: bir sayım, adların seçimi ve son modelin istediğimiz gibi olduğunun kontrolü. İlk okumada sayımı doğru kabul edin.

::: proof
*Sayım.* $M$ içinde çalışalım. $\mu < \kappa$ sonsuz bir kardinal olsun. $\kappa$ düzenli olduğundan $\mu$'den $\kappa$'ya her fonksiyon sınırlıdır. Ayrıca $|\alpha|^\mu \le 2^{|\alpha| \cdot \mu} \le 2^{<\kappa}$ olur (@eq:pcar-weak-power). Buna göre şunu elde ederiz:
$$ \kappa^\mu \le \sum_{\alpha < \kappa} |\alpha|^\mu \le \kappa \cdot 2^{<\kappa} = \kappa . $$ {#eq:itma-count}

Uzunluğu $\kappa$ olan sonlu destekli bir yineleme kurarız ve her $\dot{\mathbb{Q}}_\alpha$'yı, $0 < \mu_\alpha < \kappa$ olan bir $\mu_\alpha$ kardinalinin kanonik adı olarak, en büyük elemanı $\check{0}$ olacak şekilde alırız. Yalnızca sıralama yeni bir addır. O zaman $p(\alpha)$ her zaman bir $\xi < \mu_\alpha$ için $\check{\xi}$'dir. Demek ki $\mathbb{P}_\alpha$ içindeki bir koşul, $\alpha$'nın sonlu bir alt kümesi ve $\kappa$'dan küçük sonlu sayıda ordinal ile verilir. Dolayısıyla her $\alpha \le \kappa$ için $|\mathbb{P}_\alpha| \le \kappa$ olur.

*Listeler.* $\mathbb{P}_\beta$'nın tanımlı olduğunu ve ccc'ye sahip olduğunu varsayalım. Bütün $(\mu, \rho)$ ikililerini ele alalım; burada $\mu$, $0 < \mu < \kappa$ olan bir kardinal, $\rho$ ise $\mu \times \mu$'nün bir alt kümesi için güzel bir $\mathbb{P}_\beta$-adıdır. $\mathbb{P}_\beta$'nın en çok $\kappa^{\aleph_0} = \kappa$ tane sayılabilir alt kümesi vardır. Buna göre @eq:itma-count gereğince her $\mu$ için en çok $\kappa$ tane $\rho$ adı ve en çok $\kappa$ tane ikili vardır. Bunların, ikililerin yinelenebildiği bir listesini sabit tutalım:
$$ (\mu_{\beta\gamma}, \rho_{\beta\gamma}) \quad \text{şu değerler için: } \gamma < \kappa . $$ {#eq:itma-list}

*Adım.* $\mathbb{P}_\alpha$'nın tanımlı olduğunu ve ccc'ye sahip olduğunu varsayalım ve @lem:itma-bookkeeping içindeki $\pi$ fonksiyonuyla $\pi(\alpha) = (\beta, \gamma)$ olsun. O zaman $\beta \le \alpha$ olur, bu yüzden $\beta$ adımının listesi vardır. $\mu_\alpha = \mu_{\beta\gamma}$ olsun. $\rho'$, $\rho_{\beta\gamma}$ içindeki her $p \in \mathbb{P}_\beta$ koşulunun yerine $i_{\beta\alpha}(p)$ koyunca elde ettiğimiz $\mathbb{P}_\alpha$-adı olsun. @lem:itma-restriction, madde 4 gereğince $\rho'$ adının $G_\alpha$ için değeri, $\rho_{\beta\gamma}$ adının $G_\beta$ için değeridir. Her $M[G_\alpha]$ genişlemesinde şu doğrudur.

> $\mu_\alpha$ üzerinde öyle bir $R$ bağıntısı vardır ki $(\mu_\alpha, R, 0)$ bir ccc kısmi sıralı kümedir ve $(\mu_\alpha, \rho', 0)$ bir ccc kısmi sıralı küme ise $R = \rho'$ olur.

Çünkü $\rho'$ bir ccc kısmi sıralı küme vermiyorsa $R = \mu_\alpha \times \mu_\alpha$ alabiliriz. Bu kısmi sıralı kümede bütün elemanlar bağdaşır. @lem:fnam-maximum gereğince öyle bir $\dot{\le}_\alpha$ adı vardır ki $\mathbb{1}$, $R = \dot{\le}_\alpha$ bağıntısının bu özelliği taşıdığını zorlar. Bu, adımı tamamlar. @thm:itma-ccc-iteration gereğince $\alpha \le \kappa$ olan bütün $\mathbb{P}_\alpha$'lar ccc'ye sahiptir. $\mathbb{P} = \mathbb{P}_\kappa$ olsun.

*Son model: kardinaller.* $G$, $\mathbb{P}$ üzerinde, $M$ üzerinde jenerik olsun. @thm:cnch-ccc-cardinals gereğince $M[G]$'nin kardinalleri $M$'ninkilerle aynıdır. $M[G]$'nin her gerçek sayısı, $\omega$'nın bir alt kümesi için güzel bir adın değeridir. $M$ içinde böyle en çok $(\kappa^{\aleph_0})^{\aleph_0} = \kappa$ ad vardır. Demek ki $M[G]$ içinde $2^{\aleph_0} \le \kappa$ olur.

*Son model: aksiyom.* $\lambda < \kappa$ sonsuz bir kardinal olsun. $M[G]$ içinde $\mathrm{MA}(\lambda)$'yı gösterelim. @lem:itma-small gereğince büyüklüğü $\mu \le \lambda$ olan bir ccc kısmi sıralı kümeye bakmak yeter. Onu, en büyük eleman $0$ olacak şekilde $\mu$ kümesine taşırız. Buna göre $(\mu, R, 0)$, $M[G]$ içinde bir ccc kısmi sıralı küme, $(D_\xi)_{\xi < \lambda}$ da $M[G]$ içinde yoğun kümelerin bir ailesi olsun. Şu kümeyi alalım:
$$ E = \{(\xi, x) \in \lambda \times \mu : x \in D_\xi\} . $$
$M$'nin çiftleme fonksiyonlarıyla $R$ ve $E$'yi, $\kappa$'dan küçük ordinallerin alt kümeleriyle kodlayabiliriz. Buna göre @lem:itma-reals-last-stage gereğince $R, E \in M[G_\beta]$ olan bir $\beta < \kappa$ vardır.

@prop:fnam-nice-names gereğince $R$, güzel bir $\mathbb{P}_\beta$-adının değeridir. Demek ki öyle bir $\gamma < \kappa$ vardır ki $\mu = \mu_{\beta\gamma}$ olur ve $R$, $\rho_{\beta\gamma}$ adının değeridir. @lem:itma-bookkeeping gereğince $\pi(\alpha) = (\beta, \gamma)$ olan bir $\alpha$ vardır ve $\alpha \ge \beta$ olur. $(\mu, R, 0)$ kısmi sıralı kümesi $M[G_\alpha]$ içinde ccc'ye sahiptir. Çünkü $M[G_\alpha]$ içindeki sayılamaz bir antizincir $M[G]$ içinde de bir antizincir olurdu ve iki modelin $\omega_1$'i aynı olduğundan orada da sayılamaz olurdu. Demek ki $\alpha$ adımında $\dot{\le}_\alpha$ adının değeri $R$'dir. $M[G_{\alpha + 1}]$ modeli, $(\mu, R, 0)$ üzerinde, $M[G_\alpha]$ üzerinde jenerik olan bir $H_\alpha$ filtresi içerir. Bütün $D_\xi$ kümeleri $M[G_\beta] \subseteq M[G_\alpha]$ içindedir. Demek ki $H_\alpha$ bunların her biriyle kesişir.

Dolayısıyla her sonsuz $\lambda < \kappa$ için $\mathrm{MA}(\lambda)$, $M[G]$ içinde doğrudur. @prop:itma-bounds gereğince bütün bu $\lambda$'lar için $\lambda < 2^{\aleph_0}$ olur, bu yüzden $2^{\aleph_0} \ge \kappa$ olur. İkisi birlikte $2^{\aleph_0} = \kappa$ verir ve $\mathrm{MA}$ doğrudur.
:::

Her görev için bir sıra yetti. Sıradan sonra ortaya çıkan yoğun kümeler zarar vermez. Onlar için bir filtre istersek daha sonraki bir $\beta$ alırız ve orada aynı kısmi sıralı kümenin yeni bir adı ve yeni bir numarası vardır.

## Suslin hipotezi

::: corollary cor:itma-suslin-independent (Suslin hipotezinin bağımsızlığı)
ZFC tutarlıysa $\mathrm{MA}$ ve $2^{\aleph_0} = \aleph_2$ ile birlikte ZFC de tutarlıdır. Demek ki ZFC tutarlıysa ZFC, Suslin hipotezini ispatlamaz ve onu çürütmez.
:::

::: proof
@thm:gchl-consistency gereğince GCH ile birlikte ZFC tutarlıdır. @thm:fnam-consistency sonucunu, Kısım 6.5'teki gibi, GCH ile birlikte ZFC temel teorisi için kullanırız. $M$, bu teorinin yeterince çok aksiyomunun sayılabilir geçişken bir modeli olsun ve $\kappa = \omega_2^M$ olsun. Bu kardinal düzenlidir ve $M$ içinde $2^{<\kappa} = 2^{\aleph_1} = \aleph_2 = \kappa$ olur. O zaman @thm:itma-solovay-tennenbaum, $\mathrm{MA}$ ve $2^{\aleph_0} = \aleph_2$ sağlayan bir genişleme verir. Orada $\mathrm{MA}(\aleph_1)$ doğrudur, bu yüzden Suslin doğrusu yoktur (@thm:itma-suslin). Dolayısıyla ZFC, Suslin hipotezini çürütmez. @cor:gchl-suslin-in-l gereğince onu ispatlamaz da.
:::

Aynı modelde, $\aleph_2$ tane gerçek sayı olduğu hâlde, $\aleph_1$ gerçek sayıdan oluşan her küme Kısım 9.3 gereğince sıfır ölçülüdür ve birinci kategoridendir. Bu, Kısım 9.1'in sorularını bir yönde yanıtlar.

::: pitfall
$H_\alpha$ filtreleri $M[G_\alpha]$ modelleri üzerinde jeneriktir. Atomsuz bir kısmi sıralı küme için, $M[G]$ içinde olup $M[G]$'nin kendisi üzerinde jenerik olan bir filtre yoktur. MA, $2^{\aleph_0}$'dan az sayıda yoğun küme için bir filtre verir, hiçbir zaman hepsi için vermez.
:::

::: check chk:itma-model
1. İspatta neden başlangıçta $M$'nin bütün küçük ccc kısmi sıralı kümelerinin bir listesini yapıp yalnızca onları ele alamayız?
2. Kısmi sıralı kümenin *son* modelde ccc'ye sahip olduğunu nerede kullanırız?
3. Teorem $\kappa = \omega_1^M$ için ne söyler?
4. $M$ içinde GCH doğru olsun. $\kappa = \omega_\omega^M$ alabilir miyiz? Bir genişlemede $\mathrm{MA}$, $2^{\aleph_0} = \aleph_{\omega + 1}$ ile birlikte doğru olabilir mi?
:::

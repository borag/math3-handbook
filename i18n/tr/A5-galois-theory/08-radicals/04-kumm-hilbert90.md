---
title: Hilbert 90 teoremi
source: content/A5-galois-theory/08-radicals/04-kumm-hilbert90.md
source_hash: "5f49a133"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:kumm-cyclic kısmında rezolvent $\beta$, $\sigma(\beta) = \zeta^{-1}\beta$ eşitliğini sağlıyordu, yani $\zeta = \beta/\sigma(\beta)$ idi. Hilbert 90 teoremi, bir elemanın ne zaman $\gamma/\sigma(\gamma)$ biçiminde yazılabileceğini söyler: ancak ve ancak normu 1 ise. Teorem her karakteristikte geçerlidir. Karakteristik 0'da @thm:kumm-cyclic için ikinci bir ispat ve Pisagor üçlüleri için bir formül verir. Karakteristik $p$'de, Kummer yönteminin kaçırdığı $p$ dereceli devirli genişlemeleri verir.

## Eşleniklerin çarpımı olarak norm

Bölüm 1, $N_{L/K}(\beta)$ normunu $\beta$ ile çarpmanın determinantı olarak tanımlamıştı (@def:fext-norm-trace). Bir Galois genişlemesi için norm, eşleniklerin çarpımıdır.

::: proposition prop:kumm-norm-product (Eşleniklerle norm ve iz)
$L/K$, grubu $G$ olan bir Galois genişlemesi olsun ve $\beta \in L$ olsun. O zaman şu eşitlikler geçerlidir:
$$ N_{L/K}(\beta) = \prod_{\tau \in G} \tau(\beta), \qquad \operatorname{Tr}_{L/K}(\beta) = \sum_{\tau \in G} \tau(\beta) . $$
:::

::: proof
$E = K(\beta)$ olsun, $m$ de $\beta$'nın $K$ üzerindeki $e$ dereceli minimal polinomu olsun ve $s = [L : E]$ olsun. $L/K$ normal ve ayrılabilir olduğundan $m$'nin $L$ içinde $e$ tane farklı kökü $\beta_1, \dots, \beta_e$ vardır. $m = (x - \beta_1)\cdots(x - \beta_e)$ olduğundan @prop:fext-norm-multiplicative önermesinin 4. maddesi $N_{E/K}(\beta) = \beta_1 \cdots \beta_e$ ve $\operatorname{Tr}_{E/K}(\beta) = \beta_1 + \dots + \beta_e$ verir.

$\gamma_1, \dots, \gamma_s$, $L$'nin $E$ üzerinde bir tabanı ve $\epsilon_1, \dots, \epsilon_e$, $E$'nin $K$ üzerinde bir tabanı olsun. $\epsilon_i\gamma_j$ çarpımları $L$'nin $K$ üzerinde bir tabanını oluşturur ve $\beta\epsilon_i\gamma_j = (\beta\epsilon_i)\gamma_j$ olur. Bu tabanda $L$ üzerinde $\beta$ ile çarpmanın matrisi blok köşegendir ve $E$ üzerinde $\beta$ ile çarpmanın matrisinin $s$ kopyasından oluşur. Dolayısıyla $N_{L/K}(\beta) = N_{E/K}(\beta)^s$ ve $\operatorname{Tr}_{L/K}(\beta) = s\operatorname{Tr}_{E/K}(\beta)$ olur.

Öbür yandan her $\tau(\beta)$, $m$'nin bir $\beta_j$ köküdür. @thm:ftgt-galois-equiv gereğince $L$, ayrılabilir bir $f$ polinomunun parçalanma cismidir. $m$, $L$ içinde parçalandığından $L$, aynı zamanda $fm$'nin farklı indirgenemez çarpanlarının çarpımının da parçalanma cismidir. Bu yüzden @prop:ftgt-transitive gereğince $m$'nin kökleri $G$'nin tek bir yörüngesini oluşturur. Her $j$ için $\tau(\beta) = \beta_j$ olan $\tau$'lar, $\operatorname{Gal}(L/E)$'nin bir yan kümesini oluşturur ve @prop:ftgt-galois-over-intermediate gereğince bu kümenin $s$ elemanı vardır. Böylece her $\beta_j$, $\tau(\beta)$ değerleri arasında $s$ kez görünür ve $G$ üzerindeki çarpım ile toplam $(\beta_1 \cdots \beta_e)^s$ ve $s(\beta_1 + \dots + \beta_e)$ olur.
:::

::: lean prop:kumm-norm-product
:::

Özel olarak, $\sigma \in G$ için $N_{L/K}(\sigma(\gamma)) = N_{L/K}(\gamma)$ olur, çünkü $\tau \mapsto \tau\sigma$ dönüşümü $G$'yi permüte eder. Bu yüzden her $\gamma/\sigma(\gamma)$ bölümünün normu 1'dir.

## Teorem

::: theorem thm:kumm-hilbert90 (Hilbert 90 teoremi)
$L/K$, herhangi bir karakteristikte, grubu $n$ mertebeli devirli ve $\sigma$ tarafından üretilen bir Galois genişlemesi olsun. $\beta \in L$ olsun.

1. $N_{L/K}(\beta) = 1$ eşitliği, ancak ve ancak bir $\gamma \in L^\times$ için $\beta = \gamma/\sigma(\gamma)$ ise sağlanır.
2. $\operatorname{Tr}_{L/K}(\beta) = 0$ eşitliği, ancak ve ancak bir $\gamma \in L$ için $\beta = \gamma - \sigma(\gamma)$ ise sağlanır.
:::

::: proof
1. Bir yön yukarıda gösterildi. $N_{L/K}(\beta) = 1$ olsun. $c_0 = 1$ ve $1 \leq k \leq n$ için $c_k = \beta\sigma(\beta)\cdots\sigma^{k-1}(\beta)$ alın. O zaman @prop:kumm-norm-product gereğince $c_n = N_{L/K}(\beta) = 1$ olur ve $\beta\sigma(c_k) = c_{k+1}$ olur. Dedekind teoremi (@thm:ftgt-dedekind) gereğince
$$ \theta \mapsto c_0\theta + c_1\sigma(\theta) + \dots + c_{n-1}\sigma^{n-1}(\theta) $$
dönüşümü, $c_0 = 1$ olduğundan $L^\times$ üzerinde özdeş olarak 0 değildir. Değerlerinden biri $\gamma \neq 0$ olsun. O zaman
$$ \beta\sigma(\gamma) = \sum_{k=0}^{n-1} \beta\sigma(c_k)\sigma^{k+1}(\theta) = \sum_{k=0}^{n-1} c_{k+1}\sigma^{k+1}(\theta) = \gamma , $$
olur, çünkü son terim $c_n\sigma^n(\theta) = \theta = c_0\theta$ eşitliğini sağlar. Demek ki $\beta = \gamma/\sigma(\gamma)$.
2. $\beta = \gamma - \sigma(\gamma)$ ise @prop:kumm-norm-product gereğince $\operatorname{Tr}_{L/K}(\beta) = 0$ olur. $\operatorname{Tr}_{L/K}(\beta) = 0$ olsun. Dedekind teoremi gereğince $t = \operatorname{Tr}_{L/K}(\theta) \neq 0$ olan bir $\theta$ vardır. $S_0 = 0$ ve $S_k = \beta + \sigma(\beta) + \dots + \sigma^{k-1}(\beta)$ alın, böylece $S_n = 0$ ve $\sigma(S_k) = S_{k+1} - \beta$ olur. $D = \sum_{k=0}^{n-1} S_k\sigma^k(\theta)$ olsun. O zaman
$$ \sigma(D) = \sum_{k=0}^{n-1} (S_{k+1} - \beta)\sigma^{k+1}(\theta) = D - \beta t , $$
olur; burada $S_0 = S_n = 0$ ve $\sum_{k=1}^{n} \sigma^k(\theta) = t$ kullanıldı. Böylece $\gamma = D/t$ için $\gamma - \sigma(\gamma) = \beta$ olur.
:::

::: lean thm:kumm-hilbert90
:::

Hilbert, birinci maddeyi sayı cisimleri üzerine yazdığı raporda Satz 90 olarak ispatladı [@hilbert1897] ve bu numara adın bir parçası oldu. İkinci madde, **Hilbert 90 teoremi** (Hilbert's Theorem 90) için toplamsal biçimdir. Karakteristik 0'da ikinci madde daha kolaydır, çünkü $\operatorname{Tr}(1) = n \neq 0$ olur ve $\theta = 1$ işe yarar.

Bu teorem, @thm:kumm-cyclic teoremini yeniden verir. $\zeta \in K$ ilkel bir $n$. dereceden birim kök ise her $\tau$, $\zeta$'yı sabit bıraktığından $N_{L/K}(\zeta) = \zeta^n = 1$ olur. Böylece bir $\gamma$ için $\zeta = \gamma/\sigma(\gamma)$ olur ve $\sigma(\gamma) = \zeta^{-1}\gamma$ elde edilir. Bu $\gamma$, @thm:kumm-cyclic ispatındaki $\beta$ rezolventinin rolünü oynar.

## Çember üzerindeki rasyonel noktalar

$\mathbb{Q}(i)/\mathbb{Q}$ içinde grup, karmaşık eşlenik alma $\sigma$ tarafından üretilir ve $N(x + yi) = (x + yi)(x - yi) = x^2 + y^2$ olur. Bu yüzden normu 1 olan elemanlar, birim çemberin $(x, y)$ rasyonel noktalarıdır ve Hilbert 90 teoremi bunların hepsini bulur (@fig:kumm-hilbert90).

::: proposition prop:kumm-pythagorean (Çemberin rasyonel noktaları)
$x, y \in \mathbb{Q}$ ve $x^2 + y^2 = 1$ olan her $(x, y)$ noktası, aralarında asal bazı $m, n$ tam sayıları için şu biçimdedir:
$$ x = \frac{m^2 - n^2}{m^2 + n^2}, \qquad y = \frac{2mn}{m^2 + n^2} $$
Dolayısıyla $a^2 + b^2 = c^2$ olan her pozitif tam sayı üçlüsü, böyle bir $m, n$ için $(m^2 - n^2, 2mn, m^2 + n^2)$ ile orantılıdır.
:::

::: proof
$\beta = x + yi$ elemanının normu 1'dir, bu yüzden @thm:kumm-hilbert90 gereğince $\beta = \gamma/\sigma(\gamma)$ olur. $\gamma$'yı sıfırdan farklı bir rasyonel sayıyla çarpmak $\gamma/\sigma(\gamma)$ değerini değiştirmez. Bu yüzden aralarında asal $m, n$ tam sayılarıyla $\gamma = m + ni$ alabiliriz. O zaman
$$ \beta = \frac{m + ni}{m - ni} = \frac{(m + ni)^2}{m^2 + n^2} = \frac{m^2 - n^2 + 2mni}{m^2 + n^2} . $$
Üçlü için bunu $(a/c, b/c)$ noktasına uygulayın.
:::

::: lean prop:kumm-pythagorean
:::

$(m, n) = (2, 1)$ için nokta $(3/5, 4/5)$'tir, yani $(3, 4, 5)$ üçlüsü. $(3, 2)$ için $(5, 12, 13)$ olur. $(-1, 0)$ noktası $(m, n) = (0, 1)$ değerlerinden gelir.

::: figure fig:kumm-hilbert90 {fig=a5-kumm-hilbert90 width=0.75}
$1 \leq n < m \leq 6$ ve $\gcd(m, n) = 1$ olan $\gamma = m + ni$ Gauss tam sayıları için birim çemberin $\gamma/\bar\gamma$ rasyonel noktaları. Her nokta $\gamma/\lvert\gamma\rvert$ değerinin karesidir, bu yüzden açısı $\gamma$'nın açısının iki katıdır. $(3/5, 4/5)$ ve $(5/13, 12/13)$ noktaları işaretlenmiştir.
:::

## Artin-Schreier genişlemeleri

Karakteristik $p$'de Kummer yöntemi $p$ derecesi için işe yaramaz. İlkel bir $p$. dereceden birim kök yoktur, çünkü $x^p - 1 = (x - 1)^p$ olur. Örneğin $\mathbb{F}_4$, $\mathbb{F}_2$ üzerinde 2 dereceli devirlidir ama $\mathbb{F}_2(\sqrt a)$ biçiminde değildir, çünkü $0$ ve $1$ kendi karekökleridir. Teoremin toplamsal biçimi devreye girer.

::: proposition prop:kumm-artin-schreier (Artin-Schreier genişlemeleri) {lean="none: Mathlib has no Artin-Schreier theory"}
$K$, karakteristiği $p > 0$ olan bir cisim olsun.

1. $L/K$ Galois ve $p$ dereceli devirli ise $\beta^p - \beta \in K$ olan bir $\beta$ için $L = K(\beta)$ olur.
2. $a \in K$ olsun. O zaman $x^p - x - a$ polinomunun ya bütün kökleri $K$ içindedir ya da $K$ üzerinde indirgenemezdir. İkinci durumda parçalanma cismi $K(\beta)$, $K$ üzerinde Galois ve $p$ dereceli devirlidir ve üreteci $\beta \mapsto \beta + 1$ dönüşümüdür.
:::

::: proof
1. $\sigma$ grubu üretsin. $-1$ elemanının izi $-p = 0$'dır, bu yüzden @thm:kumm-hilbert90 gereğince $\beta - \sigma(\beta) = -1$ olan bir $\beta$ vardır, yani $\sigma(\beta) = \beta + 1$. Frobenius dönüşümü sayesinde $\sigma(\beta^p - \beta) = (\beta + 1)^p - \beta - 1 = \beta^p - \beta$ olur. Demek ki $\beta^p - \beta \in K$. $0 \leq j < p$ için $\sigma^j(\beta) = \beta + j$ elemanları farklıdır, bu yüzden $\beta$'yı yalnızca birim eleman sabit bırakır ve temel teorem gereğince $L = K(\beta)$ olur.
2. $\beta$ bir kök ise her $j \in \mathbb{F}_p$ için $\beta + j$ de köktür, çünkü $(\beta + j)^p - (\beta + j) = \beta^p - \beta$. Bunlar $p$ tane farklı köktür, yani köklerin hepsidir. $g$, derecesi $0 < d < p$ olan monik bir çarpan olsun. Kökleri bazı $\beta + j$ elemanlarıdır, bu yüzden $x^{d-1}$ katsayısı, bir $c \in \mathbb{F}_p$ için $-(d\beta + c)$ olur. $d$, $K$ içinde tersinir olduğundan $\beta \in K$ olur ve bütün kökler $K$ içinde yer alır. Böyle bir çarpan yoksa $x^p - x - a$ indirgenemezdir ve $K(\beta)$ bütün $p$ kökü içerir. Böylece $K(\beta)$, ayrılabilir bir polinomun parçalanma cismidir ve $p$ dereceli Galois'dır. @thm:splf-extension gereğince $\beta \mapsto \beta + 1$ olan bir otomorfizma vardır ve bunun mertebesi $p$'dir.
:::

$\beta^p - \beta \in K$ ve $\beta \notin K$ olan bir $K(\beta)/K$ genişlemesine **Artin-Schreier genişlemesi** (Artin-Schreier extension) denir. $\mathbb{F}_2$ üzerinde $a = 1$ alın: $x^2 + x + 1$ polinomunun $\mathbb{F}_2$ içinde kökü yoktur, bu yüzden indirgenemezdir ve parçalanma cismi $\mathbb{F}_4$'tür. $\beta^2 = \beta + 1$ olduğundan $\beta \mapsto \beta + 1$ üreteci, Frobenius otomorfizmasıdır.

::: check chk:kumm-hilbert90
1. $\mathbb{Q}(\sqrt 2)/\mathbb{Q}$ için $N(3 + 2\sqrt 2)$ değerini hesaplayın ve $3 + 2\sqrt 2 = \gamma/\sigma(\gamma)$ olan bir $\gamma$ bulun.
2. Hangi $(m, n)$ ikilisi $(7, 24, 25)$ üçlüsünü verir?
3. $x^3 - x - 1$ polinomu $\mathbb{F}_3$ üzerinde indirgenemez midir? @prop:kumm-artin-schreier bu konuda ne söyler?
:::

---
title: İki çözümlü örnek
source: content/A5-galois-theory/06-galois-fundamental-theorem/05-ftgt-worked.md
source_hash: "b6d13736"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Temel teorem, cisim arayışını alt grupların bir listesine çevirir. Bu kısım listeyi $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ve $\mathbb{Q}(\sqrt[3]{2}, \omega)$ için çıkarır ve her cisim için bir üreteç bulur. Kısım, Bölüm 7'nin genelleştirdiği devirli bir durum olan $\mathbb{Q}(\zeta_7)$ ile biter.

## Her sabit cisim için bir üreteç

Bir $L^H$ cismini adlandırmak için onu üreten tek bir eleman isteriz. Bir yörünge üzerindeki toplam adaylar verir.

$L/K$ Galois olsun, grubu $G$ olsun, $H$ bir alt grup olsun ve $\gamma \in L$ olsun. $\gamma$'nın $H$ altındaki yörünge toplamı şudur:
$$ \beta = \sum_{\gamma'} \gamma' , $$
Burada $\gamma'$, $h \in H$ için $h(\gamma)$ biçimindeki farklı elemanlar üzerinde dolaşır. Her $h \in H$ yörüngeyi permüte eder, dolayısıyla $h(\beta) = \beta$ ve $\beta \in L^H$ olur. Yani $K(\beta) \subseteq L^H$ ve @thm:ftgt-fundamental gereğince $[L^H : K] = [G : H]$ olur. @prop:ftgt-orbit-minpoly gereğince $[K(\beta) : K]$, $g \in G$ için $g(\beta)$ değerlerinin farklı olanlarının sayısıdır. Böylece ancak ve ancak $\beta$'nın $G$ altında $[G : H]$ tane farklı görüntüsü varsa $K(\beta) = L^H$ olur. O zaman bu görüntüler üzerinden $x - g(\beta)$ çarpımı $\beta$'nın minimal polinomudur.

::: algorithm alg:ftgt-fixed-generator (Bir sabit cismin üreteci)
1. her $\gamma$ adayı için, en basitinden başlayarak:
2. | $\beta \gets$ $h \in H$ için farklı $h(\gamma)$ elemanlarının toplamı
3. | $C \gets$ $g \in G$ için farklı $g(\beta)$ değerleri
4. | $\lvert C\rvert = [G : H]$ ise: $\beta$'yı ve $m_\beta = \prod_{c \in C}(x - c)$ polinomunu döndürün
:::

`examples/A5/galois` paketi $K = \mathbb{Q}$ ile ve bir polinomun köklerini karmaşık sayılar olarak alarak çalışır. Her $\gamma$ adayını köklerin bir polinomu olarak yazar, örneğin $r_1$, $r_1r_2$ ya da $r_1 + 2r_2$. $G$'nin bir elemanı, kökleri permüte ederek $\gamma$ üzerinde etki eder. $m_\beta$'nın katsayıları kayan noktalı sayılar olarak çıkar ve tam sayıya yuvarlanır. Bu, $\mathbb{Z}[x]$ içindeki monik bir polinom için kesindir, çünkü o zaman $\beta$ cebirsel tam sayıların çarpımlarının bir toplamıdır.

```go file=examples/A5/galois/galois.go region=orbitsum
beta := OrbitSum(H, roots, theta)      // fixed by H
conj := Conjugates(G, H, roots, theta) // the values g(beta)
if len(conj) == index {                // [Q(beta) : Q] = [G : H]
    m, err := MinPoly(conj)
    return beta, m, i, err
}
```

Bir yörünge toplamı, $L^H$'den daha küçük bir cisimde kalarak, yani $H$'den fazlası tarafından sabit bırakılarak başarısız olabilir. Uç durum 0'dır: $x^3 - 2$'nin üç kökünün toplamı 0'dır, bu yüzden $\theta$'nın $\langle\rho\rangle$ altındaki yörünge toplamı hiçbir şey vermez. Böyle olunca algoritma sıradaki adaya geçer. Adaylardan en az biri her zaman işe yarar. İlkel eleman teoremi (@thm:sepn-primitive-element) gereğince bir $\gamma$, $L$'yi üretir ve böyle bir $\gamma$ için $\prod_{h \in H}(x - h(\gamma))$ çarpımlarının katsayıları $L^H$'yi üretir (@exr:ftgt-artin1944). Uygulamada ilk birkaç aday yeter.

## √2 ve √3 cismi

::: proposition prop:ftgt-v4 (Q(√2, √3) cisminin cisimleri) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olsun ve grubu $V_4 = \{1, \sigma, \tau, \sigma\tau\}$ olsun. Burada $\sigma$, $\sqrt 2$'nin işaretini, $\tau$ ise $\sqrt 3$'ün işaretini değiştirir. Ara cisimleri tam olarak şu beş cisimdir:
$$ L = \mathbb{Q}(\sqrt 2 + \sqrt 3), \quad \mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}, \quad \mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}, \quad \mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}, \quad \mathbb{Q} . $$
Beşi de $\mathbb{Q}$ üzerinde Galois'dır.
:::

::: proof
Lagrange teoremi gereğince mertebesi 4 olan bir grubun alt gruplarının mertebesi 1, 2 ya da 4'tür. Mertebesi 2 olanlar, mertebesi 2 olan elemanlarca üretilir ve $V_4$'ün böyle üç elemanı vardır. Yani $V_4$'ün beş alt grubu vardır ve @thm:ftgt-fundamental gereğince $L$'nin beş ara cismi vardır. Mertebesi 2 olan üç alt grubun sabit cisimleri @ex:ftgt-fixed-sqrt örneğinde bulundu. $\sqrt 2 + \sqrt 3$'ün $V_4$ altındaki yörüngesi dört elemanlıdır, dolayısıyla $L$'yi üretir ve minimal polinomu $x^4 - 10x^2 + 1$'dir. Grup değişmelidir, bu yüzden her alt grup normaldir ve madde 3 gereğince her cisim $\mathbb{Q}$ üzerinde Galois'dır.
:::

@fig:ftgt-sqrt2-sqrt3-lattices içindeki resim iki kafesi de gösterir.

::: figure fig:ftgt-sqrt2-sqrt3-lattices {fig=a5-ftgt-sqrt2-sqrt3-lattices width=0.95}
$V_4$'ün alt grup kafesi (solda) ve $\mathbb{Q}(\sqrt 2, \sqrt 3)$'ün ara cisimler kafesi (sağda). Her alt grup, sabit cisminin yüksekliğine gelecek biçimde çizilmiştir. Her cismin altında, gösterilen üretecin minimal polinomu vardır. Cisim kafesi, alt grup kafesinin baş aşağı çevrilmiş hâlidir.
:::

Önerme, Bölüm 1'deki @fig:fext-sqrt2-sqrt3-lattice içindeki resmin yalnızca gösterebildiğini ispatlar: $L$ içinde dördüncü bir kuadratik cisim yoktur. $L$ içinde $\mathbb{Q}(\sqrt 5)$ ya da $\mathbb{Q}(\sqrt{10})$ gibi bir kuadratik cisim olsaydı, mertebesi 2 olan dördüncü bir alt grup gerekirdi.

## 2'nin küpkökünün cismi

::: proposition prop:ftgt-s3 (Q(∛2, ω) cisminin cisimleri) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
$\theta = \sqrt[3]{2}$ ve $L = \mathbb{Q}(\theta, \omega)$ olsun. Grubu, @ex:ftgt-four-groups örneğindeki gibi $S_3 = \langle\rho, \kappa\rangle$'tür. Altı alt grup ve sabit cisimleri şöyledir:
$$ \{1\} \leftrightarrow L, \quad \langle\kappa\rangle \leftrightarrow \mathbb{Q}(\theta), \quad \langle\rho\kappa\rangle \leftrightarrow \mathbb{Q}(\omega^2\theta), \quad \langle\rho^2\kappa\rangle \leftrightarrow \mathbb{Q}(\omega\theta), \quad \langle\rho\rangle \leftrightarrow \mathbb{Q}(\omega), \quad S_3 \leftrightarrow \mathbb{Q} . $$
$\mathbb{Q}$, $\mathbb{Q}(\omega)$ ve $L$ cisimleri $\mathbb{Q}$ üzerinde Galois'dır, üç kübik cisim ise değildir.
:::

::: proof
$S_3$'ün aşağıdaki alt grupları vardır: aşikâr alt grup, üç transpozisyonun ürettiği mertebesi 2 olan üç alt grup, mertebesi 3 olan $A_3 = \langle\rho\rangle$ alt grubu ve kendisi. Lagrange teoremi gereğince ve mertebesi 2 ya da 3 olan bir alt grup devirli olduğu için başka alt grup yoktur.

$\theta, \omega\theta, \omega^2\theta$ kökleri üzerinde $\kappa$ transpozisyonu $\theta$'yı sabit bırakır. Sonra $\rho\kappa(\omega^2\theta) = \rho(\omega\theta) = \omega^2\theta$ olur, yani $\rho\kappa$, $\omega^2\theta$'yı sabit bırakır ve aynı biçimde $\rho^2\kappa$, $\omega\theta$'yı sabit bırakır. Bu köklerin her birinin derecesi 3'tür ve mertebesi 2 olan her alt grubun indeksi 3'tür. Dolayısıyla @ex:ftgt-fixed-kappa örneğindeki sayıma göre, bir $r$ kökünü sabit bırakan transpozisyonun sabit cismi $\mathbb{Q}(r)$'dir. $\rho$ otomorfizması, derecesi 2 olan $\omega$'yı sabit bırakır ve $A_3$'ün indeksi 2'dir. Yani $L^{A_3} = \mathbb{Q}(\omega)$ olur.

$S_3$'ün normal alt grupları $\{1\}$, $A_3$ ve $S_3$'tür; mertebesi 2 olan alt gruplar normal değildir. Son ifadeyi @thm:ftgt-fundamental teoreminin 3. maddesi verir.
:::

@fig:ftgt-cbrt2-lattices içindeki resim altı alt grubu altı cismin yanında gösterir.

::: figure fig:ftgt-cbrt2-lattices {fig=a5-ftgt-cbrt2-lattices width=0.95}
$S_3$'ün altı alt grubu (solda) ve $\mathbb{Q}(\sqrt[3]{2}, \omega)$'nın altı cismi (sağda). Ayrıtlar, her alt grubun hemen altındaki alt grup içindeki indeksiyle ve her cismin hemen altındaki cisim üzerindeki derecesiyle işaretlenmiştir. $A_3 \leftrightarrow \mathbb{Q}(\omega)$ çifti vurgu renginde çizilmiştir: $A_3$, $\{1\}$ ve $S_3$ dışındaki tek normal alt gruptur; $\mathbb{Q}(\omega)$ ise $\mathbb{Q}$ ile $L$ arasında kalıp ikisinden de farklı olan ve $\mathbb{Q}$ üzerinde Galois olan tek cisimdir.
:::

@alg:ftgt-fixed-generator algoritmasının yörünge toplamları aynı üreteçleri bulur, birkaç sürprizle birlikte. $\theta$ ile $\omega\theta$'nın yerini değiştiren $\langle\rho\kappa\rangle$ altında $\theta$'nın yörünge toplamı şudur:
$$ \theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta , $$
Bu eleman, minimal polinomu $x^3 + 2$ olan $\mathbb{Q}(\omega^2\theta)$'yı üretir. Paket önce $H$ tarafından sabit bırakılan adayları dener, bu yüzden $\langle\rho\kappa\rangle$ için $x^3 - 2$'nin bir kökü olan $\omega^2\theta$'yı verir. $A_3$ altında $\theta$'nın yörünge toplamı $\theta + \omega\theta + \omega^2\theta = 0$ olur ve hiçbir şey üretmez. Sonraki adaylar daha iyidir: $\theta^2 \cdot \omega\theta = 2\omega$, $\rho$ tarafından sabit bırakılır ve minimal polinomu $x^2 + 2x + 4$'tür. Tüm cisim için paket $\theta + 2\omega\theta = (1 + 2\omega)\theta = \sqrt{-3}\,\theta$ elemanını bulur ve minimal polinomu $x^6 + 108$'dir. Yani $L = \mathbb{Q}(\sqrt{-3}\,\sqrt[3]{2})$.

## Devirli bir örnek

$\zeta = e^{2\pi i/7}$ olmak üzere $L = \mathbb{Q}(\zeta)$ için $G \cong (\mathbb{Z}/7)^\times$ grubu, mertebesi 6 olan devirli bir gruptur. Devirli bir grubun, mertebesini bölen her sayı için tek bir alt grubu vardır: burada, $\sigma_a$ yerine $a$ yazarak, $\{1\}$, $\{1, 6\}$, $\{1, 2, 4\}$ ve $G$. $\zeta$'nın bunlar altındaki yörünge toplamları şunlardır:
$$ \zeta, \qquad \zeta + \zeta^6 = 2\cos\frac{2\pi}{7}, \qquad \zeta + \zeta^2 + \zeta^4 = \frac{-1 + \sqrt{-7}}{2}, \qquad \zeta + \zeta^2 + \dots + \zeta^6 = -1 . $$
İlk üçünün her birinin eşlenik sayısı, alt grubunun indeksi kadardır. Böylece $L$'nin, $\mathbb{Q}$ ile $L$ arasında kalıp ikisinden de farklı olan tam olarak iki cismi vardır: @prop:rcc-heptagon önermesindeki gerçek kübik cisim $\mathbb{Q}(\cos(2\pi/7))$ ve kuadratik $\mathbb{Q}(\sqrt{-7})$ cismi (@fig:ftgt-zeta7-preview).

::: figure fig:ftgt-zeta7-preview {fig=a5-ftgt-zeta7-preview width=0.9}
Mertebesi 6 olan devirli bir grup olan $(\mathbb{Z}/7)^\times$'in dört alt grubu ve $\zeta = e^{2\pi i/7}$ için $\mathbb{Q}(\zeta)$'nın dört cismi. $\{1, 6\}$ alt grubunu karmaşık eşlenik alma üretir ve cismi, derecesi 3 olan $\mathbb{Q}(\zeta + \zeta^{-1})$'dir. Karelerden oluşan $\{1, 2, 4\}$ alt grubunun cismi, derecesi 2 olan $\mathbb{Q}(\sqrt{-7})$'dir.
:::

Bölüm 7 aynısını her $n$ için yapar: $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$ olur ve $\zeta_n$'nin yörünge toplamları, yani Gauss periyotları, sabit cisimleri üretir.

::: check chk:ftgt-worked
1. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\sqrt 2 + \sqrt 3$'ün $\langle\sigma\rangle$ altındaki yörünge toplamını bulun. Hangi cismi üretir?
2. $\theta + \omega\theta$'nın $x^3 + 2$'nin bir kökü olduğunu gösterin.
3. $\mathbb{Q}(\zeta_7)$ içinde hangi alt grup $\sqrt{-7}$'yi sabit bırakır? Hangisi $\cos(2\pi/7)$'yi sabit bırakır?
:::

---
title: "Kanonik dönüşümler ve Poisson parantezleri"
source: content/C8-classical-mechanics/08-canonical-transformations/index.md
source_hash: "3dae1bb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H = \frac12(q^2 + p^2)$ osilatörü çemberler üzerinde hareket eder. @fig:cano-opening içindeki $\varphi$ açısı ve $I = \frac12(q^2 + p^2)$ değişkeniyle denklemleri $\varphi' = 1$ ve $I' = 0$'dır. Çözülecek bir şey kalmaz. $(q, p)$ değişkenlerinde, Hamilton denklemleri her $H$ için biçimini koruyacak şekilde, hangi değişiklikleri yapabiliriz?

::: figure fig:cano-opening {fig=c8-cano-opening width=0.95}
İki kanonik koordinat sisteminde osilatör. (a) Orijini çıkarılmış $q$ ve $p$ düzlemi. (b) $\varphi$ açısının ve $I > 0$'ın, $\varphi = \pm\pi$'de kesilip açılmış silindiri. Çemberler $I = \frac12, 1, \dots, \frac52$ doğruları olur. Boyalı hücrelerin alanı iki resimde de aynıdır, $0.4$'tür; oklar hareketin yönünü gösterir.
:::

Cevap şudur: tam olarak $\omega = dq \wedge dp$ simplektik formunu koruyan değişiklikler. Aynı form, fonksiyonların bir çarpımını, $\{f, g\}$ Poisson parantezini verir. Bu parantez $f$'nin $g$'nin akışı boyunca nasıl değiştiğini söyler ve eski hareket sabitlerinden yenilerini bulur. Sonunda, adımlarının kendileri bu türden değişiklikler olan bilgisayar yöntemleri kurarız. Bunlar bir gezegeni bin tur boyunca izler ve enerji kayıp gitmez.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün kanonik olup olmadığına bir matrisle, parantezlerle ya da formlarla karar vermek;
- Poisson parantezlerini hesaplamak ve Jacobi özdeşliğini kullanmak;
- bilinen iki integralden yeni bir integral bulmak ve ne zaman yeni olmadığını söylemek;
- açısal momentumun ve Runge-Lenz vektörünün parantezlerini hesaplamak;
- $Q$'nun bir dönüşümünü $T^*Q$'ya yükseltmek ve yükseltilmiş bir simetriyi üreten fonksiyonu bulmak;
- düzlemdeki bir alan formu için kanonik koordinatlar bulmak ve Darboux teoremini ifade etmek;
- ayrılabilir bir sistemi simplektik Euler yöntemi ve Störmer-Verlet yöntemiyle integrallemek ve bu yöntemlerin neyi koruyup neyi korumadığını söylemek.

## Ön koşullar

Bölüm 7'den $T^*Q$ üzerindeki Hamilton denklemleri gerekir (@thm:hmec-hamilton-equations, @prop:hmec-coordinates). Bu bölüm ispatlarını G4'ten alır: $\omega$ kanonik formu (@thm:dfm-symplectic-canonical), [[hamiltonian-vector-field|Hamilton alanları]] ve akışları (@def:dfm-hamiltonian-field, @thm:dfm-hamiltonian-flow), geri çekmeler (@def:dfm-pullback), Cartan formülü (@thm:dfm-cartan) ve alanların [[lie-bracket-vector-fields|parantezi]] (@def:vff-lie-bracket). Kısım 8.4, [[lie-group|Lie gruplarının]] pürüzsüz etkilerini kullanır (@def:lgp-smooth-action). A2'den simplektik tabanlar (@thm:form-symplectic-basis), N4'ten [[first-integral|ilk integraller]] (@def:exu-first-integral) gerekir. Bu cildin Bölüm 1'inden Kepler problemi ve Runge-Lenz vektörü (@def:nwtn-runge-lenz) gerekir.

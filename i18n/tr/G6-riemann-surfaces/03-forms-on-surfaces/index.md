---
title: "Bir yüzey üzerinde diferansiyel formlar"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/index.md
source_hash: "3785902c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyonun bir yüzeyin noktalarındaki değerleri hesaplanabilir, bir $f(z) \, dz$ diferansiyelinin ise yüzeyin yolları boyunca integrali alınabilir. Kompakt bir Riemann yüzeyi üzerinde holomorf fonksiyonlar sabitlerdir, ama $0$ olmayan holomorf diferansiyeller bulunabilir. @fig:sdf-opening bunların ilkini, bir simit üzerindeki $dz$'yi gösteriyor. Onun simidin ilmekleri boyunca integralleri kafesi geri verir. Bu bölüm diferansiyelleri sıfırları, kutupları, rezidüleri ve integralleri yoluyla inceler. Riemann-Roch teoremi ve Abel-Jacobi teoremi bunların üzerine kurulur.

::: figure fig:sdf-opening {fig=g6-sdf-opening width=0.9}
Bir simit üzerindeki $dz$ diferansiyeli. Her ok, ortak bir ölçek farkıyla, $dz(v) = 1$ olan $v$ teğet vektörüdür. (a) Kafesin bir paralelkenarında okların hepsi eşittir, bu yüzden yapıştırılan kenarlar boyunca birbirine uyarlar. (b) Simit üzerinde sıfırı olmayan bir teğet vektör alanı oluştururlar. Uzaydaki simit uzunlukları değiştirir, bu yüzden oklar orada eşit görünmez.
:::

Kısım 3.1 dört diferansiyeli haritalarda hesaplar; Kısım 3.2 ve 3.3 genel tanımları ve başka örnekleri verir. Kısım 3.4-3.6 sıfırları ve kutupları sayar, ilmekler boyunca integral alır ve rezidü teoremini ispatlar. Kısım 3.7, Bölüm 4'ün gereksindiği yıldız operatörünü ve $1$-formların iç çarpımını tanımlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $1$-formu iki tipine ayırmak ve bir haritada $\partial$ ile $\bar{\partial}$'yi hesaplamak;
- bir diferansiyelin haritasını değiştirmek ve $\infty$'un üzerindeki noktalar dahil, sıfırlarını, kutuplarını ve rezidülerini bulmak;
- $y^2 = h(x)$ üzerinde ve cinsi $g$ olan pürüzsüz bir düzlem eğrisi üzerinde $g$ tane doğrusal bağımsız holomorf diferansiyel yazmak;
- bir periyodun neden yalnızca bir homoloji sınıfına bağlı olduğunu açıklamak ve periyotları aritmetik-geometrik ortalamayla ve Go paketi `periods` ile hesaplamak;
- kutupları verilen fonksiyonların var olmadığını göstermek için rezidü teoremini kullanmak;
- $\star \omega$'yı ve $\| \omega \|^2$'yi hesaplamak ve kompakt bir yüzey üzerinde $\dim \Omega(X) \leq g$ olduğunu ispatlamak.

## Ön koşullar

Bölüm 1'den haritalara ve mertebelere (@def:rsurf-complex-chart, @eq:rsurf-order), özdeşlik teoremine (@prop:rsurf-identity), @thm:rsurf-compact-constant teoremine, düzlem eğrilerine (@thm:rsurf-affine-curve, @thm:rsurf-projective-curve) ve @eq:rsurf-second-chart ile birlikte $y^2 = x^5 - 1$ yüzeyine ihtiyacınız var. Bölüm 2'den holomorf bir dönüşümün katlılıklarına ve derecesine (@def:brc-multiplicity, @thm:brc-degree), Riemann-Hurwitz formülüne (@thm:brc-riemann-hurwitz) ve $y^2 = h(x)$'in ve pürüzsüz bir düzlem eğrisinin cinsine (@prop:brc-hyperelliptic-genus, @prop:brc-plane-curve-genus) ihtiyacınız var. G4'ten diferansiyel formlara, dış türeve (@def:dfm-k-form, @def:dfm-exterior-derivative), Stokes teoremine (@thm:stk-stokes) ve de Rham teoremine (@thm:drc-de-rham) ihtiyacınız var. G5'ten $H_1$'e ve Hurewicz teoremine (@thm:shom-hurewicz) ihtiyacınız var. N5'ten Wirtinger türevlerine (@def:hol-wirtinger), rezidülere (@def:res-residue, @thm:res-residue-theorem) ve aritmetik-geometrik ortalamaya (@def:ell-agm, @thm:ell-agm-period) ihtiyacınız var. A2'den Hodge yıldızına (@def:wedge-hodge-star) ihtiyacınız var.

---
title: De Rham kohomolojisi
source: content/G4-manifolds/10-de-rham/index.md
source_hash: "4af1fa8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam olmayan kapalı bir form bir deliği saptar. Çember üzerindeki açı formu, simit üzerindeki $d\theta$ ve $d\varphi$ formları ve küre üzerindeki alan formu kapalıdır. Stokes teoremi bunların hiçbirinin tam olmadığını gösterir, çünkü her birinin kapalı bir eğri ya da yüzey üzerindeki integrali sıfırdan farklıdır. De Rham kohomolojisi, kapalı formların tam formlara göre bölüm vektör uzayıdır. Bu uzayın boyutları, yani Betti sayıları, her boyuttaki delikleri sayar. @fig:drc-opening üç örneği gösteriyor.

::: figure fig:drc-opening {fig=g4-drc-opening width=1.0}
Tam olmayan kapalı formlar. (a) Eşit açılı çentikler olarak çizilmiş $d\theta$ açı formuyla çember ve integrali $2\pi$. (b) $a$ ve $b$ döngüleriyle simit. $d\theta$ ve $d\varphi$ formlarının $a$ üzerindeki integralleri $2\pi$ ve $0$, $b$ üzerindeki integralleri $0$ ve $2\pi$'dir. (c) Ters kare vektör alanının dışa doğru akısıyla küre; bu alanın $2$-formunun orijin etrafındaki her küre üzerindeki integrali $4\pi$'dir.
:::

Kısım 10.1, de Rham gruplarını, indüklenmiş dönüşümleri ve sınıfların çarpımını tanımlar ve çemberi hesaplar. Kısım 10.2, homotopik dönüşümlerin aynı dönüşümleri indüklediğini bir homotopi operatörüyle ispatlar ve Poincaré lemmasını türetir. Kısım 10.3, iki açık kümenin birleşiminin Mayer-Vietoris dizisini kurar ve çember için bağlantı dönüşümünü hesaplar. Kısım 10.4, küreleri ve simiti hesaplar, Betti sayılarını ve Euler karakteristiğini tanımlar.

Kısım 10.5, projektif uzayları küreden hesaplar ve en yüksek derecenin yönlendirilebilirliği saptadığını gösterir. Kısım 10.6, bir dönüşümün derecesini integralle tanımlar, derecenin ters görüntüleri işaretleriyle saydığını ispatlar ve tüylü top teoremini ve cebirin temel teoremini türetir. Kısım 10.7, de Rham gruplarını $\mathbb{R}$ üzerinde tekil kohomolojiyle özdeşleştiren de Rham teoremini ve Poincaré dualitesini ifade eder. Kısım 10.8, G3'teki $V - E + F$ Euler karakteristiğinin Betti sayılarının alterne toplamı olduğunu ispatlar ve Gauss-Bonnet teoremini sınıfların bir özdeşliği olarak okur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Poincaré lemması, homotopi değişmezliği ve Mayer-Vietoris dizisiyle de Rham gruplarını hesaplamak;
- kürelerin, simitlerin, yüzeylerin, projektif uzayların ve delikli açık kümelerin de Rham gruplarını bulmak;
- kapalı bir formun tam olup olmadığına, kapalı eğriler ve yüzeyler üzerindeki integrallerine bakarak karar vermek;
- bir dönüşümün derecesini integralle ve ters görüntüleri işaretleriyle sayarak hesaplamak;
- tüylü top teoremini ve cebirin temel teoremini dereceyle ispatlamak;
- de Rham teoremini ve Poincaré dualitesini ifade etmek ve bunlarla Betti sayılarını kontrol etmek;
- üçgenlenmiş yüzeylerin Betti sayılarını sınır matrislerinden, $S^2$ dönüşümlerinin derecelerini ise bilgisayarla hesaplamak.

## Ön koşullar

Bölüm 8: kapalı ve tam formlar, geri çekme ve Cartan formülü. Bölüm 9: yönlendirmeler, integrasyon ve Stokes teoremi. Bölüm 4: birimin ayrışımları, pürüzsüz homotopiler, Sard teoremi ve mod 2 derece. A2'den bölüm uzayları ve tam diziler. N2'den Poincaré lemması ve küp zincirleri üzerinde integrasyon. G3'ten Euler karakteristiği ve Gauss-Bonnet teoremi, @sec:drc-link-g3 için.

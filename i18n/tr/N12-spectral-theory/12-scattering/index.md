---
title: "Saçılma teorisi ve dalga operatörleri"
source: content/N12-spectral-theory/12-scattering/index.md
source_hash: "5de0e785"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir potansiyel kuyusuna bir dalga paketi gönderin. Bir kısmı geçer, bir kısmı geri döner ve büyük zamanlarda iki parça da serbest paketler gibi hareket eder (@fig:scat-opening). Bu bölüm $e^{-itH}$ hareketini, büyük $|t|$ için $e^{-itH_0}$ serbest hareketiyle karşılaştırır. Karşılaştırma dalga operatörlerini ve saçılma operatörünü, bir boyutta da hesaplanabilen iletim ve yansıma katsayılarını verir.

::: figure fig:scat-opening {fig=n12-scat-opening width=0.95}
Ortalama dalga sayısı $0.4$ olan ve $x = -48$'den başlayan bir paketin, $H = -\frac{d^2}{dx^2} - \operatorname{sech}^2 x$ altında, $t = 0, 30, 60, 90, 120$ anlarındaki $|\psi(x, t)|^2$ yoğunluğu (alttan üste). Kuyu en altta çizilidir. $t = 120$'de $0.736$ kütlesi kuyunun sağında, $0.264$ kütlesi solundadır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dalga operatörlerini tanımlamak ve $H$ ile $H_0$'ı örgülediklerini ispatlamak;
- var olduklarını Cook yöntemiyle, örneğin $V \in L^2(\mathbb{R}^3)$ için, ispatlamak;
- asimptotik tamlığı ve onun ana teoremlerini ifade etmek;
- nokta etkileşimlerinin, kare kuyuların ve $\operatorname{sech}^2$ kuyusunun iletim ve yansıma katsayılarını hesaplamak;
- rezonansları $t(k)$'nin kutupları olarak bulmak ve katsayıları transfer matrisleriyle hesaplamak.

## Ön koşullar

Bölüm 3-5'ten: $\mathcal{H}_{ac}$ ve $\mathcal{H}_{pp}$ spektral alt uzayları (@def:spbd-spectral-types), bir çarpan olarak Laplasyen (@prop:spub-laplacian), Stone teoremi ve RAGE teoremi (@thm:ston-stone, @thm:ston-rage). Bölüm 7'den: Kato ve Rellich teoremi (@thm:krel-kato-rellich) ve nokta etkileşimi (@prop:krel-delta). N8'den: Schrödinger çekirdeği ve onun dağılma sınırı (@prop:fpde-dispersion).

Önceki gibi $\langle x, y \rangle$, $y$'ye göre doğrusaldır ve $-\Delta$, $4\pi^2 |\xi|^2$ çarpanıdır. $H^2(\mathbb{R}^n)$ üzerinde $H_0 = -\Delta$'dır, dolayısıyla $u(t) = e^{-itH_0} f$, $i u_t + \Delta u = 0$ denklemini çözer. Bir boyutta düzlem dalga $e^{ikx}$'tir ve enerjisi $k^2$'dir.

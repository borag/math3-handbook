---
title: "TQ üzerinde Lagrange mekaniği"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/index.md
source_hash: "de36b7fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sarkacı hangi koordinatlar betimler? Topun kendi düzleminde iki koordinatı vardır, ama çubuk onları birbirine bağlar ve bir açı yeter. Bir çift sarkaç için iki açı gerekir. Bir açının başı ve sonu yoktur, dolayısıyla iki açı bir simidin bir noktasıdır ve bir hareket, @fig:lagm-opening içindeki gibi, onun üzerinde bir eğridir. Bu bölüm mekaniği böyle uzaylar üzerinde yazar.

::: figure fig:lagm-opening {fig=c8-lagm-opening width=0.8}
Bir çift sarkacın konumlarının uzayı bir simittir. Üst çubuğun $\theta_1$ açısı eksenin etrafında, alt çubuğun $\theta_2$ açısı borunun etrafında dolanır. Eğri, $\theta_1 = 2.5$, $\theta_2 = 2$'de (nokta) durgun hâlden başlayan hareketin $0 \le t \le 12$ için olan parçasıdır. Görünmeyen parçaları kesiklidir.
:::

Newton denklemleri, çubuğun bilinmeyen kuvvetini içerir. D'Alembert ilkesi onu ortadan kaldırır: çubuk, izin verdiği yer değiştirmeler üzerinde iş yapmaz. Geriye her koordinat için bir denklem kalır ve bunların hepsi, teğet demet üzerindeki bir $L = T - U$ fonksiyonundan çıkar. Bu denklemlerin biçimi her haritada aynıdır. Böylece $L$ enerjiyi, dönen bir çerçevedeki kuvvetleri ve bir manyetik alanın kuvvetini verir. Sonda çift sarkacı hesaplıyor ve hiçbir bilgisayarın uzun süre izleyemeyeceği bir hareketle karşılaşıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kısıtlı bir sistemin konfigürasyon uzayını bulmak ve üzerinde koordinatlar seçmek;
- bir kısıtın ne zaman ideal olduğunu söylemek ve kuvvetini çarpanlarla hesaplamak;
- bir sistemin Lagrange denklemlerini kinetik ve potansiyel enerjisinden yazmak;
- denklemlerin neden haritaya bağlı olmadığını ve ne zaman $TQ$ üzerinde bir vektör alanı olduklarını açıklamak;
- enerji fonksiyonunu kullanmak ve onun ne zaman $T + U$ olduğunu söylemek;
- dönen bir çerçevedeki kuvvetleri ve dönen bir halkadaki boncuğun denge noktalarını bulmak;
- elektromanyetik bir alandaki bir yükün Lagranjiyenini yazmak;
- bir hareketi hesaplamak ve onu enerjiyle ve denklemlerin artığıyla test etmek.

## Ön koşullar

G4'ten [[regular-level-set|regüler seviye kümeleri]] (@thm:sie-regular-level-set), doğal haritalarıyla birlikte [[tangent-bundle|teğet demet]] (@def:tgt-tangent-bundle, @eq:tgt-natural-chart), zincir kuralı (@thm:tgt-chain-rule), integral eğrileri (@thm:vff-integral-curves) ve [[riemannian-metric|Riemann metriği]] (@def:tlie-riemannian-metric) gerekir. Bir alıştırma Frobenius teoremini (@thm:frb-frobenius) kullanır. N2'den [[lagrange-multiplier|Lagrange çarpanları]] (@thm:lagrange-several-constraints) ve [[curl|rotasyonel]] (@def:curl) gerekir. N4'ten [[first-integral|ilk integraller]] (@def:exu-first-integral), korunumlu sistemler (@thm:phpl-energy), Lyapunov teoremi (@thm:lyap-stability) ve Runge-Kutta yöntemi (@alg:foe-rk4) gerekir. Bu cildin Bölüm 1'inden Newton denklemleri, kinetik ve potansiyel enerji ve sarkaç gerekir.

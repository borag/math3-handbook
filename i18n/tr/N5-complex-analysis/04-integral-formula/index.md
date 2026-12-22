---
title: Cauchy integral formülü ve sonuçları
source: content/N5-complex-analysis/04-integral-formula/index.md
source_hash: "e7d25829"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$, kapalı birim diskin bir komşuluğunda holomorf olsun ve $z$, birim çemberin içinde bir nokta olsun. Cauchy teoremi $f(\zeta)/(\zeta - z)$ bölümüne uygulandığında $f(z)$ değerini çember üzerinde bir integral olarak verir. İntegral, $f$'nin çember üzerindeki değerlerinin $1/(\zeta - z)$ ağırlıklarıyla alınmış bir ortalamasıdır ve @fig:cif-opening bu ağırlıkları gösteriyor. Merkezde çemberin bütün noktalarının ağırlığı eşittir. Nokta çembere yakınken en büyük ağırlığı en yakın değerler taşır.

::: figure fig:cif-opening {fig=n5-cif-opening width=1}
(a) Birim çember ve onun içindeki $z = 0$, $0.5$ ve $0.8$ noktaları. (b) $\zeta = e^{it}$ için formül, $f(\zeta) \, d\zeta$ ifadesini $1/(\zeta - z)$ ile çarpar. Bu çarpanın modülü üç nokta için gösterilmiştir. $z = 0$ için çemberin bütün noktalarının ağırlığı eşittir. $z$ çembere yaklaştıkça $f$'nin $z$ yakınındaki noktalarda aldığı değerlerin ağırlığı artar ve $1/(1 - z)$'ye kadar çıkar, uzak taraftaki değerlerin ağırlığı ise azalır.
:::

Bu tek formül teoriyi değiştirir. $z$ değişkeni yalnızca $1/(\zeta - z)$ çarpanında görünür ve bu çarpan $z$'ye göre bir geometrik seridir. Böylece bir holomorf fonksiyonun her mertebeden türevi vardır ve tanım kümesindeki her diskte bir Taylor serisi vardır. İntegral üzerindeki sınır, bütün türevler için sınırlar verir. Bunlardan Liouville teoremi, cebirin temel teoreminin bir ispatı, sıfırların yalıtılmış olması, özdeşlik teoremi ve maksimum modül ilkesi çıkar. Bölüm, Cauchy teoreminin çevrimler için Dixon ispatıyla ve bir çember üzerindeki değerlerden Taylor katsayılarını hesaplayan bir programla biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $f$ ve türevleri için Cauchy formülüyle $\oint f(\zeta) (\zeta - z)^{-n-1} \, d\zeta$ biçimindeki integralleri hesaplamak;
- bir holomorf fonksiyonun analitik olduğunu ispatlamak ve Taylor serisinin yarıçapını en yakın tekil noktaya olan uzaklıktan bulmak;
- Cauchy kestirimleriyle Liouville teoremini ve onun polinom biçimini ispatlamak, cebirin temel teoremini ispatlamak;
- Morera teoremiyle bir fonksiyonun holomorf olduğunu, holomorf fonksiyonların yerel düzgün limitinin holomorf olduğunu ispatlamak;
- bir sıfırın mertebesini bulmak ve özdeşlik teoremiyle özdeşlikleri gerçek sayı doğrusundan düzleme taşımak;
- maksimum modül ilkesiyle $|f|$'nin kompakt bir küme üzerindeki maksimumunu ve minimumunu bulmak;
- Dixon'ın argümanıyla Cauchy teoremini ve formülünü çevrimler için ifade etmek ve ispatlamak;
- ayrık Cauchy formülüyle Taylor katsayılarını hesaplamak, örtüşmeye ve yuvarlama hatasına bakarak yarıçapı ve nokta sayısını seçmek.

## Ön koşullar

Bölüm 3'ten kontur integrallerini ve onların kestirimini, tek bir istisnai noktası olan bir diskte Cauchy teoremini, Goursat teoremini ve bir eğrinin indisini bilmeniz gerekir (@thm:cint-estimate, @thm:cint-cauchy-disc, @thm:cint-goursat, @def:cint-index, @thm:cint-index-integer, @thm:cint-general). Bölüm 2'den kuvvet serilerini ve türevlerini bilmeniz gerekir (@thm:cps-holomorphic, @prop:cps-m-test). Bölüm 1'den holomorf fonksiyonları ve Cauchy-Riemann denklemlerini bilmeniz gerekir (@def:hol-holomorphic, @thm:hol-cauchy-riemann). N3'ten kompaktlığı, bağlantılılığı ve düzgün yakınsaklığı bilmeniz gerekir (@thm:cpt-heine-borel, @def:mcon-connected, @thm:mcont-heine-cantor, @def:nsp-uniform-convergence, @thm:nsp-uniform-limit).

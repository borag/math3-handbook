---
title: "Laplace yöntemi, durağan faz ve en dik iniş"
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/index.md
source_hash: "ea00f4c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok fonksiyon integrallerle verilir ve integral çoğu zaman büyük bir sayı içerir. $(1 - t^2)^n$'nin $[-1, 1]$ üzerindeki integrali bir örnektir. $n = 1000$ için kimse kuvveti açmak istemez. Resim, daha iyisinin nasıl yapılacağını söyler: @fig:sdpt-peak, integralin $t = 0$ çevresindeki dar bir bölgede yaşadığını ve fonksiyonun bu bölgede neredeyse bir Gauss fonksiyonu olduğunu gösterir. Demek ki değeri yaklaşık $\sqrt{\pi/n}$'dir.

::: figure fig:sdpt-peak {fig=n23-sdpt-peak width=1}
(a) $n = 10$, $100$ ve $1000$ için $(1 - t^2)^n$ fonksiyonları. (b) $n = 2$ ve $n = 10$ için aynı fonksiyonlar, $s = \sqrt n \, t$'nin fonksiyonu olarak, ve $e^{-s^2}$ limiti (kesikli).
:::

Bu bölüm bu düşünceden bir kuram kurar. Üs gerçek, sanal ya da holomorf olabilir. Son durumda Cauchy teoremi yolu seçmemize izin verir. İyi bir yol bir eyer noktasından geçer ve oradan iki yana olabildiğince hızlı iner. Böyle bir yol üzerinde integral yine tek tepeli bir integraldir.

Bu yöntemle, Airy fonksiyonlarının 0'ın iki yanında büyük argümanlar için nasıl davrandığını ve büyük mertebeli Bessel fonksiyonlarının büyüklüğünü buluruz. İki eyer noktasının buluştuğu ya da bir eyer noktasının bir uç noktayla buluştuğu yerde formüller geçerliliğini yitirir. Düzgün açılımlar bunu onarır. Sonunda aynı yollar hesap için de işe yarar. 10 terimli bir toplam $\mathrm{Ai}(5)$'i 10 basamakla verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- büyük bir gerçek üs içeren bir integralin baş terimini ve ilk düzeltmesini bulmak;
- yöntemi çok değişkenli olarak kullanmak;
- salınımlı bir integralin durağan noktalarının ve uç noktalarının terimlerini bulmak;
- holomorf bir fonksiyonun eyer noktalarını ve en dik iniş yönlerini bulmak;
- bir yolu bir eyer noktasına kaydırmak ve buna neden izin olduğunu söylemek;
- $\mathrm{Ai}$ ve $\mathrm{Bi}$'nin ve büyük bir mertebe için $J_n$'nin asimptotik biçimlerini çıkarmak;
- düzgün bir açılımın ne olduğunu ve basit bir açılımın nerede geçerliliğini yitirdiğini söylemek;
- bir integrali, en dik iniş yolu üzerinde yamuk kuralıyla hesaplamak.

## Ön koşullar

N1'den Taylor formülü ve Gauss integrali (@thm:gaussian-integral) gerekir. N2'den ters fonksiyon teoremi (@thm:inverse-function), çok değişkenli Gauss integrali (@prop:gaussian-integral-rn) ve [[hessian-matrix|Hesse matrisi]] gerekir. N4'ten Airy fonksiyonlarının kuvvet serileri (@eq:frob-ai-bi), Bessel fonksiyonlarının üreteç fonksiyonu (@eq:frob-generating) ve Rodrigues formülü (@prop:frob-rodrigues) gerekir.

N5'ten Cauchy teoremi (@thm:cint-simply-connected) ve türevler için Cauchy formülü (@thm:cif-derivative-formula) gerekir. Holomorf bir fonksiyonun yerel biçimi (@thm:argp-local-form) ve gama fonksiyonunun yansıma formülü (@thm:gz-reflection) de gerekir. N6'dan [[dominated-convergence-theorem|baskın yakınsaklık]] (@thm:mct-dominated) gerekir. N8'den pürüzsüz fonksiyonların Fourier dönüşümü (@thm:ftr-inversion, @thm:ftr-multiplication) gerekir.

Bu cildin Bölüm 1'inden [[gamma-function]], bir yarı doğru üzerindeki holomorf integraller (@lem:gmfn-parameter) ve $\operatorname{erfc}$ fonksiyonu (@def:gmfn-erf) gerekir. Bölüm 2'den doğru üzerindeki yamuk kuralı (@thm:eums-trapezoid-line) gerekir. Bölüm 5'ten açılımların cebiri (@prop:asxp-algebra) ve Watson lemması (@thm:asxp-watson) gerekir. Hiçbir ispat Bölüm 3'ü ya da Bölüm 4'ü kullanmaz.

$x > 0$ için $\ln x$ doğal logaritmadır. Karmaşık $z \ne 0$ için $\operatorname{Log} z = \ln |z| + i \operatorname{Arg} z$, $-\pi < \operatorname{Arg} z \le \pi$ ile esas logaritmadır ve $z^s = e^{s \operatorname{Log} z}$'dir. Bu bölümde büyük $x$ parametresi, $x$'in karmaşık olduğunu söylediğimiz yerler dışında, gerçektir. *Pürüzsüz*, sonsuz kez türevlenebilir demektir.

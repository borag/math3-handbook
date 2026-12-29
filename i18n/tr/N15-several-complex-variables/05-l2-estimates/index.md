---
title: "$\\bar\\partial$-denklemi ve Hörmander'in $L^2$ kestirimleri"
source: content/N15-several-complex-variables/05-l2-estimates/index.md
source_hash: "02deb94e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir noktada değeri 1 ve normu küçük olan holomorf bir fonksiyon arıyoruz. Bir $\chi$ kesme fonksiyonunun bu özellikleri vardır, ama holomorf değildir: hatası $\bar\partial \chi$'dir. $\bar\partial u = \bar\partial \chi$ denklemini, o noktada 0 olan küçük bir $u$ ile çözebilirsek $\chi - u$ holomorftur ve orada değeri 1'dir.

Demek ki görev, $\bar\partial u = f$ denklemini bir sınırla birlikte çözmektir. Bu bölümün eşitsizliği şudur:
$$ \int_\Omega \lvert u \rvert^2 e^{-\varphi} \, d\lambda \le \frac1c \int_\Omega \lvert f \rvert^2 e^{-\varphi} \, d\lambda . $$ {#eq:dbar-goal}
Burada $\Omega$ sözde dışbükey bir açık küme, $f$, $\bar\partial f = 0$ olan bir $(0, 1)$-formdur ve $\varphi$ ağırlığının Levi formunun bütün özdeğerleri en az $c > 0$'dır. Sabit, $\Omega$'nın ne büyüklüğünü ne de biçimini içerir. $\varphi$'yi biz seçebiliriz. Bir noktada kutbu olan bir ağırlık, $u$'yu orada 0 olmaya zorlar. @fig:dbar-weights içindeki üçüncü ağırlığın böyle bir kutbu vardır.

::: figure fig:dbar-weights {fig=n15-dbar-weights width=0.75}
Düzlemin gerçek ekseni boyunca $e^{-\varphi}$ ağırlığı: $\varphi = \lvert z \rvert^2$ için, $\varphi = 2 \lvert z \rvert^2$ için ve $\varphi = \lvert z \rvert^2 + \log \lvert z \rvert^2$ için. Üçüncü ağırlık 0 noktasında sonsuza gider.
:::

İspat hiçbir çekirdek gerektirmez. Hilbert uzayları üzerine bir lemma, eşlenik operatör için bir eşitsizliği bir çözüme dönüştürür. Eşitsizliği kısmi integrasyon verir, $\varphi$'nin ikinci türevleri ise bir komütatörden gelir. Çok değişkende $\Omega$'nın sınırı güçlük çıkarır ve orada hızlı büyüyen ağırlıklar bu güçlükleri giderir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kapalı bir operatörün eşleniğini bulmak ve eşlenik için bir eşitsizliğin nasıl bir çözüm verdiğini açıklamak;
- düzlemde, diskte ve yuvarda $\bar\partial u = f$ denkleminin minimal çözümlerini hesaplamak;
- temel özdeşliği türetmek ve Hörmander'in ispatındaki üç ağırlığı açıklamak;
- Hörmander teoremini kendi seçtiğiniz bir ağırlıkla kullanmak, daha yüksek dereceli formlar ve kutupları olan ağırlıklar için de;
- bir çözümü bir noktada 0 olmaya zorlamak ve bu yolla holomorf fonksiyonlar kurmak.

## Ön koşullar

Bölüm 1'den @prop:hsev-dbar, @prop:hsev-mean, @eq:hsev-mean ve @eq:hsev-l2-mean sonuçlarını kullanıyoruz. Bölüm 2'den şunları kullanıyoruz:

- @eq:hart-transform Cauchy dönüşümünü ve bir polidisk üzerindeki denklemi, @cor:hart-polydisc;
- örneklerde @prop:hart-punctured ve @thm:hart-extension sonuçlarını.

Bölüm 4'ten @prop:plsh-levi-form, @prop:plsh-operations, @prop:plsh-calculus, @ex:plsh-standard ve her şeyden önce @thm:plsh-exhaustion sonucunu kullanıyoruz.

N7 şu sonuçları verir:

- Hilbert uzayları için @thm:hilb-decomposition, @prop:hilb-perp-perp, @thm:hilb-riesz-frechet ve @def:omap-closed-operator;
- zayıf limitler için @prop:wtop-sequential ve @cor:wtop-lower-semicontinuous;
- distribüsyonlar için @def:lcvx-derivative, @prop:lcvx-function-determined, @prop:lcvx-solve ve @thm:lcvx-mollifier-density.

N6'dan @thm:mct-monotone, @thm:mct-fatou, @thm:mct-dominated, @thm:lsp-riesz-fischer, @prop:lsp-mollify, @thm:cvar-polar sonuçlarını ve Fubini teoremini kullanıyoruz. G4, @lem:pou-compact-exhaustion ve @prop:pou-cutoff sonuçlarını, N5 ise bir alıştırma için @thm:laur-riemann-removable teoremini verir.

Fonksiyonların $(g, f)$ iç çarpımı $f$'ye göre doğrusaldır. Önceki gibi $\Delta$ birim disk, $B_n$ birim yuvar ve $\lambda$ Lebesgue ölçüsüdür. Program `examples/N15/dbar/` içindedir.

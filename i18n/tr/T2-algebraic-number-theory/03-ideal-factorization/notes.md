---
title: "Notlar"
source: content/T2-algebraic-number-theory/03-ideal-factorization/notes.md
source_hash: "469356e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarih

Kummer, mertebesi asal olan bir birim kökten kurulan tam sayılarla çalıştı. 1847 tarihli bir makalede, gerçek asal çarpanların eksik olduğu yerlere ideal asal çarpanlar ekledi, bunları sağladıkları bölünebilme testleriyle tanımladı ve bunlara ayrılışın biricik olduğunu ispatladı [@kummer1847]. Kummer'in, Fermat'nın son teoremi için düzenli asallardaki genel ispatı 1850'de çıktı [@kummer1850]. Edwards bu yolu tarihsel sırayla izler; ideal çarpanlar üzerine bir bölümü ve düzenli asallar üzerine bir bölümü vardır [@edwards1977].

Dedekind ideal sayıların yerine sahici sayıların kümelerini koydu. Dirichlet'nin derslerine 1871'de yazdığı ek, idealleri her cebirsel sayı cismi için tanıtır [@dedekind1871]. 1877 tarihli inceleme, teoriyi $a + b\sqrt{-5}$ sayılarıyla açıklar [@dedekind1877]; bunu Stillwell çevirdi [@dedekind1996]. 1882'de Dedekind ve Weber, bir değişkenli cebirsel fonksiyonların teorisini aynı ideallerle kurdu [@dedekindweber1882]. Bu, A7'deki ortak teorinin kaynaklarından biridir. Carlitz'in, en çok iki sınıfı olan cisimleri karakterize etmesi 1960'tandır [@carlitz1960].

## Buradan nereye

Bölüm 4, her $p$ asal sayısı için $p\mathcal{O}_K$'yi çarpanlarına ayırır ve $L$'nin asallarının $K$'nin asallarının üstünde nasıl bulunduğunu söyler. Bölüm 6, her $K$ için $\operatorname{Cl}(K)$'nin sonlu olduğunu ispatlar, onu birçok cisim için hesaplar ve @sec:idfn-equations kısmındaki denklemleri yeniden ele alır. Bölüm 8, kuadratik bir cismin sınıflarını ikili kuadratik formlarla ilişkilendirir ve @fig:idfn-classes içindeki iki sırayı açıklar. Bölüm 9 Kummer'in halkalarına geri döner, Bölüm 10 ise idealleri normlarına göre sayar.

Mathlib'de [@mathlib2026] bir idealin normu `Ideal.absNorm`'dur. Monoitlerin bir homomorfizması olarak tanımlanmıştır, dolayısıyla @thm:idfn-norm-multiplicative tanımın bir parçasıdır. @prop:idfn-norm-determinant `Ideal.natAbs_det_basis_change`, @prop:idfn-norm-principal `Ideal.absNorm_span_singleton` ve @prop:idfn-finite `Ring.HasFiniteQuotients.finite_absNorm_le` olarak bulunur. @exr:idfn-norm-inside ise `Ideal.absNorm_mem`'dir. İçermenin bölmek olduğu kuralı `Ideal.dvd_iff_le`'dir. Sınıf grubu `ClassGroup`'tur ve `ClassGroup.mk0_eq_one_iff` gereğince bir idealin sınıfı ancak ve ancak ideal esas ise aşikârdır. Kesirli bir idealin normu `FractionalIdeal.absNorm`'dur.

## Başka kitaplar

[@marcus2018, Bölüm 3], sayı halkalarında asallara ayrılışı birçok alıştırmayla ele alır. [@stewarttall2015], cebirsel sayılardan sınıf grubuna gider ve teoriyi Fermat'nın son teoremine uygular. [@neukirch1999, Bölüm I] daha kısadır. Çarpanlara ayrılışı Dedekind bölgeleri için ispatlar, sonra normları ve sınıfları ele alır.

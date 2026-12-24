---
title: Notlar
source: content/T8-diophantine-approximation/03-liouville-e-pi/notes.md
source_hash: "351be009"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Liouville, sayılarını 1844'te yayımladı [@liouville1844]. Hermite $e$ hakkındaki teoremi 1873'te [@hermite1873], Lindemann ise $\pi$ hakkındaki teoremi 1882'de ispatladı [@lindemann1882]. Erdős, Liouville sayılarının toplamları ve çarpımları üzerine 1962'de yazdı [@erdos1962c].

Apéry, $\zeta(3)$'ün irrasyonel olduğunu 1978'de duyurdu ve makalesi 1979 tarihlidir [@apery1979]. Beukers, $\zeta(2)$ ve $\zeta(3)$ için integralleri 1979'da yayımladı [@beukers1979]. Chebyshev'in $\psi$ fonksiyonu için verdiği sınır 1852 tarihlidir [@chebyshev1852]. $\mu(\pi)$ için Mahler'e ait olan ilk sınır $42$ idi [@mahler1953]. [@zeilbergerzudilin2020] kaynağının giriş kısmı, bu sınır ile $7.1033$ arasındaki sınırların yazarlarını adlarıyla verir.

Mahler'in sınıfları 1932 tarihlidir [@mahler1932]. Popken'in $e$ üzerine makalesi daha eskidir [@popken1929]. [@ooto2019] kaynağının giriş kısmı, sınıflar hakkındaki temel olguları bir araya getirir.

## Buradan nereye

Bölüm 4, Lindemann ve Weierstrass'ın teoremini keyfî cebirsel üsler için ispatlar. Bölüm 5-9, kimsenin açıkça yazamadığı yardımcı fonksiyonlara ihtiyaç duyar. $\zeta(3)$ için olan integral T22'ye aittir ve N8'de $\zeta(2)$'ye giden başka yollar vardır.

Mathlib'de [@mathlib2026] yüklem `Liouville` adını taşır ve ilgili teorem `Liouville.transcendental` teoremidir. @thm:dliu-residual-null teoreminin iki yarısı `eventually_residual_liouville` ve `volume_setOfPred_liouville` adlarını taşır. Hermite'in ispatının analitik kısmı `LindemannWeierstrass.exp_polynomial_approx` adıyla bulunur. $\pi$ için `irrational_pi` vardır. Bu adlar, bu kitabın kullandığı sürümdendir. 24 Aralık 2026 tarihli sürümde `transcendental_e` ve `Real.transcendental_pi` de vardır.

## Başka kitaplar

[@baker1975b, Bölüm 1], teorinin kökenlerini sekiz sayfada ele alır. [@bugeaud2004, Bölüm 1] rasyonel sayılarla yaklaşım hakkındadır ve aynı kitabın Bölüm 3'ü Mahler ve Koksma'nın sınıfları hakkındadır.

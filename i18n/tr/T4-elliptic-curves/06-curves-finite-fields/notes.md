---
title: Notlar
source: content/T4-elliptic-curves/06-curves-finite-fields/notes.md
source_hash: "5f223354"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gauss'un matematik günlüğünün 9 Temmuz 1814 tarihli son kaydı, $p \equiv 1 \pmod 4$ olan bir $p$ asalı için $x^2 + y^2 + x^2y^2 \equiv 1$ denkleminin mod $p$ çözümlerini sayar. Sonsuzdaki dört nokta eklenince sayımı $(A - 1)^2 + B^2 = p + 1 - 2A$ olur. Burada $A$ ve $B$, @sec:ecff-supersingular içindeki gibidir. Bu aynı zamanda $y^2 = x^3 - x$ eğrisinin nokta sayısıdır.

Emil Artin'in 1924 tarihli tezi, $\mathbb{F}_p$ üzerindeki rasyonel fonksiyonlar cisminin kuadratik genişlemelerini, yani $y^2 = f(x)$ eğrilerinin fonksiyon cisimlerini inceledi [@artin1924]. Bu cisimlerin zeta fonksiyonlarını tanımladı ve birçok örnekte sıfırların $\operatorname{Re} s = \tfrac12$ doğrusu üzerinde olduğunu kontrol etti. Helmut Hasse bunu 1933'te eliptik eğriler için ispatladı ve ispatı üç makalede yayımladı [@hasse1936]. İspatı, @sec:ecff-hasse içindeki gibi endomorfizma halkasını kullanır.

Max Deuring, eliptik eğrilerin endomorfizma halkalarını bütün cisimler üzerinde sınıflandırdı [@deuring1941]. Endomorfizmaları değişmeli olmayan bir halka oluşturabilen süpertekil eğrileri buldu ve @thm:ecff-deuring teoremini ispatladı. André Weil, 1948'de sonlu cisim üzerindeki her eğri için Riemann hipotezini ispatladı ve 1949'da her boyuttaki varyeteler için sanılarını ortaya koydu [@weil1949].

## Buradan nereye

Bölüm 7, $E(\mathbb{F}_p)$ gruplarını kriptografi için ve Lenstra'nın çarpanlara ayırma yöntemi için kullanır. Orada Hasse sınırı grup mertebelerini denetler. Bölüm 9, dual ve diferansiyeller üzerine kaynaktan alınan sonuçlardan yararlanarak @prop:ecff-degree içindeki olguları ispatlar. Bölüm 10, Gauss'un $a_p = 2A$ formülünü karmaşık çarpımla açıklar. Bölüm 12'de bütün $p$ asalları için $a_p$ sayıları, $\mathbb{Q}$ üzerindeki bir eğrinin $L$-fonksiyonunu oluşturur.

## Başka kitaplar

[@silverman2009, Bölüm V], Hasse sınırını (Teorem V.1.1), zeta fonksiyonunun rasyonelliğini ve eliptik eğriler için Riemann hipotezini (Kısım V.2) ispatlar. Süpertekil eğrilerin birkaç nitelemesini de verir (Teorem V.3.1). [@silvermantate2015, Bölüm 4], bu bölümün düzeyinde sonlu cisimler üzerinde nokta sayar ve $\mathbb{Q}$ üzerindeki eğrilerin indirgemesini ele alır.

Mathlib'de [@mathlib2026] `WeierstrassCurve.baseChange`, bir eğriyi $\mathbb{F}_q$ üzerinden $\mathbb{F}_{q^n}$ gibi bir genişlemeye taşır. İyi indirgemeli yerel bir cisim üzerindeki bir eğri için `WeierstrassCurve.localPolynomial`, indirgenmiş eğrinin @eq:ecff-zeta-rational içindeki $1 - aT + qT^2$ polinomudur. `WeierstrassCurve.localEulerFactor` ise bu polinomdan kurulan Euler çarpanıdır.

## Bağlantılar

A5, Bölüm 5 sonlu cisimleri ve Frobenius otomorfizmasını kurar (@def:ffld-frobenius). A5, Bölüm 12, $\mathbb{F}_p$ üzerinde $\overline{\mathbb{F}}_p$'nin Galois grubunu profinit tam sayılarla ve Frobenius otomorfizmasının $k$'ncı kuvvetini $k$ tam sayısıyla özdeşleştirir (@thm:igal-galois-fp). T1, Bölüm 2 bebek adımları ve dev adımları verir (@alg:ord-bsgs). T1, Bölüm 3 ise Legendre sembolünü ve Euler ölçütünü verir (@thm:qres-euler-criterion). N5, Bölüm 12 Riemann zeta fonksiyonu için Riemann hipotezini ifade eder. @sec:ecff-zeta bunun $E$ için benzerini ispatlar.

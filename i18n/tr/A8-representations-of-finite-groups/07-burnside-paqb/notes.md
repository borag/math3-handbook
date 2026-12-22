---
title: "Notlar"
source: content/A8-representations-of-finite-groups/07-burnside-paqb/notes.md
source_hash: "28424ff8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Burnside @thm:bpq-burnside teoremini 1904'te, karakterlerle, büyüklüğü asal kuvvet olan bir sınıfın grubun basit olmasını olanaksız kıldığını göstererek ispatladı [@burnside1904]. Kitabının 1911 tarihli ikinci baskısı karakterler teorisini ve bu ispatı içeriyordu [@burnside1911]. Frobenius @thm:bpq-frobenius-kernel teoremini 1901'de, birim elemandan başka hiçbir elemanın iki simgeyi sabit bırakmadığı geçişli gruplar için ispatladı [@frobenius1901]. Burnside teoreminin karakter kullanmayan ispatları altmış yıldan fazla bir süre sonra Goldschmidt [@goldschmidt1970], Bender [@bender1972] ve Matsuyama'dan [@matsuyama1973] geldi. Feit ve Thompson 1963'te, mertebesi tek sayı olan her grubun çözülebilir olduğunu ispatladı [@feitthompson1963].

## Buradan nereye

Bölüm 8, simetrik grupların karakterlerini kurar; bunların bütün değerleri tam sayıdır. Karakter değerlerinin cebirsel tam sayı olması bloklar teorisinde geri gelir; orada karakter değerleri bir asal modülünde indirgenir. A15 Frobenius teoremini yeniden karakterlerle ispatlar ve Frobenius gruplarını grup teorisinin araçlarıyla daha ayrıntılı inceler.

Mathlib'de [@mathlib2026] bir cebirsel tam sayı, `IsIntegral ℤ` özelliği olan bir elemandır ve `IsIntegral.add` ile `IsIntegral.mul`, @thm:bpq-ring teoremini verir. `Representation.isIntegral_character`, @prop:bpq-character-values önermesidir. Çözülebilir bir grup `IsSolvable`'dır ve aşikâr olmayan bir $p$-grubunun merkezini `IsPGroup.center_nontrivial` ele alır. @thm:bpq-degree-divides, @thm:bpq-class-lemma, @thm:bpq-burnside ve @thm:bpq-frobenius-kernel henüz Mathlib'de yoktur.

## Başka kitaplar

[@serre1977, Kısım 6.5] derecelerin mertebeyi ve merkezin indeksini böldüğünü, @exr:bpq-tate alıştırmasının tensör kuvvetleriyle ispatlar. [@isaacs1976, Bölüm 3 ve 7] Burnside teoremini ve Frobenius teoremini ispatlar ve cebirsel tam sayı olma özelliği hakkında daha fazlasını verir. [@jamesliebeck2001, Bölüm 22 ve 31] derecelerin bölünebilmesini ve Burnside teoremini, çözülmüş birçok tabloyla ispatlar.

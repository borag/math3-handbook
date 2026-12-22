---
title: "Notlar"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/notes.md
source_hash: "4413ae37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Cebirsel fonksiyonların integralleri yüzeylerden önce geldi. Abel, 1826'da Paris Akademisi'ne sunulan ve 1841'de basılan bir incelemede [@abel1841], $x$ ile $y$'nin bir polinom denklemini sağladığı $\int f(x, y) \, dx$ integrallerinin toplamlarını inceledi. Aynı $f$ ile herhangi sayıda böyle integralin toplamının, bunlardan sabit sayıda olanının toplamı ile cebirsel ve logaritmik terimlere indirgendiğini gösterdi. Jacobi bu integrallere Abel'in adını verdi [@jacobi1832] ve bunların toplamlarının ters fonksiyonlarını sordu.

Riemann 1857'de integralleri bir yüzey üzerine taşıdı [@riemann1857]. @exr:sdf-three-kinds alıştırmasının üç türü, bu teorideki integral türleridir. Aritmetik-geometrik ortalama ile eliptik bir integral arasındaki @eq:sdf-agm-period bağıntısını Gauss 1799'da bulmuştu. Bu tarihi Cox anlatır [@cox1984].

$\bar{\partial}$ operatörü adını, 1953'te her boyuttan karmaşık manifoldlar üzerinde ondan bir kohomoloji kuran Dolbeault'dan alır [@dolbeault1953]. @exr:sdf-fermat-periods alıştırmasındaki, Fermat eğrilerinin periyotları, Rohrlich'in Gross'un bir makalesine yazdığı bir ektedir [@rohrlich1978].

## Buradan nereye

Bölüm 4, Kısım 3.7'nin iç çarpımını bir Hilbert uzayına tamlar ve her kohomoloji sınıfında bir harmonik form bulur. Bu, her kompakt yüzey üzerinde kutupları verilen fonksiyonlar ve diferansiyeller sağlar, dolayısıyla @thm:sdf-degree teoreminin varsayımı ortadan kalkar. Bölüm 4, $\dim \Omega(X) = g$ olduğunu ispatlar. Bölüm 7, bir simit üzerinde $\Lambda$'nın $dz$'den gelmesi gibi, $\Omega(X)$'in bir tabanının periyotlarını $\mathbb{C}^g$'deki bir kafeste toplar.

Mathlib'de [@mathlib2026] bir fonksiyonun bir çember boyunca integrali, `∮ z in C(c, R), f z` gösterimiyle `circleIntegral`'dir. @exr:sdf-lean alıştırmasındaki, $dz/z$'nin periyodu `circleIntegral.integral_sub_inv_of_mem_ball`'dur. Normlu bir uzay üzerindeki diferansiyel formların `extDeriv` dış türevi vardır. Orada manifoldlar üzerinde diferansiyel formlar bulamadık.

## Başka kitaplar

Springer [@springer1957] diferansiyelleri, periyotlarını ve varlık teoremlerini ayrıntılı olarak ele alır. Forster [@forster1981] $\partial$ ve $\bar{\partial}$ hesabını ve rezidü teoremini kendi kitabının Kısım 9 ve 10'unda geliştirir.

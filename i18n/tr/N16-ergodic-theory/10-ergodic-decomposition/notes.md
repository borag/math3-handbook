---
title: "Notlar ve tarihçe"
source: content/N16-ergodic-theory/10-ergodic-decomposition/notes.md
source_hash: "648dd749"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Von Neumann'ın mekanikteki operatörler üzerine 1932 tarihli makalesi, bir sistemin ergodik parçalara ayrışımını başlatır [@vonneumann1932b]. Rokhlin teoremi Lebesgue uzayları için, bir bölüntünün parçaları üzerindeki ölçülerle, ispatladı [@rokhlin1949]. Oxtoby'nin derlemesi, değişmez ölçülerin sürekli fonksiyonlar aracılığıyla incelendiği kompakt uzay durumunu ele alır [@oxtoby1952]. Furstenberg birleştirmeleri ve ayrışık sistemleri 1967'de ortaya koydu [@furstenberg1967]. Orada, de la Rue'nün aktardığı gibi, entropisi $0$ olan sistemlerin, bütün Bernoulli kaydırmalarından ayrışık olan sistemlerle tam olarak aynı olduğunu ispatladı [@delarue2006].

## Buradan nereye

Bölüm 11'de $\mu \times_{\mathcal{Y}} \mu$ birleştirmesi iki tür genişleme arasında karar verir ve evrişim, $\mathcal{Y}$ ile $\mathcal{B}$ arasında bir çarpan bulur. N45'te aynı ayrışım, bir operatör cebirini, ayrıştırılamayan cebirler olan faktörler cinsinden yazar.

## Başka kitaplar

Einsiedler ve Ward koşullu ölçüleri, çarpanları ve birleştirmeleri ele alır [@einsiedler2011, Bölüm 5 ve 6]. Walters sürekli dönüşümlerin değişmez ölçülerini ele alır [@walters1982, Bölüm 6]. Furstenberg lifler üzerindeki ölçüleri kendi teoremi için ele alır [@furstenberg1981, Bölüm 5]. Birleştirmeler için Glasner'i [@glasner2003, Bölüm 6], ilk bir derleme için de la Rue'yü [@delarue2006] okuyun. Choquet teoremi, Phelps'in kitabının konusudur [@phelps2001].

Mathlib'de standart bir Borel uzayında bir σ-cebirin koşullu ölçüleri `ProbabilityTheory.condExpKernel` olarak vardır [@mathlib2026]. Orada bir ergodik ayrışım bulamadık.

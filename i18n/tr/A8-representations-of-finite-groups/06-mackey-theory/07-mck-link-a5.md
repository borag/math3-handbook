---
title: "Kuspidal karakterler ve sonlu cisimler"
source: content/A8-representations-of-finite-groups/06-mackey-theory/07-mck-link-a5.md
source_hash: "f762a87c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kuspidal karakterler ve sonlu cisimler {#sec:mck-a5-link link=A5}

Bu kısım bölümü A5 kitabına bağlar; kitabın geri kalanı buna dayanmaz.

A5, Bölüm 5, her $q$ için $F$'yi içeren, $q^2$ elemanlı bir $E$ cismi olduğunu ispatlar. Ayrıca $E^{\times}$'ın mertebesi $q^2 - 1$ olan devirli bir grup olduğunu ve $x \mapsto x^q$ Frobenius dönüşümünün $E$'nin $F$ üzerindeki otomorfizmalarını ürettiğini ispatlar. Kısım 6.6 bu cisimle $G$'nin içinde karşılaştı: eliptik bir matris, $E \cong F^2$ üzerinde etki eden, $E^{\times} \setminus F^{\times}$'ın bir elemanıdır. Böyle iki eleman $G$'de ancak ve ancak eşitse ya da $x \mapsto x^q$ onların yerlerini değiştiriyorsa eşleniktir. $T$'nin esas seri için oynadığı rolü, kuspidal karakterler için $E^{\times} \subseteq G$ eliptik toru oynar.

Kuspidal karakterler, $\varphi^q(x) = \varphi(x^q)$ olmak üzere, $E^{\times}$ devirli grubunun $\varphi^q \ne \varphi$ olan $\varphi$ karakterleriyle, $\varphi \sim \varphi^q$ farkıyla, indislenir. $q^2 - 1$ tane $\varphi$ karakteri vardır ve bunlardan $q - 1$ tanesi $\varphi^q = \varphi$ eşitliğini sağlar; bunlar, $F^{\times}$ üzerine olan $x \mapsto x^{q+1}$ normu üzerinden çarpanlara ayrılanlardır. Demek ki $(q^2 - q)/2$ çift vardır; bu, @thm:mck-gl2-degrees teoreminde bulunan kuspidal karakterlerin sayısıdır. $\varphi$'nin karakteri $\mathrm{St}$'den, bir esas seri karakterinden ve $\operatorname{Ind}_{E^{\times}}^G\varphi$'den kurulur ve eliptik bir $\zeta$ elemanındaki değeri $-(\varphi(\zeta) + \varphi(\zeta^q))$'dur [@fultonharris1991, Kısım 5.2]. Demek ki özdeğerleri $F$'de olan parçalanmış sınıflar esas seriyi, özdeğerleri $E$'de olup $F$'de olmayan eliptik sınıflar ise kuspidal karakterleri taşır.

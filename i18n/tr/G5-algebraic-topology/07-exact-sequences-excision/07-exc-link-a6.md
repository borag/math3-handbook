---
title: "Bağlantı: modüller ve yılan lemması"
source: content/G5-algebraic-topology/07-exact-sequences-excision/07-exc-link-a6.md
source_hash: "e2061e18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A6, modül kompleksleri için uzun tam diziyi, tek bir diyagram hakkındaki bir lemmadan ispatlar. Bu kısım o ispatı Kısım 7.2'deki takiple karşılaştırır. Sonraki bölümler buna dayanmaz.

## Yılan lemması ve uzun tam dizi {#sec:exc-link-snake link=A6}

A6'nın yılan lemması (@thm:exsq-snake), üçer modüllük iki tam satırın bir dönüşümünü alır ve düşey dönüşümlerin çekirdeklerini ve koçekirdeklerini altı terimli tek bir tam dizide birleştirir. Yeni $\delta \colon \ker c \to \operatorname{coker} a$ dönüşümü, @eq:exc-connecting eşitliğindeki $\partial$ dönüşümüyle aynı dört adımla kurulur: yukarı kaldırın, aşağı itin, geri çekin ve sınıfı alın.

A6 sonra, modül komplekslerinin bir $0 \to A \to B \to C \to 0$ kısa tam dizisi için uzun tam diziyi türetir (@thm:exsq-long-exact). $k$ derecesinde yılan lemmasını şu satırlara uygular:
$$ A_k / \operatorname{im} \partial \to B_k / \operatorname{im} \partial \to C_k / \operatorname{im} \partial \to 0 , \qquad 0 \to Z_{k-1}(A) \to Z_{k-1}(B) \to Z_{k-1}(C) , $$
burada düşey dönüşümler $\partial$'nın indüklediği dönüşümlerdir. Bu dönüşümlerin çekirdekleri $H_k$ grupları, koçekirdekleri $H_{k-1}$ gruplarıdır. Demek ki yılanın altı terimi uzun tam dizinin iki bloğudur ve $\delta$ bağlantı dönüşümüdür. $R = \mathbb{Z}$ için modüller değişmeli gruplardır ve bu @thm:exc-long-exact teoremidir. İki ispat aynı eşitlikleri kontrol eder. A6 takibi tek bir lemmaya koyar, Kısım 7.2 ise onu kompleksler üzerinde yapar.

A6'daki biçimin burada iki yararı vardır. Birincisi, bu bölümde hiçbir şey zincirlerin modül yapısından fazlasını kullanmadı. Katsayıları bir $R$ halkasında olan tekil zincirlerin, yani tekil simpleksler üzerindeki serbest $R$-modüllerin homolojisi $H_n(X; R)$'dir. Uzun tam diziler, eksizyon ve Mayer-Vietoris dizisi onlar için aynı ispatlarla geçerlidir. $R = \mathbb{Q}$ ile bunlar @eq:exc-mv-ranks eşitliğindeki vektör uzaylarıdır. İkincisi, yılan lemması, iki kısa tam dizinin bir dönüşümü için kısa beş lemmasını doğrudan verir. Tam beş lemması bu duruma bir indirgeme gerektirir. Yılan lemması Mathlib'in kullandığı biçimdir de. Orada yılan lemması `ShortComplex.SnakeInput.snake_lemma`'dır ve uzun tam dizi `HomologicalComplex.HomologySequence` içinde ondan kurulur.

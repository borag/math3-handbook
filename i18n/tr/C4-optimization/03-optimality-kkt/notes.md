---
title: Notlar
source: content/C4-optimization/03-optimality-kkt/notes.md
source_hash: "d103ee6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Lagrange, mekanik çalışmasında eşitlik olan kısıtlar için çarpanları ortaya koydu [@lagrange1788]. W. Karush, eşitsizlik kısıtları için koşulları 1939 tarihli, hiç yayımlanmamış bir yüksek lisans tezinde ispatladı [@karush1939]. F. John, amaç fonksiyonu için de bir çarpan içeren ve kısıt nitelemesi gerektirmeyen koşulları verdi [@john1948]. H. Kuhn ve A. Tucker bu koşulları bir kısıt nitelemesiyle ve eyer noktası biçimiyle yeniden buldu ve makaleleri koşulları geniş çevrelere tanıttı [@kuhn1951]. M. Slater, kesin olurlu bir noktanın bulunması koşulunu Cowles Komisyonu'nun bir raporunda verdi [@slater1950]. O. Mangasarian ve S. Fromovitz daha zayıf olan kendi kısıt nitelemelerini ortaya koydu [@mangasarian1967]. H. Markowitz portföy problemini 1952'de ortaya attı [@markowitz1952]. Kuhn daha sonra teoremin hikâyesini anlattı ve Karush'a hak ettiği payı verdi [@kuhn1976]. O günden beri koşullar üç ad taşıyor.

## Buradan nereye

Bölüm 4, @thm:kkt-convex-slater teoremini güçlü dualite olarak okur ve çarpanları dual problemin bilinmeyenleri olarak ele alır. Bölüm 5, bir doğrusal program için tamamlayıcı gevşekliğin bir köşeyi bir dual çözüme bağladığını gösterir. Bölüm 6, @eq:kkt-fixed-point sabit nokta biçimini izdüşümlü gradyan yöntemi olarak çalıştırır. Bölüm 9, tamamlayıcı gevşekliği $\lambda_i g_i(x) = -t$ biçiminde gevşeterek KKT koşullarını çözer ve $t$'yi $0$'a götürür. Bölüm 12, dışbükey olmayan problemler için ikinci mertebeden koşulları kullanır.

## Başka kitaplar

J. Nocedal ve S. Wright [@nocedal2006, Bölüm 12], KKT teoremini ve ikinci mertebeden koşulları teğet ve doğrusallaştırılmış konilerle ispatlar. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 4 ve 5], dışbükey problemleri, Slater koşulunu ve aralarında su doldurmanın da bulunduğu pek çok uygulamayı ele alır.

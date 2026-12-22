---
title: "Karmaşık dinamik: Julia kümeleri ve Mandelbrot kümesi"
source: content/N10-dynamical-systems/13-julia-sets/index.md
source_hash: "a8299b6b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $c$ karmaşık sayısı alın ve $z \mapsto z^2 + c$ dönüşümünü $z = 0$ noktasından başlayarak yineleyin. $c = -1$ için yörünge $0, -1, 0, -1, \ldots$ olur, $c = i$ için ise $0, i, -1 + i, -i, -1 + i, \ldots$ olur. İkisi de sınırlı kalır. $c = -0.8 + 0.4i$ için yörünge yedinci adımda $2$ yarıçaplı diskten çıkar ve sonra sonsuza ıraksar. Yörüngesi sınırlı kalan $c$ sayılarının kümesi Mandelbrot kümesi $M$'dir. Bu küme @fig:jul-opening içindeki resmin solunda koyu renkli şekil olarak görünür.

::: figure fig:jul-opening {fig=n10-jul-opening panels=1 width=1.0}
Solda: $c$ düzleminde Mandelbrot kümesi $M$. Küme, $f_c(z) = z^2 + c$ olmak üzere $|f_c^{40}(0)| \le 2$ koşulunu sağlayan $c$ sayılarının kümesi olarak çizilmiştir. Sağda: işaretli dört parametrenin dolu Julia kümeleri $K_c$, daha küçük ölçekte. 1: $c = -1$, bazilika. 2: tavşan, $c \approx -0.1226 + 0.7449i$. 3: $c = i$, iç noktası olmayan bir ağaç. Parametresi $M$'nin ızgara için fazla ince bir filamanı üzerindedir. 4: $c = -0.8 + 0.4i$, $M$'nin dışında, $K_c$ toz hâline gelir.
:::

Her sabit $c$ için aynı soruyu her $z$ başlangıç noktası için sorabiliriz. Yörüngesi sınırlı olan noktalar dolu Julia kümesi $K_c$'yi oluşturur ve bu kümenin sınırı Julia kümesi $J_c$'dir. @fig:jul-opening içindeki resmin sağında bu kümelerden dördü vardır. İlk üçü bağlantılıdır ve parametreleri $M$ içindedir. Dördüncüsü bir toz bulutudur ve parametresi $M$'nin dışındadır. Bu bir rastlantı değildir. Her $c$ için, $c \in M$ ise $K_c$ bağlantılıdır, $c \notin M$ ise $K_c$ bir Cantor kümesidir. Yani $M$, Julia kümelerinin bir haritasıdır: hangilerinin bir bütün olarak durduğunu kaydeder.

Bölüm, "sınırlı" ifadesini bir bilgisayarın uygulayabileceği bir teste çeviren kaçış yarıçapı ile başlar. $c = 0$ ve $c = -2$ parametrelerinin Julia kümelerini tam olarak bulabiliriz: bir çember ve bir doğru parçası. Bunların üzerinde dönüşüm, önceki bölümlerdeki ikiye katlama dönüşümü ve lojistik dönüşümdür. Sonra çeken çevrimler ve $J_c$'nin özellikleri, Mandelbrot kümesi ve Julia kümelerini bağlantılı kümelere ve Cantor kümelerine ayıran teorem gelir. Son kısım, önceki kısımların yalnızca ifade ettiğini ispatlamak için karmaşık analizdeki normal aileleri kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- her ikinci dereceden polinomu $z^2 + c$ biçimine indirmek ve bir yörüngenin ne zaman sınırsız olduğuna karar vermek için kaçış yarıçapını kullanmak;
- $K_c$ ve $J_c$'yi tanımlamak, bunların kompakt, boş olmayan ve tamamen değişmez olduğunu ispatlamak ve onları kaçış zamanıyla ve ters yinelemeyle çizmek;
- $c = 0$ ve $c = -2$ için $J_c$'yi tam olarak bulmak ve üzerindeki dönüşümü ikiye katlama dönüşümüyle ve lojistik dönüşümle ilişkilendirmek;
- $z^2 + c$ dönüşümünün sabit noktalarını ve periyodu $2$ olan noktalarını çarpanlarıyla birlikte bulmak ve iten periyodik noktaların $J_c$ içinde olduğunu göstermek;
- kaçış hızını tanımlamak ve $c = 0$ ile $c = -2$ için tam olarak bulmak;
- $M$'nin $2$ yarıçaplı diskin içinde olduğunu ispatlamak, ana kardioidi ve periyot $2$ diskini bulmak ve $M \cap \mathbb{R} = [-2, \frac14]$ olduğunu ispatlamak;
- $|c| \ge 3$ için $K_c$'nin bir Cantor kümesi olduğunu ve üzerinde $z^2 + c$ dönüşümünün kaydırma dönüşümüne eşlenik olduğunu ispatlamak.

## Ön koşullar

A1, Bölüm 8'den karmaşık sayıları, modüllerini ve kutupsal biçimi bilmeniz gerekir. N2 ve G1'den kompakt kümeleri (@thm:heine-borel), bağlantılı kümeleri (@def:tcon-connected) ve bir kümenin sınırını (@def:tsp-boundary) bilmeniz gerekir. N3'ten Cantor kümesini (@def:cpt-cantor-set), iç içe kompakt kümeleri (@cor:cpt-nested-compact), ortalama değer eşitsizliğini (@thm:bder-mean-value) ve Chebyshev polinomlarını (@def:sw-chebyshev-polynomial) bilmeniz gerekir. Bu ciltten sabit noktaları, periyodik noktaları ve eşlenikliği (@def:orb-attracting-point, @def:orb-periodic-point, @def:orb-conjugacy), ikiye katlama dönüşümünü (@prop:orb-doubling-periodic), lojistik aileyi (@def:logi-logistic-map, @thm:logi-feigenbaum) ve kaydırmayı (@def:symb-shift, @thm:symb-logistic) bilmeniz gerekir. N5'teki gibi karmaşık analiz yalnızca son kısımda kullanılır.

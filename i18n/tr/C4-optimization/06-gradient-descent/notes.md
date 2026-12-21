---
title: Notlar
source: content/C4-optimization/06-gradient-descent/notes.md
source_hash: "1649f6d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. Cauchy 1847'de, astronomiden gelen eş zamanlı denklemlerin çözümü üzerine yazdığı kısa bir notta en dik iniş yöntemini önerdi [@cauchy1847]. Denklem sistemini $u \ge 0$ olan tek bir $u = 0$ denklemi olarak yazdı ve bir tahminden başlayarak $u$'nun negatif gradyanı boyunca, $u$'yu küçülten bir adımla ilerledi. Adımı tek boyutlu bir denklemi çözerek seçti; bu, kesin doğru aramasının erken bir biçimidir. L. Landweber 1951'de aynı yinelemeyi birinci tür doğrusal integral denklemler için inceledi [@landweber1951] ve adım yeterince küçük olduğunda yinelemenin bir çözüme yakınsadığını ispatladı.

B. Polyak 1963'te, bugün onun ve S. Łojasiewicz'in adını taşıyan eşitsizlik altında gradyan inişinin doğrusal yakınsadığını ispatladı [@polyak1963]. A. Goldstein [@goldstein1964] ile E. Levitin ve B. Polyak [@levitin1966], kısıtlar için izdüşümlü gradyan yöntemini ortaya koydu. M. Frank ve P. Wolfe, yöntemlerini 1956'da doğrusal kısıtlı kuadratik programlar için verdi [@frank1956]. L. Armijo, adım seçimi için kuralını 1966'da önerdi [@armijo1966]; bu kural kesin doğru aramasına gerek duymaz ve yöntemin yakınsamasını korur. J. Barzilai ve J. Borwein 1988'de, son iki gradyandan alınan bir adımın gradyan inişini uygulamada çok hızlandırdığını buldu; ancak bu adımla değerler her adımda azalmaz [@barzilai1988].

B. Polyak'ın kitabı [@polyak1987] gradyan yöntemlerinin teorisini $L$ ve $\mu$ sabitleriyle bir araya getirdi; Y. Nesterov'un dersleri [@nesterov2018] buna hangi hızların en iyi olduğunu gösteren alt sınırları ekler. Y. Nesterov 2012'de rastgele koordinat inişinin hızını ispatladı [@nesterov2012]; S. Wright koordinat yöntemlerini derleyen bir inceleme yazdı [@wright2015].

## Buradan nereye

Bölüm 7, dışbükey $L$-pürüzsüz fonksiyonlarda hiçbir birinci mertebeden yöntemin $1/k^2$ mertebesinden daha iyisini yapamayacağını gösterir ve bu mertebeye ulaşan Nesterov'un hızlandırılmış yöntemini verir. Kuvvetli dışbükeylik altında bu yöntem $1 - 1/\kappa$ çarpanını yaklaşık $1 - 1/\sqrt\kappa$ ile değiştirir; bu, kuadratik bir fonksiyonda eşlenik gradyan yönteminin hızıdır. Bölüm 8, bir minimumun yakınında $\kappa$'ya bağımlılığı ortadan kaldırmak için ikinci türevleri kullanır. Bölüm 10, izdüşümlü gradyan yöntemini $\lVert x \rVert_1$ normu gibi pürüzsüz olmayan terimler için proksimal gradyan yöntemine genişletir. Bölüm 11, makine öğrenmesinde olduğu gibi gradyanı rastgele bir kestirimle değiştirir; makine öğrenmesinde adım uzunluğuna öğrenme oranı denir. Bölüm 12, dışbükey olmayan fonksiyonlar için @thm:gdes-nonconvex-rate içinde verilen hızı kullanır.

## Başka kitaplar

Y. Nesterov [@nesterov2018, Bölüm 1 ve 2] gradyan yöntemlerinin hızlarını ve alt sınırları ispatlar; B. Polyak [@polyak1987] klasik bir kaynaktır. A. Beck [@beck2017] izdüşümlü ve proksimal gradyan yöntemlerini, Frank-Wolfe yöntemini ve koordinat inişini tam ispatlarla ele alır. S. Boyd ve L. Vandenberghe [@boyd2004, Bölüm 9] ile J. Nocedal ve S. Wright [@nocedal2006, Bölüm 3] doğru aramalarını ve iniş yöntemlerinin uygulamasını tartışır. P. C. Hansen [@hansen2010] yinelemeli yöntemlerin filtre çarpanlarını ve kötü konulmuş problemlerde erken durdurmayı açıklar.

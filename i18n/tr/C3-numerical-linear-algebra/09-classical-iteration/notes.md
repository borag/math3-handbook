---
title: Notlar
source: content/C3-numerical-linear-algebra/09-classical-iteration/notes.md
source_hash: "9ae959dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

L. F. Richardson, 1911'de bir yığma barajdaki gerilmeleri kendi adını taşıyan yinelemeyle hesapladı ve adım uzunluğunu bir taramadan ötekine değiştirdi [@richardson1911]. P. Stein ve R. L. Rosenberg, 1948'de negatif olmayan yineleme matrisleri için Jacobi ve Gauss-Seidel yöntemlerini karşılaştırdı [@stein1948]. A. M. Ostrowski, M-matrisleri 1937'de tanıtmıştı [@ostrowski1937].

S. P. Frankel [@frankel1950] ve D. M. Young, 1950 tarihli ve 1954'te yayımlanan tezinde [@young1954], ilk elektronik bilgisayarlar için sabit çarpanlı aşırı gevşetmeyi tanıttı. Young, A özelliğini ve tutarlı sıralamayı tanımladı ve @thm:cit-young içindeki bağıntıyı ispatladı. J. W. Sheldon, simetrik biçimi 1955'te önerdi [@sheldon1955]. G. H. Golub ve R. S. Varga, 1961'de Chebyshev yarı yinelemesi yöntemini inceledi ve onu SOR ile karşılaştırdı [@golubvarga1961]. Varga, 1960'ta düzenli parçalanışları tanıttı ve 1962 tarihli kitabı [@varga2000], arkasında negatif olmayan matrisler teorisi bulunan bu parçalanışları ve karşılaştırma teoremlerini ana araç hâline getirdi.

## Buradan nereye

Klasik yöntemler nadiren çözücünün tamamıdır ama başka yöntemlerin parçaları olarak yaşamayı sürdürür. Bölüm 12, spektrum üzerinde hiçbir sınır gerektirmeden @sec:cit-chebyshev içindeki polinomdan en az onun kadar iyi bir polinom bulan eşlenik gradyan yöntemini kurar. Bölüm 13, Jacobi, SSOR ve blok yöntemlerini ön koşullandırıcı olarak kullanır. @fig:cit-smoothing içindeki düzgünleştirme, C10 Sayısal KDD'nin geliştirdiği çok ızgaralı yöntemin temelidir ve orada Gauss-Seidel taramaları düzgünleştirici olarak kullanılır. M-matrisler, @sec:cit-m-matrices içindeki maksimum ilkesi aracılığıyla difüzyon için ayrık şemaların kararlılığında yeniden karşımıza çıkar.

## Başka kitaplar

Varga [@varga2000], parçalanışlar, M-matrisler ve Young teorisi için klasik metindir. Hageman ve Young [@hagemanyoung1981], Chebyshev hızlandırmasını ve $\omega$'nın uygulamada kestirilmesini ele alır. Saad [@saad2003], klasik yöntemleri Krylov yöntemlerine ilk adım olarak verir. Greenbaum [@greenbaum1997], bunların yakınsama hızlarını Krylov yöntemlerinkilerle karşılaştırır.

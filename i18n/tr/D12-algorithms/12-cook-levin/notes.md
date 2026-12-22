---
title: Notlar
source: content/D12-algorithms/12-cook-levin/notes.md
source_hash: "474ab131"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

S. A. Cook 1971'de, deterministik olmayan bir makinenin polinom zamanda kabul ettiği her problemin, sağlanabilirliğin tümleyeni olan disjonktif normal biçimdeki totolojilere indirgendiğini ispatladı [@cook1971]. Ayrıca alt çizge probleminin de aynı derecede zor olduğunu ispatladı. L. A. Levin aynı teoremi arama problemleri için bağımsız olarak buldu ve bir kümenin örtüsü gibi birkaç evrensel problemi sıraladı [@levin1973]. R. M. Karp 1972'de, sağlanabilirlikten başlayan bir indirgeme ağacıyla 21 problemin NP-tam olduğunu gösterdi [@karp1972]. Ağacında klik, köşe örtüsü, kromatik sayı, Hamilton döngüsü, sırt çantası ve parçalama vardır.

L. Stockmeyer 1973'te, üç rengin düzlemsel çizgeler için bile zor olduğunu ispatladı [@stockmeyer1973]. M. R. Garey, D. S. Johnson ve L. Stockmeyer 1976'da bu tür indirgemelerin birçoğunu sadeleştirdi [@garey1976]. Garey ve Johnson da 1979 tarihli kitaplarında bilinen NP-tam problemleri bir araya getirdi [@garey1979]. C. A. Tovey 1984'te her değişkenin kaç kez geçebileceğini sınırladı [@tovey1984]. B. Aspvall, M. F. Plass ve R. E. Tarjan 1979'da 2-SAT'ı doğrusal zamana indirdi [@aspvall1979].

Davis ve Putnam'ın yöntemi [@davis1960] ile Davis, Logemann ve Loveland'ın geri izlemeli biçimi [@davis1962], modern çözücülerin temelidir. S. Kirkpatrick ve B. Selman 1994'te rastgele formüllerin eşiğini inceledi [@kirkpatrick1994]. U. Schöning 1999'da 3-SAT için rastgele yürüyüşünü verdi [@schoning1999]. G. J. Woeginger 2003'te NP-zor problemler için kesin algoritmaları derledi [@woeginger2003].

## Buradan nereye

D14 Hesaplama Karmaşıklığı; bellek alanını, polinom hiyerarşisini ve devreleri ele alır ve daha çok problemin kendi sınıfları için tam olduğunu ispatlar. F2 Mantık, önerme formüllerini ve DPLL'ye dayanan çözücüleri inceler. D15 Rastgele Algoritmalar, Schöning'in yürüyüşü gibi rastgele yürüyüşleri analiz eder. C7 Kombinatoryal Optimizasyon, NP-zor problemler için yaklaşım algoritmaları verir. D25 Olasılıksal Olarak Denetlenebilir İspatlar ise bunlardan bazılarının iyi yaklaşıklanamayacağını gösterir.

## Başka kitaplar

J. Kleinberg ve É. Tardos [@kleinberg2006, Bölüm 8], 3-SAT'ı bağımsız kümeye, yönlü Hamilton döngüsüne, üç renkle boyamaya ve alt küme toplamına bu bölümdekilere yakın düzeneklerle indirger ve NP-tam problemleri ailelere ayırır. T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022, Bölüm 34] önce devre sağlanabilirliğinin zorluğunu ispatlar, sonra ondan sağlanabilirliğe, 3-SAT'a, klike, köşe örtüsüne, Hamilton döngüsüne, gezgin satıcı problemine ve alt küme toplamına indirger.

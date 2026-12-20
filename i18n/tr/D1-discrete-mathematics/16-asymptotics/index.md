---
title: Asimptotik ve algoritmalar
source: content/D1-discrete-mathematics/16-asymptotics/index.md
source_hash: "35bd16c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün programlarını denediğimiz sunucuda birleştirmeli sıralama, bir milyon rastgele sayıdan oluşan bir listeyi yarım saniyeden kısa sürede sıraya koydu. Eklemeli sıralama aynı liste için yaklaşık yedi dakika harcadı. Makine aynıdır ve iki program da kısadır. Fark, adım sayısının listenin uzunluğuyla nasıl büyüdüğündedir: birleştirmeli sıralamada $n \log_2 n$ gibi, eklemeli sıralamada $n^2$ gibi. Bu bölüm böyle büyümeleri ölçer. @fig:growth-curves en sık karşılaşılan fonksiyonları gösteriyor.

::: figure fig:growth-curves {fig=d1-growth-curves width=1.0}
$\log_2 n$, $n$, $n \log_2 n$, $n^2$ ve $2^n$ fonksiyonları. (a) Doğrusal ölçekler, 8'e kadar $n$ için; $n = 3$ iken $2^n$ hâlâ $n^2$'den küçüktür. (b) Logaritmik bir düşey ölçek, 40'a kadar $n$ için: ölçeğin her adımı 1000 ile çarpar. Burada $2^n$ bir doğrudur ve diğerlerinin hepsini geride bırakır.
:::

İlk kısım bir algoritmanın bir adımının ne olduğunu belirler ve çalışma süresini, verilen büyüklükteki girdilerdeki en büyük adım sayısı olarak tanımlar. İlk örnek ikili aramadır; doğruluğunu bir döngü değişmezi ispatlar. Kısım 2 ve 3 büyümenin dilini verir. $O$, $\Omega$ ve $\Theta$ gösterimi bir fonksiyonun büyümesini tutar ve sabit çarpanları yok sayar; işin çoğunu kısa bir kural listesi yapar. Sonra logaritmaları, kuvvetleri, üstel fonksiyonları ve faktöriyelleri karşılaştırır ve Bölüm 15'teki harmonik sayıları sınırlarız.

Son dört kısım bu dili algoritmalara uygular. Kısım 4, eklemeli sıralamanın ve birleştirmeli sıralamanın doğru olduğunu ispatlar ve karşılaştırmalarını sayar. Kısım 5, Bölüm 6'nın önceden haber verdiği gibi, böl ve yönet indirgeme bağıntılarını ana teoremin basit bir biçimiyle çözer. Kısım 6, ağırlıklı bir çizgede en kısa yolları Dijkstra algoritmasıyla bulur. Kısım 7, elemanları yalnızca karşılaştıran hiçbir sıralama yönteminin birleştirmeli sıralamayı bir sabit çarpandan fazla geçemeyeceğini ispatlar ve P ile NP sınıflarını adlandırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- basit bir algoritmanın adımlarını en kötü durumda saymak ve algoritmanın doğruluğunu bir döngü değişmeziyle ispatlamak;
- $O$, $\Omega$ ve $\Theta$ içeren önermeleri tanımlardan, açık sabitlerle ve toplam ile çarpım kurallarıyla ispatlamak;
- bilinen fonksiyonları büyümelerine göre sıralamak ve harmonik sayıları logaritmalarla sınırlamak;
- eklemeli sıralamanın ve birleştirmeli sıralamanın doğruluğunu ispatlamak ve karşılaştırma sayılarını bulmak;
- böl ve yönet indirgeme bağıntılarını ana teoremle çözmek;
- Dijkstra algoritmasını çalıştırmak ve doğruluğunu ispatlamak;
- karşılaştırmalarla sıralama için $\log_2 n!$ alt sınırını ispatlamak ve P ile NP'nin ne olduğunu söylemek.

## Ön koşullar

F1'den [[function|fonksiyonlara]], [[sequence|dizilere]], [[proof-by-induction|tümevarıma]] ve [[strong-induction|güçlü tümevarıma]] (@thm:strong-induction) ihtiyacınız var. Önceki bölümlerden [[permutation|permütasyonlara]] (Bölüm 2), binom teoremine (@prop:bin-expansion) ve Bölüm 6'daki birleştirmeli sıralamanın indirgeme bağıntısına (@ex:rec-merge) ihtiyacınız var. Ayrıca çizgelerdeki [[graph-path|yollara]] ve [[graph-distance|uzaklıklara]] ve genişlik öncelikli aramaya (@def:graph-distance, @alg:bfs), [[rooted-tree|köklü ağaçlara]] ve ikili ağaçlara (@prop:tree-binary-height), ayrıca [[indicator-variable|gösterge değişkenlerine]] ve beklenen değerin doğrusallığına (@thm:linearity-expectation-finite) ihtiyacınız var. Kısım 3 doğal logaritmayı ve analizden limitlerle ilgili bir olguyu kullanır; metin bu yerleri işaretler.

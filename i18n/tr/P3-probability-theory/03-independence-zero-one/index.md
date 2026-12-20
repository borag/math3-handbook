---
title: Bağımsızlık, çarpım ölçüleri ve Kolmogorov 0-1 yasası
source: content/P3-probability-theory/03-independence-zero-one/index.md
source_hash: "08492aaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı $n$ kez atın ve $L_n$, en uzun tura serisinin uzunluğu olsun. Şekil programının $6$ tohumuyla çizdiği dizinin ilk $64$ atışında en uzun seri $5$ turadan, ilk $2^{14} = 16384$ atışında ise $13$ turadan oluşur. @fig:indep-opening içindeki resim, bu dizinin bütün serilerini $\log_2 n$'ye karşı gösterir. En uzun seri $\log_2 n$ doğrusunu yakından izler ve hiçbir seri $2 \log_2 n$ doğrusuna yaklaşmaz. Her yeni tohum başka bir dizi verir ve aynı resmi çıkarır.

::: figure fig:indep-opening {fig=p3-indep-opening width=1.0 panels=2}
Adil atışlarda tura serileri, tohum $6$. (a) İlk $64$ atış: dolu hücre bir turadır ve en uzun seri çerçeve içine alınmıştır. (b) $2^{14}$ atış, $\log_2 n$'ye karşı: $n$ numaralı atışta biten her tura serisi, uzunluğu kadar yükseklikte bir noktadır ve basamaklı çizgi en uzun seri $L_n$'dir. Sürekli çizgi $\log_2 n$, kesikli çizgi $2 \log_2 n$'dir.
:::

Demek ki $L_n / \log_2 n$ oranı her dizi için $1$'e yakınsıyor gibi görünür. Bu, olasılığı $1$ olan bir önermedir ve bölüm onu ispatlar (@prop:indep-longest-run). İspat, P1'deki Borel ve Cantelli'nin iki lemmasını kullanır. İkinci lemma bağımsızlık ister ve “burada uzun bir seri başlıyor” olayları üst üste biner. Bu yüzden bölüm önce σ-cebirler için bağımsızlığı kesin olarak tanımlar, sonra daha az bağımsızlıkla geçerli olan bir ikinci lemma ispatlar.

Bu türden birçok olayın olasılığı basit bir nedenle $0$ ya da $1$'dir. İlk birkaç atış değişince bu olaylar değişmez. Kolmogorov 0-1 yasası, bağımsız bir dizinin böyle bir kuyruk olayının olasılığının $0$ ya da $1$ olduğunu söyler. Hewitt-Savage yasası, bağımsız ve aynı dağılımlı bir dizinin sonlu sayıda teriminin yerleri değiştirilince değişmeyen olaylar için aynısını söyler. “Rastgele yürüyüş $0$'ı sonsuz kez ziyaret eder” bunun bir örneğidir. Bu yasalar iki değerden hangisinin doğru olduğunu söylemez, ama soruyu bir evet ya da hayır sorusuna indirger. Sonra bir sınır, bir lemma ya da bir simülasyon çoğu zaman karar verir.

Bölüm bu sonuçların altındaki araçları da kurar. Bağımsızlık, N6'daki π-λ teoremiyle bir π-sistemi üzerinde kontrol edilir. Bağımsız bir ailenin ayrık blokları bağımsızdır. Bağımsız değişkenlerin ortak dağılımı bir çarpım ölçüsüdür, bu yüzden Fubini teoremi $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ eşitliğini verir. İkişerli bağımsızlık karşılıklı bağımsızlıktan zayıftır ve varyanslar ile rastgelelikten arındırılmış algoritmalar için yeterlidir. Bir Go paketi her örneği sabit tohumlarla hesaplar. Şekil programları Python'un üretecini kullanır, bu yüzden dizileri Go örneklerindeki dizilerden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bağımsız σ-cebirleri tanımlamak ve bağımsızlığı üreteçlerin bir π-sistemi üzerinde kontrol etmek;
- bağımsız bir ailenin ayrık bloklarının fonksiyonlarının bağımsız olduğunu göstermek için gruplama lemmasını kullanmak;
- bağımsızlığı bir çarpım dağılımıyla özdeşleştirmek ve çarpımların beklenen değerlerini Fubini teoremiyle hesaplamak;
- $k$ adil bitten $2^k - 1$ ikişerli bağımsız bit kurmak ve bunlarla bir algoritmayı rastgelelikten arındırmak;
- Borel ve Cantelli'nin ikinci lemmasını bir varyans sınırından ispatlamak ve en uzun tura serisinin $\log_2 n$ gibi büyüdüğünü ispatlamak;
- kuyruk olaylarını ve değiştirilebilir olayları tanımak, Kolmogorov ile Hewitt ve Savage'ın 0-1 yasalarını ispatlamak;
- bir 0-1 yasasını bir sınırla birlikte kullanarak rastgele bir kuvvet serisinin yakınsaklık yarıçapını hesaplamak ve bir rastgele yürüyüşün ne zaman sonsuz kez geri döndüğüne karar vermek.

## Ön koşullar

P1'den bağımsız olayları ve rastgele değişkenleri, ayrıca Borel ve Cantelli'nin iki lemmasını (Bölüm 2) bilmeniz gerekir. Kovaryansı ve bir toplamın varyansını (Bölüm 7), Chebyshev eşitsizliğini (Bölüm 4), büyük sayılar yasalarını (Bölüm 10) ve Bölüm 12'deki rastgele yürüyüşü de bilmelisiniz. N6'dan π-λ teoremini (Bölüm 2) ve Tonelli ile Fubini teoremlerini içeren çarpım ölçülerini (Bölüm 7) bilmeniz gerekir. Bölüm 1 ve 2'den bir rastgele değişkenin σ-cebirini, bir dağılımın π-sistemi üzerindeki tekliğini, ikili basamaklar olarak madenî para atışlarını ve yakınsaklık teoremlerini bilmeniz gerekir.

---
title: "Simetri farkıyla saymak: Burnside lemması ve Pólya teoremi"
source: content/D2-combinatorics/10-polya/index.md
source_hash: "95233e85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küpün her yüzünü siyah ya da beyaz boyayın. Bunu yapmanın $2^6 = 64$ yolu vardır, ama bunların çoğu aynı küpün elinizde çevrilmiş hâlidir. Dönme farkıyla yalnızca 10 tane vardır ve @fig:pol-opening içindeki resim hepsini gösterir. Siyah yüz sayısına göre sayılar $1, 1, 2, 2, 2, 1, 1$'dir. Bölme bu sayıları bulmaz: $64/24$ bir tam sayı bile değildir, çünkü bazı küpler bir dönmeden sonra aynı görünür, bazıları görünmez.

::: figure fig:pol-opening {fig=d2-pol-opening width=1.0}
Bir küpün yüzlerinin iki renkle dönme farkıyla 10 boyaması. Her biri açılmış bir küp olarak çizilmiştir. Siyah yüz sayısına göre 0'dan 6'ya kadar sıralanmıştır. 2, 3 ve 4 siyah yüzlü boyamaların her biri iki türlüdür ve renkli çerçeveler bunları gösterir. 2 siyah yüzde yüzler karşılıklıdır ya da komşudur. 3 siyah yüzde yüzler bir köşede buluşur ya da bir bant oluşturur.
:::

Bu bölüm nesneleri bir simetri grubu farkıyla sayar. İlk araç Burnside lemmasıdır: sınıf sayısı, bir simetrinin sabit bıraktığı nesnelerin ortalama sayısıdır. Küpün bir dönmesi bir boyamayı ancak ve ancak boyama, dönmenin yüzler üzerindeki her devrinde sabit ise sabit bırakır. Bu yüzden sayım için yalnızca her dönmenin devirlerinin yapısı gerekir ve Pólya'nın devir indeksi bu yapıyı tek bir polinomda toplar. Pólya teoremi de sınıfları, @fig:pol-opening içindeki sıra gibi, her renkten kaç tane bulunduğuna göre sayar.

Aynı yöntem kolyeleri ve bilezikleri, $n$ köşeli çizgeleri izomorfizma farkıyla ve alkanların izomerlerini sayar. Bölüm 7'de bunun iki durumu görüldü: devir yapısında ve köklü ağaçların sayımında. Burada grup keyfîdir ve Bölüm 7'deki çoklu küme yapısının simetrik grubun devir indeksi olduğu ortaya çıkar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir permütasyon grubuyla, yörüngeleri ve sabitleyenleriyle çalışmak ve yörünge-sabitleyen teoremini kullanmak;
- bir kümenin bir grup altındaki sınıflarını Burnside lemmasıyla saymak, kolyeleri ve bilezikleri saymak;
- devirli grubun, dihedral grubun, simetrik grubun ve bir küpün dönmelerinin devir indeksini hesaplamak;
- Pólya teoremiyle boyamaları bir grup altında, her renkten kaç tane bulunduğuna göre saymak;
- $n$ köşeli çizgeleri izomorfizma farkıyla, ayrıt sayısına göre saymak;
- köklü ağaçları, alkanları ve alkolleri simetrik grubun devir indeksiyle saymak.

## Ön koşullar

D1'den [[permutation|permütasyonlar]] (Bölüm 2), bunların [[cycle-decomposition|devir ayrışımı]] (Bölüm 8), [[graph-isomorphism|izomorf çizgeler]] (Bölüm 9) ve [[rooted-tree|köklü ağaçlar]] (Bölüm 11) gerekir. F1'den [[euler-phi|Euler fonksiyonu]] ve [[fermat-little-theorem|Fermat'nın küçük teoremi]] gerekir. Bu kitaptan Bölüm 7'deki [[multiset-construction|çoklu küme]] ve [[cycle-construction|devir yapıları]], Bölüm 8'deki üstel formül ve Bölüm 9'daki [[lyndon-word|Lyndon kelimeleri]] gerekir. Grup teorisi bilgisi varsayılmaz: bölüm, permütasyon gruplarına ilişkin kullandığı az sayıdaki olguyu ispatlar.

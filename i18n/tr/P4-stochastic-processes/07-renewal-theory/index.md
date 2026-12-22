---
title: "Yenileme teorisi"
source: content/P4-stochastic-processes/07-renewal-theory/index.md
source_hash: "f5239c6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir lamba gece gündüz yanar ve her ampul, bozulduğunda değiştirilir. Ampuller ortalama 2 bin saat yaşar. @fig:renw-opening simüle edilmiş bir lambayı gösterir. Başlangıçtan uzak bir günde bulduğunuz ampul ortalama olarak bundan daha uzun yaşar: $X$ ömrünün bir yoğunluğu ve sonlu bir ikinci momenti varsa, $\mathbb{E}[X^2] / \mathbb{E}[X]$ bin saat.

::: figure fig:renw-opening {fig=p4-renw-opening width=1.0}
$20$ anına kadar simüle edilmiş bir lamba. Her çubuk tek bir ampulün ömrüdür ve çubukların tonu her bozulmada değişir. Kesikli çizgi lambaya $14$ anında bakar. Orada bulunan ampulün ömrü $5.67$'dir, yani ortalamadan çok daha uzundur.
:::

Bu bölüm, herhangi bir dağılımdan gelen, bağımsız ve aynı dağılımlı boşluklardan sonra geri gelen olayları inceler. Bir Markov zincirinin bir duruma ziyaretleri ve bir kuyruğun boşaldığı zamanlar başka örneklerdir. Yöntem, rastgele bir yolu bağımsız ve aynı dağılımlı döngülere keser ve uzun vadeyi tek bir döngüden okur.

İlk yarı, $[0, t]$'deki ve çok uzaktaki bir penceredeki olayların ortalama sayısını ve onunla birlikte ampulün yaşını bulur. İkinci yarı döngüleri kullanır: birim zaman başına maliyetler için, bir kuyruktaki müşterilerin ortalama sayısı için ve Markov zincirleri için merkezî limit teoremi için. Sonda teorem, Los Angeles'ta bir kıştaki yağışlı günlerin sayısının yıldan yıla ne kadar değiştiğini öngörür; kayıt bundan daha çok değişir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dağılımın yenileme fonksiyonunu bir formülle, bir ızgara üzerinde bir yenileme denklemiyle ya da asimptotik doğrusuyla hesaplamak;
- bir ortalamayı bir yenileme denkleminin çözümü olarak yazmak ve limitini anahtar yenileme teoremiyle bulmak;
- yaşın ve kalan ömrün limit dağılımlarını bulmak ve denetim paradoksunu açıklamak;
- uzun vadeli bir maliyeti ya da zaman oranını tek bir döngüden hesaplamak;
- Little yasasını kullanmak ve bir M/G/1 kuyruğunun ortalama uzunluğunu hesaplamak;
- bir Markov zinciri için merkezî limit teoremindeki varyansı vermek.

## Ön koşullar

P3'ten büyük sayılar güçlü yasası ve onun yenileme sayıları için biçimi (Bölüm 4), [[stopping-time|durma zamanları]] ve Wald özdeşliği (Bölüm 10), Slutsky teoremi (Bölüm 5) ve Poisson süreci (Bölüm 12) gerekir. Bu kitabın Bölüm 2'sinden bir zincirin gezintileri, pozitif kalıcılık ve yakınsama teoremi, Bölüm 3'ünden bir ispat için Foster ölçütü gerekir. P1'den gama dağılımı ve merkezî limit teoremi gerekir.

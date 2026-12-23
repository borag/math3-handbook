---
title: Beklenen maliyet
source: content/D12-algorithms/01-ram-amortized/07-amz-expected.md
source_hash: "7982340a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki amortize sınırlar her işlem dizisi için geçerlidir. Beklenen maliyet ise başka türden bir sınırdır. Bir ortalamadır ve ancak arkasındaki olasılık yasası kadar iyidir. Böyle bir yasanın iki kaynağı vardır.

1. Girdi rastgeledir. @def:amz-average-case ile verilen ortalama durum maliyeti, girdiler üzerindeki bir yasaya göre ortalama alır ve sınır yalnızca girdiler bu yasaya uyduğunda doğrudur.
2. Algoritma rastgele seçimler yapar. O zaman her sabit girdinin maliyeti bir rastgele değişkendir ve biz her girdi için bunun ortalamasını sınırlarız. Girdiler üzerinde bir yasaya gerek yoktur.

İkinci tür daha güçlüdür, çünkü kötü bir girdi var olamaz. Algoritma girdisini önce rastgele bir sıraya koyduğunda iki tür aynı sayıları verir. Bu kısmın örneği bunu gösterir.

## Rekorlar

Farklı sayılardan oluşan $a_1, \dots, a_n$ dizisinin bir rekoru, $a_1, \dots, a_{k-1}$ terimlerinin hepsinden büyük olan bir $a_k$ terimidir. $a_1$ terimi her zaman bir rekordur. 3 1 4 5 2 dizisinin rekorları 3, 4 ve 5'tir. Sayım tek bir olguya dayanır: $a_k$ terimi, ancak ve ancak ilk $k$ terimin en büyüğüyse bir rekordur.

::: theorem thm:amz-records (Rastgele bir permütasyonun rekorları) {lean="none: the proof needs the probability that the k-th entry of a random permutation is a record, which this library has not stated yet"}
$a_1, \dots, a_n$, $n$ farklı sayının düzgün rastgele bir sıralaması olsun. Beklenen rekor sayısı $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ harmonik sayısıdır ve bu yüzden $\ln(n+1)$ ile $1 + \ln n$ arasındadır.
:::

::: proof
$X_k$, $a_k$'nin bir rekor olması olayının gösterge değişkeni olsun (@def:indicator-variable). Düzgün rastgele bir sıralamada ilk $k$ terimden her birinin bunların en büyüğü olma olasılığı eşittir, bu yüzden $\Pr[X_k = 1] = 1/k$ ve $\mathbb{E}[X_k] = 1/k$ olur. Rekor sayısı $X_1 + \dots + X_n$ toplamıdır ve @thm:linearity-expectation-finite ortalamayı $1 + 1/2 + \dots + 1/n = H_n$ olarak verir. Sınırlar @prop:harmonic-log ile gelir.
:::

$X_k = 1$ olayları aslında bağımsızdır ama ispat buna ihtiyaç duymaz. Beklenen değerin doğrusallığı her rastgele değişken için geçerlidir. @fig:amz-records teoremi bir simülasyonla karşılaştırıyor.

::: figure fig:amz-records {fig=d12-amz-records width=0.75}
50 sayının 10 000 rastgele permütasyonunda ilk $n$ terimdeki ortalama rekor sayısı (noktalar) ve $H_n$ (eğri). Her ortalama $H_n$'ye 0.05'ten az uzaklıktadır ve $H_{50} \approx 4.50$.
:::

Knuth, en büyük değeri arayan bir algoritmanın o anki en iyi terimini kaç kez değiştirdiğini de aynı biçimde sayar. Rastgele bir girdide bu ortalama $H_n - 1$ kez olur [@knuth1968, Kısım 1.2.10].

## İşe alım problemi

Bir firmanın yeni bir memura ihtiyacı var. Bir ajans, seçtiği bir sırayla her gün bir tane olmak üzere $n$ aday gönderiyor. Firma her adayla $c_i$ maliyetle görüşüyor. Aday o andaki memurdan daha iyiyse firma o memuru işten çıkarıyor ve adayı, $c_i$'den çok daha büyük olan $c_h$ maliyetle işe alıyor. İşe alımlar adayların sıralamasının rekorlarıdır ve toplam maliyet $n c_i + c_h R$ olur. Burada $R$ rekor sayısıdır [@cormen2022, Kısım 5.1].

En kötü durumda adaylar en kötüden en iyiye doğru gelir ve $R = n$ olur. Ajans adayları rastgele bir sırayla gönderirse @thm:amz-records gereğince $\mathbb{E}[R] = H_n$ olur. Bu bir ortalama durum sınırıdır ve ajans rastgele değilse geçersiz kalır.

Firma sınırı güvenli hâle getirebilir. Önce $n$ adayın tam listesini ister, listeyi düzgün rastgele bir sıraya koyar, sonra adaylarla bu sırayla görüşür. Ajans hangi listeyi gönderirse göndersin artık sıra rastgeledir ve her girdi için beklenen maliyet $n c_i + c_h H_n$ olur. Bu, en kötü durumdaki $n c_i + c_h n$ yerine $n c_i + O(c_h \log n)$ eder. Rastgele seçim olasılığı girdiden algoritmaya taşır.

::: pitfall pit:amz-expected-not-always (Ortalama, her çalıştırma için bir sınır değildir)
$O(\log n)$ işe alımlık beklenen maliyet, her çalıştırmanın $O(\log n)$ işe alım yaptığını söylemez. $1/n!$ olasılıkla rastgele sıra en kötü sıradır ve o çalıştırma $n$ işe alım yapar. Yalnızca ortalama küçüktür.
:::

::: check chk:amz-expected
1. 2 7 1 8 2 8 1 8 dizisinin rekorlarını yazın. Eşitler rekor sayılmasın. Sayı kaçtır?
2. $n = 4$ için $H_4$'ü hesaplayın ve 1, 2, 3, 4 sayılarının tam 4 rekorlu ve tam 1 rekorlu sıralamalarını yazın.
3. Ajans adayları en kötüden en iyiye doğru gönderirse, işe alım probleminin iki beklenen maliyetinden hangisi geçerli kalır?
:::

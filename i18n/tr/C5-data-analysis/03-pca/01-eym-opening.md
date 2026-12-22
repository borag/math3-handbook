---
title: "İki sayıyla rakamlar"
source: content/C5-data-analysis/03-pca/01-eym-opening.md
source_hash: "f57ab2e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün verisi E. Alpaydin ve C. Kaynak'ın optik rakamlarından gelir [@alpaydin1998]. 1797 satırın her biri, el yazısı bir rakamın 8'e 8 piksellik bir görüntüsüdür ve her pikselde 0 ile 16 arasında bir gri düzeyi vardır. On rakamın her birinin 174 ile 183 arasında görüntüsü vardır. Yani veri matrisi $X \in \mathbb{R}^{1797 \times 64}$'tür ve her satıra 0 ile 9 arasında bir etiket eşlik eder. Kenardaki üç piksel her görüntüde 0'dır.

Soru şudur. 1797 görüntüyü düzlemde noktalar olarak, on rakam birbirinden ayrılacak biçimde çizebilir miyiz? Düzlemdeki bir noktanın iki koordinatı vardır, bu yüzden 64 sayının yerine 2 sayı koymalıyız. Bu iki sayı, görüntülerin yayılımını olabildiğince korumalıdır.

## Temel bileşenleri anımsayalım

A1 Bölüm 14, soruyu genel olarak, her veri için cevapladı. Sonuçlarını bu cildin gösterimiyle anımsıyoruz. $X$ veri matrisi $n \times p$ boyutludur, satırları $x_1^{\mathsf T}, \dots, x_n^{\mathsf T}$, ortalaması $\bar x$'tir. $X_c$ merkezlenmiş verisinin satırları $(x_i - \bar x)^{\mathsf T}$'dir ve örneklem kovaryansı $S = X_c^{\mathsf T} X_c / (n - 1)$'dir. A1 boyut için $N \times d$, doğrultular için $\mathbf{w}_j$ yazar; burada bunlar $n \times p$ ve $v_j$'dir.

$S$'nin özdeğerleri $\lambda_1 \ge \dots \ge \lambda_p \ge 0$, ortonormal özvektörleri $v_1, \dots, v_p$ olsun. Verinin bir $v$ birim vektörü boyunca varyansı $v^{\mathsf T} S v$'dir. @thm:pca-variance gereğince bu varyans $v = v_1$'de en büyüktür ve değeri $\lambda_1$'dir. $v_1, \dots, v_{k-1}$'e dik birim vektörler arasında ise $v_k$'de en büyüktür ve değeri $\lambda_k$'dir. $v_k$ vektörü $k$ numaralı [[principal-direction|temel doğrultudur]] ve $i$. satırın onun üzerindeki skoru $z_{ik} = (x_i - \bar x)^{\mathsf T} v_k$'dir (@def:principal-score).

Bu resmi, A1'den iki sonuç daha tamamlar. @thm:pca-svd gereğince doğrultular $X_c$'nin sağ tekil vektörleridir ve $\sigma_k$, $X_c$'nin tekil değerleri olmak üzere $\lambda_k = \sigma_k^2 / (n - 1)$'dir. @thm:best-subspace gereğince $v_1, \dots, v_k$'nin gerdiği uzay, uzaklıkların kareleri toplamı bakımından merkezlenmiş satırlara en yakın olan $k$ boyutlu alt uzaydır. Uzaklıkların kareleri toplamı o zaman $(n - 1)(\lambda_{k+1} + \dots + \lambda_p)$'dir.

## Düzlemde rakamlar

Rakamlar için toplam varyans $\operatorname{tr} S = 1202.15$'tir, dolayısıyla bir pikselin ortalama varyansı $18.78$'dir. En büyük altı özdeğer 179.01, 163.72, 141.79, 101.10, 69.51 ve 59.11'dir. Birinci bileşen varyansın $179.01 / 1202.15$ payını, yani $\%14.89$'unu, ikincisi $\%13.62$'sini tutar. Her zaman 0 olan üç piksel, $X_c$'nin üç sıfır sütununu verir. Gerçekten de $X_c$'nin rankı 61'dir, dolayısıyla $\lambda_{62} = \lambda_{63} = \lambda_{64} = 0$'dır.

@fig:eym-opening her görüntüyü $(z_{i1}, z_{i2})$ skorlarında çizer. İki skor varyansın $\%28.51$'ini tutar, yine de rakamların çoğu kendi bulutunu oluşturur. Sıfırlar $(2.0, -21.1)$ ortalama skorlarıyla aşağıda, dörtler $(22.3, 0.6)$ ile sağdadır. Birler ve yediler yukarıyı paylaşır, üçler soldadır. Beşler ve sekizler ortaya düşer ve komşularıyla örtüşür.

Basit bir test, bulutların ne kadar iyi ayrıldığını ölçer. Her rakam için, görüntülerinin skorlarının ortalamasını alın. Sonra en yakın olduğu ortalama kendi rakamınınki olan bir görüntüye doğru deyin. @fig:eym-opening içindeki iki skor üzerinde görüntülerin $\%61.77$'si doğrudur. İlk 13 skor üzerinde bu pay $\%89.26$, 64 koordinatın hepsi üzerinde $\%90.48$'dir.

Demek ki iki sayı bütün rakamları ayırmaz, ama 13 sayı neredeyse 64 sayı kadar iyidir. Rakamlar düşük boyutlu bir alt uzaya yakındır ve bölümün geri kalanı bunu kesinleştirir. @sec:eym-choose, 13 sayısının nereden geldiğini açıklar. @sec:eym-milestone, boyutu 13 olan hiçbir alt uzayın makul hiçbir anlamda daha iyi olmadığını ispatlar.

::: check chk:eym-opening
1. Üç piksel her görüntüde 0'dır. $S$'nin neden en az üç sıfır özdeğeri vardır ve karşılık gelen özvektörler nelerdir?
2. Her gri düzeyi 2 ile çarpılıyor. $S$'nin özdeğerlerine, temel doğrultulara ve varyansın paylarına ne olur?
3. İki ortonormal doğrultu rakamların varyansının $\%28.51$'inden fazlasını tutabilir mi? A1'in hangi sonucu bunu cevaplar?
:::

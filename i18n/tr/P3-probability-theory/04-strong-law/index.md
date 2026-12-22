---
title: Genel durumda güçlü yasa
source: content/P3-probability-theory/04-strong-law/index.md
source_hash: "f4b65aca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $k$ için hilesiz bir madenî para atın. Tura gelirse $+1/k$, yazı gelirse $-1/k$ ekleyin. @fig:slaw-opening böyle yirmi yol çizer. Her yol kendi değerine yerleşiyor gibi görünür ve değerler, genişliği yaklaşık $5$ olan bir aralığa yayılır. Şimdi $\pm 1/k$ yerine $\pm 1/\sqrt{k}$ ekleyin. Bu yollar yerleşmez: $n$'nin her on katına çıkışında yaklaşık bir birim ya da daha fazla hareket etmeyi sürdürürler. Bu bölümün Go programı her tohum için aynı resmi verir. $1$ tohumuyla birinci serinin değeri $n = 10^6$ için $2.7683$'tür. İkinci seri ise $n = 10^4$ için $5.50$ iken $n = 10^6$ için $10.83$ olmuştur.

::: figure fig:slaw-opening {fig=p3-slaw-opening width=1.0 panels=2}
Hilesiz rastgele işaretli bir serinin kısmi toplamlarının yirmi yolu, $n$ en çok $10^5$ olmak üzere $\log_{10} n$'ye karşı çizilmiştir. (a) $\pm 1/k$ terimleri: her yol yerleşir. (b) $\pm 1/\sqrt{k}$ terimleri: yollar hareket etmeyi sürdürür ve yayılımları $\sqrt{\log n}$ gibi büyür. İşaretler, $1$ ile $20$ arasındaki tohumlarla Python üretecinden gelir.
:::

Bölüm 3, “seri yakınsar” olayının olasılığının $0$ ya da $1$ olduğunu gösterdi. Bu bölüm, bağımsız terimli her seri için hangi değerin doğru olduğuna karar verir. Cevap Kolmogorov'un üç seri teoremidir. Araç, kısmi toplamların en büyüğünü sonuncusunun varyansıyla sınırlayan Kolmogorov maksimal eşitsizliğidir.

Yakınsak bir rastgele seri, büyük sayıların güçlü yasasını da verir. $\sum_k (X_k - \mu)/k$ yakınsarsa, gerçek dizilerle ilgili bir olgu olan Kronecker lemması $(X_1 + \cdots + X_n)/n \to \mu$ sonucunu verir. N6, sonlu ortalamalı bağımsız ve aynı dağılımlı değişkenler için güçlü yasayı Etemadi yöntemiyle ispatladı. Burada aynı yasa seriden çıkar. Ayrıca farklı dağılımlı değişkenler için Kolmogorov güçlü yasası ve karşıtı da elde edilir: sonlu ortalama yoksa ortalamalar yakınsamaz. Bölüm uygulamalarla biter: yenileme sayıları, ampirik dağılım fonksiyonu, bir kaynağın entropisi ve yinelenmiş logaritma yasası. Bir Go paketi her örneği sabit tohumlarla hesaplar. Go örnekleri, Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu belirtir. Resimlerin programları Python ve numpy üreteçlerini kullanır, bu yüzden yolları Go örneklerinin yollarından farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir rastgele serinin varyansını hesaplamak ve onunla serinin yakınsayıp yakınsamadığına karar vermek;
- Kolmogorov maksimal eşitsizliğini, bir yolun bir bandı ilk terk ettiği zamanla ispatlamak ve simetrik terimler için Lévy eşitsizliğini kullanmak;
- toplanabilir varyanslı, bağımsız ve merkezlenmiş terimlerden oluşan bir serinin hemen hemen kesin yakınsadığını ispatlamak;
- işaretli ve ağır kuyruklu seriler için üç seri teoremini, yeterlilik ve gereklilik yönleriyle birlikte ifade etmek ve kullanmak;
- Kronecker lemmasını ispatlamak ve kesme yoluyla Kolmogorov güçlü yasasını ve sonlu ortalamalı bağımsız ve aynı dağılımlı bir dizi için güçlü yasayı türetmek;
- sonlu ortalaması olmayan bağımsız ve aynı dağılımlı bir dizinin ortalamalarının yakınsamadığını göstermek;
- güçlü yasayı yenileme sayılarına, ampirik dağılım fonksiyonuna ve bir kaynağın entropisine uygulamak ve yinelenmiş logaritma yasasını ifade etmek.

## Ön koşullar

P1'den Borel ve Cantelli lemmalarını (Bölüm 2), Chebyshev eşitsizliğini (Bölüm 4), bir toplamın varyansını (Bölüm 7) ve büyük sayılar yasalarını (Bölüm 10) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini (Bölüm 6) ve Etemadi güçlü yasasını (Bölüm 7) bilmeniz gerekir. Bölüm 2 ve 3'ten ortalama için kuyruk formülünü, blokların bağımsızlığını ve Kolmogorov 0-1 yasasını bilmeniz gerekir.

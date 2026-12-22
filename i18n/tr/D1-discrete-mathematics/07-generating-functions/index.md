---
title: Üreteç fonksiyonlar
source: content/D1-discrete-mathematics/07-generating-functions/index.md
source_hash: "f57f251e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ikili ağaç ya boştur ya da bir kökü vardır ve bu kökün altında bir sol ve bir sağ ikili ağaç bulunur. $n$ düğümlü kaç ikili ağaç vardır? Düğümsüz bir ağaç ve tek düğümlü bir ağaç var. İki düğümlü iki ağaç, şekildeki gibi üç düğümlü beş ağaç ve dört düğümlü 14 ağaç var. Sayılar bir kurala uyar: $n + 1$ düğümlü bir ağaç, bir kök, $k$ düğümlü bir sol ağaç ve $n - k$ düğümlü bir sağ ağaçtan oluşur. Bölüm 6 bu kuralla karşılaştı ve çözemedi, çünkü kural doğrusal değildir.

::: figure fig:gf-binary-trees {fig=d1-binary-trees width=0.85}
Üç düğümlü beş ikili ağaç. Her düğüm derinliğine karşılık gelen yükseklikte durur ve bir sol çocuk ebeveyninin solunda yer alır. Soldan başlayarak ağaçlar şöyle iner: sağ ve sağ, sağ sonra sol, iki yana, sol sonra sağ, sol ve sol.
:::

Bu bölüm bir dizinin bütün terimlerini tek bir nesnede, $a_0 + a_1 x + a_2 x^2 + \dots$ kuvvet serisinde toplar ve hesabı bu nesneyle yapar. İki serinin çarpımı, ağaçlar için kuralın tam olarak ihtiyaç duyduğu toplamları bir araya getirir. Böylece kural, tek bir seri için ikinci dereceden tek bir denkleme dönüşür ve bu denklem $\frac{1}{n+1}\binom{2n}{n}$ formülünü verir. Aynı araç Bölüm 6'daki doğrusal indirgeme bağıntılarını yeniden çözer, para üstü verme yollarını sayar ve Euler'in tam sayıların toplamları üzerine bir teoremini ispatlar. Paydalarında $n!$ bulunan bir çeşidi, düzensiz sıralamalar gibi etiketli kümeler üzerindeki yapıları sayar. Serilere formal nesneler olarak bakarız: $x$ bir semboldür, bir sayı değildir ve yakınsaklık sorusu ortaya çıkmaz. Son kısım olan N1'e Bağlantı, bir serinin ne zaman aynı zamanda bir fonksiyon olduğunu söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- formal kuvvet serileriyle hesap yapmak: onları toplamak, konvolüsyon olarak çarpmak, tersini almak ve türevlemek;
- bir indirgeme bağıntısından ya da bir sayma kuralından bir dizinin üreteç fonksiyonunu bulmak ve katsayıları geometrik seriyle ve basit kesirlere ayırarak okumak;
- ikili ağaçları, Dyck yollarını, üçgenlemeleri ve parantezlemeleri Catalan sayılarıyla saymak ve bunların formülünü iki yoldan ispatlamak;
- tam sayı bölüntülerini Euler çarpımıyla saymak ve bütün parçaları tek sayı olan bölüntülerin sayısının, parçaları birbirinden farklı olan bölüntülerin sayısına eşit olduğunu cebirle ve bir birebir eşlemeyle ispatlamak;
- etiketli yapılar için üstel üreteç fonksiyonları kullanmak ve düzensiz sıralama ile örten fonksiyon sayılarını yeniden bulmak;
- kısa bir programla 1000'e kadar $n$ için $p(n)$ bölüntü sayılarını hesaplamak.

## Ön koşullar

F1'deki [[sequence|dizileri]] ve [[fibonacci-number|Fibonacci sayılarını]] bilmeniz gerekir. Önceki bölümlerden, Bölüm 2 ve 3'teki binom teoremiyle (@prop:bin-expansion) ve yıldızlar ve çubuklarla (@thm:stars-and-bars) birlikte [[binomial-coefficient|binom katsayılarını]] bilmeniz gerekir. Kısım 4, Bölüm 3'teki [[lattice-path|kafes yollarını]], Kısım 6 ise Bölüm 5'teki [[derangement|düzensiz sıralamaları]] ve [[surjection-count|örten fonksiyon sayılarını]] kullanır. Kısım 3, Bölüm 6'nın yöntemini [[linear-recurrence|doğrusal indirgeme bağıntıları]] ve onların [[recurrence-characteristic-polynomial|karakteristik polinomları]] ile yineler. Okul cebirinden polinomların bölünmesini ve basit kesirlere ayırmayı bilmeniz gerekir. Kısım 7'deki Bağlantı, N1 Bölüm 15'teki kuvvet serilerini kullanır; onu atlayabilirsiniz.

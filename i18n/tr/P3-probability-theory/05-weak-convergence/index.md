---
title: Zayıf yakınsaklık, sıkılık ve Prokhorov teoremi
source: content/P3-probability-theory/05-weak-convergence/index.md
source_hash: "23df0b2f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tura gelme olasılığı $0.3$ olan bir madenî parayı atın, $n$ atıştaki turaları sayın ve bu sayıyı standartlaştırın. @fig:wconv-opening, sonucun dağılımını $n = 5$, $20$ ve $100$ için bir histogram olarak, normal yoğunlukla birlikte çiziyor. Çubuklar eğriye yaklaşır, ama her dağılım hâlâ bir nokta kafesi üzerindedir ve normal dağılım her kafese $0$ olasılığını verir. Yani dağılımlar küme küme yakınsamaz. Daha zayıf bir anlamda yakınsarlar: sınırlı ve sürekli her fonksiyonun ortalaması yakınsar. $\cos x$ için bu bölümün Go programı $0.5989$, $0.6046$ ve $0.6062$ ortalamalarını verir; normal limit ise $e^{-1/2} = 0.6065$'tir.

::: figure fig:wconv-opening {fig=p3-wconv-opening width=1.0 panels=3}
$p = 0.3$ için standartlaştırılmış bir binom sayısının dağılımı, alanı $1$ olan çubuklarla, standart normal yoğunluğa (kesikli) karşı çizilmiştir. (a) $n = 5$. (b) $n = 20$. (c) $n = 100$. Çubuklar eğriye yaklaşır, ama her dağılım kendi atom kafesine $1$ olasılığını verir.
:::

Bu yakınsama biçimi bölümün konusudur. P1, doğru üzerinde dağılımda yakınsaklığı dağılım fonksiyonları aracılığıyla tanımlamıştı. Burada bu, bir metrik uzay üzerindeki dağılımların zayıf yakınsaklığı olur ve ikisi doğru üzerinde örtüşür. Portmanteau teoremi bunun beş denk biçimini verir, sürekli dönüşüm teoremi ise onu fonksiyonlardan geçirir. Helly seçim teoremi ve Prokhorov teoremi, bir dağılım dizisinin ne zaman yakınsak bir alt dizisi olduğuna karar verir. Cevap sıkılıktır: hiçbir kütle sonsuza kaçamaz. Skorokhod temsili zayıf yakınsaklığı tek bir uzayda hemen hemen kesin yakınsaklığa çevirir, Slutsky lemması ise onu olasılıkta yakınsaklıkla birleştirir. Dağılımlar üzerindeki iki uzaklık, Lévy ve Kolmogorov uzaklıkları, bir dağılımın limitinden ne kadar uzak olduğunu ölçer.

Go örnekleri binom dağılımları altındaki kesin ortalamaları, iki uzaklığı ve normal örneklemlerin t istatistiğini hesaplar; Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu kullanılır. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerininkinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir metrik uzay üzerindeki dağılımların zayıf yakınsaklığını tanımlamak ve bunun doğru üzerinde dağılımda yakınsaklık olduğunu göstermek;
- portmanteau teoremini ispatlamak ve bir dağılımın süreklilik kümelerini bulmak;
- sürekli dönüşüm teoremini yakınsak bir dizinin karelerine, maksimumlarına ve başka fonksiyonlarına uygulamak;
- Helly seçim teoremini ispatlamak ve kütlenin sonsuza nasıl kaçtığını açıklamak;
- bir dağılım ailesinin sıkı olup olmadığına karar vermek ve yakınsak alt diziler elde etmek için Prokhorov teoremini kullanmak;
- Skorokhod temsilini doğru üzerinde kantil dönüşümüyle kurmak ve limit teoremlerini ispatlamak için kullanmak;
- Slutsky lemmasını t istatistiğine uygulamak ve iki dağılım arasındaki Lévy ve Kolmogorov uzaklıklarını hesaplamak.

## Ön koşullar

P1'den dağılımda yakınsaklığı (Bölüm 10), de Moivre ve Laplace teoremiyle birlikte merkezî limit teoremini (Bölüm 11) ve kantil dönüşümünü (Bölüm 3) bilmeniz gerekir. N6'dan yakınsaklık teoremlerini (Bölüm 6) ve ölçülerin zayıf yakınsamasıyla birlikte Riesz temsil teoremini (Bölüm 12) bilmeniz gerekir. Bölüm 1 ve 2'den dağılımları, kantil kurulumunu ve düzgün integrallenebilirlikle birlikte yakınsaklık biçimlerini bilmeniz gerekir.

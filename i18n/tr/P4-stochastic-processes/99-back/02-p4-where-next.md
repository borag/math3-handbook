---
title: "Sonraki adım"
source: content/P4-stochastic-processes/99-back/02-p4-where-next.md
source_hash: "1db96d2e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Artık bir süreci sonlu boyutlu dağılımlarından kurabilir, sayılabilir bir küme üzerindeki bir zincirin kalıcı olup olmadığına ve ne kadar hızlı karıştığına karar verebilirsiniz. Poisson nokta süreçleriyle, sürekli zamanlı zincirlerle, yenileme süreçleriyle ve dallanma süreçleriyle hesap yapabilirsiniz. Brown hareketini kurabilir, yol özelliklerini ispatlayabilir, maksimumlarının ve geçiş zamanlarının dağılımlarını hesaplayabilir ve Donsker değişmezlik ilkesini ispatlayabilirsiniz. Bu beceriler birkaç yolu açar.

## P6 Stokastik Kalkülüs

Bir Brown yolunun türevi yoktur, dolayısıyla N1'in analizi onun üzerinde işlemez. P6 sürekli yarımartingallere göre stokastik integrali kurar, Itô formülünü ispatlar ve çözümleri difüzyonlar olan stokastik diferansiyel denklemleri çözer. Bölüm 10-12'nin sürekli zamanlı martingallerinden, güçlü Markov özelliğinden ve yansıma ilkesinden başlar; ilk bölümü ise Kısım 11.8'in karesel değişiminden başlar. Kısım 12.7'nin Dynkin formülü onun bir üretece ilk örneği, Bölüm 9'un Ornstein-Uhlenbeck süreci ise ilk difüzyonudur. Girsanov teoremi, yerel zaman, stokastik kontrol ve Black ve Scholes formülüyle devam eder. Dönüm noktası, parabolik bir denklemin çözümünü yollar üzerinden bir ortalama olarak yazan Feynman ve Kac formülüdür. N7 Fonksiyonel Analiz de gerekir.

## P14 Karışma Zamanları

Bölüm 4, 52 kartlık bir desteyi karıştırmak için kaç iki desteli karma gerektiğini gösterdi. Yedi karma, düzgün bir sıralamaya toplam varyasyon uzaklığını 1/2'nin altına, sekiz karma 1/4'ün altına indirir. P14 aynı soruyu birçok zincir için, zincirlerin karşılaştırılması ve spin sistemlerinin karışmasıyla birlikte sorar. Keskin eşik (cutoff) olgusunu gösterir: birçok zincir karışmamış durumdan karışmış duruma, karışma zamanından çok daha kısa bir pencerede geçer. Bölüm 4'ün bağlaşımını, güçlü durağanlık zamanlarını, spektral aralığını ve iletkenliğini kullanır. Dönüm noktası, rastgele düzenli çizgeler üzerindeki rastgele yürüyüş için keskin eşiktir. D3 Çizge Teorisi de gerekir.

## P10, P13 ve P17

P10 Perkolasyon ve Kafes Modelleri, bir kafesin kenarlarını rastgele açar ve sonsuz bir öbeğin ne zaman ortaya çıktığını sorar. P13 Etkileşen Parçacıklar ve KPZ Evrenselliği, birçok parçacığın bir kafes üzerinde sıçramasına izin verir ve rastgele yüzeylerin büyümesini inceler. İkisi de modellerini Bölüm 6'nın sürekli zamanlı zincirlerinden ve Bölüm 5'in Poisson saatlerinden kurar. P17 Bayesçi Parametrik Olmayan Yöntemler, bir fonksiyon ya da dağılım uzayı üzerine bir önsel dağılım koyar. Bölüm 9'un Gauss süreçlerini ve Bölüm 5'in Poisson nokta süreçlerini kullanır ve Dirichlet sürecini kurar.

## C13, C23 ve C24

C13 Monte Carlo Yöntemleri, genel durum uzaylarında Markov zinciri Monte Carlo yöntemini çalıştırır. Bölüm 2'nin ergodik teoremini, Bölüm 3'ün Foster-Lyapunov ölçütünü ve Kısım 7.8'in zincirler için merkezî limit teoremini genişletir. C23 Matematiksel Biyoloji salgınları ve yapılı nüfusları ele alır. Bölüm 8'in dallanma süreçlerini ve temel üreme sayısını, Bölüm 7'nin yenileme denklemini kullanır. C24 Kontrol Teorisi, Kalman filtresi için Bölüm 9'un Gauss koşullamasını ve sistemlerinin gürültüsü olarak Brown hareketini kullanır.

## D15 ve D18

D15 Rastgele Algoritmalar, zincirleri örneklemek ve saymak için kullanır. Bir örnekleyicinin süresini Bölüm 4'ün bağlaşımı ve iletkenliğiyle sınırlar ve çizgeler üzerindeki rastgele yürüyüşleri Bölüm 3'ün harmonik fonksiyonlarıyla inceler. D18 Rastgele Çizgeler, rastgele bir çizgeyi bir köşeden başlayarak keşfeder ve bu keşif bir dallanma sürecidir. Dev bileşeni Bölüm 8'in toplam soyuyla bulur.

## Kitaplar

Norris, Markov Chains, Bölüm 2, 3 ve 6'yı birçok örnekle kapsar [@norris1997]. Durrett, Essentials of Stochastic Processes, zincirleri, Poisson süreçlerini, yenileme teorisini ve kuyrukları daha hafif bir düzeyde ele alır [@durrett2016]. Onun Probability: Theory and Examples kitabı bu kitabın çoğunu tam ispatlarla kapsar [@durrett2019]. Levin, Peres ve Wilmer, Markov Chains and Mixing Times, Bölüm 4'ü sürdürür [@levin2017]. Kingman, Poisson Processes, Bölüm 5'i sürdürür [@kingman1993]. Mörters ve Peres, Brownian Motion, Bölüm 10-12'yi sürdürür [@morters2010]. Billingsley, Convergence of Probability Measures, Bölüm 13'ü sıçramaları olan yolların uzaylarına sürdürür [@billingsley1999].

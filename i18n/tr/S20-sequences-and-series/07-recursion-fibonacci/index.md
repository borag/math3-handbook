---
title: "Her terim bir öncekinden: indirgeme bağıntısı ve Fibonacci sayıları"
source: content/S20-sequences-and-series/07-recursion-fibonacci/index.md
source_hash: "1418b84e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çiftçi, etrafı duvarla çevrili bir tarlaya bir çift yeni doğmuş tavşan koyuyor. Bir çift tavşan, bir ay sonra yavru sahibi olabilecek yaşa gelir. Bundan sonra her çiftin her ay yeni bir yavru çifti olur ve hiçbir tavşan ölmez. 12. ayda tarlada kaç çift vardır?

::: figure fig:rcs-opening {fig=s20-rcs-opening width=0.85}
İlk altı aydaki tavşan çiftleri. İçi boş nokta yavru bir çifti, içi dolu nokta yetişkin bir çifti gösterir. Her yetişkin çiftin sonraki ayda yavru bir çifti olur ve her yavru çift yetişkin olur. Sayılar 1, 1, 2, 3, 5, 8'dir.
:::

@fig:rcs-opening içinde çiftleri ay ay sayabiliriz ama resim çok geçmeden fazla büyür. Daha iyi bir yol var. Her ay çift sayısı, önceki iki ayın sayılarından gelir. Bu kuralla istediğimiz kadar ileri gidebiliriz. Bu bölümde bu biçimde verilen dizileri, yani bir ilk terim ve sonraki terim için bir kuralla verilen dizileri inceleyeceğiz. Bunların en ünlüsü tavşanların dizisidir: Fibonacci sayıları.

::: note {for=teachers}
@sec:rcs-rules bir indirgeme bağıntısını ve bir açık formülü tanımlar, aynı başlangıca ve aynı kurala sahip iki dizinin eşit olduğunu ispatlar. Bu kısa akıl yürütme, Bölüm 8'deki tümevarımla ispatların tohumudur. @sec:rcs-rabbits, Pisalı Leonardo'nun tavşanlarından Fibonacci dizisini kurar. @sec:rcs-counting merdiven çıkma ve bir şeridi döşeme yollarını sayar ve Fibonacci sayılarını yeniden bulur. @sec:rcs-patterns toplam kurallarını teleskopik toplamlarla ispatlar, çift terimleri ve eksik kareli bir bulmacayı inceler. @sec:rcs-golden altın oranı ardışık terimlerin oranlarının limiti olarak bulur ve Binet formülünü ispatlar. Sık görülen hatalar şunlardır: başlangıcı olmayan bir kural, yalnızca bir başlangıç terimi olan iki adımlı bir kural ve beş terimden yapılan tahminin ispat sayılması. Öğrencilerden, formül aramadan önce terimleri elle ya da bir hesap tablosunun bir sütununda hesaplamalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir diziyi indirgeme bağıntısıyla vermek, terimlerini hesaplamak ve bir açık formülü başlangıçtan ve kuraldan ispatlamak;
2. Fibonacci sayılarını hesaplamak ve onları merdiven, karo ve ritim sayma problemlerinde bulmak;
3. Fibonacci sayıları için toplam kurallarını teleskopik toplamlarla ispatlamak;
4. ardışık Fibonacci sayılarının oranlarının neden altın orana yaklaştığını açıklamak ve Binet formülünü kullanmak.

## Başlamadan önce

Bölüm 1'den bir [[number-sequence|diziyi]], onun [[sequence-term|terimlerini]] ve [[nth-term]] formülünü bilmeniz gerekir. Bölüm 2'den bir [[arithmetic-sequence]] ile @prop:ari-nth önermesini bilmeniz gerekir. Bölüm 6'dan [[sigma-notation]] ile @thm:sig-telescope teoremindeki [[telescoping-sum|teleskopik toplamları]] bilmeniz gerekir. S17'den bir fonksiyonun [[function-iterate|yinelemelerini]], [[fixed-point-of-function|sabit noktalarını]] ve @thm:fcomp-linear-iterate teoremini bilmeniz gerekir. S15'ten kök formülünü, yani @thm:qf-formula teoremini bilmeniz gerekir.

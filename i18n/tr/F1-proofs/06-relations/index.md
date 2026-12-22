---
title: Bağıntılar, denklik ve sıralama
source: content/F1-proofs/06-relations/index.md
source_hash: "12ddf9f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Saat 10'da bir arkadaşınız sizi 4 saat sonra arayacağını söylüyor. Aramanın saat 14'te değil, saat 2'de geleceğini biliyorsunuz. Bir saat 14 ile 2'yi aynı saat sayar, 26 ile $-10$'u da. @fig:clock-mod-12 içindeki resim, tam sayıları bir saatin kadranı çevresine sarar. Aynı yere düşen bütün sayılar bir “saat” oluşturur.

::: figure fig:clock-mod-12 {fig=f1-clock-mod-12 width=0.4}
0'dan 11'e kadar saatleri olan bir saatin çevresine sarılmış tam sayılar. 2, 14, 26 ve $-10$ sayıları aynı yere düşer, çünkü aralarındaki farklar 12'nin katlarıdır.
:::

Saat iki tam sayıyı karşılaştırır ve evet ya da hayır cevabı verir: aynı yere düşüyorlar mı? Böyle bir karşılaştırma bir bağıntıdır. Bağıntılar matematiğin her yerindedir: “$a < b$”, “$a$, $b$'yi böler”, “$S$ kümesi $T$ kümesinin bir alt kümesidir”, “iki üçgen benzerdir”. Bu bölümde bir bağıntı, Bölüm 5'te bir fonksiyonun bir ikililer kümesi olması gibi, bir ikililer kümesidir. İki tür bağıntıyı ayrıntılı inceliyoruz. Bir denklik bağıntısı, saatteki 14 ile 2 gibi, iki nesnenin ne zaman “amacımız için aynı” olduğunu söyler. Bir kümeyi sınıflara ayırır ve bu sınıflar yeni bir kümenin elemanları olur. Bir sıralama bağıntısı, sayılar için $\leq$ ya da kümeler için $\subseteq$ gibi, bir nesnenin ne zaman bir başkasından “önce” geldiğini söyler. Bu bağıntı üst sınırlara ve en küçük üst sınırlara götürür. Analiz cildi gerçek sayıları betimlemek için bunları kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir bağıntıyı sıralı ikililer kümesi, sıfırlardan ve birlerden oluşan bir tablo ve yönlü bir çizge olarak yazmak;
- bir bağıntının yansıyan, simetrik, ters simetrik ya da geçişken olup olmadığına ispatla ya da karşı örnekle karar vermek;
- bir bağıntının denklik bağıntısı olduğunu ispatlamak ve denklik sınıflarını bulmak;
- denklik bağıntıları ile bir kümenin bölüntüleri arasında geçiş yapmak;
- bir bölüm kümesi üzerindeki bir kuralın iyi tanımlı olduğunu kontrol etmek ve doğal sayı ikililerinden tam sayıları kurmak;
- sonlu bir kısmi sıralamanın Hasse diyagramını çizmek;
- bir kısmi sıralamada bir kümenin üst sınırlarını, en küçük üst sınırını, maksimal elemanlarını ve en büyük elemanını bulmak.

## Ön koşullar

Bölüm 4'teki kümeler, özellikle alt kümeler, kuvvet kümesi (@def:power-set) ve Kartezyen çarpım (@def:cartesian-product) gerekir. Bölüm 5'ten fonksiyonlar (@def:function), grafikleri (@def:graph-of-function) ve birebir, örten ve birebir örten fonksiyonlar gerekir. Bölüm 1 ile 3 arasından “her”, “vardır”, koşullu önermeler ve başlıca ispat türleri gerekir. Okuldan bilinen kalanlı tam sayı bölmesini ve $a \mid b$ diye yazılan “$a$, $b$'yi böler” sözünü kullanıyoruz: $b = ak$ olacak biçimde bir $k$ tam sayısı vardır. Bölmeyle ilgili olguları Bölüm 8 ispatlar.

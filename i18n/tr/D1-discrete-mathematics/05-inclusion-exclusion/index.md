---
title: İçerme ve dışlama
source: content/D1-discrete-mathematics/05-inclusion-exclusion/index.md
source_hash: "a634c198"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfta 30 öğrenci var. Bunların 18'i Fransızca, 15'i Almanca öğreniyor. Kaç öğrenci hiçbir dil öğrenmiyor? $18 + 15 = 33$ toplamı bütün sınıftan büyüktür, bu yüzden bazı öğrencileri iki kez sayıyor olmalı: iki dili de öğrenenleri. İki dili de öğrenen 8 öğrenci varsa, en az bir dil öğrenen $33 - 8 = 25$ öğrenci vardır ve $30 - 25 = 5$ öğrenci hiçbir dil öğrenmiyor.

::: figure fig:ie-venn-two {fig=d1-venn-two width=0.75}
30 kişilik sınıf bir dikdörtgen, $F$ (Fransızca) ve $G$ (Almanca) kümeleri de daireler olarak gösterilmiştir. $\lvert F \rvert + \lvert G \rvert = 18 + 15$ toplamı ortadaki 8 öğrenciyi iki kez, her dairede bir kez sayar.
:::

Sayımı @fig:ie-venn-two içindeki resim gösterir. Önce her kümeyi içeririz, sonra iki kez saydığımızı dışlarız. Üç ya da daha çok kümede de aynı fikir sürer: içer, dışla, yeniden içer; işaretler sırayla değişir. Bu bölüm bu fikri tek bir ilkeye dönüştürür, kısa bir sayımla ispatlar ve dört klasik soruyu yanıtlamak için kullanır. $n$ şapka $n$ sahibine, hiç kimse kendi şapkasını almayacak biçimde kaç yolla geri verilebilir? Bir $n$ elemanlı kümeden bir $k$ elemanlı kümeye kaç örten fonksiyon vardır? $n$'ye kadar olan sayılardan kaçının $n$ ile ortak çarpanı yoktur? Ve dönüşümlü toplamı erken kestiğimizde yanıt ne kadar iyidir?

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki ya da üç kümenin birleşiminin ve bir kümenin bunların dışında kalan kısmının eleman sayısını bulmak;
- $n$ küme için içerme ve dışlama ilkesini ifade etmek ve her elemanın kaç kez sayıldığını sayarak ispatlamak;
- düzensiz sıralamaları saymak ve bunların tüm permütasyonlar içindeki oranının neden $1/e$'ye yakın olduğunu görmek;
- bir $n$ elemanlı kümeden bir $k$ elemanlı kümeye örten fonksiyonları saymak ve böylece ikinci tür Stirling sayıları için bir formül bulmak;
- Euler phi fonksiyonunun çarpım formülünü ispatlamak ve değerlerini $n$'ye kadar bir kalburla hesaplamak;
- dönüşümlü toplamın ilk terimleriyle bir sayıyı üstten ve alttan sınırlamak.

## Ön koşullar

Bölüm 1 ve 2'yi bilmeniz gerekir: [[sum-rule|toplama ilkesi]], [[double-counting|iki yoldan sayma]], fonksiyonların sayısı olan $n^k$, [[permutation|permütasyonların]] sayısı olan $n!$ ve bir $n$ elemanlı kümenin [[combination|$k$ elemanlı alt kümeleri]]. F1'den kümelerin [[union|birleşimini]], [[intersection|kesişimini]] ve [[complement|tümleyenini]], [[surjective|örten]] fonksiyonları, F1 Bölüm 7'deki [[binomial-coefficient|binom katsayılarını]] ve binom teoremini bilmeniz gerekir. Ayrıca F1 Bölüm 8'deki [[greatest-common-divisor|en büyük ortak böleni]], F1 Bölüm 9'daki [[prime|asalları]] ve [[euler-phi|Euler phi fonksiyonunu]] bilmeniz gerekir. Kısım 3, $e$ sayısını kullanan, N1'e bir Bağlantı kısmıyla biter; bölümün geri kalanı buna gerek duymaz.

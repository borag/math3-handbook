---
title: "Gauss 1 + 2 + ... + 100 toplamını nasıl buldu?"
source: content/S20-sequences-and-series/03-gauss-sum/index.md
source_hash: "76448820"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öğretmen sınıftan 1'den 100'e kadar bütün doğal sayıları toplamasını istiyor. Öğrencilerin çoğu $1 + 2 = 3$, sonra $3 + 3 = 6$, sonra $6 + 4 = 10$ diye başlıyor ve 99 toplama yapmaları gerekiyor. Bir hikâyeye göre Carl Friedrich Gauss adlı bir çocuk, birkaç saniye sonra cevabı yazdı: 5050. Toplamı bu kadar çabuk nasıl bulabilirsiniz?

::: figure fig:gau-opening {fig=s20-gau-opening width=1}
1'den 100'e kadar sayılar bir sırada. İlk sayı ile son sayı bir çift oluşturur, ikinci sayı ile sondan ikinci sayı bir çift oluşturur ve böyle sürer. 50 çiftin her biri 101 eder.
:::

Kısa yol @fig:gau-opening içindeki resimde görülüyor. Sayıları sırayla toplamayın. Onları iki uçtan çiftler hâlinde toplayın: $1 + 100 = 101$, $2 + 99 = 101$, $3 + 98 = 101$ ve böyle devam ederek $50 + 51 = 101$. 50 çift var, bu yüzden toplam $50 \cdot 101 = 5050$ olur. Bu bölümde bu kısa yolu her aritmetik dizi için çalışır hâle getiriyoruz. Onu bir tiyatrodaki koltuklar, düşen bir taş ve tokalaşmalar için kullanıyoruz. Sonra soruyu tersine çevirip kaç terimin toplamının verilen sayıya eşit olduğunu buluyoruz.

::: note {for=teachers}
@sec:gau-story, Gauss'un okul hikâyesini en eski kaynağıyla anlatır ve çift kurma kısa yolunu, tek sayıda terim için de işleyen iki satır yöntemine dönüştürür. @sec:gau-triangular, S8'deki üçgensel sayılar için $\frac{n(n + 1)}{2}$ formülünü cebirle ve resimlerle ispatlar. @sec:gau-arith-series, bir dizinin ilk $n$ teriminin toplamını tanımlar ve aritmetik seri için iki formülü ispatlar. Ayrıca bir aritmetik dizinin toplamlarının ikinci dereceden bir kurala uyduğunu gösterir. @sec:gau-odd tek sayıları ve çift sayıları toplar. @sec:gau-backwards, ikinci dereceden bir denklemle toplamdan terim sayısını bulur. Bölümün olağan hatası terimleri bir eksik ya da fazla saymaktır: öğrencilerden formül kullanmadan önce terim sayısını yüksek sesle söylemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. 1'den $n$'ye kadar doğal sayıları bir resimle ve bir formülle toplamak;
2. bir aritmetik dizinin ilk $n$ teriminin toplamını, ilk ve son terimlerinden ya da ilk terimi ve ortak farkından bulmak;
3. bir aritmetik dizinin terimlerini bir birimlik hata yapmadan saymak;
4. tek sayıları ve çift sayıları toplamak, sonuçları resimlerle açıklamak;
5. verilen bir toplamı veren terim sayısını ikinci dereceden bir denklemle bulmak.

## Başlamadan önce

S8, Bölüm 2'den [[triangle-number|üçgensel sayıları]] ve [[square-number|kare sayıları]] bilmeniz gerekir. S15'ten bir [[quadratic-equation]] çözmeyi, çarpanlarına ayrılmadığında [[quadratic-formula]] ile çözmeyi bilmeniz gerekir. Bölüm 2'den [[arithmetic-sequence|aritmetik dizileri]], bunların [[common-difference|ortak farkını]] $d$ ve terimleri için $a_n = a_1 + (n - 1)d$ formülünü bilmeniz gerekir.

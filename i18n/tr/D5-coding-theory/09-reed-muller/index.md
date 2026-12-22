---
title: "Reed-Muller kodları"
source: content/D5-coding-theory/09-reed-muller/index.md
source_hash: "9f0d3ee3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mars yakınındaki bir uzay aracının vericisi zayıftır ve bitlerinin birçoğu yanlış ulaşır. 1969'da ve 1971'de üç uzay aracı, her seferinde 6 biti 32 bitlik kelimelerle gönderdi. Bu kod, 7 yanlış bitten oluşan her örüntüyü düzeltir. 64 kelime birbirinden nasıl bu kadar uzak olabilir ve en yakın kelime nasıl hızlı bulunur?

::: figure fig:rmc-opening {fig=d5-rmc-opening width=0.62}
Mariner 6, 7 ve 9 uzay araçlarının kodunun, uzunluğu 32 olan 64 kelimesi; her satırda bir kelime vardır. Koyu bir hücre 1'dir. İlk 32 satır, solda işaretli beş kelimenin toplamlarıdır; öteki satırlar bunların tümleyenleridir.
:::

Cevap yine bir değerler listesidir (@fig:rmc-opening). Bölüm 7'de polinomların tek bir değişkeni vardı ve cismin, uzunluk kadar büyük olması gerekiyordu. Şimdi polinomların birçok değişkeni vardır ve $\mathbb{F}_2$ cismi yeter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{F}_2^m$ üzerindeki her fonksiyonu bir polinom olarak yazmak ve katsayılarını hızlı bulmak;
- bir Reed-Muller kodunun boyutunu, en küçük uzaklığını ve dualini bulmak;
- $(u, u + v)$ kelimeleriyle iki kısa koddan uzun bir kod kurmak;
- çok değişkenli bir polinomun sıfırlarının sayısını sınırlamak;
- çoğunluk oylarıyla çözmek ve mertebesi 1 olan bir kodu hızlı bir dönüşümle çözmek;
- iletinin bir bitini, hasarlı bir kelimenin iki harfinden okumak.

## Ön koşullar

A4'ten çok değişkenli polinomlar gerekir. Bölüm 2'den dual kod, Bölüm 3'ten Hamming kodları, simpleks kodları ve genişletilmiş kodlar gerekir. Bölüm 4'ten Plotkin sınırı (@thm:cbd-plotkin) gerekir. Kısım 9.4, Bölüm 7'nin Reed-Solomon kodlarını kullanır.

---
title: "Girdi, kural, çıktı: tablolar"
source: content/S8-patterns-rules-and-data/04-input-rule-output/index.md
source_hash: "988599f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren bir karton kutudan bir makine yapıyor. Canan bir karta bir sayı yazıyor ve kartı soldan içeri koyuyor. İçerideki Eren sayıya bir şey yapıyor ve sağdan yeni bir kart çıkıyor. Canan 3'ü koyuyor ve 7 çıkıyor. 10'u koyuyor ve 21 çıkıyor. @fig:iro-opening makineyi gösteriyor. Canan “Makinen ne yapıyor?” diye soruyor. Eren “Bul bakalım” diyor.

::: figure fig:iro-opening {fig=s8-iro-opening width=1}
Eren'in kutu makinesi. 3 girince 7 çıkıyor, 10 girince 21 çıkıyor. İçerideki kural nedir?
:::

Bölüm 3'te 100. adımı bulmak için harfli bir kural kullandınız. Bu bölümde kurala bir makine gibi bakacaksınız: bir sayı girer, kural ona işlem yapar ve bir sayı çıkar. Girenleri ve çıkanları bir tabloya yazacaksınız. Sonra gizli bir kuralı tablosundan bulacak ve bir makineyi tersten çalıştıracaksınız.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir adımlı ya da iki adımlı bir sayı makinesini kullanmak;
- giren ve çıkan sayıların tablosunu doldurmak;
- bir makinenin kuralını tablosundan bulmak ve kuralı denemek;
- neyin girdiğini bulmak için bir makineyi tersten çalıştırmak;
- fiyatlar ve taksi ücretleri gibi günlük hayattaki kuralları kullanmak.

## Başlamadan önce

$3n + 1$ gibi harfli bir ifadenin değerini bulabiliyorsunuz (@sec:ltr-hundredth). Bölmenin çarpmanın ters işlemi (@sec:divide-with-the-tables), toplamanın da çıkarmanın ters işlemi olduğunu (@sec:undo-to-check) biliyorsunuz. Bir listenin sıçramasını bulabiliyorsunuz (@sec:nxt-find-jump).

::: note {for=parents}
Sayı makinesi, fonksiyonun sevimli bir resmidir: giren her sayı tek bir çıkan sayı verir. Girdi-çıktı tablosu bu bölümün ana aracıdır, çünkü Bölüm 6'daki grafiklere ve sonraki kitaplardaki fonksiyonlara götürür. Sık yapılan hatalar, tahmin edilen bir kuralı yalnızca tek bir sütunda denemek ve iki adımlı bir makineyi yanlış sırayla geri almaktır. Nasıl yardım edebilirsiniz: masada ya da arabada “Kuralı tahmin etme” oyununu oynayın ve çocuktan her tahmini sesli söylemeden önce bütün sütunlarda denemesini isteyin.
:::

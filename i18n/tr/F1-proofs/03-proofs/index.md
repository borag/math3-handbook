---
title: İspatlar
source: content/F1-proofs/03-proofs/index.md
source_hash: "311aca25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki tek sayıyı toplayın: $1 + 3 = 4$, $3 + 5 = 8$, $7 + 5 = 12$, $9 + 11 = 20$. Toplam her seferinde çifttir. Bir bilgisayar bir saniyede bir milyon ikiliyi kontrol edebilir ve aynı şeyi bulur. Bu, iki tek sayının toplamının her zaman çift olduğunu gösterir mi? Göstermez. Sonsuz sayıda ikili vardır ve bir milyon kontrol geri kalan bütün ikilileri açık bırakır. @sec:counterexamples, ilk kırk sayının her biri için bir asal sayı veren, sonra da bozulan bir formülü gösteriyor.

Şimdi her sayıyı, @fig:pf-even-odd içindeki gibi, ikişerli noktalar olarak çizin. Çift sayı, ikililerden oluşan bir sıradır. Tek sayı, ikililerden oluşan ve bir noktası artan bir sıradır. İki tek sayıyı bir araya getirin: artan iki nokta bir ikili daha oluşturur. Böylece toplam, hiçbir noktası artmayan bir ikililer sırası olur: çifttir.

::: figure fig:pf-even-odd {fig=f1-even-odd-dots width=0.9}
İkişerli noktalar olarak çift ve tek sayılar. (a) Çift sayı ikili noktalardan oluşur, tek sayının ise bir noktası artar. (b) İki tek sayının toplamı: artan iki nokta bir ikili oluşturur, bu yüzden toplam çifttir.
:::

Resim 7 ve 5 sayılarını kullanmaz. Herhangi iki tek sayı için aynı şekilde çalışır, bu yüzden sonsuz sayıdaki bütün durumları aynı anda kapsar. İspat tam olarak bunu yapar. İspat, bir önermenin yalnızca kontrol ettiğiniz durumlar için değil, söz ettiği her durum için doğru olduğunu gösteren bir gerekçeler zinciridir.

Bu bölüm size böyle zincirler yazmayı öğretir. Önce ispatın ne olduğuyla ve nelerden yararlanabileceğiyle başlar. Sonra ispatın dört biçimini gösterir: doğrudan ispat, karşıt tersle ispat, çelişkiyle ispat ve durumlara ayırarak ispat. Bunlarla, karesi 2 olan hiçbir kesir bulunmadığını ispatlarsınız. Bu olgu Yunanlıları şaşırtmıştı. Sonra bir önermenin yanlış olduğunu tek bir karşı örnekle nasıl göstereceğinizi öğrenirsiniz. Sonunda aynı ispatları, her adımı bir komut olan Lean'de görürsünüz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ispatın nelerden yararlanabileceğini söylemek: tanımlar, aksiyomlar ve daha önce ispatlanmış teoremler;
- tanımlardan yola çıkarak çift ve tek tam sayılarla doğrudan ispat yazmak;
- bir önermeyi karşıt tersiyle ispatlamak ve bu biçimin ne zaman yardımcı olduğunu söylemek;
- $\sqrt2$ sayısının irrasyonel olduğunu çelişkiyle ispatlamak;
- bir ispatı durumlara bölmek ve durumların bütün olasılıkları kapsadığını kontrol etmek;
- bir önermeyi karşı örnekle çürütmek;
- `intro`, `exact`, `apply`, `rcases` ve `by_contra` içeren kısa Lean ispatlarını okumak ve bunlardan birinin bir satırını değiştirmek.

## Ön koşullar

Bölüm 1 ve 2'yi bilmeniz gerekir: bağlaçlar, karşıt ters, niceleyiciler ve onların değillemesi. Okuldan $\mathbb{Z}$ tam sayılarını, kesirleri, cebir kurallarını ve Pisagor teoremini bilmeniz gerekir. Kalanlı bölmeyi de bilmeniz gerekir: her $n$ tam sayısı için $n = 2q + r$ olacak şekilde, $r$ sayısı 0 veya 1 olan $q$ ve $r$ tam sayıları vardır. Bölüm 8 bunu ispatlar.

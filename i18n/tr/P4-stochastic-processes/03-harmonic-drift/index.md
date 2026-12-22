---
title: "Harmonik fonksiyonlar, martingaller ve Foster-Lyapunov ölçütleri"
source: content/P4-stochastic-processes/03-harmonic-drift/index.md
source_hash: "bc98329c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sunucu her birim zamanda bir müşteriye hizmet verir ve bu süre içinde ortalama $\rho$ yeni müşteri gelir. $\rho < 1$ için, $x$ müşterilik bir sıranın boşalması, varışların öteki ayrıntıları ne olursa olsun, ortalama $x/(1 - \rho)$ zaman alır. Bu bölüm bunu tek bir kısa hesapla ispatlar: $x \ge 1$'den başlayınca sıranın bir adımdaki ortalama değişimi $\rho - 1$'dir. Aynı hesap, kuyruğun bir durağan dağılımı olduğunu gösterir, ama bu dağılımı hiç bulmaz.

Bölüm 2 böyle sorulara değişmez ölçülerle karar verdi. Bir değişmez ölçü sonsuz bir denklem sistemini çözer ve birçok zincir için bu sistemi çözen bir formül yoktur. Bu bölüm denklemlerin yerine eşitsizlikler koyar. Durumun bir $V$ fonksiyonunu seçeriz ve onun bir adımdaki ortalama değişimine bakarız. Bu değişimin sonlu bir kümenin dışındaki işareti, zincirin geçici mi, kalıcı mı, yoksa pozitif kalıcı mı olduğuna karar verir (@fig:drift-map). P3'teki martingaller, bir adım için olan eşitsizliği bütün yol hakkında bir önermeye çevirir.

::: figure fig:drift-map {fig=p4-drift-map width=1.0}
Bölümün tek diyagramda özeti. Her satırda solda durumun bir fonksiyonu, sağda onun ispatladığı şey vardır; okun yanındaki not ek koşulu ya da yöntemi söyler. Burada $F$ sonlu bir durum kümesidir ve bir fonksiyonun sürüklenmesi, onun bir adımdaki ortalama değişimidir. Mavi üç satır, bir $V \ge 0$ fonksiyonunun sürüklenmesini kullanır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ulaşma olasılığını ya da bir ortalama ulaşma zamanını, bir doğrusal sistemin negatif olmayan minimal çözümü olarak yazmak ve onu bir hata sınırıyla hesaplamak;
- kalıcılık ile geçicilik arasında karar vermek için negatif olmayan üst martingalleri kullanmak;
- $\mathbb{Z}^d$ üzerindeki rastgele yürüyüşün $d \ge 3$ için geçici olduğunu bir test fonksiyonuyla ispatlamak;
- bir fonksiyonun sürüklenmesini bulmak ve onu kalıcılığı ve pozitif kalıcılığı ispatlamak için kullanmak;
- ortalama ulaşma zamanlarını ve durağan ortalamaları, durağan dağılım olmadan, sürüklenme ile sınırlamak.

## Ön koşullar

P1'den [[recurrent-state|kalıcı]] ve [[transient-state|geçici durumlara]] ve Bölüm 12'deki ulaşma olasılıklarına ihtiyacınız var. P3'ten [[stopping-time|durma zamanlarına]] ve Wald özdeşliğine (Bölüm 10), [[supermartingale|üst martingallere]] ve onların yakınsaklığına (Bölüm 10 ve 11) ve [[strong-markov-property|güçlü Markov özelliğine]] (Bölüm 12) ihtiyacınız var. Bölüm 2'den $\tau_A$ ulaşma zamanına, $\tau_x^+$ dönüş zamanına ve pozitif kalıcılığı durağan dağılımlara bağlayan teoreme (@thm:cmc-positive-recurrence) ihtiyacınız var.

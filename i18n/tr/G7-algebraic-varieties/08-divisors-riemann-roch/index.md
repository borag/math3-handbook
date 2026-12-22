---
title: "Eğriler üzerinde bölenler ve Riemann-Roch teoremi"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/index.md
source_hash: "9a480b23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir eğri üzerinde kaç fonksiyon yaşar? Projektif doğru üzerinde sıfırları ve kutupları istediğiniz gibi seçebilirsiniz. Tek koşul, her biri mertebesiyle sayıldığında, sıfırların sayısının kutupların sayısına eşit olmasıdır (@fig:cdiv-opening). Pürüzsüz bir kübik eğri üzerinde aynı koşul gereklidir, ama yeterli değildir. Böyle bir kübik üzerinde, bir basit kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoktur. Peki verilen bir eğri üzerindeki bir fonksiyonun hangi sıfırları ve kutupları olabilir?

::: figure fig:cdiv-opening {fig=g7-cdiv-opening width=0.95}
Projektif doğru üzerindeki $f = t^2(t - 2)/(t - 1)$ fonksiyonu. $0$'da çift katlı bir sıfırı, $2$'de basit bir sıfırı, $1$'de basit bir kutbu ve $\infty$'da çift katlı bir kutbu vardır. $2$, $1$, $-1$ ve $-2$ mertebelerinin toplamı $0$'dır.
:::

Bu bölüm soruyu, cebirsel kapalı bir cisim üzerindeki bütün pürüzsüz projektif eğriler için, her karakteristikte yanıtlar. Sıfırlar ve kutuplar için olan dileği bir $D$ böleni olarak, yani noktaların tam sayı katsayılı sonlu bir toplamı olarak yazarız. Kutupları $D$'nin izin verdiğinden kötü olmayan fonksiyonlar, sonlu $l(D)$ boyutlu bir $L(D)$ vektör uzayı oluşturur. Riemann-Roch teoremi bu boyutu hesaplar:
$$ l(D) - l(K - D) = \deg D + 1 - g . $$
$g$ sayısı eğrinin cinsidir ve $K$, bir fonksiyonun böleni farkıyla, eğriye ait olan bir bölendir. Doğrunun cinsi $0$, pürüzsüz bir kübiğin cinsi $1$'dir.

İspat, eğrinin fonksiyonlarının cismini ve doğrusal cebiri kullanır. Ne bir integral ne de kulpları olan bir yüzey ortaya çıkar. Sonra teoremi eğrileri projektif uzaylara gömmek, cinsi $0$ ve $1$ olan bütün eğrileri betimlemek ve bir düzlem eğrisinin ve bir örtünün cinsini bulmak için kullanırız. Son kısım bu ispatı, $\mathbb{C}$ üzerindeki analizle yapılan ispatla karşılaştırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun, pürüzsüz bir eğrinin bir noktasındaki mertebesini ve fonksiyonun bölenini bulmak;
- eğrilerin bir morfizmasının derecesini bulmak ve liflerinin noktalarını katlılıklarıyla saymak;
- $L(D)$'nin boyutunu doğru üzerinde, bir kübik üzerinde ve $y^2 = h(x)$ eğrileri üzerinde elle ve bir programla hesaplamak;
- Riemann-Roch teoremini repartisyonlarla ispatlamak ve dört teriminin her birinin neyi saydığını söylemek;
- teoremi bir eğriyi gömmek ve küçük cinsli bir eğri için bir denklem bulmak için kullanmak;
- bir eğrinin cinsini diferansiyellerden, düzlemdeki derecesinden ya da bir örtüden bulmak.

## Ön koşullar

Bu kitaptan aşağıdaki bölümler gerekir.

- Bölüm 3: morfizmalar ve rasyonel dönüşümler, bir projektif varyetenin kapalı görüntüsü, fonksiyon cismi.
- Bölüm 4: sonlu morfizmalar ve tek bir denklemle belirlenen bir kümenin boyutu.
- Bölüm 5: pürüzsüz noktalar ve bir fonksiyonun pürüzsüz bir noktadaki kuvvet serisi.
- Bölüm 7: düzlem eğrileri üzerine Bézout ve Max Noether teoremleri, kesişim sayılarıyla birlikte. Bunlar Kısım 8.2, 8.3, 8.7 ve 8.8 için gerekir.

A2'den [[quotient-space|bölüm uzayları]] ve [[dual-space|dual uzaylar]] gerekir. A5'ten bir cisim genişlemesinin [[transcendence-degree|aşkınlık derecesi]], [[separable-extension|ayrılabilir genişlemeler]] ve [[field-trace|iz]] gerekir. [[nakayama-lemma|Nakayama lemması]] A6'dadır. A7'den [[local-ring|yerel halkalar]], [[integral-closure|tam kapanış]] (Bölüm 5) ve [[dedekind-domain|Dedekind bölgeleriyle]] birlikte [[discrete-valuation-ring|ayrık değerleme halkaları]] (Bölüm 10) gerekir. Kısım 8.10 sonuçları G6 ile karşılaştırır. Öteki bütün kısımları onsuz okuyabilirsiniz.

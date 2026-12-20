---
title: Diziler ve limitler
source: content/N1-calculus/02-sequences/index.md
source_hash: "e0e0c422"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki ikiye bölme $[1, 2]$, $[1, \tfrac32]$, $[\tfrac54, \tfrac32]$ diye devam eden aralıkları verdi ve bunların sol uçları olan $1, 1, \tfrac54, \tfrac{11}{8}, \dots$ sayıları $\sqrt{2}$'ye yaklaşır. Okulda böyle sayıların $\sqrt{2}$'ye “yaklaştığını” ya da ona “istediğiniz kadar yaklaştığını” söylerdiniz. Bu bölüm bu sözleri kontrol edilebilir bir tanıma dönüştürüyor. @fig:seq-sequence-plot, bir dizinin bu bölüm boyunca kullandığımız iki resmini gösteriyor.

::: figure fig:seq-sequence-plot {fig=n1-sequence-plot width=1}
$a_n = 1 + (-1)^{n+1}/n$ dizisi, yani $2, \tfrac12, \tfrac43, \tfrac34, \tfrac65, \dots$, iki biçimde çizilmiştir. (a) Sayı doğrusunda terimler 1'in çevresine iki yandan yığılır ama terimlerin sırası kaybolur. (b) İndis ekseni üzerinde $(n, a_n)$ noktaları olarak çizildiğinde sıra görünür kalır ve terimler 1 yüksekliğindeki kesikli doğruya yaklaşır.
:::

Tanım şunu söyler: her $\varepsilon > 0$ toleransı için, bir indisten itibaren her terim limite $\varepsilon$'dan daha az uzaklıktadır. Tanımda üç niceleyici vardır ve bölümün büyük kısmı bunları okuma ve kullanma alıştırmasıdır. Bir limitin tek olduğunu, yakınsak bir dizinin sınırlı olduğunu ve limitlerin toplam, çarpım, oran ve eşitsizliklerle uyumlu olduğunu ispatlıyoruz. Ardından sonraki bölümlerin tekrar tekrar kullandığı limitleri hesaplıyoruz: $1/n$, $r^n$, $\sqrt[n]{c}$, $\sqrt[n]{n}$ ve $n^k/r^n$. Bölüm, sınırsız büyüyen dizilerle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir dizinin verilen bir limite yakınsadığını tanımdan ispatlamak ve verilen bir $\varepsilon$ için bir $N$ indisi bulmak;
- tanımın değillemesini kullanarak bir dizinin yakınsamadığını ispatlamak;
- limit cebiriyle toplamların, çarpımların ve oranların limitlerini bulmak ve kuralların ne zaman uygulanamayacağını söylemek;
- sıkıştırma teoremini ve limitlerin sıralama özelliklerini kullanmak;
- $r^n$, $\sqrt[n]{c}$, $\sqrt[n]{n}$ ve $n^k/r^n$ için standart limitleri ifade etmek ve ispatlamak;
- sonsuza ıraksayan bir diziyi yalnızca sınırsız olan bir diziden ayırt etmek.

## Ön koşullar

Bölüm 1'e ihtiyacınız var: mutlak değer ve üçgen eşitsizliği (@thm:reals-triangle), Arşimet özelliği ve onun sonucu olan, büyük $n$ için $1/n < \varepsilon$ eşitsizliği (@cor:reals-one-over-n) ve $n$. dereceden kökler (@thm:reals-nth-root). F1'den niceleyiciler ve değillemeleri (F1, Bölüm 2), doğal sayılar üzerinde tanımlı fonksiyonlar olarak diziler (F1, Bölüm 5) ve Bernoulli eşitsizliği ile binom teoremiyle birlikte tümevarım (F1, Bölüm 7) gerekiyor.

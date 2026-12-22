---
title: "Kompakt Riemann yüzeyleri cebirsel eğrilerdir"
source: content/G6-riemann-surfaces/08-algebraic-curves/index.md
source_hash: "0657043b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Pürüzsüz bir projektif eğri kompakt bir Riemann yüzeyidir. Bu bölüm karşıtını ispatlar. Riemann-Roch, kompakt bir yüzeyi bir projektif uzaya gömmeye yetecek kadar meromorf fonksiyon verir (@fig:acrv-opening) ve görüntü, polinomların ortak sıfırlarının kümesidir. Meromorf fonksiyonların cismi de yüzeyi belirler. Demek ki kompakt Riemann yüzeyleri, $\mathbb{C}$ üzerindeki pürüzsüz projektif eğriler ve belirli cisimler tek bir kuramın üç biçimidir.

::: figure fig:acrv-opening {fig=g6-acrv-opening width=1}
Cinsi $2$ olan bir yüzey ve görüntüsünün bir kısmı. (a) Topolojik bir nesne olarak yüzey. (b) $y^2 = x^5 - 1$'in $(1 : x : x^2 : y)$ altındaki görüntüsünün gerçek noktaları, uzayda bir eğri. Gri eğri, bunun alt düzleme izdüşümüdür; $(x, x^2)$ noktalarından oluşan parabolün bir yayıdır.
:::

Kısım 8.1 bilinen üç eğriye bakar. Kısım 8.2 meromorf fonksiyonların cismini inceler. Kısım 8.3, $X$'i büyük dereceli bir bölenle gömer, Kısım 8.4 ise görüntünün pürüzsüz bir cebirsel eğri olduğunu ispatlar. Kısım 8.5 yüzeylerin ve fonksiyon cisimlerinin birbirini belirlediğini gösterir. Kısım 8.6 kanonik dönüşümü ve düzlem eğrilerinin cinsini, Kısım 8.7 kübikler üzerindeki grup işlemini inceler. Kısım 8.8 ve 8.9, Galois kuramına ve eliptik eğrilere bağlantılardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki meromorf fonksiyon arasında, elle ve Go paketi `curves` ile, bir polinom denklemi bulmak;
- bir bölenin bir gömme verip vermediğine boyutlarla karar vermek;
- kompakt bir Riemann yüzeyinin $\mathbb{P}^n$'deki görüntüsünün neden polinomlarla verildiğini açıklamak;
- yüzeylerin dönüşümlerinden fonksiyon cisimlerinin homomorfizmalarına ve geriye geçmek;
- cinsi en az $2$ olan bir yüzeyin kanonik dönüşümünü betimlemek ve hipereliptik durumu ötekilerden ayırt etmek;
- bir düzlem eğrisinin cinsini, derecesinden ve tekil noktalarının $\delta$ sayılarından bulmak;
- pürüzsüz bir kübik üzerinde noktaları toplamak.

## Ön koşullar

Pürüzsüz düzlem eğrilerine (@def:rsurf-projective-curve), bir dönüşümün derecesine (@thm:brc-degree), hipereliptik yüzeylere (@def:brc-hyperelliptic) ve bir cebirsel fonksiyonun yüzeyine (@thm:brc-algebraic-function) ihtiyacınız var. Ayrıca bir diferansiyelin derecesine (@thm:sdf-degree), bir doğrusal sistemin dönüşümüne (@thm:divl-linear-system-map) ve sonuçlarıyla birlikte Riemann-Roch teoremine (@thm:rroc-riemann-roch) ihtiyacınız var. Yalnızca Kısım 8.7 Bölüm 7'yi, yani Abel teoremini (@thm:ajac-abel) ve @thm:ajac-genus-one teoremini kullanır. A2'den bir cisim genişlemesinin derecesine ve kule yasasına (@thm:fld-tower), A4'ten bir kesirler cismi üzerindeki indirgenemez polinomlara (@prop:pring-irreducible-over-fraction-field) ihtiyacınız var.

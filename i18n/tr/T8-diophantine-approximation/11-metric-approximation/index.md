---
title: Metrik Diofant yaklaşımı ve Duffin-Schaeffer teoremi
source: content/T8-diophantine-approximation/11-metric-approximation/index.md
source_hash: "d5942de2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele bir gerçek sayı seçin. Kesirler ona ne kadar iyi yaklaşır? Bundan önceki bölümler $e$ ya da $\sqrt[3]2$ gibi verilmiş sayıları ele aldı ve orada sorular zordur. Hemen hemen her sayı için ise cevaplar eksiksizdir: onları bir seri belirler. @fig:dmet-union iki seriyi gösteriyor. Birincinin aralıkları $[0, 1)$ aralığının gittikçe daha fazlasını örter, ikincininkiler ise $1000$'e kadar olan paydalar için yalnızca yaklaşık üçte birini örter.

::: figure fig:dmet-union {fig=t8-dmet-union width=0.85}
Paydaları $10$ ile $Q$ arasında olan sadeleşmiş kesirlerin çevresindeki, yarıçapı $\frac1{q^2\log q}$ (üstteki eğri) ve $\frac1{q^2(\log q)^2}$ (alttaki eğri) olan aralıkların birleşiminin ölçüsü, $Q \leq 1000$ için. Kesikli eğriler uzunlukların toplamlarıdır.
:::

Duffin ve Schaeffer'in teoremini ispatlıyoruz ve soruyu her fonksiyon için karara bağlayan Koukoulopoulos ve Maynard teoremini ifade ediyoruz. Sonra sıfır ölçülü kümelerin içine bakıyoruz. Bir Cantor kümesi onların boyutunu bulur ve iki oyunculu bir oyun, sıfır ölçülü bir kümenin bütün ötelemeleriyle kesişebileceğini gösterir. Son kısımlar birkaç sayıyı aynı anda ele alır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- hemen hemen her sayının verilen nitelikte sonsuz çoklukta yaklaşımı olup olmadığına bir seriyle karar vermek;
- cevabın her zaman “hemen hemen hepsi” ya da “hemen hemen hiçbiri” olduğunu ispatlamak;
- verilen bir yaklaşım mertebesine sahip sayıların Hausdorff boyutunu hesaplamak;
- kötü yaklaşılabilir sayılar için Schmidt oyununu oynamak;
- Khinchin ve Groshev teoremini en az iki değişken için ispatlamak.

## Ön koşullar

N6'dan Borel ve Cantelli lemması (@prop:mct-borel-cantelli), yoğunluk noktaları (@thm:ldiff-density) ve kütle dağılımı ilkesi (@thm:haus-mass-distribution) gerekir. T1'den $\varphi$ fonksiyonu ve değerlerinin ortalaması (@prop:arf-phi-sum) gerekir. Bölüm 1-3 kötü yaklaşılabilir sistemleri (@def:dgeo-bad), irrasyonellik üssünü (@def:dcfr-irrationality-exponent) ve Liouville sayılarını verdi.

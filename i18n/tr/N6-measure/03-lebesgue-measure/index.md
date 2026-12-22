---
title: "Dış ölçü ve Lebesgue ölçüsünün inşası"
source: content/N6-measure/03-lebesgue-measure/index.md
source_hash: "40f2be7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aralık olmayan bir gerçek sayı kümesinin uzunluğu nedir? @fig:omeas-opening bunu bulmanın bir yolunu gösteriyor. $E$ kümesi, bir aralık ile $0.9$'a doğru yığılan bir nokta dizisinin birleşimidir. $E$'yi açık aralıklarla örteriz ve uzunluklarını toplarız. Bir aralık $0.80$ toplamını verir, iki aralık $0.70$ verir ve her noktanın çevresine kısa bir aralık koyan bir örtü $0.41$ verir. Daha iyi her örtü daha küçük bir toplam verir ve hiçbir örtü, aralık kısmının uzunluğu olan $0.3$'ten daha iyisini yapamaz. Bütün örtüler üzerindeki en iyi toplam $E$'nin dış ölçüsüdür ve bu bölüm onu Lebesgue ölçüsüne dönüştürür.

::: figure fig:omeas-opening {fig=n6-omeas-opening width=0.9}
Alttaki doğru üzerinde $E = [0.2, 0.5] \cup \{0.9 - 0.3 \cdot 2^{-n} : n \ge 0\} \cup \{0.9\}$ kümesi ve $E$'nin açık aralıklarla üç örtüsü. Yukarıdan başlayarak toplamlar $0.8$, $0.7$ ve $0.40875$'tir. Son örtü, $n \le 5$ için her $0.9 - 0.3 \cdot 2^{-n}$ noktasının çevresine uzunluğu $0.04 \cdot 2^{-n}$ olan bir aralık, geri kalanın çevresine de uzunluğu $0.01$ olan tek bir aralık koyar. Noktaların çevresindeki daha kısa aralıklar toplamı $0.3$'e doğru iter.
:::

Bölüm 1, $\mathbb{R}$'nin bütün alt kümelerinde bir uzunluk tanımlanamayacağını gösterdi ve Bölüm 2 bir $\sigma$-cebirin ve bir ölçünün çerçevesini verdi. Bu bölüm çerçeveyi doldurur. Dış ölçü her kümeye bir büyüklük verir ama toplamsal değildir (@sec:omeas-outer). Carathéodory testi, dış ölçünün üzerinde toplamsal olduğu kümeleri seçer (@sec:omeas-caratheodory) ve aralıklar için bu, Borel kümelerini içeren bir $\sigma$-cebir üzerinde Lebesgue ölçüsünü verir (@sec:omeas-lebesgue, @sec:omeas-regularity). Aynı inşa her ön ölçüyü genişletir (@sec:omeas-extension), artan ve sağdan sürekli her fonksiyon için bir ölçü verir (@sec:omeas-stieltjes) ve $\mathbb{R}^n$'de de işler (@sec:omeas-rn). Son kısım, P1'in ispatsız kabul ettiği düzgün dağılımın var olduğunu ispatlar (@sec:omeas-link-p1).

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örtülerden dış ölçüleri hesaplamak ve bir aralığın dış ölçüsünün uzunluğuna eşit olduğunu ispatlamak;
- Carathéodory testini geçen kümelerin bir $\sigma$-cebir oluşturduğunu ve bu $\sigma$-cebirin Borel kümelerini içerdiğini ispatlamak;
- ölçülebilir bir kümeyi bir kompakt küme ile bir açık küme arasına sıkıştırmak;
- bir ön ölçüyü bir ölçüye genişletmek ve artan, sağdan sürekli bir fonksiyonun Lebesgue-Stieltjes ölçüsünü kurmak;
- düzlemsel bir ölçüyü sınırlamak için dyadik kareleri saymak ve Lebesgue ölçüsünü Jordan içeriğiyle karşılaştırmak;
- Lebesgue ölçüsünün, $\mathbb{R}^n$ üzerinde $m([0, 1]^n) = 1$ olan ve öteleme altında değişmez olan tek ölçü olduğunu ispatlamak.

## Ön koşullar

Bölüm 2'den $\sigma$-cebirlere (@def:salg-sigma-algebra), Borel kümelerine (@def:salg-borel), ölçülere (@def:salg-measure) ve bunların monoton dizilerdeki sürekliliğine (@thm:salg-continuity), ayrıca sıfır kümelerine (@def:salg-null-set) ihtiyacınız var. N3'ten sıfır ölçülü kümelere (@def:leb-measure-zero) ve bir aralığın sıfır ölçülü olmadığını söyleyen teoreme (@thm:leb-interval-not-null) ihtiyacınız var. Ayrıca şişman Cantor kümesine (@prop:leb-fat-cantor), Cantor kümesine (@def:cpt-cantor-set, @thm:cpt-cantor-set) ve Cantor fonksiyonuna (@prop:bv-cantor-function) ihtiyacınız var. N2'den Heine ve Borel teoremine (@thm:heine-borel) ve Jordan içeriğine (@def:content-zero, @def:jordan-measurable) ihtiyacınız var. Son kısım P1'den dağılım fonksiyonlarını ve kantil fonksiyonlarını kullanır (@def:distribution-function, @def:quantile-function).

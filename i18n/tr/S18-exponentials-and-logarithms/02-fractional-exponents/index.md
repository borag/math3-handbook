---
title: "Kökler ve kesirli üsler"
source: content/S18-exponentials-and-logarithms/02-fractional-exponents/index.md
source_hash: "aa7c6b55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S12, Bölüm 7'de, $2 \text{ m}^3$ hacmindeki küp biçimli bir su deposunun ayrıtını bulmuştunuz. Bu ayrıt 2'nin küpkökü olan $\sqrt[3]{2}$ sayısıdır ve yaklaşık 1.26 m'dir. S15'te $2^3$, $2^0$ ve $2^{-3}$ gibi tam sayı üslü kuvvetleri (üslü ifadeleri) öğrendiniz. @fig:rtx-opening su deposunu ve 2'nin bu kuvvetlerini gösterir.

::: figure fig:rtx-opening {fig=s18-rtx-opening width=1}
(a) Hacmi $1 \text{ m}^3$ olan bir küp ve hacmi $2 \text{ m}^3$ olan bir küp yan yana. İkincisinin ayrıtı $\sqrt[3]{2} \approx 1.26$ m'dir. (b) $-2$ ile 2 arasındaki tam sayı üsler $n$ için $\left(n, 2^n\right)$ noktaları. $x = \frac{1}{3}$ noktasındaki içi boş nokta $\sqrt[3]{2}$ yüksekliğindedir. Bu, 2'nin bir kuvveti midir?
:::

2'nin, $\sqrt[3]{2}$ sayısını veren bir kuvveti var mıdır? $\left(a^m\right)^n = a^{mn}$ kuralı bir ipucu verir. $2^{1/3}$ bir anlam taşıyorsa $\left(2^{1/3}\right)^3 = 2^{1} = 2$ olur. Demek ki $2^{1/3}$ su deposunun ayrıtı olmalıdır.

Bu bölümde her dereceden kökü tanımlıyoruz: karekökler, küpkökler, dördüncü dereceden kökler ve daha fazlası. Köklerle ilgili kuralları ispatlıyoruz. Sonra pozitif bir $a$ tabanı için $a^{1/n}$ ve $a^{m/n}$ kuvvetlerine bir anlam veriyoruz ve üs kurallarının doğru kaldığını ispatlıyoruz. Sonunda negatif tabanı neden şimdilik dışarıda bıraktığımızı görüyoruz.

::: note {for=teachers}
S12, Bölüm 7'deki küpkök, bu bölümün modelidir. Kısım 1, $n$. dereceden kökü tanımlar ve çift ve tek $n$ için $x^n = c$ denkleminin çözümlerini sayar. Kısım 2, köklerle ilgili kuralları tek bir sonuçtan çıkarır: her pozitif sayının yalnızca bir pozitif $n$. dereceden kökü vardır. Kısım 3, üs kurallarının $a^{1/n} = \sqrt[n]{a}$ eşitliğini zorunlu kıldığını gösterir, Kısım 4 ise $a^{m/n}$ ifadesini tanımlar ve rasyonel üsler için kuralları ispatlar. Köklerin varlığı, S15'te karekökler için yapıldığı gibi gerçek sayı doğrusundan alınır; geri kalan her önermenin bir ispatı vardır. Kısım 4'teki $(-8)^{1/3}$ ve $(-8)^{2/6}$ tuzağı, kitabın rasyonel üsleri pozitif tabanlara ayırmasının nedenidir. Buna zaman ayırın.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. küpkökleri ve $n$. dereceden kökleri, $n$ tek sayı olduğunda negatif sayılarınkileri de, bulmak;
2. $x^4 = 81$ ve $x^5 = -32$ gibi denklemleri çözmek ve $x^n = c$ denkleminin kaç gerçek çözümü olduğunu söylemek;
3. kökleri çarpmak, bölmek ve sadeleştirmek, örneğin $\sqrt[3]{54} = 3\sqrt[3]{2}$;
4. $8^{2/3} = 4$ ve $27^{-1/3} = \frac{1}{3}$ gibi rasyonel üslü kuvvetleri hesaplamak;
5. rasyonel üsler için üs kurallarını kullanmak ve tabanın neden pozitif olması gerektiğini açıklamak.

## Başlamadan önce

S12, Bölüm 7'den küpkökü (@def:sqr-cube-root) bilmeniz gerekir. S15, Bölüm 1'den tam sayı üslü kuvvetleri ve kurallarını (@thm:exp-laws-integers) bilmeniz gerekir. S15, Bölüm 2'den karekökü, kurallarını (@prop:surd-product ve @prop:surd-quotient) ve en sade kök biçimini bilmeniz gerekir. S17, Bölüm 6'dan birebir fonksiyon fikrini bilmeniz gerekir.

---
title: Bir niceliğin yüzdesi
source: content/S9-ratio-and-rate/06-percent/03-percent-of-a-quantity.md
source_hash: "b0fd8e5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir torbada 240 g pirinç var ve Mai bunun %30'unu pişiriyor. Kaç gram pişiriyor? Cevap, bildiğiniz bir bütünün bir parçasıdır. Yüzde şeridi parçayı, bütünü ve yüzdeleri tek bir resimde gösterir.

## Yüzde şeridi

::: definition def:pct-percent-bar (Yüzde şeridi) {lean="none: the name of a picture; the propositions of this chapter state the facts about the numbers"}
**Yüzde şeridi**, bir bütünü gösteren ve boyunca bir çift sayı doğrusu bulunan bir şerittir. %0'dan %100'e kadar yüzdeler şeridin üstünde, 0'dan bütüne kadar miktarlar şeridin altındadır. Parça, 0'dan kendi yüzdesine kadar boyanır.
:::

Yüzde şeridi bir çift sayı doğrusudur, bu yüzden @sec:two-scales kısmındaki kurallar geçerlidir. %0, 0'ın üstündedir; %100, bütünün üstündedir ve eşit yüzde adımları eşit miktar adımlarının üstündedir. @fig:pct-bar içindeki resim pirinç torbasını gösteriyor.

::: figure fig:pct-bar {fig=s9-pct-bar width=1}
240 g pirinçlik bir torba için yüzde şeridi. %100, 240 g'ın üstündedir. %10, şeridin onda biridir ve 24 g'ın üstündedir. Boyalı parça %30'dur, yani %10'luk üç adımdır ve 72 g'ın üstündedir.
:::

%10, bütünün onda biridir, bu yüzden 240 g'ın %10'u $240 \div 10 = 24$ g eder. %30, %10'luk 3 adımdır, yani $3 \times 24 = 72$ g eder. Mai 72 g pirinç pişiriyor.

## Adım adım

%10, %5 ve %1'lik adımlarla %1, %2, %3 gibi bütün yüzdeler bulunabilir. %10, bütünün 10'a bölünmesidir; %5, %10'un yarısıdır ve %1, bütünün 100'e bölünmesidir. @fig:pct-steps içindeki resim 60'ın %35'ini bu yolla buluyor.

::: figure fig:pct-steps {fig=s9-pct-steps width=1}
Adım adım 60'ın %35'i. 60'ın %10'u 6'dır, bu yüzden %30'u 18'dir. %5, %10'un yarısıdır, yani 3'tür. Böylece %35, $18 + 3 = 21$ eder.
:::

Adımlar @prop:dnl-add önermesini kullanır: uç uca konan %30'luk bir adım ile %5'lik bir adım 18 ile 3'ün üstündedir, bu yüzden %35, $18 + 3 = 21$'in üstündedir. Adımlar büyüklük için bir kontrol de verir: %35, üçte birden biraz fazladır ve 21 de 60'ın üçte birinden biraz fazladır.

::: example ex:pct-steps-tip (Bir fiyatın bir parçası)
Bir montun fiyatı 80 lira. Bir dükkân fiyatın %15'ini hediye kartı olarak geri veriyor. Hediye kartının değeri ne kadar?

80 liranın %10'u 8 liradır. %5, bunun yarısıdır, yani 4 liradır. Böylece %15, $8 + 4 = 12$ lira eder. Hediye kartının değeri 12 liradır.
:::

::: example ex:pct-steps-one (%1'lik adımlar)
300 kg'ın %23'ünü bulun.

300 kg'ın %1'i $300 \div 100 = 3$ kg'dır. %10'u 30 kg'dır, bu yüzden %20'si 60 kg'dır. %3'ü $3 \times 3 = 9$ kg'dır. Böylece %23'ü $60 + 9 = 69$ kg eder.
:::

## Tek bir çarpmayla

Adımlar işe yarar ama sayılar zor olduğunda bir kural daha hızlıdır.

::: proposition prop:pct-of (Bir niceliğin yüzdesi)
Bir $x$ niceliğinin $\%p$'si $\tfrac{p}{100} \times x$'tir.
:::

::: proof
$x$ için yüzde şeridini çizin. Bu, bilinen çifti 100 ile $x$ olan bir çift sayı doğrusudur: 100, $x$'in üstündedir. @prop:dnl-same-ratio uyarınca $p$ yüzdesinin altındaki miktar $\tfrac{x}{100} \times p$'dir. Bu sayı $\tfrac{p}{100} \times x$ ile aynıdır, çünkü ikisi de $p \times x \div 100$'dür.
:::

Böylece 240 g'ın %30'u $\tfrac{30}{100} \times 240 = 0.3 \times 240 = 72$ g eder. Bu, adımların verdiği sonuçla aynıdır. Ondalık gösterimle: 450 g'ın %17'si $0.17 \times 450 = 76.5$ g eder.

::: example ex:pct-over-100 (Bütünden fazla)
Bir bitki 40 cm boyundaydı. Şimdi boyu, o boyun %125'i. Bitkinin şimdiki boyu ne kadar?

40 cm'nin %125'i $1.25 \times 40 = 50$ cm eder. Yüzde 100'den büyük, bu yüzden cevap 40 cm'den büyüktür. Olması gereken de budur.
:::

## Yüzde ile niceliğin yer değiştirmesi

Bazı problemleri kolaylaştıran bir olgu var. 50'nin %8'i kaçtır? Öbür yönden bakın: 8'in %50'si kaçtır? 8'in yarısı 4'tür. @fig:pct-swap içindeki resim iki cevabın aynı olduğunu gösteriyor.

::: figure fig:pct-swap {fig=s9-pct-swap width=1}
Parçası aynı olan iki yüzde şeridi. Üstte: bütün 50'dir ve %8'i 4'tür. Altta: bütün 8'dir ve %50'si 4'tür.
:::

::: proposition prop:pct-swap (Yüzde ile niceliğin yer değiştirmesi)
Her $p$ ve $x$ sayısı için $x$'in $\%p$'si, $p$'nin $\%x$'ine eşittir.
:::

::: proof
@prop:pct-of uyarınca $x$'in $\%p$'si $\tfrac{p}{100} \times x = \tfrac{p \times x}{100}$'dür ve $p$'nin $\%x$'i $\tfrac{x}{100} \times p = \tfrac{x \times p}{100}$'dür. $p \times x$ ile $x \times p$ çarpımları eşittir, bu yüzden iki sayı eşittir.
:::

Böylece 75'in %4'ü, 4'ün %75'idir ve bu 3 eder. 25'in %12'si de 12'nin %25'idir, yani 12'nin dörtte biridir: 3.

::: pitfall pit:pct-not-subtract (Yüzde, çıkarılacak bir sayı değildir)
Leo 60'ın %20'sini bulmak istiyor ve $60 - 20 = 40$ yazıyor. Bu yanlıştır. Yüzde, 100'e bir orandır, niceliğin bir miktarı değildir. 60'ın %20'si $\tfrac{20}{100} \times 60 = 12$'dir. Leo %20 çıkarıldıktan sonra kalan parçayı istiyorsa bu $60 - 12 = 48$'dir ve 60'ın %80'idir.
:::

::: check chk:pct-of
1. 140'ın %10'unu, %5'ini ve %15'ini bulun.
2. 250 m'nin %36'sını bulun.
3. Yer değiştirmeyi kullanarak 50'nin %16'sını bulun.
4. Bir kutu fayansın kütlesi 12 kg. Bu kütlenin %150'si kaç kg eder?
:::

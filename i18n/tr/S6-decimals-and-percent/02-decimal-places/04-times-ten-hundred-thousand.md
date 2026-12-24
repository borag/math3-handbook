---
title: 10, 100 ve 1000 ile çarpma
source: content/S6-decimals-and-percent/02-decimal-places/04-times-ten-hundred-thousand.md
source_hash: "935ef705"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başında Canan, bir kâğıt 0.1 mm kalınlığındaysa 10 kâğıtlık yığının ne kadar yüksek olduğunu sormuştu. Şimdi onun sorusunu her ondalık gösterim için cevaplıyoruz.

## Bir parçanın on kopyası

$10 \times 0.04$ kaçtır? @fig:dpl-ten-copies içindeki resme bakın. (a) içinde 10 sütunun her birinde 4 hücre boyalıdır. Bir sütun onda birdir ve onun 4 hücresi 0.04 eder, yani kare 0.04'ün 10 kopyasını gösterir. (b) içinde aynı 40 hücre 4 tam sütunu doldurur. 4 sütun, 4 tane onda birdir.

::: figure fig:dpl-ten-copies {fig=s6-dpl-ten-copies width=0.8}
$10 \times 0.04 = 0.4$ neden doğrudur? (a) 4 tane yüzde birin on kopyası, her sütunda 4 hücre. (b) Aynı 40 hücre 4 sütunu doldurur, bunlar 4 tane onda birdir.
:::

Demek ki $10 \times 0.04 = 0.4$. 4 rakamı yüzde birler basamağındaydı, şimdi onda birler basamağında. Bir basamak sola kaydı. @prop:dpl-ten-of-each de bunu söyler: 10 tane yüzde bir, 1 tane onda bir eder, yani 4 tane yüzde birin 10 katı 4 tane onda bir eder.

## Rakamlar kayar, nokta yerinde kalır

Şimdi @fig:dpl-times-chart içindeki resme bakın. Her satır, üstündeki satırın 10 katıdır. Her rakam bir basamak sola kayar, nokta ise yerinden oynamaz.

::: figure fig:dpl-times-chart {fig=s6-dpl-times-chart width=1}
0.347, 3.47, 34.7 ve 347 satırlarını içeren bir basamak tablosu. Her satır, üstündeki satırın 10 katıdır. Oklar her rakamı, bir basamak solundaki aynı rakama bağlar.
:::

::: proposition prop:dpl-times-power (10, 100 ve 1000 ile çarpmak)
Bir ondalık gösterimi 10 ile çarpmak için her rakamı bir basamak sola kaydırın. 100 ile çarpmak için her rakamı iki basamak sola kaydırın. 1000 ile çarpmak için her rakamı üç basamak sola kaydırın. Nokta olduğu yerde kalır.
:::

::: proof (Neden işe yarar)
@prop:dpl-place-worth gereğince her basamak, sağındaki basamağın 10 katı değerindedir. 10 ile çarptığımızda sayının her parçası 10 kat büyür. Böylece 3 tane onda bir, 3 birlik olur, 4 tane yüzde bir, 4 tane onda bir olur ve böyle devam eder: her rakam solundaki basamağa geçer. 100 ile çarpmak, önce 10 ile sonra yine 10 ile çarpmaktır, bu yüzden her rakam iki basamak kayar. 1000 ile çarpmak, 10 ile üç kez çarpmaktır, bu yüzden her rakam üç basamak kayar.
:::

Birçok kişinin kullandığı ifadeyle “nokta sağa kayar”. Cevap aynıdır, ama yerini değiştiren rakamlardır. Nokta her zaman birler basamağından hemen sonra gelir.

::: example ex:dpl-paper-stack (Canan'ın kâğıt yığınları)
Bir kâğıt 0.1 mm kalınlığındadır.

- 10 kâğıt: $10 \times 0.1 = 1$. 1 rakamı onda birler basamağından birler basamağına geçer. Yığın 1 mm yüksekliğindedir.
- 100 kâğıt: $100 \times 0.1 = 10$. 1 rakamı iki basamak kayarak onlar basamağına gelir. Yığın 10 mm yüksekliğindedir.
- 1000 kâğıt: $1000 \times 0.1 = 100$. 1 rakamı üç basamak kayarak yüzler basamağına gelir. Yığın 100 mm yüksekliğindedir.

@fig:dpl-opening içindeki resim de bunu gösterir.
:::

::: example ex:dpl-fill-zeros (Boş basamaklara sıfır yazılır)
$1000 \times 0.52$ değerini bulun. 5 onda birler basamağında, 2 yüzde birler basamağındadır. Her rakamı üç basamak sola kaydırın: 5 yüzler basamağına, 2 onlar basamağına gider. Birler basamağı boş kalır, oraya 0 yazarız: $1000 \times 0.52 = 520$.
:::

::: example ex:dpl-times-hundred (Bir ondalık gösterimi 100 ile çarpmak)
$100 \times 0.026$ değerini bulun. 2 rakamı yüzde birler basamağından birler basamağına, 6 rakamı binde birler basamağından onda birler basamağına geçer. Demek ki $100 \times 0.026 = 2.6$. Kesirlerle kontrol edin: $100 \times \frac{26}{1000} = \frac{2600}{1000} = \frac{26}{10} = 2.6$.
:::

::: pitfall pit:dpl-add-zero (Sona sıfır eklemek)
Doğal sayılar için hızlı bir yol biliyorsunuz: $25 \times 10 = 250$, yani “sona bir sıfır ekle”. Bu, ondalık gösterimlerde işe yaramaz. Kim $2.5 \times 10 = 2.50$ yazıyor. Ama 2.50, 2.5 ile aynı sayıdır. Doğru cevap 25'tir: 2 rakamı onlar basamağına, 5 rakamı birler basamağına geçer. Sıfırları değil, rakamları kaydırın.
:::

::: check chk:dpl-times
1. $10 \times 6.3$, $100 \times 6.3$ ve $1000 \times 6.3$ değerlerini bulun.
2. $100 \times 0.007$ değerini bulun.
3. Bir madenî para 1.85 mm kalınlığındadır. Bu paralardan 100 tanesinin oluşturduğu yığın ne kadar yüksektir?
:::

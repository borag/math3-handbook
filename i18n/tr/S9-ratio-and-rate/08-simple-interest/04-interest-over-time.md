---
title: Zamana göre faiz
source: content/S9-ratio-and-rate/08-simple-interest/04-interest-over-time.md
source_hash: "c0bf9535"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her borç tam yıllar sürmez. Bir dükkân 6 aylığına borç verebilir, bir banka da 3 ay için faiz ödeyebilir. Oran yine bir yıllık orandır. Bu yüzden süreyi yılın bir parçası olarak yazarsınız.

## Aylar

Bir yılda 12 ay vardır. Bu yüzden 6 ay yılın $\tfrac{6}{12} = \tfrac{1}{2}$ kadarıdır, 3 ay ise yılın $\tfrac{3}{12} = \tfrac{1}{4}$ kadarıdır. @fig:sint-months içindeki resim, yıllık %10 ile 1200 liranın faizini ay ay gösteriyor.

::: figure fig:sint-months {fig=s9-sint-months width=1}
Yıllık %10 ile 1200 liranın faizi. 12 ay 120 lira kazandırır, yani 1 ay 10 lira, 6 ay 60 lira kazandırır.
:::

12 aylık faiz, 1200 liranın %10'udur, yani 120 liradır. Faiz süreyle orantılıdır (@prop:sint-proportional). Bu yüzden 1 ay $120 \div 12 = 10$ lira kazandırır, 6 ay ise $6 \times 10 = 60$ lira kazandırır.

::: proposition prop:sint-months (Aylar için faiz)
Bir $P$ anaparasının yıllık $\%r$ ile $m$ aylık basit faizi $P \times \tfrac{r}{100} \times \tfrac{m}{12}$ olur.
:::

::: proof
$m$ ay, yılın $\tfrac{m}{12}$ kadarıdır. @prop:sint-formula önermesinde $t = \tfrac{m}{12}$ alın.
:::

::: example ex:sint-three-months (Kısa bir borç)
Bir dükkân yıllık %4 ile 3 aylığına 3000 lira borç veriyor. Faiz kaç lira olur?

$I = 3000 \times \tfrac{4}{100} \times \tfrac{3}{12} = 120 \times \tfrac{1}{4} = 30$ lira.
:::

::: pitfall pit:sint-months-as-years (Aylar yıl değildir)
Leo, %4 ile 3000 liranın 3 aylık faizini $3000 \times \tfrac{4}{100} \times 3 = 360$ lira diye buluyor. Süre olarak 3'ü kullandı ama süre 3 yıl değil, 3 aydır. Doğru faiz 30 liradır. Büyüklük kontrolü işe yarar: bir yıldan kısa bir borç, bir yıllık faiz olan 120 liradan az tutar.
:::

## Basit faizin grafiği

@fig:sint-graph içindeki resim, Mai'nin yıllık %5 ile 5 yıl bankada duran 2000 lirasını iki grafikte gösteriyor. Birinci grafik faizi gösteriyor. İkinci grafik bankadaki parayı gösteriyor.

::: figure fig:sint-graph {fig=s9-sint-graph width=1}
Yıllık %5 ile 2000 lira. (a) Süreye göre faiz: noktalar 0'dan geçen bir doğru üzerindedir ve her yıl 100 lira ekler. (b) Süreye göre toplam para: noktalar 0'dan değil, 2000'den başlayan bir doğru üzerindedir.
:::

Faiz $100 \times t$ lira olur, yani süreyle orantılıdır. Noktaları 0'dan geçen bir doğru üzerindedir. Toplam para $2000 + 100 \times t$ lira olur. Bu noktalar da bir doğru üzerindedir, çünkü her yıl aynı 100 lira eklenir. Ama doğru 2000'den başlar. Toplam para süreyle orantılı değildir: 2 yılda toplam para 2200 lira olur, 1 yıl sonraki paranın iki katı olmaz.

::: example ex:sint-two-savers (Aynı grafikte iki banka hesabı)
Mai 2000 lirayı yıllık %5 faizle bankaya yatırıyor. Leo 1500 lirayı yıllık %10 faizle bankaya yatırıyor. Kaç yıl sonra paraları eşit olur?

Mai'nin parası yılda 100 lira, Leo'nun parası yılda 150 lira artar. Leo 500 lira geriden başlar ve her yıl aradaki farkı $150 - 100 = 50$ lira kapatır. Bu yüzden paraları $500 \div 50 = 10$ yıl sonra eşit olur. O zaman her birinde $2000 + 10 \times 100 = 3000$ lira vardır.
:::

::: check chk:sint-time
1. Yıllık %5 ile 2400 liranın 6 aylık basit faizini bulun.
2. Yıllık %3 ile 6000 liranın 8 aylık basit faizini bulun.
3. 1000 lira, yıllık %6 ile basit faiz kazanıyor. 1, 2, 3 ve 4 yıl sonraki toplam parayı yazın. Toplam para süreyle orantılı mıdır?
:::

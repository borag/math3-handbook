---
title: Ortak katlar ve ortak bölenler
source: content/S4-big-numbers/08-factors-and-multiples/05-fmul-common.md
source_hash: "ffa30401"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki sayının ortak katları da, ortak bölenleri de olabilir. Bu kısımda iki listenin ortak sayılarını bulacak ve çarpanlarla bir oyun oynayacaksınız.

## Ortak katlar

Canan bardakları 4'lü paketlerle, tabakları 6'lı paketlerle alıyor. Bardak ve tabak sayısının aynı olmasını istiyor. Alabileceği en küçük sayı kaçtır?

Bardak sayıları 4'ün katlarıdır: 4, 8, 12, 16, 20, 24 ve böyle devam eder. Tabak sayıları 6'nın katlarıdır: 6, 12, 18, 24 ve böyle devam eder. @fig:s4-fmul-two-lines içindeki resme bakın. Dörderlik sıçramalar da altışarlık sıçramalar da 12'ye ve 24'e varır.

::: figure fig:s4-fmul-two-lines {fig=s4-fmul-two-lines width=0.9}
Üstteki doğruda dörderlik, alttaki doğruda altışarlık sıçramalar. İkisi de 12'ye ve 24'e varır.
:::

Her iki listede de bulunan bir sayıya 4 ile 6'nın **ortak kat**ı denir. 4 ile 6'nın ortak katları 12, 24, 36 ve böyle devam eder. İlki 12'dir. Böylece Canan 12 bardak ve 12 tabak alır: 3 paket bardak ve 2 paket tabak.

::: example ex:fmul-six-eight (6'lı ve 8'li paketler)
Ekmekler 6'lı paketlerle, sosisler 8'li paketlerle satılıyor. Eren, ekmek ve sosis sayısının aynı olmasını istiyor. En küçük sayıyı bulun.

*Cevap.* 8'in katları 8, 16, 24, 32 ve böyle devam eder. Her birini 6'nın katları listesinde kontrol edin: 8 değil, 16 değil, 24 evet, çünkü $4 \times 6 = 24$. Demek ki en küçük ortak kat 24'tür: 4 paket ekmek ve 3 paket sosis.
:::

::: pitfall pit:fmul-product (Her zaman çarpım değil)
Eren, 4 ile 6'nın ilk ortak katının $4 \times 6 = 24$ olduğunu söylüyor. 24 bir ortak kattır ama ilki değildir: ondan önce 12 gelir. İki sayının çarpımı her zaman bir ortak kattır, ama daha küçük bir ortak kat olabilir.
:::

## Ortak bölenler

Kim'in 24 kırmızı ve 36 mavi boncuğu var. Boncukları birbirinin aynısı olan torbalara koymak istiyor ve hiç boncuk artmamalı. Kaç torba yapabilir?

Torba sayısı hem 24'ün hem 36'nın bir çarpanı olmalıdır. @fig:s4-fmul-venn içindeki resimde 24'ün ve 36'nın çarpanları iki halkanın içinde. İki halkada da bulunan sayılar ortadadır.

::: figure fig:s4-fmul-venn {fig=s4-fmul-venn width=0.65}
Sol halkada 24'ün çarpanları, sağ halkada 36'nın çarpanları. 1, 2, 3, 4, 6 ve 12 ortak bölenleri, halkaların kesiştiği yerdedir.
:::

Her iki sayının da çarpanı olan bir sayıya **ortak bölen** denir. 24 ile 36'nın ortak bölenleri 1, 2, 3, 4, 6 ve 12'dir. Böylece Kim 1, 2, 3, 4, 6 ya da 12 torba yapabilir. En büyük sayı 12'dir, yani 24 ile 36'nın *en büyük ortak böleni*. 12 torbayla her torbada $24 \div 12 = 2$ kırmızı ve $36 \div 12 = 3$ mavi boncuk olur.

::: example ex:fmul-twelve-eighteen (12 ile 18'in ortak bölenleri)
12 ile 18'in ortak bölenlerini ve en büyük ortak böleni bulun.

*Cevap.* 12'nin çarpanları 1, 2, 3, 4, 6 ve 12'dir. 18'in çarpanları 1, 2, 3, 6, 9 ve 18'dir. İki listede de bulunan sayılar 1, 2, 3 ve 6'dır. Demek ki ortak bölenler 1, 2, 3 ve 6'dır ve en büyük ortak bölen 6'dır.
:::

## Oyun: Çarpan oyunu

Oyuncular: 2. 1'den 30'a kadar sayıların altışarlık 5 satır hâlinde yazıldığı bir tahta ve iki farklı renkte kalem gerekir.

1. A oyuncusu boş bir sayı seçer ve onu boyar.
2. B oyuncusu, o sayının henüz boş olan bütün çarpanlarını, sayının kendisi hariç, boyar.
3. Boş çarpanı kalmamış bir sayıyı seçemezsiniz.
4. Sonra B bir sayı seçer, A onun boş çarpanlarını boyar. Sırayla devam edin.
5. Kimse sayı seçemediğinde her oyuncu kendi rengindeki sayıları toplar. Toplamı büyük olan kazanır.

@fig:s4-fmul-game içindeki resimde üç turdan sonraki bir tahta var. A 29'u seçti, B 1'i aldı. Sonra B 25'i seçti, A 5'i aldı. Sonra A 27'yi seçti, B 3 ile 9'u aldı.

::: figure fig:s4-fmul-game {fig=s4-fmul-game width=0.85}
Üç turdan sonra çarpan oyunu. A oyuncusunun sayılarında içi boyalı daireler var: 29, 5 ve 27. B oyuncusunun sayılarında kalın halkalar var: 1, 25, 3 ve 9.
:::

Oyun hakkında konuşun. 29 neden A için iyi bir ilk sayıydı? 30'u erken seçmek neden kötüdür?

::: check chk:fmul-common
1. 3 ile 4'ün ilk iki ortak katını bulun.
2. 20 ile 30'un bütün ortak bölenlerini bulun.
3. Çarpan oyununda başlangıçta hangi sayı diğer oyuncuya daha çok kazandırır: 29 mu, 30 mu?
:::

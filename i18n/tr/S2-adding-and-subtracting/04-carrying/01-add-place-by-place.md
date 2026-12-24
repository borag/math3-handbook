---
title: Basamak basamak toplayın
source: content/S2-adding-and-subtracting/04-carrying/01-add-place-by-place.md
source_hash: "c4f92169"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan'ın 34 deniz kabuğu var. Kim ona 25 kabuk veriyor. Canan'ın şimdi kaç kabuğu var? $34 + 25$ işlemini bulalım.

34'ü, @fig:carry-place-by-place (a) içindeki gibi 3 çubuk ve 4 küçük küple kurun. 25'i, (b) içindeki gibi 2 çubuk ve 5 küçük küple kurun. Sonra (c) içindeki gibi bir araya getirin. Çubukları çubukların, küçük küpleri küçük küplerin yanına koyun.

::: figure fig:carry-place-by-place {fig=s2-carry-place-by-place width=1}
Bloklarla $34 + 25$. (a) 34, 3 çubuk ve 4 küçük küptür. (b) 25, 2 çubuk ve 5 küçük küptür (beyaz). (c) Birlikte 5 çubuk ve 9 küçük küp eder.
:::

Çubukları sayın: $3 + 2 = 5$ çubuk, yani 5 onluk. Küçük küpleri sayın: $4 + 5 = 9$ birlik. Böylece birlikte 5 onluk ve 9 birlik eder, bu da 59'dur. Canan'ın 59 kabuğu var ve $34 + 25 = 59$.

Onlukları onluklarla, birlikleri birliklerle topladınız. Daha büyük sayıları da aynı yolla toplayabilirsiniz. $243 + 152$ için yüzlükleri yüzlüklerle, onlukları onluklarla, birlikleri birliklerle toplayın.

::: proposition prop:carry-place-by-place (Basamak basamak toplayın)
İki sayıyı toplamak için birlikleri birliklerle, onlukları onluklarla ve yüzlükleri yüzlüklerle toplayın. Bu toplamların her biri 9 ya da daha küçükse, bunlar cevabın rakamlarıdır.
:::

::: proof (Neden işe yarar)
Her sayı, yüzlüklerinden, onluklarından ve birliklerinden oluşur (@prop:hundreds-tens-ones). Bir toplamın parçalarını istediğiniz sırayla toplayabilirsiniz (@sec:any-order). Bu yüzden birlikleri bir araya, onlukları bir araya ve yüzlükleri bir araya getirebilirsiniz. Bir toplam 9 ya da daha küçükse tek rakamlıdır ve kendi basamağının rakamıdır.
:::

## Alt alta yazın

Blokları her seferinde kurmanız gerekmez. Sayıları @fig:carry-columns içindeki gibi alt alta yazın. Birlikler birliklerin, onluklar onlukların, yüzlükler yüzlüklerin altına gelir. Küçük Y, O ve B harfleri basamakları gösterir. Altlarına bir çizgi çizin.

::: figure fig:carry-columns {fig=s2-carry-columns width=0.3}
Alt alta $243 + 152$. Y, O ve B harfleri yüzleri, onları ve birleri gösterir.
:::

Birliklerle başlayın: $3 + 2 = 5$. 5'i çizginin altına, birler basamağına yazın. Sonra onluklar: $4 + 5 = 9$. Sonra yüzlükler: $2 + 1 = 3$. Böylece $243 + 152 = 395$.

::: example ex:carry-books (Bir raf dolusu kitap)
Bir rafta 126 kitap var. Öğretmen rafa 32 kitap daha koyuyor. Rafta kaç kitap var? 32'yi 126'nın altına yazın, 2 de 6'nın altında olsun. Birlikler: $6 + 2 = 8$. Onluklar: $2 + 3 = 5$. Yüzlükler: 1, çünkü 32'nin yüzlüğü yok. Böylece 158 kitap var.
:::

::: pitfall pit:carry-line-up (Her rakamı kendi basamağına yazın)
Kim $34 + 5$ işlemini yazarken 5'i 3'ün altına yazıyor. $3 + 5 = 8$ topluyor ve 84 yazıyor. Ama 5, 5 birliktir, 5 onluk değil. 4'ün altına gelmelidir. O zaman $4 + 5 = 9$ birlik eder ve 3 onluk kalır. Böylece $34 + 5 = 39$. Sayıları sağdan hizalayın: birlikler birliklerin altına.
:::

::: check chk:carry-place-by-place
1. $52 + 36$ işlemini bulun.
2. $415 + 273$ işlemini bulun.
3. $61 + 7$ işlemini alt alta yazın. 7 nereye gelir? Cevabı bulun.
:::

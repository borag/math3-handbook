---
title: Alt alta toplayın
source: content/S2-adding-and-subtracting/06-columns/02-add-in-columns.md
source_hash: "64080be8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi Canan ile Eren şenliğin biletleri için $468 + 357$ işlemini yapıyor. 357'yi 468'in altına, birlikleri birliklerin altına gelecek şekilde yazıyorlar. Sonra @fig:col-add-steps içindeki gibi sağdan başlayarak her seferinde bir basamağı topluyorlar.

::: figure fig:col-add-steps {fig=s2-col-add-steps width=0.85}
$468 + 357$, her seferinde bir basamak. Renkli sütun, üzerinde çalıştığınız basamaktır. (a) Birlikler: $8 + 7 = 15$. (b) Onluklar: $1 + 6 + 5 = 12$. (c) Yüzlükler: $1 + 4 + 3 = 8$.
:::

Birlikler: $8 + 7 = 15$. Bu, 1 onluk ve 5 birliktir. 5'i birler basamağına yazın ve onlukların üstüne küçük bir 1 yazın. Onluklar: $1 + 6 + 5 = 12$. Bu, 1 yüzlük ve 2 onluktur. 2'yi onlar basamağına yazın ve yüzlüklerin üstüne küçük bir 1 yazın. Yüzlükler: $1 + 4 + 3 = 8$. Demek ki $468 + 357 = 825$ eder ve şenlikte 825 bilet satılmıştır.

Bu toplama yoluna **alt alta toplama** denir. Bunun her adımını Bölüm 4'te yaptınız. Şimdi bütün adımları tek seferde yapabilirsiniz.

::: proposition prop:col-add-steps (Alt alta toplama)
Sayıları birlikler birliklerin altına gelecek şekilde yazın. Birliklerden başlayın ve her seferinde bir basamak sola gidin. Her basamakta rakamları ve varsa elde olan 1'i toplayın. Toplam 9 ya da daha azsa yazın. Toplam 10 ya da daha fazlaysa birler basamağındaki rakamını yazın ve 1'i sonraki basamağa elde olarak aktarın. Sonunda son eldeyi yeni bir rakam olarak yazın.
:::

::: proof (Neden işe yarar)
Her basamak ayrı ayrı toplanır, bu yüzden toplam, iki sayının parçalarının toplamıdır (@prop:carry-place-by-place). Elde, bir basamaktaki on birimi sonraki basamaktaki bir birimle değiştirir ve bu değişim toplamı değiştirmez (@prop:carry-next-place). Son basamaktan sonra her rakam 9 ya da daha azdır, bu yüzden rakamlar cevabı verir.
:::

::: example ex:col-three-carries (Bine kadar)
$574 + 426$ kaç eder? Birlikler: $4 + 6 = 10$. 0 yazın ve 1'i elde olarak aktarın. Onluklar: $1 + 7 + 2 = 10$. 0 yazın ve 1'i elde olarak aktarın. Yüzlükler: $1 + 5 + 4 = 10$. 0 yazın ve 1'i binler basamağına elde olarak aktarın. Demek ki $574 + 426 = 1000$ eder.
:::

::: example ex:col-no-carry-tens (Bir elde, sonra elde yok)
$239 + 145$ kaç eder? Birlikler: $9 + 5 = 14$. 4 yazın ve 1'i elde olarak aktarın. Onluklar: $1 + 3 + 4 = 8$. Elde yok. Yüzlükler: $2 + 1 = 3$. Demek ki $239 + 145 = 384$ eder.
:::

::: pitfall pit:col-start-left (Birliklerden başlayın)
Eren, $468 + 357$ işlemine soldan başlıyor. Yüzler basamağına $4 + 3 = 7$, onlar basamağına $6 + 5 = 11$ yazıyor. Şimdi eldeki yüzlüğü yazacak yeri kalmıyor, çünkü 7 zaten yazılmış. Birliklerden başlarsanız her elde, henüz işlem yapmadığınız bir basamağa gider. Alt alta toplama bu yüzden sağdan sola doğru yapılır.
:::

::: check chk:col-add-steps
1. $356 + 279$ işlemini yapın.
2. $608 + 195$ işlemini yapın.
3. Bir dükkân pazartesi 287, salı 348 elma satıyor. İki günde kaç elma satar?
:::

---
title: Kontrol için işlemi geri alın
source: content/S2-adding-and-subtracting/07-check-and-estimate/01-undo-to-check.md
source_hash: "98bcdfce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, $604 - 278$ işlemini alt alta yapıyor ve 326 buluyor. Doğru mu? Aynı çıkarmayı yeniden yapabilir. Ama bir hata yaptıysa aynı hatayı yine yapabilir. Daha iyi bir kontrol ters yönden gider.

Parçaları ve bütünü düşünün (@sec:parts-and-whole). $604 - 278 = 326$ işleminde bütün 604'tür. Bir parça 278, öbür parça 326'dır. Bu yüzden iki parça bütünü oluşturmalıdır: $326 + 278$ toplamı 604 olmalıdır. Kim alt alta toplar. Birlikler: $6 + 8 = 14$. 4 yazın, 1 elde var. Onluklar: $1 + 2 + 7 = 10$. 0 yazın, 1 elde var. Yüzlükler: $1 + 3 + 2 = 6$. Toplam 604'tür, bu yüzden Kim'in cevabı doğrudur. @fig:est-undo içindeki (a) bu kontrolü gösteriyor.

::: figure fig:est-undo {fig=s2-est-undo width=0.9}
Kontrol etmek için adımı geri alın. (a) 278 çıkarın, sonra 278 ekleyin: 604'e geri dönersiniz. (b) 357 ekleyin, sonra 357 çıkarın: 468'e geri dönersiniz.
:::

278 çıkarıp sonra 278 eklemek sizi başlangıca getirir. Toplamak, çıkarmayı geri alır. Aynı şekilde, (b) içinde olduğu gibi, çıkarmak da toplamayı geri alır. Toplamak ve çıkarmak ters adımlardır.

::: proposition prop:est-undo (Kontrol için geri alın)
$a - b = c$ ise $c + b = a$ olur. $a + b = c$ ise $c - b = a$ olur. Böylece bir farkı bir toplamla, bir toplamı da bir farkla kontrol edebilirsiniz.
:::

::: proof (Neden işe yarar)
$a - b = c$ işleminde bütün $a$'dır, parçaları $b$ ve $c$'dir. İki parça birlikte bütünü oluşturur, bu yüzden $c + b = a$ olur. $a + b = c$ işleminde bütün $c$'dir, parçaları $a$ ve $b$'dir. Bütünden bir parçayı çıkarırsanız öbür parça kalır, bu yüzden $c - b = a$ olur.
:::

::: example ex:est-check-sum (Bir toplamı kontrol edin)
Fuarda $468 + 357 = 825$ bilet satıldı (@sec:add-in-columns). Kontrol: $825 - 357$. Birlikler: bir onluk bozun, $15 - 7 = 8$. Onluklar: bir yüzlük bozun, $11 - 5 = 6$. Yüzlükler: $7 - 3 = 4$. İlk sayı olan 468'i bulursunuz. Demek ki 825 doğrudur.
:::

::: example ex:est-find-mistake (Bir kontrol hatayı bulur)
Eren, $52 - 17 = 45$ diyor. Kontrol: $45 + 17 = 62$. Bu 52 değil, bu yüzden 45 yanlıştır. Eren yeniden bakıyor ve hatasını buluyor: birliklerde 7'den 2'yi çıkarmış. Doğru cevap 35'tir ve $35 + 17 = 52$.
:::

::: pitfall pit:est-check-wrong-number (Doğru sayıyı geri ekleyin)
Kim, $604 - 278 = 326$ işlemini kontrol ediyor. $326 + 604$ işlemini yapıyor ve 930 buluyor. Bu 604 değil, bu yüzden cevabının yanlış olduğunu düşünüyor. Ama yanlış sayıyı eklemiş. “278 çıkarın” adımını geri almak için bütünü değil, 278'i geri ekleyin. Kontrol $326 + 278$ işlemidir.
:::

::: check chk:est-undo
1. $731 - 285 = 446$ işlemini bir toplamla kontrol edin. Doğru mu?
2. $389 + 247 = 626$ işlemini bir farkla kontrol edin. Doğru mu? Değilse doğru cevabı bulun.
3. $900 - 362 = 538$ işlemini hangi toplam kontrol eder?
:::

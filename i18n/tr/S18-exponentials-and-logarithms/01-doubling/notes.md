---
title: Notlar
source: content/S18-exponentials-and-logarithms/01-doubling/notes.md
source_hash: "16525581"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Satranç tahtası hikâyesi eskidir ve birçok biçimde anlatılır. Yaklaşık 1000 yılında âlim el-Biruni, birçok halkın takvimlerini anlattığı kitabında tahtadaki pirinci hesapladı. 63 kez ikiyle çarpmadı. Kare aldı: 2. karedeki sayı 2'dir, bunun karesi 3. karedeki sayıdır, onun karesi 5. karedeki sayıdır ve böyle devam ederek 33. karede $2^{32} = 4\,294\,967\,296$ bulunur. Bir kez daha kare almak $2^{64}$ verir ve toplam ondan bir eksiktir: $18\,446\,744\,073\,709\,551\,615$ tane [@biruni1879]. Onun hesabı @fig:dbl-sum içinde gösterilen özelliği kullanır: her kare, kendinden önceki bütün karelerin toplamından bir tane fazla pirinç içerir. @exr:dbl-squaring onun adımlarını izler (@fig:dbl-biruni).

::: figure fig:dbl-biruni {fig=s18-dbl-biruni width=0.55}
El-Biruni'nin kare alma zinciri. İşaretli 2, 3, 5, 9, 17 ve 33. karelerde 2, 4, 16, 256, $65\,536$ ve $2^{32}$ tane vardır. İşaretli her karedeki sayı, kendinden önceki işaretli karedeki sayının karesidir.
:::

1202 yılında Fibonacci, satranç tahtasındaki ikiye katlamayı Liber Abaci adlı kitabına koydu. Bu kitap Hint-Arap rakamlarının Avrupa'da yayılmasında büyük rol oynamıştır. Aynı bölümde onun tavşan problemi de vardır [@sigler2002, Bölüm 12]. 1883 yılında Édouard Lucas, Hanoi kuleleri bulmacasını çıkardı. Efsanesi 64 altın diskten söz eder. Bunlar için $2^{64} - 1$ hamle gerekir ve bu, yine satranç tahtasının sayısıdır [@lucas1893]. @exr:dbl-hanoi bunu ispatlar.

@prop:dbl-bernoulli eşitsizliği, onu sonsuz seriler üzerine çalışmasında kullanan Baselli Jacob Bernoulli'nin adını taşır. Şans üzerine kitabı Ars conjectandi, ölümünden sonra, 1713'te yayımlandı [@bernoulli1713]. Bernoulli ayrıca gitgide daha sık faiz getiren parayı da inceledi. Bölüm 6 bu soruyu $e$ sayısına kadar izler.

## Buradan nereye

Bu bölümdeki bütün üsler tam sayıdır. @sec:dbl-back-in-time sonundaki soru, yani bir dakikalık adım için çarpan, köklere ihtiyaç duyar. Bölüm 2 onları ve kesirli üsleri tanımlar. Bölüm 3 bütün gerçek sayı üslere geçer, Bölüm 4 ise $y = a \cdot b^x$ ifadesini bir fonksiyon olarak çizer. Bölüm 5 bir çarpanla büyümeyi paraya uygular. Bölüm 10 büyümeyi ve azalmayı, ikiye katlanmak ya da yarılanmak için geçen süreyle ölçer. “Kendinizi sınayın” kutularındaki “kaç adım sonra?” sorusu logaritmalarla çözülür. Bu, Bölüm 7'nin konusudur.

Bu bölümdeki $a, ab, ab^2, \dots$ dizileri geometrik dizilerdir. $1 + 2 + \dots + 2^{n-1}$ ise bir geometrik dizinin ilk $n$ teriminin toplamıdır. S20 Diziler ve Seriler kitabı ikisini de inceler ve @prop:dbl-bernoulli ispatındaki yöntemi tümevarım adıyla ele alır. @sec:dbl-linear kısmındaki yarış N1 Analiz'de yeniden karşımıza çıkar. Orada $b > 1$ için $b^x$ ifadesinin, $x$ büyüdükçe $x$'in her kuvvetini geçtiği ispatlanır. Simmons [@simmons1981] ve Axler [@axler2012] aynı konuyu üniversite matematiğine hazırlık dersi (precalculus) için işler, Wu [@wu2020c] ise öğretmenler için açıklar.

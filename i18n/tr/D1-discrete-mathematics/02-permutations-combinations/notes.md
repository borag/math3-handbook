---
title: Notlar
source: content/D1-discrete-mathematics/02-permutations-combinations/notes.md
source_hash: "e941c3c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Seçimlerin sayılması, kombinatoriğin en eski sonuçlarından biridir. Hindistan'daki yazarlar, Avrupa'dan çok yüzyıl önce tatları ve kokuları karıştırmanın yollarını ve bir dizenin uzun ve kısa hecelerinin dizilişlerini saymıştı. On ikinci yüzyılda Bhaskara II, bu bölümün ispatladığı sıralama ve seçim kurallarını verdi. 1321'de Levi ben Gerson, $n!$, $n^{\underline{k}}$ ve $\binom{n}{k}$ formüllerini tümevarıma yakın bir akıl yürütmeyle ispatladı. [@knuth2011, Kısım 7.2.1.7] bu tarihi ayrıntılı olarak anlatır.

@alg:next-permutation içindeki, sözlük sırasında bir sonraki permütasyonu bulan kural, on dördüncü yüzyıl Hindistan'ında Narayana Pandita'ya dayanır ve birçok kez yeniden bulunmuştur [@knuth2011, Kısım 7.2.1.2]. B. R. Heap yöntemini 1963'te yayımladı [@heap1963]. Bu yöntem, bir permütasyondan ötekine en az işlemle geçerek bütün permütasyonları gerektiren programlar içindi.

Kısım 6'daki toplar ve kutular tablosu, G.-C. Rota'nın 1960'lardaki derslerine dayanır. [@stanley2012, Kısım 1.9] onu “on iki katlı yol” adıyla tanıttı. Tablo, sayma kombinatoriğinin ilk yarısının haritasıdır: her hücre bir teoriye çıkar.

@exr:sel-burnside içindeki formül, W. Burnside'ın 1897 tarihli kitabından [@burnside1897] ötürü Burnside lemması diye anılır. Burnside bunu G. Frobenius'a atfetmiştir ve A. Cauchy de onu daha önce biliyordu. Alıştırmadaki ispatı, Bölüm 1'deki gibi ikililerin iki yoldan sayılmasıdır. Lemma, yalnızca dönmeleri değil, nesneleri herhangi bir simetri grubu farkıyla sayar ve Polya'nın sayma teorisi onun üzerine kurulur.

## Buradan nereye

Bölüm 3, $\binom{n}{k}$ ifadesinin iki anlamını karşılaştırır ve özdeşlikleri sayarak ispatlar. Bunların birçoğunda Kısım 2'deki kafes yollarını kullanır. Bölüm 5 örten fonksiyonları sayar ve on iki katlı yolun bir hücresini doldurur, Bölüm 8 ise hücreleri Stirling sayıları ve bölüntülerle doldurur. Bölüm 7, yıldızlar ve çubukları $1/(1 - x)^n$ ifadesinin katsayıları olarak yeniden bulur. P1 Olasılık, kart, zar ya da komite içeren her problemde bu bölümdeki sayımları kullanır. D2 Kombinatorik, Kısım 5'teki bölme kuralını simetri altında Polya'nın sayma teorisine genişletir ve A2, bir kümenin permütasyonlarını bir grup olarak inceler.

## Başka kitaplar

[@lovasz2003, Bölüm 1 ve 3] aynı sayımları aynı hızda, bilmecelerle birlikte ele alır. [@levin2019, Bölüm 1] çevrimiçi ücretsizdir ve yıldızlar ve çubuklar ile kafes yolları üzerine çok sayıda alıştırma içerir. [@graham1994, Bölüm 5] binom ve multinom katsayılarını bu bölümdeki azalan faktöriyel gösterimiyle işler. [@stanley2012, Bölüm 1] on iki katlı yolu eksiksiz anlatır. [@knuth2011, Kısım 7.2.1] permütasyonları ve kombinasyonları listeleyen programlar için başvuru kaynağıdır.

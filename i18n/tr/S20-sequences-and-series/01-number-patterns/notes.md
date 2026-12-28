---
title: Notlar
source: content/S20-sequences-and-series/01-number-patterns/notes.md
source_hash: "0f3728ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İnsanlar sayı örüntülerini uzun zamandır topluyor, ama bugün bir katalog bunların çoğunu bir arada tutuyor. 1964 başında N. J. A. Sloane Cornell'de lisansüstü öğrencisiydi ve karşılaştığı dizileri kartlara yazmaya başladı. İlk kitabı A Handbook of Integer Sequences 1973'te 2372 dizi ile çıktı. Simon Plouffe ile birlikte yazdığı ikinci kitap The Encyclopedia of Integer Sequences 1995'te 5487 dizi ile çıktı. 1996'da koleksiyon On-Line Encyclopedia of Integer Sequences adıyla internete taşındı ve bugün 400 000'den fazla dizi içeriyor [@oeis2026]. oeis.org adresine bir dizinin ilk terimlerini yazın. Site, bu terimlerle başlayan dizileri, formüllerini ve onlara götüren problemleri verir (@fig:npt-timeline).

::: figure fig:npt-timeline {fig=s20-npt-timeline width=0.9}
Sloane'un dizi koleksiyonu: 1964'ün kartlarından bugünün sitesine.
:::

Kısa bir başlangıç için arama birçok cevap verir ve @sec:npt-many-rules kısmının dersi budur. Daire probleminin $1, 2, 4, 8, 16, 31$ terimleri katalogda A000127 dizisi olarak, @sec:npt-many-rules kısmındaki formülle birlikte yer alır.

1988'de Richard Guy, “The strong law of small numbers” başlıklı bir makale yazdı. Makale, ilk terimleri bir örüntü düşündüren 35 dizi verir ve okura hangi örüntülerin geçerli olduğunu sorar. Bir dairenin bölgeleri onun örneklerinden biridir [@guy1988]. Onun bu dersi kısaca söyleyişi şudur: küçük sayılar, kendilerinden istenen pek çok şey için yetmez. Conway ve Guy bölgeleri bir resimle sayar ve $1 + \frac{n(n-1)}{2} + \frac{n(n-1)(n-2)(n-3)}{24}$ formülünü bulur [@conway1996, s. 76-79].

Bir dizinin farkları, integraller yerine toplamların bulunduğu, diziler için bir hesabın başlangıcıdır. Graham, Knuth ve Patashnik bunu geliştirir [@graham1994, Kısım 2.6]. Gelfand ve Shen, bu türden birçok problemle okul öğrencileri için cebire bir giriş sunar [@gelfand1993]. Zeitz ise küçük durumlara nasıl bakılacağını ve sonra örüntünün nasıl ispatlanacağını açıklar [@zeitz2017].

## Buradan nereye

Bu cildin geri kalanı özel dizi türlerini inceler. Bölüm 2 farkları sabit olan dizileri, yani aritmetik dizileri ele alır ve Bölüm 3 onların terimlerini toplar (@thm:gau-sum). Bölüm 4 oranı sabit olan dizileri ele alır ve Bölüm 5 onların terimlerini birikim ve krediler için toplar. Bölüm 6 toplamları $\sum$ işaretiyle yazar ve @exr:npt-sums alıştırmasındaki fikir orada bir teleskopik toplama dönüşür. Bölüm 7 dizileri, Fibonacci sayılarında olduğu gibi, bir adım kuralıyla tanımlar. Bölüm 8 tümevarımla ispatı verir. Bu araç, bir örüntüyü her $n$ için geçerli bir sonuca dönüştürür. Bölüm 9, kareler toplamı için @exr:npt-cubes alıştırmasındaki üçüncü farkları kullanır. Bölüm 10 ve 11 sonsuz sayıda terimi toplar ve @sec:npt-behaviour kısmındaki bir sayıya yaklaşma fikri, sonsuz bir serinin toplamını verir.

N1 Analiz, bir sayıya yaklaşma fikrini dizinin limitiyle kesin hâle getirir. Daire probleminde yapılan sayma, F1'deki binom katsayılarını kullanır ve D1, adım kurallarını ve sonlu farkları daha derinlemesine inceler.

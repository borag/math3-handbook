---
title: Notlar
source: content/G1-topology/04-connected-spaces/notes.md
source_hash: "7e71039e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

N3, bağlantılı kümenin bugünkü tanımının nasıl ortaya çıktığını anlatır. N. J. Lennes bu tanımı 1911'de, düzlemin kümeleri için, ayrılmış kümeler cinsinden verdi [@lennes1911]. @exr:tcon-lennes alıştırması onun biçimini bizimkiyle karşılaştırır. Felix Hausdorff bağlantılılığı 1914'te genel topoloji üzerine yazılan ilk kitaba koydu [@hausdorff1914]. Orada bir kümenin bileşenlerini onun en büyük bağlantılı alt kümeleri olarak tanımladı. Bağlantılı kümelerin yerine açık-kapalı kümeleri koyarak yarı bileşenleri de tanımladı. Yani @prop:tcon-quasi içindeki ikili, konunun kendisi kadar eskidir.

Bronisław Knaster ve Kazimierz Kuratowski, 1921 tarihli uzun bir makalede bileşenleri ve kesim noktalarını inceledi [@knasterkuratowski1921]. Örnekleri arasında, bir nokta çıkarıldığında noktalara dağılan bağlantılı kümeler de vardı. Bu örnekler, bağlantılı bir uzayın bir aralıktan ne kadar uzak olabileceğini gösterdi. Tarak uzayı ve topoloğun sinüs eğrisi, aynı türden daha uysal örneklerdir. Kompakt bir Hausdorff uzayında bileşenlerin ve yarı bileşenlerin aynı olması Šura-Bura'ya aittir. [@engelking1989, Teorem 6.1.23] bunu @exr:tcon-sura-bura içindeki biçimiyle verir.

## Buradan nereye

Bölüm 5 kompaktlığı ekler ve onunla birlikte @exr:tcon-compact-quasi içindeki durumu da getirir. Bölüm 12, dönüşümlerin oluşturduğu bir uzayın ne zaman yol bağlantılı olduğunu sorar. Bu, iki dönüşümün bir dönüşümler yoluyla birleştirilip birleştirilemeyeceği sorusudur. Bu soru homotopi teorisinin başlangıcıdır: G5, temel grubu ilmekler ve onların deformasyonları cinsinden tanımlar. Temel grup $\mathbb{R}^2$ ile $\mathbb{R}^3$'ü birbirinden ayırır, bağlantılılık ise bunu yapamaz. Karmaşık analizde N5, düzlemin açık ve bağlantılı kümeleri olan bölgeler üzerinde çalışır. Orada @thm:tcon-open-path-connected, integraller için yollar sağlar.

## Başka kitaplar

[@munkres2000, Bölüm 3], bağlantılı ve yol bağlantılı uzayları, bileşenleri, yol bileşenlerini ve yerel bağlantılılığı ele alır. Alıştırmalarında tarak uzayı ve topoloğun sinüs eğrisi vardır. [@engelking1989, Bölüm 6], bağlantılılığı derinlemesine işler. Yarı bileşenleri, kalıtsal olarak bağlantısız uzayları ve kontinuumları da kapsar. Mathlib'de bir uzay `ConnectedSpace` olduğunda, bir küme de `IsConnected` sağlandığında bağlantılıdır. Görüntüler ve çarpımlar `IsConnected.image` ve `isConnected_univ_pi` ile verilir. Bir noktanın bileşeni `connectedComponent` ile gösterilir ve `connectedComponent_subset_iInter_isClopen` onu yarı bileşenin içine koyar. Yol bağlantılı uzaylar `PathConnectedSpace`, yol bileşenleri `pathComponent` ile gösterilir. Yerel özellikler `LocallyConnectedSpace` ve `LocallyPathConnectedSpace` ile verilir [@mathlib2026].

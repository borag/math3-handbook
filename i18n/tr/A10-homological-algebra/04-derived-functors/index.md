---
title: "Türetilmiş funktörler"
source: content/A10-homological-algebra/04-derived-functors/index.md
source_hash: "a92c7a3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki elemanlı $C_2$ grubu, $\mathbb{Z}$ üzerinde işaretle etki eder: üreteci $n$'yi $-n$'ye gönderir. Bu etki, $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ tam dizisiyle uyumludur. Şimdi yalnızca grubun sabit bıraktığı elemanları alın. $\mathbb{Z}$'de bu $0$'dır, $\mathbb{Z}/2$'de ise her şeydir. Demek ki $\mathbb{Z}/2$'de sabit kalan $1$ sınıfı, @fig:drvf-opening içindeki resmin gösterdiği gibi, sabit kalan bir tam sayının görüntüsü değildir. Bir eleman yitirilmiştir. Bu eleman hangi grupta yaşar?

::: figure fig:drvf-opening {fig=a10-drvf-opening width=0.95}
$0 \to \mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2 \to 0$ üzerindeki işaret etkisi; yansıma yaylarla çizilmiştir. Sabit kalan elemanlar renklidir. $1$ sınıfı sabit kalır, ama kaldırmaları tek sayı olan tam sayılardır ve yansıma bunların her birini hareket ettirir.
:::

Soldan tam bir $F$ funktörü, bir kısa tam diziyi, sağ ucu dışında tam olan bir diziye dönüştürür. Bu bölüm diziyi sağa doğru yeni $R^1F, R^2F, \dots$ funktörleriyle, yani $F$'nin türetilmiş funktörleriyle sürdürür. Bunları tek bir tarifle buluruz: nesnenin yerine bir injektif çözülümünü koyun, $F$'yi uygulayın ve kohomolojiyi alın. Sonra başka bir seçimin mümkün olmadığını ve daha kolay çözülümlerin de iş gördüğünü gösteririz. Bölümün ikinci yarısını iki funktör doldurur. Bir kulenin limitinin yalnız bir türetilmiş funktörü vardır. Bir demetin global kesitlerinin ise bütün bir türetilmiş funktör dizisi vardır ve bu dizi uzayın kohomolojisidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- soldan ya da sağdan tam bir funktörün türetilmiş funktörlerini tanımlamak ve uzun tam dizilerini yazmak;
- türetilmiş funktörleri, silinebilir delta funktörleri üzerine teoremle tanımak;
- asiklik çözülümlerle hesap yapmak ve boyut kaydırmak;
- bir kulenin limitini ve türetilmiş limitini bulmak, Mittag-Leffler koşulunu ve Milnor'un tam dizisini kullanmak;
- bir demetin kohomolojisini tanımlamak ve onu gevşek demetlerle ve iki Mayer-Vietoris dizisiyle hesaplamak;
- bir aralığın yüksek kohomolojisinin olmadığını ispatlamak ve çemberin kohomolojisini bulmak.

## Ön koşullar

Bölüm 2'den [[long-exact-cohomology-sequence|uzun tam kohomoloji dizisi]] ve [[cone-of-morphism|koni]], Bölüm 3'ten [[injective-resolution|injektif çözülümler]], karşılaştırma teoremi ve at nalı lemması gerekir. @sec:drvf-sheaf kısmı ve ondan sonraki kısımlar için F6, Bölüm 12 gerekir: demetler ve sapları (@def:shv-sheaf, @def:shv-stalk), değişmeli grup demetlerinin Abel kategorisi (@thm:shv-abelian), direkt ve ters görüntüler (@def:shv-images).

---
title: Kapasiteden daha hızlı
source: content/P5-information-theory/08-fano-converse/01-cnvs-opening.md
source_hash: "c5cf2618"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir şirket bir radyo bağlantısı için bir kod satıyor. Bağlantı ikili simetrik bir kanaldır: her bit, ötekilerden bağımsız olarak, 0.1 olasılıkla yanlış ulaşır. Kod 600 mesaj bitini 1000 gönderilen bite yerleştirir, dolayısıyla oranı 0.6'dır. Broşür “neredeyse hiç hata yok” diye söz veriyor. Bu doğru olabilir mi?

Bağlantının kapasitesi kullanım başına $1 - h(0.1) = 0.531$ bittir (@prop:cpty-examples). Demek ki 1000 kullanım mesaj hakkında en çok 531 bit taşır (@thm:cpty-n-letters). Mesajda 600 hilesiz bit vardır. Kelime ulaştıktan sonra geriye en az 69 bit belirsizlik kalır.

Eksik 69 bit çok hata mı demektir? Hemen değil. Belirsizlik bir ortalamadır ve farklı biçimlerde dağılabilir:

- Çözücü, blokların $\%88.5$'inde mesajı kesin olarak bilebilir, öteki $\%11.5$'inde ise hiçbir şey bilmeyebilir. Ortalama yine $0.115 \cdot 600 = 69$ bittir.
- Her blokta birkaç yanlış bit olabilir.
- Her blok tamamen kaybolabilir.

Bu bölümün üç teoremi broşüre cevap verir.

1. *Bloklar.* Bu kodun bloklarının en az $\%11$'i yanlıştır (@thm:cnvs-weak-converse). Daha uzun bloklar yardımcı olmaz. 0.6 oranı için sınır, uzunlukla birlikte $\%11.5$'e yükselir.
2. *Bitler.* Her blok uzunluğu için, ortalama olarak mesaj bitlerinin en az $\%1.5$'i yanlıştır (@prop:cnvs-bit-error).
3. *Uzun bloklar.* Listenin birinci durumu uzun bloklar için mümkün değildir. 1000 blok uzunluğu için blokların en çok $\%24.3$'ü, 10 000 için en çok $\%2$'si, 100 000 için en çok $\%0.2$'si doğrudur (@thm:cnvs-strong-converse).

Müşteri, kimsenin denemediği yeni bir fikir umabilirdi. Bu teoremler bunu dışlar, çünkü her kodlayıcı ve her çözücü için geçerlidirler. Bilgiyi ya da çıktı kelimelerinin kümelerini sayarlar ve kodun içine hiçbir zaman bakmazlar.

Peki ya geri besleme? Alıcının güçlü bir vericisi olduğunu ve alınan her biti hatasız geri gönderebildiğini varsayalım. O zaman gönderici her an neyin yanlış gittiğini bilir. Bu bile broşürü kurtarmaz ve $\%11$'lik sınır aynı kalır (@thm:cnvs-feedback).

0.531'in altında teoremler susar ve susmalıdır da. Bölüm 9, kapasitenin altındaki her oran için küçük hatalı kodların var olduğunu ispatlar. Demek ki 0.531 sayısı kesin sınırdır.

::: check chk:cnvs-opening
1. Bağlantının yerine, her biti 0.4 olasılıkla kaybeden bir ikili silinti kanalı konuyor. Bir kod 1000 kullanımda 700 hilesiz bit gönderiyor. Geriye en az kaç bit belirsizlik kalır?
2. Satıcı $00 \ldots 0$ mesajını bir milyon kez gönderiyor ve çözücünün her seferinde doğru cevap verdiğini gösteriyor. Bu neden hiçbir şey ispatlamaz?
3. Aynı şirket oranı 0.5 olan bir kod sunuyor. Üç teorem bunun hakkında ne söyler?
:::

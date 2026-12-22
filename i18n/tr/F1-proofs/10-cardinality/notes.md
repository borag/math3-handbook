---
title: Notlar
source: content/F1-proofs/10-cardinality/notes.md
source_hash: "44f58d0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Galileo Galilei bu bölümün bilmecesini 1638'de gördü. İki yeni bilim üzerine diyaloğunda her doğal sayıyı karesiyle eşleştirdi. Böylece sayılar “kadar” kare vardı, oysa sayıların çoğu kare değildir. Galileo, “eşit”, “büyük” ve “küçük” sözcüklerinin sonsuz topluluklara uygulanamayacağı sonucuna vardı. İki yüz yıldan uzun bir süre matematikçiler onu izledi ve tamamlanmış sonsuz kümelerden kaçındı.

Georg Cantor öbür yolu seçti. 1874'te kısa bir makalede iki sonuç yayımladı: cebirsel sayılar sayılabilir bir küme oluşturur, gerçek sayılar oluşturmaz [@cantor1874]. Gerçek sayılar için ispatı köşegeni değil, iç içe aralıkları kullanıyordu. Joseph Liouville ilk aşkın sayıları 1844'te zorlu eşitsizlik hesaplarıyla bulmuştu. Cantor'un sayımı bu sayıların var olduğunu birkaç satırda gösterdi ve bir anlamda sayıların çoğunun aşkın olduğunu ortaya koydu. 1877'de bir karenin, bir kenarı kadar noktası olduğunu buldu ve Richard Dedekind'e “Görüyorum ama inanmıyorum” diye yazdı. Bu sonucu içeren 1878 tarihli makale, aynı zamanda eşgüçlü kümeleri tanımlar ve süreklilik hipotezini ortaya koyar [@cantor1878]. Köşegen yöntemi 1891'de, üç sayfalık bir makalede geldi. Bu makale, fonksiyon kümeleri için kuvvet kümeleri teoremini de ispatlar [@cantor1891].

Dedekind, doğal sayılar üzerine 1888 tarihli kitabında @prop:card-finite-proper-subset özelliğini sonsuz kümelerin tanımı olarak aldı. @sec:schroeder-bernstein kısmındaki teoremin birçok adı vardır. Cantor onu ortaya koydu ama genel olarak ispatlamadı. Dedekind 1887'de ispatladı ama ispatını yayımlamadı. Ernst Schröder 1896'da bir ispat duyurdu ve ispatta bir boşluk vardı. Cantor'un öğrencisi Felix Bernstein 1897'de doğru bir ispat verdi. Güvercin yuvası ilkesi bunların hepsinden eskidir. Peter Gustav Lejeune Dirichlet onu 1834'te sayı teorisinde kullandı ve Almancada ona bugün de Dirichlet'ye atfen “çekmece ilkesi” denir.

Sonsuz sayıda odası olan otel, David Hilbert'in 1924 tarihli sonsuz üzerine derslerinden gelir. Fizikçi George Gamow hikâyeyi 1947 tarihli bir popüler kitapta anlattı ve “Hilbert'in oteli” adı oradan yayıldı. Calkin-Wilf ağacı yenidir: Neil Calkin ve Herbert Wilf onu 2000'de American Mathematical Monthly'de kısa bir notla yayımladı [@calkin2000]. İçindeki sayılar daha önceden biliniyordu. Paylar, düzey düzey okunduğunda, Moritz Stern'in 1858'de incelediği bir dizi oluşturur.

Süreklilik hipotezi, Hilbert'in 1900 tarihli 23 probleminin ilkiydi. Kurt Gödel 1938'de onun küme teorisinin aksiyomlarından çürütülemeyeceğini gösterdi [@godel1938]. Paul Cohen 1963'te aksiyomlardan ispatlanamayacağını gösterdi [@cohen1963]. Cohen'in zorlama adlı yöntemi küme teorisinin ana araçlarından biri oldu. Ernst Zermelo seçim aksiyomunu 1904'te, her kümenin iyi sıralanabileceğine dair ispatında ortaya koydu [@zermelo1904]. Leopold Kronecker ve başkaları, Cantor'un yaşadığı sürece onun tamamlanmış sonsuzunu reddetti. Hilbert 1926'da şöyle karşılık verdi: “Hiç kimse bizi Cantor'un yarattığı cennetten çıkaramayacak.”

## Buradan nereye

Bölüm 11, $\mathbb{Z}$ ve $\mathbb{Q}$ kümelerini $\mathbb{N}$'den sınıf kümeleri olarak kurar. Bu bölümdeki $\mathbb{Q}$'nun sayılabilirliği de o zaman bu sınıflar hakkında bir olgu olur. N1'de gerçek sayılar tamlık aksiyomuyla gelir ve @ex:card-reals-uncountable, hiçbir ondalık veya kesir listesinin hepsini veremeyeceğini açıklar. Ölçü teorisinde sayılabilir bir kümenin uzunluğu sıfırdır. Böylece $\mathbb{Q}$, $\mathbb{R}$ içinde sıfır ölçülüdür ve “hemen hemen her sayı irrasyoneldir” sözü kesin bir anlam kazanır. Hesaplanabilirlikte bir bilgisayarın programları sayılabilir bir küme oluşturur, oysa $\mathbb{N}$'den $\mathbb{N}$'ye fonksiyonlar sayılamaz bir küme oluşturur (@exr:card-functions-uncountable). Bu yüzden fonksiyonların çoğu hesaplanamaz. Köşegen yöntemi, Alan Turing'in hiçbir programın bir programın durup durmadığına karar veremeyeceğine dair ispatında ve Gödel'in eksiklik teoremlerinde yeniden karşımıza çıkar. Küme teorisi cildi olan F3, kardinal ve ordinal sayıları tanımlar, seçim aksiyomunun herhangi iki kümeyi karşılaştırılabilir kıldığını ispatlar ve süreklilik hipotezinin hikâyesini tam olarak anlatır.

## Başka kitaplar

Velleman'ın “How to Prove It” kitabı, Bölüm 8'de eşgüçlü kümeleri, sayılabilir kümeleri, Cantor teoremini ve Schröder-Bernstein teoremini birçok alıştırmayla işler [@velleman2019]. Hammack'in ücretsiz “Book of Proof” kitabı aynı konuları, kümelerin kardinalitesi üzerine Bölüm 14'te birçok çizimle kapsar [@hammack2018]. Halmos'un “Naive Set Theory” kitabı bu sonuçları kümelerin aksiyomlarına dayandırır ve klasik kısa anlatımdır [@halmos1960]. “Proofs from THE BOOK” kitabında kümeler, fonksiyonlar ve süreklilik hipotezi üzerine, Calkin-Wilf ağacını ve Schröder-Bernstein teoreminin bir ispatını içeren bir bölüm vardır [@aigner2018]. Lean için `Mathlib/Logic/Equiv/Defs.lean`, `Mathlib/Data/Countable/Basic.lean`, `Mathlib/Data/Nat/Pairing.lean` ve `Mathlib/SetTheory/Cardinal/SchroederBernstein.lean` dosyaları @sec:cardinality-in-lean içindeki sonuçları içerir [@mathlib2026].

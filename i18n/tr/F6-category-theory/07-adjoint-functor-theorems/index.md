---
title: Eşlenik funktör teoremleri
source: content/F6-category-theory/07-adjoint-functor-theorems/index.md
source_hash: "804940be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, bir sağ eşleniğin limitleri koruduğunu ispatladı. Bu bölüm karşıtını sorar: bir funktör limitleri koruyorsa, sol eşleniği var mıdır? Genel olarak cevap hayırdır. @fig:aft-question içindeki resim, tüm limitleri koruyan ve sol eşleniği olmayan bir funktörü gösterir. Bu funktör, ordinallerin kategorisinin karşıtından tek nesneli kategoriye giden funktördür.

::: figure fig:aft-question {fig=f6-aft-question width=0.85}
Limitleri koruyan ve sol eşleniği olmayan bir funktör. Ordinaller, $\alpha \le \beta$ olduğunda $\alpha$'dan $\beta$'ya tek bir morfizma bulunan $\mathsf{Ord}$ kategorisini oluşturur. Solda: $\mathsf{Ord}^{\mathrm{op}}$ karşıt kategorisi; $0$, $1$, $2$, $\omega$, $\omega + 1$ ordinalleri ve her birinden bir sonraki küçüğe giden bir ok vardır. Ayrıca $\mathsf{Ord}^{\mathrm{op}}$'tan tek nesnesi $\ast$ olan $\mathbf{1}$ kategorisine giden $G$ funktörü ve eksik olan sol eşlenik, kesikli çizgiyle gösterilmiştir. Bu eşlenik $\ast$'ı en büyük bir ordinale gönderirdi. Sağda: $\mathsf{Ord}^{\mathrm{op}}$'un $\{0, 1, \dots, n\}$ kesmeleri ($n \le 4$), her birinde başlangıç nesnesi $n$ işaretlidir. $n$ büyüdükçe başlangıç nesnesi yukarı kayar ve $\mathsf{Ord}^{\mathrm{op}}$'un kendisinde başlangıç nesnesi yoktur. Program, $n \le 8$ olan her kesmeyi alır. Boş olmayan her alt kümenin bir en büyük alt sınırı, yani en büyük elemanı olduğunu ve her nesneye morfizması bulunan tek nesnenin $n$ olduğunu kontrol eder. Ayrıca bir nesneler kümesinin ancak ve ancak $n$'yi içeriyorsa zayıf başlangıç kümesi olduğunu kontrol eder.
:::

@fig:aft-question içindeki sorun büyüklüktür. $\mathsf{Ord}^{\mathrm{op}}$ kategorisinin tüm limitleri vardır ama başlangıç nesnesi olamayacak kadar büyüktür. Freyd gereken ek koşulu buldu: çözüm kümesi koşulu denen bir büyüklük sınırı. Bu koşulun yeterli olduğunu da ispatladı [@freyd1964]. Bu koşulla, tam bir kategoriden çıkan bir funktörün sol eşleniği ancak ve ancak funktör limitleri koruyorsa vardır. Buna genel eşlenik funktör teoremi denir. İkinci bir biçim olan özel eşlenik funktör teoremi, çözüm kümesi koşulunun yerine yalnızca kategori üzerine konan koşulları koyar.

Teoremler, bir inşa vermeden serbest nesneler verir. Grupların unutkan funktörü limitleri koruduğu ve bir $S$ kümesinin ürettiği grubun en çok $\max(|S|, \aleph_0)$ elemanı olduğu için serbest grup vardır. İndirgenmiş kelimelere gerek yoktur. Kompakt Hausdorff uzaylarının tüm limitleri olduğu ve yoğun bir $D$ kümesi olan bir Hausdorff uzayının en çok $2^{2^{|D|}}$ noktası olduğu için Stone-Čech kompaktlaştırması vardır. Teoremler ayrıca $\mathsf{Set}$'e giden bir funktörün ne zaman temsil edilebilir olduğunu da belirler. Bazı funktörler büyüklük koşulunu sağlamaz: Gaifman ve Hales'in bir teoremine göre tam Boole cebirlerinin serbest nesneleri yoktur [@gaifman1964; @hales1964].

`aft` adlı bir Go paketi sonlu durumları hesaplar. Sonlu kafesler arasında en büyük alt sınırları koruyan bir fonksiyonun sol eşleniğini, her virgül kategorisinin başlangıç nesnesi olarak bulur. Ayrıca sonlu bir ön sıralamanın başlangıç nesnesini bir zayıf başlangıç kümesinden bulur. Sonlu bir grubun, sonlu bir kümeden giden fonksiyonların ürettiği alt gruplarını da listeler; bu, çözüm kümesinin sonlu biçimidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- limitleri koruyan bir funktörün neden sol eşleniğe sahip olmak zorunda olmadığını, ordinaller ve tam Boole cebirleri örnekleriyle açıklamak;
- zayıf başlangıç kümelerini, virgül kategorilerini ve çözüm kümesi koşulunu tanımlamak ve cebirin unutkan funktörleri için çözüm kümeleri bulmak;
- zayıf başlangıç kümesi olan tam bir kategorinin bir başlangıç nesnesi olduğunu ve küçük tam bir kategorinin ön sıralama olduğunu ispatlamak;
- genel eşlenik funktör teoremini ifade etmek ve ispatlamak, onunla serbest grupları, değişmelileştirmeleri ve Stone-Čech kompaktlaştırmasını kurmak;
- alt nesneleri, iyi kuvvetli kategorileri ve koayırıcı kümeleri tanımlamak ve bunları $\mathsf{Set}$, $\mathsf{Grp}$, vektör uzayları ve kompakt Hausdorff uzaylarında karara bağlamak;
- özel eşlenik funktör teoremini ifade etmek ve ispatlamak, $[0, 1]$ aralığını kullanarak Stone-Čech kompaktlaştırmasını bir kez daha kurmak;
- $\mathsf{Set}$'e giden bir funktörün ne zaman temsil edilebilir olduğunu belirlemek ve sonlu kafesler arasındaki fonksiyonların sol eşleniklerini bir programla hesaplamak.

## Ön koşullar

Bölüm 1'den [[locally-small-category|yerel olarak küçük kategoriler]], [[preorder|ön sıralamalar]] ve [[monomorphism|monomorfizmalar]] gerekir. Bölüm 4'ten [[representable-functor|temsil edilebilir funktörler]] ve [[category-of-elements|elemanlar kategorisi]] gerekir. Bölüm 5'ten [[initial-object|başlangıç nesneleri]], [[categorical-product|çarpımlar]], [[equalizer|eşitleyiciler]], [[pullback-square|geri çekmeler]] ve [[complete-category|tam kategoriler]] gerekir. Bölüm 6'dan [[adjunction|eşleniklikler]], [[universal-arrow|evrensel oklar]] ve sağ eşleniklerin limitleri koruduğu bilgisi gerekir. A3'ten [[free-group|serbest grup]] (A3, Bölüm 11) gerekir. F3'ten [[cardinal-exponentiation|kardinallerin kuvvetleri]] ve [[aleph|alefler]] (F3, Bölüm 6) gerekir. G1'den Tychonoff teoremi (G1, @thm:tych-tychonoff), [[top-compact-space|kompakt uzaylar]] ve [[stone-cech-compactification|Stone-Čech kompaktlaştırması]] (G1, Bölüm 5 ve 9) gerekir.

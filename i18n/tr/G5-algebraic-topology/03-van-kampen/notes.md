---
title: "Notlar"
source: content/G5-algebraic-topology/03-van-kampen/notes.md
source_hash: "1b30de92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Poincaré temel grubu 1895'te tanımladı [@poincare1895] ve @sec:svk-cells kısmındaki gibi, üreteçleri kenarlardan ve bağıntıları yüzlerden alarak, çokyüzlülerden yapıştırılan bazı uzaylar için hesapladı. Dehn, yüzeyleri ve düğümleri incelemek için üreteçler ve bağıntılarla verilen grupları kullandı ve 1911'de bunlar için kelime problemini ifade etti [@dehn1911]. Nielsen 1921'de bir serbest grubun sonlu üreteçli alt gruplarının serbest olduğunu ispatladı [@nielsen1921]. Schreier bunu 1927'de bütün alt gruplara genişletti ve birleştirilmiş bir alt grubu olan serbest çarpımları kurdu [@schreier1927]. Nielsen-Schreier teoreminin örtü çizgeleriyle topolojik ispatı Bölüm 4'tedir.

Seifert, @sec:svk-theorem kısmının teoremini 1931'de simpleksel kompleksler için ispatladı [@seifert1931]. Onu, yapıştırarak kurduğu $3$ boyutlu uzayların, yani @exr:svk-seifert alıştırmasındaki türden uzayların gruplarını hesaplamak için kullandı. Van Kampen teoremi 1933'te bağımsız olarak, kesişimi bağlantılı olmak zorunda olmayan iki kompleksin birleşimi için ispatladı [@vankampen1933]. Açık kümeler için olan ve kare üzerinde bir ızgarayla ispatlanan biçim, bugün çoğu kitaptaki biçimdir. Brown, son kısımdaki grupoitler için olan biçimi 1967'de ispatladı [@brown1967]. Stillwell'in kitabı [@stillwell1993] bu tarihi anlatır ve aralarında Dehn'in düğüm gruplarının da bulunduğu özgün örneklerin çoğunu verir.

## Buradan nereye

Bölüm 4, sekiz şeklinin ve yüzeylerin örtü uzaylarını kurar ve gruplarının alt gruplarını bunlardan okur. @fig:svk-cayley-tree içindeki Cayley ağacı $S^1 \vee S^1$'in evrensel örtüsüdür. Kısım 4.6, A3'ün Nielsen-Schreier teoreminin (@thm:pres-nielsen-schreier), bir buketin örtü çizgeleriyle ve @thm:svk-graph-free ile topolojik bir ispatını verir. Bölüm 5, CW komplekslerini @sec:svk-cells kısmındaki gibi hücrelerden kurar ve Kısım 5.6, her kapalı yüzeyin, @prop:svk-surfaces önermesinin kelimeleriyle, $S^2$, $M_g$ ya da $N_h$'den biri olduğunu gösterir. Kısım 6.6 birinci homoloji grubunun temel grubun değişmelileştirmesi olduğunu ispatlar, dolayısıyla @cor:svk-abelianization-distinguishes aynı zamanda bir homoloji hesabıdır. Bölüm 8 yüzeylerin homolojisini @sec:svk-surfaces kısmının kelimelerinden hesaplar. A3'te Bölüm 3, 8 ve 11, bu bölümün kullandığı değişmelileştirmeyi, Smith biçimini ve serbest grupları verir. Serre'in ağaçlar üzerine kitabı [@serre1980], birleştirilmiş çarpımları ve grup çizgelerinin gruplarını ağaçlar üzerindeki etkileriyle inceler ve @ex:svk-modular örneğindeki $\mathrm{SL}(2, \mathbb{Z})$ ve $\mathrm{PSL}(2, \mathbb{Z})$ hakkındaki iddiaları ispatlar.

Mathlib'de [@mathlib2026] serbest grup `FreeGroup α` ile yazılır; bir harf için `FreeGroup.of`, @thm:pres-universal için `FreeGroup.lift` vardır. `FreeGroup.reduce` bir harf listesinin serbest indirgemesidir ve `FreeGroup.toWord`, `FreeGroup.toWord_injective` ile birlikte, bir elemanın indirgenmiş kelimesini verir. Bunlar, @exr:svk-lean-commutator alıştırmasının kullandığı karar verilebilir eşitliği verir. İki monoidin ya da grubun serbest çarpımı `Monoid.Coprod` ile, evrensel özelliği `Monoid.Coprod.lift` ile yazılır; bir ailenin serbest çarpımı ise `Monoid.CoprodI.lift` ile birlikte `Monoid.CoprodI`'dir. Bir ailenin bir grup üzerinde birleştirilmiş çarpımı `Monoid.PushoutI` ile yazılır. Sunumla verilen grup `PresentedGroup` ile yazılır ve bu, @thm:svk-every-group teoremini cebir tarafında verir; değişmelileştirme `Abelianization` ile yazılır. Mathlib'de @thm:svk-van-kampen, @thm:svk-graph-free ve @thm:svk-attach-cell yoktur. `CategoryTheory/Limits/VanKampen.lean` dosyası bir kategorideki van Kampen kolimitleri hakkındadır; bu, aynı adı taşıyan farklı bir kavramdır.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 1.2] teoremi açık kümeler için aynı ızgara argümanıyla ispatlar ve çizgelerin, hücre komplekslerinin, yüzeylerin ve simit düğümlerinin gruplarını hesaplar. Onun 1.A kısmı çizgeleri ele alır ve @exr:svk-tree-contractible alıştırmasındaki gibi her ağacın büzülebilir olduğunu ispatlar. Stillwell [@stillwell1993] grupları öne koyar ve serbest çarpımları, birleştirilmiş çarpımları ve kelime problemini tarihleriyle birlikte ele alır. Serre [@serre1980], birleştirilmiş çarpımlar ve ağaçlar hakkında okunacak yerdir.

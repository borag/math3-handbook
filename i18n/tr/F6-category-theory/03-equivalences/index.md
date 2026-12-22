---
title: Kategorilerin denklikleri
source: content/F6-category-theory/03-equivalences/index.md
source_hash: "7ce81994"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kategori ne zaman aynıdır? Bölüm 2 ilk bir cevap verdi: kategorilerin izomorfizması, yani ters bir funktörü olan bir funktör. Küçük kategoriler için bu, $\mathsf{Cat}$ içinde bir izomorfizmadır. Bu cevap, önem taşıyan durumların çoğu için fazla katıdır. @fig:eqv-opening ana örneği gösteriyor. $\mathrm{Mat}_K$ kategorisinin her boyut için tek bir $n$ nesnesi vardır ve bir matris bir morfizmadır. Sonlu boyutlu uzayların $\mathsf{FinVect}_K$ kategorisinde ise her boyutta, hepsi izomorf olan birçok nesne vardır. Birincisinden ikincisine giden bir funktörün ters bir funktörü olamaz ve yine de iki kategori aynı doğrusal cebiri anlatır.

::: figure fig:eqv-opening {fig=f6-eqv-opening width=0.85}
Solda: her boyut için tek bir $n$ nesnesi olan $\mathrm{Mat}_K$ kategorisi. Sağda: her boyutta birçok nesnenin bulunduğu, burada izomorf uzayların sınıfları olarak gruplanmış $\mathsf{FinVect}_K$ kategorisi. Kesikli oklar $n$'yi $K^n$'ye gönderir. Program, iki elemanlı cisim üzerinde ve $m, n \le 2$ için $K^m \to K^n$ doğrusal dönüşümlerini sayar ve her matris için bir tane olmak üzere $2^{mn}$ tane olduklarını kontrol eder.
:::

Çare, daha azını istemektir. Kategorilerin denkliği, bileşkeleri birim funktörlere eşit olmayan ama onlara doğal olarak izomorf olan bir funktör çiftidir. Bu durumda izomorf nesneler tek bir nesneye gidebilir ve bir nesne, izomorf kopyalarının herhangi biri olarak geri dönebilir. Bu bölüm, $\mathrm{Mat}_K$ ile $\mathsf{FinVect}_K$'nin denk olduğunu, bir ön sıralamanın izomorf elemanlarının sınıflarından oluşan kısmi sıralı kümeye denk olduğunu ve her kategorinin bir iskelete denk olduğunu gösterir. İskelet, izomorf nesnelerin her sınıfından tek bir nesne içeren tam alt kategoridir.

Bir funktör ancak ve ancak tam sadık ise ve hedefin her nesnesi bir görüntüye izomorf ise bir denkliğin parçasıdır. Bu ölçüt bölümün aracıdır. Bir karşıt kategoriyle kurulan denklik bir dualitedir. Sonlu kümeler sonlu Boole cebirlerine dualdir, sonlu boyutlu uzaylar $V \mapsto V^{*}$ ile kendilerine dualdir ve sonlu değişmeli gruplar karakter gruplarıyla kendilerine dualdir. Son kısım, bir denkliğin hangi özellikleri koruduğunu sorar. Cevabı, kitabın geri kalanı için bir kuraldır: kategori teorisinin bir kavramı, bir kategori ona denk bir kategoriyle değiştirildiğinde değişmemelidir.

`equiv` adlı bir Go paketi, sonlu bir kategorinin nesnelerini izomorf nesne sınıflarına ayırır, bir iskelet kurar, ölçütü test eder ve alt kümelerin ters görüntüsüyle hesap yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir funktörün kategorilerin izomorfizması olup olmadığına karar vermek ve $\mathsf{Ab}$ ile $\mathsf{Mod}_{\mathbb{Z}}$'nin izomorf olduğunu göstermek;
- bir kategorilerin denkliğini $G \circ F \cong 1$ ve $F \circ G \cong 1$ doğal izomorfizmalarıyla tanımlamak ve doğrusal cebirden, sıralamalardan ve gruplardan denklik örnekleri vermek;
- bir funktörün ancak ve ancak tam sadık ise ve hedefin her nesnesi bir görüntüye izomorf ise bir denklik olduğunu ispatlamak;
- bir kategorinin iskeletini kurmak ve kategorileri karşılaştırmak için iskeletleri kullanmak;
- sonlu kümelerin sonlu Boole cebirlerine dual olduğunu, sonlu boyutlu uzayların ve sonlu değişmeli grupların kendilerine dual olduğunu göstermek;
- bir denkliğin neleri koruduğunu listelemek ve nesne sayısının neden bunlardan biri olmadığını açıklamak.

## Ön koşullar

Bölüm 1'den [[category-isomorphism|kategoride izomorfizma]], [[groupoid|grupoit]], bir [[preorder|ön sıralama]]nın kategorisi, [[matrix-category|matrisler kategorisi]], [[opposite-category|karşıt kategori]], [[full-subcategory|tam alt kategori]] ve [[small-category|küçük kategori]] kavramlarına ihtiyacınız var. Bölüm 2'den [[functor|funktör]], [[contravariant-functor|kontravaryant funktör]], [[fully-faithful-functor|tam sadık funktör]], [[natural-isomorphism|doğal izomorfizma]], [[functor-category|funktör kategorisi]] ve [[category-of-categories|küçük kategoriler kategorisi]] kavramlarına ihtiyacınız var. A1'den [[dimension|boyut]] (A1, Bölüm 5) ve vektör uzaylarının [[isomorphism|izomorfizması]] (A1, Bölüm 6) gerekir. A2'den [[dual-space|dual uzay]], [[dual-map|dual dönüşüm]] ve [[double-dual|ikinci dual]] (A2, Bölüm 3) gerekir. A3'ten [[symmetric-group|simetrik grup]] (A3, Bölüm 1) ve sonlu bir değişmeli grubun [[abelian-invariant-factors|değişmez çarpanları]] (A3, Bölüm 8) gerekir. A4'ten [[module|modül]] (A4, Bölüm 8) gerekir. F1'den [[power-set|kuvvet kümesi]], [[preimage|ters görüntü]], [[equivalence-relation|denklik bağıntısı]] ve [[quotient-set|bölüm kümesi]] (F1, Bölüm 6) gerekir.

---
title: "Seçmek: kombinasyonlar"
source: content/S21-counting-and-probability/03-choosing-subsets/index.md
source_hash: "b544a122"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kulübün her birinde 10 üye var. Birinci kulüp, üyeleri arasından bir kurul için 3 kişi seçiyor. İkinci kulüp ise birbirinden farklı üç kişiyi başkan, sekreter ve sayman olarak seçiyor. İki kulübün seçenek sayısı aynı mı?

::: figure fig:cmb-opening {fig=s21-cmb-opening width=0.9}
Solda, $A$, $B$ ve $C$ kişilerinin başkan, sekreter ve sayman olarak dizildiği $3! = 6$ liste. Sağda, tek bir kurul $\{A, B, C\}$. Altı listenin hepsi aynı kurulu verir.
:::

İkinci kulüp üç görevi sırayla doldurur, bu yüzden Bölüm 2'ye göre $10 \cdot 9 \cdot 8 = 720$ seçeneği vardır. Birinci kulüp kurulunu sıraya koymaz. Üç kişilik her kurul, @fig:cmb-opening içinde gösterildiği gibi, 720 seçenek arasında tam $3! = 6$ kez geçer. Bu yüzden birinci kulübün yalnızca $\frac{720}{6} = 120$ seçeneği vardır. Bu bölüm bu bölmeyi bir formüle dönüştürür ve formülü iskambil ellerini, kurulları ve şeker paylaşımlarını saymak için kullanır.

::: note {for=teachers}
Bir sayma probleminde en zor adım, herhangi bir formülden önce gelir. @sec:cmb-order bir testle başlar: saydığınız nesnelerden, aynı üyelere sahip ama sırası farklı iki tanesini yazın ve bunların aynı nesne olup olmadığına karar verin. @sec:cmb-formula kombinasyonları ve $\binom{n}{k}$ binom katsayısını tanımlar ve formülünü iki yolla ispatlar: bölmeyle ve E ve H dizgileriyle kurulan bir eşleştirmeyle. @sec:cmb-symmetry, her seçimi dışarıda bıraktığı nesnelerle eşleştirerek $\binom{n}{k} = \binom{n}{n - k}$ eşitliğini ispatlar. @sec:cmb-mixed kombinasyonları Bölüm 1'deki iki ilkeyle birleştirir. @sec:cmb-stars eş nesneleri yıldızlar ve çubuklarla paylaştırır. Öğrencilerden, formül seçmeden önce testi her alıştırmada sesli uygulamalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir sayımda sıranın önemli olup olmadığına @sec:cmb-order kısmındaki testle karar vermek;
2. $n$ nesne arasından $k$ nesne seçmenin yol sayısı olan $\binom{n}{k}$ sayısını hesaplamak;
3. binom katsayılarının özdeşliklerini bir sayımla ispatlamak;
4. seçimleri çarpma yoluyla sayma ilkesi ve toplama yoluyla sayma ilkesiyle birleştirmek;
5. eş nesneleri kişiler arasında paylaştırmanın yol sayısını saymak.

## Başlamadan önce

Bölüm 1'den [[multiplication-principle]], [[addition-principle]] ve bir kümenin [[school-subset|alt küme]]lerine ihtiyacınız var. Bölüm 2'den, $n$ nesne arasından $k$ nesnenin [[k-permutation|permütasyon]]larına (@thm:pmn-some), [[n-factorial|faktöriyel]]e ve tekrarlı harfler içeren kelimelere (@thm:pmn-repeats) ihtiyacınız var.

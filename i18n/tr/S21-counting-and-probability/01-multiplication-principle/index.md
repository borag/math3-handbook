---
title: "Bir liste yapın, sonra çarpın: çarpma yoluyla sayma ilkesi"
source: content/S21-counting-and-probability/01-multiplication-principle/index.md
source_hash: "b1cf9290"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küçük bir kafe üç çeşitten oluşan bir yemek sunuyor. 2 giriş yemeği var: çorba ya da salata. 3 ana yemek var: balık, tavuk ya da pilav. 2 tatlı var: meyve ya da kek. Bir yemek, bir giriş yemeğinden, bir ana yemekten ve bir tatlıdan oluşur. Kaç farklı yemek sipariş edebilirsiniz?

::: figure fig:mpr-opening {fig=s21-mpr-opening width=1}
Yemeklerin ağacı. İlk dallar giriş yemeğini, sonraki dallar ana yemeği, son dallar tatlıyı verir. Kökten bir yaprağa giden her yol bir yemektir ve 12 yaprak vardır.
:::

Yemekleri, @fig:mpr-opening içindeki ağacın yaptığı gibi listeleyebilirsiniz. Soldan sağa giden her yol bir yemektir. Ağacın başlangıçta 2 dalı, her giriş yemeğinden sonra 3 dalı ve her ana yemekten sonra 2 dalı vardır. Bu yüzden iki çeşitten sonra $2 \cdot 3 = 6$ yolu, sonunda $6 \cdot 2 = 12$ yaprağı vardır. Bu bölümde bu gözlemi bir kurala dönüştüreceğiz ve listelenemeyecek kadar çok olan nesneleri, örneğin 8 karakterli parolaları saymak için kullanacağız.

::: note {for=teachers}
@sec:mpr-lists, S13'teki ağaç şemaları ve tablolarla, sabit bir sırada dikkatli listeler yapmayı ister. @sec:mpr-product, çarpma yoluyla sayma ilkesini önce iki aşama için bir nokta dikdörtgeniyle, sonra herhangi sayıda aşama için ifade eder ve ispatlar. @sec:mpr-addition, toplama yoluyla sayma ilkesini verir ve bir sayımı durumlara böler. @sec:mpr-words dizgileri ve alt kümeleri sayar ve $n$ elemanlı bir kümenin $2^n$ alt kümesi olduğunu, E ve H dizgileriyle kurulan bir eşleştirmeyle ispatlar. Bu eşleştirme kitaptaki birçok eşleştirmenin ilkidir. Bölümün yaygın hatası, bir aşamadaki seçenek sayısı daha önceki bir seçime bağlıyken çarpmaktır. Öğrencilerden çarpmadan önce “her ilk seçim için ... tane ikinci seçim var” cümlesini yüksek sesle söylemelerini isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. küçük bir sayımın bütün nesnelerinin listesini, hiçbirini atlamayan ve hiçbirini tekrarlamayan bir sırayla yapmak;
2. art arda yapılan seçimlerin çıktılarını çarpma yoluyla sayma ilkesiyle saymak;
3. bir sayımı birbiriyle örtüşmeyen durumlara bölmek ve durumları toplamak;
4. verilen bir simge kümesinden belirli uzunluktaki dizgileri saymak;
5. sonlu bir kümenin alt kümelerini saymak.

## Başlamadan önce

S13, Bölüm 9'dan [[tree-diagram|ağaç şemaları]] ile bir [[two-stage-experiment]] için [[table-of-outcomes|çıktı tabloları]] gerekir. S15, Bölüm 1'den $2^{10}$ ve $10^6$ gibi [[power|kuvvetler]] gerekir. S11, Bölüm 5'ten $\{2, 4, 6\}$ gibi, küme parantezleriyle yazılan kümeler gerekir. S20, Bölüm 8'deki tümevarımla ispatlar bir kez karşınıza çıkacak.

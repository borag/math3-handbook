---
title: Doğrusal cebirin iki kategorisi
source: content/F6-category-theory/03-equivalences/01-eqv-opening.md
source_hash: "af19392f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K$ bir cisim olsun. Sonlu boyutlu doğrusal cebir iki kategoride yapılabilir. Birincisi, Bölüm 1'deki $\mathrm{Mat}_K$ kategorisidir (@def:cat-matrices). Nesneleri $n \ge 0$ sayılarıdır ve $n$'den $m$'ye bir morfizma, matris çarpımıyla bileşkesi alınan bir $m \times n$ matristir. İkincisi $\mathsf{FinVect}_K$ kategorisidir. Bu kategori, $\mathsf{Vect}_K$'nin, nesneleri sonlu boyutlu uzaylar olan tam alt kategorisidir. Morfizmaları bütün doğrusal dönüşümlerdir.

## Aralarındaki funktör

Bölüm 2, bir $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$ funktörü verdi. Bu funktör $n$'yi $K^n$'ye, bir $A$ matrisini de $x \mapsto Ax$ dönüşümüne gönderir ve tam sadıktır (@prop:fnt-mat-vect). Yani morfizmalarda hiçbir şey kaybolmaz ve hiçbir şey eksik kalmaz: $m \times n$ boyutlu matrisler, $K^n \to K^m$ doğrusal dönüşümleriyle birebir örtüşür.

Nesnelerde iki kategori farklı görünür. $\mathrm{Mat}_K$'de her boyuttan tek bir nesne vardır. $\mathsf{FinVect}_K$'de ise çok sayıda nesne vardır: $K^2$ düzlemi, derecesi $2$'den küçük polinomlar, $K^3$ içinde $0$'dan geçen her düzlem ve iki elemanlı bir kümeden $K$'ye giden fonksiyonların uzayı. Bu uzayların hepsi birbirinden farklıdır ve hepsi izomorftur, çünkü aynı boyutlu iki uzay izomorftur (A1, @thm:isomorphic-iff-dimension). $\mathsf{FinVect}_K$'nin nesneleri hatta bir öz sınıf oluşturur.

Bu yüzden hiçbir $G \colon \mathsf{FinVect}_K \to \mathrm{Mat}_K$ funktörü, $\mathsf{Cat}$ anlamında $M$'nin tersi olamaz. $M \circ G$ birim funktör olsaydı, sonlu boyutlu her uzay bir $K^n$ olurdu. Oysa her $V$ uzayı tek bir $K^n$ ile izomorftur, yani $n = \dim V$ olanla. $V$'nin bir tabanını seçmek böyle bir izomorfizma verir ve onunla her doğrusal dönüşüm için bir matris elde edilir. A1, doğrusal dönüşümler ile matrisler arasında böyle geçiş yapmıştı.

## Üç durum daha

Aynı şey doğrusal cebirin dışında da olur.

1. *Kümeler.* $\mathsf{FinSet}$ kategorisinde üç elemanlı çok sayıda küme vardır. $\{0, 1, \dots, n - 1\}$ kümelerinin oluşturduğu tam alt kategoride her büyüklükten tek bir küme vardır. $n$ elemanlı bir küme, elemanlarının numaralandırılmasıyla $\{0, \dots, n - 1\}$ kümesine izomorftur.
2. *Gruplar.* Mertebesi $2$ olan gruplar, aralarındaki izomorfizmalarla birlikte bir grupoit oluşturur. Nesneleri arasında $\{\pm 1\}$ grubu, $\mathbb{Z}/2$ grubu, düzlemin $0$ ve $\pi$ kadar dönmelerinin grubu ve daha birçoğu vardır. Hepsi izomorftur ve her birinin tek bir otomorfizması vardır, bu yüzden her hom-kümesinin tek bir elemanı vardır. Tek nesnesi ve tek morfizması olan kategori aynı yapıyı anlatır.
3. *Sıralamalar.* Bir ön sıralamada $x \ne y$ iken hem $x \le y$ hem $y \le x$ olabilir. Örneğin $|x| \le |y|$ olduğunda $x \le y$ diyerek sıraladığımız tam sayılar böyledir. Orada $-1$ ve $1$ izomorf nesnelerdir. $0 < 1 < 2 < \dots$ mutlak değerlerinin kısmi sıralı kümesi, her sınıftan tek bir nesneyle aynı sıralamayı korur.

Her durumda, çok sayıda izomorf nesnesi olan bir kategori, daha az nesnesi olan daha küçük bir kategoriyle karşılaştırılır. Bir funktör bir yönde gider, öbür yön her sınıfta bir seçim ister: bir taban, bir numaralandırma, bir izomorfizma ya da bir temsilci. Bileşkeler birim funktör değildir ama onlara doğal olarak izomorftur. Sonraki kısımlar bunu kesinleştirir.

::: check chk:eqv-opening
1. $K$'nin $q$ elemanı olduğunda $\mathrm{Mat}_K$'de $2$'den $3$'e kaç morfizma vardır? Kaç tane $K^2 \to K^3$ doğrusal dönüşümü vardır?
2. $\mathsf{FinVect}_{\mathbb{R}}$'nin boyutu $3$ olan üç farklı nesnesini söyleyin.
3. $|x| \le |y|$ olduğunda $x \le y$ olan tam sayıların ön sıralamasında hangi nesneler $3$'e izomorftur?
:::

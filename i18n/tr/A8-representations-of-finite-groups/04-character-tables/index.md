---
title: "Karakter tabloları"
source: content/A8-representations-of-finite-groups/04-character-tables/index.md
source_hash: "3d500715"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir küpün $24$ dönmesi, küpün dört uzun köşegenini permüte eder ve bu yolla $S_4$ grubudur. @fig:ctab-opening küpü, $25$ sayılık kare bir tablonun yanında gösterir. Satırlar $S_4$'ün beş indirgenemez karakteri, sütunlar ise beş eşlenik sınıfıdır. Son satırda, dönmelerin $3 \times 3$ matrisler olarak izleri bulunur. Böyle bir tablo, bir grubun ne kadarını içerir?

::: figure fig:ctab-opening {fig=a8-ctab-opening width=0.95}
Solda: dört uzun köşegeni $1$'den $4$'e kadar numaralanmış bir küp. Dönmeleri köşegenleri permüte eder ve bu, $S_4$'ün tamamını verir. Sağda: $S_4$'ün karakter tablosu. $1, 6, 3, 8, 6$ sınıf büyüklüklerinin satırı sınıfların altında durur. Pozitif elemanlar bir renkle, negatif elemanlar başka bir renkle boyalıdır. $\chi_3'$ satırı, dönmelerin $\mathbb{R}^3$ üzerindeki izlerini içerir.
:::

Bu bölüm, tablonun ne kadarını içerdiğini gösterir. Bölüm 3 gereğince satırlar ortonormaldir; sütunlar da ortogonaldir ve normları merkezleyenlerin mertebeleridir. Satırların çekirdekleri her normal alt grubu verir; bu yüzden tablo, grubun basit ya da çözülebilir olup olmadığını söyler. Sınıf büyüklükleriyle birlikte, sınıf cebirinin sabitlerini, böylece bir elemanı iki sınıftan bir çarpım olarak yazmanın yollarının sayısını da verir. Devirli ve dihedral grupların, $A_4$'ün ve altın oranın ortaya çıktığı $A_5$'in tablolarını kuruyoruz. Burnside ve Dixon'ın bir algoritması tabloyu grubun çarpımından hesaplar ve bir Go paketi bunu mertebesi en çok $120$ olan gruplar için çalıştırır. Tablo her şeyi içermez. $D_4$ ve $Q_8$ grupları izomorf değildir, ama tabloları aynıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir grubun karakter tablosunu doğrusal karakterlerden, permütasyon karakterlerinden ve ortogonallik bağıntılarından satır satır kurmak;
- merkezleyenlerin mertebelerini sütunlardan okumak ve tek bir satırı eksik bir tabloyu tamamlamak;
- normal alt grupları, merkezi ve komütatör alt grubunu tablodan okumak ve grubun basit olup olmadığına karar vermek;
- devirli ve dihedral grupların, direkt çarpımların, $A_4$'ün ve altın oranla birlikte $A_5$'in tablolarını yazmak;
- sınıf cebiri sabitlerini hesaplamak ve birbiriyle değişmeli ikilileri tablodan saymak;
- bir tabloyu Burnside-Dixon algoritmasıyla, $S_3$ için elle, daha büyük gruplar için programla hesaplamak;
- tablonun neleri söyleyemediğini, $D_4$ ve $Q_8$ örneğiyle söylemek.

## Ön koşullar

Bölüm 3'ten karakterler (@def:chor-character), iç çarpım (@def:chor-inner-product), ortogonallik bağıntıları (@thm:chor-orthogonality), taban teoremi (@thm:chor-basis), kareler toplamı (@cor:chor-sum-squares) ve merkezî karakterler (@def:chor-central-character) gerekir. Bölüm 1'den doğrusal karakterler (@def:rgal-linear-character) ve bunların değişmelileştirmeyle bağlantısı (@prop:rgal-linear-abelianization) gerekir. A3'ten [[normal-subgroup|normal alt gruplar]] ve [[quotient-group|bölüm grupları]] (Bölüm 3), [[conjugacy-class|eşlenik sınıfları]] ve [[centralizer|merkezleyenler]] (Bölüm 4), $S_n$ ve $A_n$'nin sınıfları (Bölüm 6) ve [[solvable-group|çözülebilir gruplar]] (Bölüm 10) gerekir. Kısım 4.7 ayrıca $\mathbb{F}_p$ sonlu cisimlerini ve A5, Bölüm 5 ve 7'deki indirgenemez siklotomik polinomları kullanır. Bunlarla karşılaşmamış bir okur bu iki olguyu kabul edip devam edebilir.

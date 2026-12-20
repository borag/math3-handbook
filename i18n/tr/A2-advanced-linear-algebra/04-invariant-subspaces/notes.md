---
title: Notlar
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/notes.md
source_hash: "27eed5bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hermann Grassmann, 1844'te birçok boyutlu nicelikleri bağımsız parçalardan kurdu [@grassmann1844]. Dilini okumak zordu ve direkt toplam ancak yirminci yüzyılın soyut vektör uzaylarıyla standart bir araç oldu.

Issai Schur, 1909'da her karmaşık kare matrisin üniter bir matris aracılığıyla bir üçgen matrise benzer olduğunu ispatladı [@schur1909]. İspatı, @sec:inv-triangularization içindeki deflasyondur: önce bir özvektör, sonra geri kalan üzerinde aynı adım. Schur, özdeğerlerin $|\lambda_j|^2$ kareleri toplamını elemanların kareleri toplamıyla karşılaştırmak için üçgen biçimi kullandı. Paul Halmos, bu bölümün teorisini matrissiz, izdüşümler ve değişmez alt uzaylarla, operatörlerin diliyle yazdı [@halmos1958].

Sonsuz boyutlu bir uzayda bir operatörün, yalnızca kapalı alt uzaylar istesek bile, $\{0\}$ ve bütün uzaydan başka bir değişmez alt uzayı olması gerekmez. Per Enflo, bir Banach uzayında böyle bir operatör kurdu; çalışma 1970'lerde yapıldı ve 1987'de basıldı [@enflo1987]. Ayrılabilir bir Hilbert uzayındaki her sınırlı operatörün bu ikisinden başka kapalı bir değişmez alt uzayı olup olmadığı, değişmez alt uzay problemidir. Bu problem hâlâ açıktır.

## Buradan nereye

Bölüm 5, minimal polinomu getirir ve bir uzayı, bir polinomun çarpanlarına göre, $T$'nin polinomu olan izdüşümlerle değişmez alt uzaylara ayırır. Bölüm 6, @thm:inv-triangularization içindeki üçgen biçimi Jordan biçimine dönüştürerek inceltir. Bölüm 7, @prop:inv-smallest-invariant içindeki devirli alt uzaylardan rasyonel kanonik biçimi kurar. Bölüm 9 bir iç çarpım ekler: üçgen taban ortonormal olabilir ve değişmeli normal operatörlerin özvektörlerden oluşan ortak bir ortonormal tabanı vardır. Diferansiyel denklemlerde, $x' = Ax$ denkleminin $A$ matrisinin bir değişmez alt uzayı, çözümleri içinde kalan başlangıç noktalarının bir kümesidir; kararlı ve kararsız alt uzaylar bu türdendir. Özdeğer programları deflasyon kullanır: bir özdeğer bulduktan sonra daha küçük bir matrisle devam ederler.

## Başka kitaplar

[@axler2024, Bölüm 1 ve 5] direkt toplamları, değişmez alt uzayları, üst üçgen matrisleri ve değişmeli operatörleri determinantsız ele alır. [@roman2008, Bölüm 1] alt uzayların herhangi bir ailesi için iç ve dış direkt toplamları verir. [@hoffmankunze1971, Bölüm 6] üçgenleştirmeyi ve eş zamanlı üçgenleştirmeyi minimal polinom ve izdüşümler yoluyla ispatlar. [@hornjohnson2013, Bölüm 2] Schur'un üniter üçgenleştirmesinden başlar ve matrisler için birçok sonuç çıkarır. [@treil2026, Bölüm 6] çevrimiçi ve ücretsizdir; üçgen biçimi ortonormal bir tabanla ispatlar.

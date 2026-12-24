---
title: Notlar
source: content/G9-differential-topology/10-exotic-spheres/notes.md
source_hash: "1d1369c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Milnor egzotik küreleri aramıyordu. 1950'lerde, homotopi grupları orta boyutun altında sıfır olan $2n$ boyutlu kapalı manifoldları inceliyordu. $8$ boyutundaki en basit durum, bir 8-hücresi olan bir 4-küredir. Örnekler kurmak için $S^4$ üzerinde, sınırı $S^7$'nin homolojisine sahip olan disk demetlerini aldı ve onları bir diskle kapatmayı denedi. Thom ve Hirzebruch'un imza teoremi bir çelişki verdi. Demek ki sınır, pürüzsüz manifold olarak $S^7$ olamazdı ve Milnor, sınırın topolojik uzay olarak $S^7$ olduğunu gösteren iki kritik noktalı fonksiyonu buldu. Makale yedi sayfadır [@milnor1956].

Milnor 1959 tarihli bir ön baskıda, rankı $8$ ve determinantı $1$ olan çift bir matristen yola çıkarak, borulama ve bir kulp daha kullanarak bir homotopi küresi kurdu. $E_8$ çizgesiyle yapılan daha basit kuruluşu Hirzebruch önerdi. Aynı yıl Milnor'un küreler üzerindeki türevlenebilir yapılar hakkındaki makalesi yayımlandı [@milnor1959]. Kervaire 1960'ta, hiçbir pürüzsüz yapısı olmayan $10$ boyutlu bir kapalı topolojik manifold buldu [@kervaire1960]. Eells ve Kuiper daha ince olan değişmezi 1962'de verdi [@eellskuiper1962], Kervaire ve Milnor da $\Theta_n$ grupları hakkındaki makaleyi 1963'te yazdı [@kervairemilnor1963]. 1966'da Brieskorn konuyu karmaşık hiperyüzeylerin tekil noktalarıyla ilişkilendirdi [@brieskorn1966].

$\Theta_n$ grupları kürelerin kararlı homotopi gruplarına bağlıdır ve bunlar hâlâ hesaplanmaktadır. Hill, Hopkins ve Ravenel, Kervaire'in sorusunu $126$ dışındaki bütün boyutlarda çözdü [@hillhopkinsravenel2016]. Wang ve Xu, yalnız bir pürüzsüz kürenin bulunduğu, tek sayı olan son boyutun $61$ olduğunu buldu [@wangxu2017]. Isaksen, Wang ve Xu tabloları, küçük boşluklarla, $90$ boyutuna kadar genişletti [@isaksenwangxu2023]. $4$ boyutunda soru açıktır. Aralık 2026 tarihli, hakem denetiminden geçmemiş bir ön baskı, egzotik 4-kürelerin var olduğunu iddia ediyor [@openai2026k].

## Buradan nereye

G11, Pontryagin sınıflarını kurar ve imza teoremini ispatlar. Böylece @sec:exot-invariant kısmındaki kutu da tamamlanır. Sonraki soruları eğrilik verir. Gromoll ve Meyer'in küresinin, eğriliği negatif olmayan bir metriği vardır [@gromollmeyer1974] ve hangi egzotik kürelerin pozitif eğrilikli metrikleri olduğu sorulabilir.

Mathlib'de [@mathlib2026] pürüzsüz manifoldlar ve vektör demetleri vardır, ama karakteristik sınıflar ve bir manifoldun imzası yoktur. Mathlib, egzotik bir 7-kürenin varlığını, ispatı olmadan, istenen bir teorem olarak ifade eder. $E_8$ matrisi, determinantıyla birlikte, bir Lie cebirinin Cartan matrisi olarak Mathlib'de vardır. @exr:exot-lean-values bunu kullanır.

## Başka kitaplar

Milnor'un makalesi [@milnor1956] kısadır ve bu bölümden sonra okunabilir. Karakteristik sınıflar için Milnor ve Stasheff'i [@milnorstasheff1974] okuyun: Pontryagin sınıfları Kısım 15'te, imza teoremi Kısım 19'dadır, Kısım 20 ise egzotik küreleri ele alır. Kosinski [@kosinski1993, Bölüm 6 ve 10], borulamayı ve $\Theta_n$ gruplarını kulplarla işler. Crowley ve Escher [@crowleyescher2003], $S^4$ üzerindeki bütün 3-küre demetlerini sınıflandırır.

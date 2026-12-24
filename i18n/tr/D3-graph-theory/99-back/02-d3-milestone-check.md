---
title: Kitap sonu değerlendirmesi
source: content/D3-graph-theory/99-back/02-d3-milestone-check.md
source_hash: "d28af3ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kontrol, kitabın dönüm noktasını test eder: Kuratowski teoremini ispatlayabilir ve ona götüren araçları kullanabilirsiniz. Kontrolde 15 soru var: her bölüm için bir ya da iki soru, kitabın beş kesimine göre gruplanmış. Soruları kalemle çözün ve kitabın programlarını yalnızca bir cevabı kontrol etmek için kullanın. Çoğu kişi için yaklaşık 90 dakika gerekir. Cevaplar @sec:d3-milestone-answers kısmındadır ve her cevap, yeniden okunacak kısımları belirtir.

## Bağlantılılık ve eşlemeler

1. $Q_3$ küpünde, $000$ köşesinden $111$ köşesine giden ve ortak iç köşesi olmayan üç yol bulun. Neden böyle dört yol yoktur? $000$ ile $111$ köşelerini ayıran en küçük köşe kümesini verin ve bu kümenin büyüklüğünü yolların sayısına eşitleyen teoremi söyleyin.
2. $G$ çizgesinde $v$ köşesini paylaşan $abv$ ve $cdv$ üçgenleri ile bir de $ce$ ayrıtı vardır. $G$ çizgesinin bloklarını ve kesim köşelerini bulun ve blok ağacını çizin.
3. $G$ çizgesinde, üç ayrık üçgenin her birinden bir köşeye bağlı bir $z$ köşesi vardır, yani çizgenin 10 köşesi vardır. Tutte-Berge formülünü kullanarak $G$ çizgesinin en büyük eşlemesinin büyüklüğünü bulun ve bu büyüklükte bir eşleme verin.
4. Mükemmel eşlemesi olmayan kübik bir çizge kurun. Bu çizge Petersen teoreminin hangi varsayımını sağlamaz?

## Döngüler ve boyamalar

5. $m < n$ olsun. $K_{m,n}$ çizgesinin Hamilton döngüsü olmadığını gösterin. Sonra $K_{3,3}$ çizgesinin kapanışını hesaplayın ve Bondy ile Chvátal teoreminin $K_{3,3}$ hakkında size ne söylediğini belirtin.
6. $M(C_5)$ Mycielski çizgesinin kaç köşesi ve kaç ayrıtı vardır? Kromatik sayısı ve en kısa döngüsünün uzunluğu nedir?
7. $K_5$ ve $K_{3,4}$ çizgelerinin kromatik indeksini bulun ve her cevabın arkasındaki teoremi söyleyin.
8. $K_{2,4}$ çizgesinin köşelerine, içlerinden uygun bir boyama seçilemeyecek biçimde 2 elemanlı listeler verin. Her düzlemsel çizge 4-seçilebilir midir? Kitabın düzlemsel çizgeler ve listeler hakkında neyi ispatladığını söyleyin.

## Ekstremal ve yönlü çizgeler

9. 10 köşeli ve $K_4$ içermeyen bir çizgenin en fazla kaç ayrıtı olabileceğini ve bu sayıya ulaşan çizgeyi bulun. Sonra aynısını 7 köşeli ve üçgen içermeyen çizgeler için yapın.
10. $(0, 1, 3, 3, 3)$ bir turnuvanın puan dizisi midir? Landau teoremini kullanın ve turnuva varsa onu oluşturun.

## Doğrusal cebir

11. $K_4$ çizgesinin kapsayan ağaçlarını iki yolla sayın: Laplace matrisinin bir kofaktörüyle ve Laplace matrisinin özdeğerleriyle.
12. Petersen çizgesi $(10, 3, 0, 1)$ parametreleriyle güçlü düzenli bir çizgedir. Çizime bakmadan, yalnızca bu dört parametreden özdeğerlerini ve katlılıklarını bulun.

## Düzlemsellik

13. $K_{3,3}$ çizgesinin düzlemsel olmadığını ispatlamak için Euler formülünü kullanın. Sonra Petersen çizgesinin düzlemsel olmadığını ispatlamak için bu formülü Petersen çizgesinin 5 olan çevresiyle birlikte kullanın. Kuratowski teoremini kullanmayın.
14. Wagner çizgesi $V_8$'in köşeleri $0, \dots, 7$'dir; ayrıtları bir 8-döngüsünün $\{i, i + 1\}$ ayrıtları (mod 8) ve dört uzun köşegen $\{i, i + 4\}$'tür. $V_8$ içinde $K_{3,3}$ çizgesinin bir altbölüntüsünü bulun. $V_8$ neden $K_5$ çizgesinin hiçbir altbölüntüsünü içeremez?
15. $K_4$ çizgesini Tutte yöntemiyle çizin; dış üçgen $(0, 0)$, $(3, 0)$ ve $(0, 3)$ noktalarında olsun. Dördüncü köşe nereye gider? Sonra $H(2)$ Heawood sayısını hesaplayın ve cinsi 2 olan yüzeyde $H(2)$ rengin gerekebileceğini hangi çizgenin gösterdiğini söyleyin.

## Nereden başlamalı

12 ya da daha fazla soruyu doğru yaptıysanız dönüm noktasına ulaştınız demektir. O zaman @sec:d3-where-next kısmındaki kitaplara geçin. Bir kesimde soruları yanlış yaptıysanız, cevaplarının belirttiği kısımları yeniden okuyun ve o kesimin sorularını bir hafta sonra yeniden çözün.

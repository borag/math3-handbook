---
title: Hazır mısınız?
source: content/D3-graph-theory/00-front/02-d3-are-you-ready.md
source_hash: "a93e690f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu test, bu kitabın D1 Ayrık Matematik ve A1 Doğrusal Cebir kitaplarından kullandığı becerileri kontrol eder. Testte 15 soru var. Soruları bilgisayar kullanmadan, kurşun kalemle çözün. Çoğu kişi için yaklaşık 45 dakika yeter. Cevaplar kitabın sonunda, @sec:d3-answers kısmındadır ve her cevap, o beceriyi öğreten D1 ya da A1 kısmını belirtir.

12 ya da daha fazla soruyu doğru yaparsanız Bölüm 1 ile başlayın. Bir soruyu yanlış yaparsanız, bu kitabın o beceriye ihtiyaç duyan bölümüne gelmeden önce cevabın belirttiği kısmı okuyun. Soru 1 ile 5 arası Bölüm 1'den itibaren gerekir. Soru 6 ile 8 arası Bölüm 2, 3 ve 6 için gerekir. Soru 9 ile 11 arası Bölüm 5, 6, 7 ve 12 için gerekir. Soru 12, Kısım 5.4 ve 10.4 için, Soru 13 ile 15 arası da Bölüm 10 ve 11 için gerekir.

## Çizgeler

1. Hiçbir çizgenin, hepsi 3 dereceli olan 9 köşesi olamayacağını ispatlayın. 3 dereceli 8 köşesi olan bir çizgenin kaç ayrıtı vardır?
2. $Q_3$ küp çizgesi iki parçalı mıdır? Petersen çizgesi iki parçalı mıdır? Her cevap için bir ispat verin.
3. $G$ çizgesinin köşeleri $1, \dots, 6$ ve ayrıtları $12$, $13$, $23$, $34$, $45$, $46$ ve $56$'dır. $G$'nin hangi ayrıtları köprüdür? D1'deki köprü testini döngüler cinsinden ifade edin.
4. 10 köşeli bir ağacın kaç ayrıtı vardır? Bir ağacın yalnızca 1 dereceli ve 3 dereceli köşeleri var ve köşelerinden dördü 3 derecelidir. Kaç yaprağı vardır?
5. $K_4$, $K_5$ ve $K_{2,4}$ çizgelerinden hangilerinin Euler devresi vardır? Kullandığınız teoremi ifade edin.

## Eşlemeler

6. Hall teoremini ifade edin. Parçaları $\{a, b, c, d\}$ ve $\{1, 2, 3, 4\}$ olan iki parçalı çizgede $a$, $b$ ve $c$ köşeleri yalnızca 1 ve 2'ye komşudur, $d$ ise 3 ve 4'e komşudur. $a$, $b$, $c$ ve $d$'yi kapsayan bir eşleme var mıdır? Hall koşulunun bozulduğu bir küme varsa onu adlandırın.
7. $P$ yolunun köşeleri sırayla $1, \dots, 6$'dır ve $M = \{23, 45\}$, $P$'nin bir eşlemesidir. $M$ için bir artırıcı yol ve onun verdiği daha büyük eşlemeyi bulun. Berge teoremini ifade edin.
8. Kőnig teoremini ifade edin. $K_{2,3}$ için bir en büyük eşleme ve bir en küçük köşe örtüsü bulun.

## Boyamalar ve düzlem çizgeleri

9. Açgözlü algoritmanın her çizgeyi en çok $\Delta(G) + 1$ renkle neden boyadığını açıklayın. $\chi(C_5)$ değerini ve Petersen çizgesinin $\chi$ değerini bulun.
10. Bağlantılı bir düzlem çizgesinin 10 köşesi ve 15 ayrıtı var. Kaç yüzü vardır? $n \ge 3$ köşeli bir düzlemsel basit çizgenin en çok $3n - 6$ ayrıtı olduğunu ispatlayın ve bundan $K_5$'in düzlemsel olmadığını çıkarın.
11. $K_4$'ün ayrıtlarını, ortak ucu olan ayrıtlar farklı renk alacak şekilde üç renkle boyayın. $K_3$'ün ayrıtları için neden üç renk gerekir?

## Olasılık

12. $m$ ayrıtlı bir çizgenin her köşesi rastgele kırmızıya ya da maviye boyanıyor; her renk $1/2$ olasılıkla seçiliyor ve seçimler öteki köşelerden bağımsız. Uçları farklı renk alan ayrıtların sayısının beklenen değeri nedir? Bundan, her çizgenin en az $m/2$ ayrıtlı bir kesimi olduğunu çıkarın.

## Doğrusal cebir

13. $\begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ matrisinin determinantını, ilk satır boyunca kofaktör açılımıyla hesaplayın.
14. $A$, $K_3$'ün komşuluk matrisi olsun. $A^2$ ve $A^3$'ü hesaplayın. Verilen bir köşeden başlayan, uzunluğu 3 olan kaç kapalı yürüyüş vardır? $A^3$'ün izi, bir çizgenin üçgenlerini nasıl sayar?
15. Köşeleri 1, 2 ve 3, ayrıtları $12$ ve $23$ olan yolun $L = D - A$ Laplace matrisini yazın. $(1, 1, 1)$, $(1, 0, -1)$ ve $(1, -2, 1)$ vektörlerinin $L$'nin özvektörleri olduğunu gösterin ve özdeğerleri bulun. Kaç özdeğer 0'dır ve bu sayı neyi sayar?

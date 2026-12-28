---
title: Bu kitap nasıl kullanılır
source: content/A5-galois-theory/00-front/01-a5-how-to-use.md
source_hash: "ffc03761"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci dereceden denklemlerin kök formülü $x^2 + bx + c = 0$ denklemini tek bir karekökle çözer. On altıncı yüzyılda İtalyan cebirciler, 3. ve 4. dereceden denklemler için karekökler ve küpkökler kullanan formüller buldu. 5. derece için kimse bir formül bulamadı ve on dokuzuncu yüzyılda Ruffini, Abel ve Galois bunun nedenini gösterdi. Bu kitap, $x^5 - 4x + 2$ polinomunun köklerinin tam sayılardan başlayarak $+$, $-$, $\times$, $\div$ ve $n$. dereceden köklerle yazılamayacağını ispatlar. Aynı fikirler, cetvel ve pergelle hiçbir çizimin bir küpü iki katına çıkaramayacağını ya da $60^\circ$'lik bir açıyı üç eşit parçaya bölemeyeceğini de gösterir. Ayrıca $q$ elemanlı bir cismin ancak ve ancak $q$ bir asalın kuvveti ise var olduğunu gösterir. Araç, bir cisim genişlemesinin Galois grubudur: A3'te incelemeyi öğrendiğiniz sonlu bir grup, A4'te kurmayı öğrendiğiniz bir cisme bağlanır. Galois'nın teoremi bu grubun alt gruplarını iki uç arasındaki cisimlerle eşler. @fig:a5-chapter-graph içindeki resim, kitabın beş kesimini ve bunların birbirine nasıl dayandığını gösterir.

::: figure fig:a5-chapter-graph {fig=a5-front-chapter-graph width=0.95}
Bu kitabın on iki bölümü, kısa başlıklarla, beş kesimde. Her kesim Kesim I'i kullanır, bu yüzden Kesim I ötekilerin altında bir şerit olarak çizilmiştir. Bir kesimden başka bir kesime giden ok, ikinci kesimin bir bölümünün birinci kesimin bir bölümünü kullandığını söyler. Bir kesim, oklardan oluşan bir yolla kendisine varılan her kesimi de kullanır; bu yüzden Kesim IV, Kesim III üzerinden Kesim II'yi kullanır.
:::

## Neden okumalı

Galois teorisi, cisimler hakkındaki bir soruyu sonlu gruplar hakkındaki bir soruya çevirir ve grup sorusu cevaplanabilir. Cetvel ve pergelle hangi uzunlukların ve hangi düzgün çokgenlerin çizilebileceğine karar verir ve Gauss'un 17 kenarlı düzgün çokgeni çizişini açıklar. Hangi denklemlerin köklerle çözülebileceğine karar verir. Her sonlu cismi betimler; sonlu cisimler de kodların, AES şifresinin ve kriptografinin önemli bir bölümünün üzerine kurulduğu zemindir. Cebirsel sayı teorisinin de başlangıcıdır: $\mathbb{Q}$ üzerindeki bir polinomun grubu, polinomun her asal modülünde nasıl çarpanlarına ayrıldığında yeniden ortaya çıkar.

Kitabı bitirdiğinizde şunları yapabileceksiniz:

- bir cisim genişlemesinin derecesini, bir elemanın minimal polinomunu ve bir $K(\alpha)$ cisminde tersleri, normları ve izleri hesaplamak;
- bir polinomun parçalanma cismini kurmak ve otomorfizmalarını saymak;
- cetvel ve pergelle hangi uzunlukların ve hangi düzgün çokgenlerin çizilebileceğine karar vermek, küpün iki katına çıkarılamayacağını ve $60^\circ$'lik açının üç eşit parçaya bölünemeyeceğini ispatlamak;
- bir polinomun katlı kökü olup olmadığını test etmek ve sonlu bir ayrılabilir genişlemenin bir ilkel elemanını bulmak;
- $\mathbb{F}_{p^n}$ cismini kurmak, çarpımsal grubunun bir üretecini bulmak, alt cisimlerini listelemek ve bir doğrusal geri beslemeli kaydırma yazmacını çalıştırmak;
- Galois teorisinin temel teoremini ispatlamak ve $\mathbb{Q}(\sqrt2, \sqrt3)$, $\mathbb{Q}(\sqrt[3]{2}, \omega)$, $x^4 - 2$ polinomunun parçalanma cismi ve $\mathbb{Q}(\zeta_7)$ için alt grup kafesini ve ara cisimler kafesini yan yana çizmek;
- $\Phi_n$ siklotomik polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu ispatlamak, $\mathbb{Q}(\zeta_n)$ cisminin Galois grubunu hesaplamak ve düzgün 17-geni çizmek;
- üçüncü ve dördüncü dereceden denklemleri Galois gruplarından yola çıkarak köklerle çözmek ve Galois ölçütünü ispatlamak;
- $x^5 - 4x + 2$ polinomunun köklerle çözülemediğini ve $n \ge 5$ için $n$. dereceden genel denklemin de köklerle çözülemediğini ispatlamak;
- $\mathbb{Q}$ üzerinde üçüncü ya da dördüncü dereceden bir polinomun Galois grubunu hesaplamak ve herhangi bir polinomun grubunu asallar modülündeki çarpanlarından tahmin etmek;
- bir cismin cebirsel kapanışını kurmak, Liouville sayılarının aşkın olduğunu ispatlamak ve aşkınlık derecelerini hesaplamak;
- $\mathbb{F}_p$ cisminin cebirsel kapanışının Galois grubunu $\widehat{\mathbb{Z}}$ profinit tam sayıları olarak betimlemek ve sonsuz genişlemeler için temel teoremi ifade etmek.

## Bu kitap kimler için

Kitap, A4 Halkalar kitabını bitirmiş, üniversitenin üçüncü yılındaki öğrenciler içindir. Kendi başına öğrenen ve denklemler hakkındaki klasik soruları cevaplayan teoriyi isteyen yetişkinler için de yazılmıştır. Üçüncü yılın ilk cebir kitabıdır; A6 Modüller ve A8 Sonlu Grupların Temsilleri kitaplarıyla yan yanadır. A7 Değişmeli Cebir, T4 Eliptik Eğriler, D5 Kodlama Teorisi, F8 Model Teorisi ve F12 Matematik Tarihi bu kitaptan başlar; T2 Cebirsel Sayı Teorisi ise ona A7 üzerinden ulaşır.

A3'ün Bölüm 1-6'sı ve Bölüm 10'u gerekir. Bunlar grupları ve alt grupları, Lagrange teoremini ve alt grup kafesini, normal alt grupları ve bölüm gruplarını kapsar. Ayrıca yörüngeleri ve sabitleyenleriyle grup etkilerini, Sylow teoremlerini, simetrik ve alterne grupları ve çözülebilir grupları kapsar. A4'ün Bölüm 1-6'sı gerekir: halkalar, idealler, bölüm halkaları, indirgenemez bir $f$ için $K[x]/(f)$ cismi, Frobenius dönüşümü, Öklid bölgeleri, polinom halkaları, Gauss lemması ve indirgenemez polinomlar için testler. A2'nin cisimler, boyut ve kule yasası üzerine Bölüm 1'i ve A2, Kısım 5.3 ve 7.2'deki minimal polinom ve eşlik matrisi gerekir. F1'in Bölüm 8-10'undaki en büyük ortak bölen, Euler fonksiyonu ve sayılabilir kümeler de gerekir. Önce @sec:a5-are-you-ready kısmındaki testi çözün. Yaklaşık 40 dakika sürer. Her cevap, o beceriyi öğreten A2, A3 ya da A4 kısmının adını verir; böylece yanlış bir cevap başlamadan önce neyi okumanız gerektiğini söyler.

## Bir bölüm nasıl ilerler

Her bölümün parçaları aynıdır.

1. Bir resim ve bölümün çözdüğü bir problem.
2. Hedefler: bölümden sonra neler yapabileceğiniz.
3. Ön koşullar: bölümün kullandığı, bu kitabın ve önceki kitapların bölümleri.
4. Kısımlar. Her kısım, içinde hesap yapabileceğiniz bir cisimle ya da sayılarla küçük bir örnekle başlar, sonra tanımları, tam ispatlı teoremleri ve daha fazla örneği verir. Uzun bir ispat, planını numaralı adımlarla vererek başlar. “Dikkat” adlı bir kutu, yapılması kolay bir hatayı adlandırır.
5. Algoritmalar. Bazı kısımlar, Go dilinde bir programla birlikte bir algoritma verir. Programlar kitabın kaynağındaki `examples/A5` klasöründedir ve onları kontrol eden testlerle birliktedir. $\mathbb{Q}(\alpha)$ ve $\mathbb{F}_q$ cisimlerinde hesap yaparlar, simetrik polinomları indirgerler, Gauss periyotlarını ve siklotomik polinomları bulurlar, üçüncü ve dördüncü dereceden denklemleri formülleriyle çözerler, gerçek kökleri sayarlar ve Galois gruplarını asallar modülündeki çarpanlardan tahmin ederler.
6. Her kısmın sonunda “Kendinizi sınayın”: kısa sorular; cevapları bölümün sonundadır.
7. Notlar: fikirlerin tarihi, sonraki matematikte nereye vardıkları ve başka kitaplar.
8. Bir özet.
9. Dört basamaklı bir merdivende alıştırmalar. Bir yıldız (★) bir kısmın doğrudan kullanımıdır. İki yıldız (★★) bir yöntem seçmeyi ya da iki kısmı birlikte kullanmayı gerektirir. Üç yıldız (★★★) bir fikir gerektirir ve bazılarının ipucu vardır. Dört yıldız (★★★★) daha zor problemlerdir; bazıları klasik makalelerden ve kitaplardandır. Her alıştırmanın, kendi bölümünün sonunda bir çözümü ya da ipucu vardır.

Bu kitabın birçok ifadesinin ardından “Lean'de” adlı kutular gelir. Böyle bir kutu, ifadenin Lean'deki adını ve ifadeyi Lean'in okuduğu biçimiyle verir; bu kutuyu atlayabilirsiniz. Kitabın teoremlerinin birçoğu serinin Lean kütüphanesinde Lean ile de ispatlanmıştır; Lean, bir ispatın her adımını kontrol eden bir bilgisayar programıdır. Her bölümde Lean ile bir alıştırma vardır. F1, Kısım 1.6'dan başlayarak Lean okumayı öğretir. Lean kütüphanesi Mathlib, Galois teorisinin önemli bir bölümünü içerir, ama cetvel ve pergelle çizimleri, Dedekind'in asallar modülündeki çarpanlar üzerine teoremini ve Chebotarev teoremini içermez.

## Nasıl okunmalı

İspatlar bu kitabın asıl içeriğidir. Her ispatı elinizde bir kalemle okuyun. Bir ispatı okumadan önce, birkaç dakika boyunca fikri kendiniz bulmaya çalışın. Okuduktan sonra kitabı kapatın ve ispatı kendi sözlerinizle yeniden yazın.

Dört cisim her bölümde yeniden karşınıza çıkar: 4. dereceden $\mathbb{Q}(\sqrt2, \sqrt3)$, 6. dereceden $\mathbb{Q}(\sqrt[3]{2}, \omega)$, birim köklerin oluşturduğu $\mathbb{Q}(\zeta_n)$ cisimleri ve $\mathbb{F}_{p^n}$ sonlu cisimleri. Genel bir teoremi okumadan önce onu bunlardan biri üzerinde kontrol edin. Bir bölüm yeni bir Galois genişlemesiyle karşılaştığında yan yana iki kafes çizin: solda Galois grubunun alt gruplarını, sağda ara cisimlerini. Birincinin her kenarına indeksi, ikincinin her kenarına dereceyi yazın. Kitabın resimleri onları bu biçimde çizer.

Büyük dereceli cisimlerdeki hesapları kontrol etmek için bilgisayar yararlıdır ve kitabın Go programları bunların çoğunu yapar. Küçük olanları önce elle yapın.

## Gösterim

Cisimler $K$, $L$, $E$ ve $F$ ile yazılır ve $L/K$ bir cisim genişlemesidir; $K$, $L$'nin bir alt cismidir. $[L : K]$ onun derecesidir, yani A2'deki gibi $L$'nin $K$ üzerinde bir vektör uzayı olarak boyutudur. $K(\alpha)$, $K$'yi ve $\alpha$'yı içeren en küçük cisimdir; $K[\alpha]$ da bunları içeren en küçük halkadır. $m_\alpha$, ya da cisim önemli olduğunda $m_{\alpha, K}$, bir $\alpha$ elemanının $K$ üzerindeki minimal polinomudur. $N_{L/K}$ ve $\operatorname{Tr}_{L/K}$ cisim normu ve cisim izidir. $\operatorname{Aut}(L/K)$, $L$'nin $K$'yi sabit bırakan otomorfizmalarının grubudur; $\operatorname{Gal}(L/K)$ ise $L/K$ bir Galois genişlemesi olduğunda aynı gruptur. $\operatorname{Gal}(f)$, bir $f$ polinomunun Galois grubudur, köklerinin permütasyonlarından oluşan bir gruptur. $L^H$, $L$'nin otomorfizmalarından oluşan bir $H$ grubunun sabit cismidir.

$\mathbb{F}_q$, $q$ elemanlı cisimdir ve $\operatorname{Frob}$, A4'teki gibi $x \mapsto x^p$ Frobenius dönüşümüdür. $\zeta_n$ bir ilkel $n$. dereceden birim köktür; $\mathbb{C}$ içinde çalışırken $e^{2\pi i/n}$'dir ve $\omega = \zeta_3$'tür. $\Phi_n$, $n$. siklotomik polinomdur ve $\varphi$ Euler fonksiyonudur. $\mathbb{Z}/n$, A3 ve A4'teki gibi $n$ modülündeki tam sayılar halkasıdır ve $(\mathbb{Z}/n)^\times$ onun tersinir elemanlar grubudur. $S_n$, $A_n$, $D_n$ ve $V_4$, A3'teki simetrik, alterne, dihedral ve Klein dörtlü gruplarıdır. $\Delta(f)$ bir polinomun diskriminantıdır ve $\overline{K}$, $K$'nin bir cebirsel kapanışıdır. $\mathbb{Z}_p$, $p$-adik tam sayılar halkasıdır ve $\widehat{\mathbb{Z}}$ profinit tam sayılar halkasıdır. “A3, Kısım 10.3” gibi bir gönderme, A3'ün bir kısmını gösterir.

## Beş kesim

Kesim I, Bölüm 1-3, cisimlerin dilini verir: cisim genişlemeleri ve dereceleri, cebirsel elemanlar ve minimal polinomlar, parçalanma cisimleri ve simetrik polinomlar, ve ilk uygulama olarak cetvel ve pergelle çizimler. Kesim II, Bölüm 4 ve 5, bir Galois genişlemesinin gerektirdiği iki koşulu, ayrılabilirliği ve normalliği verir ve her sonlu cismi kurar. Kesim III, Bölüm 6 ve 7, Galois teorisinin temel teoremini ispatlar ve onu birim köklerin cisimleri için ayrıntılı olarak işler. Kesim IV, Bölüm 8-10, denklemler hakkındadır: Kummer genişlemeleri ve köklerle çözülebilirlik için Galois ölçütü, beşinci dereceden denklemin köklerle çözülemezliği ve Galois gruplarının hesaplanması. Kesim V, Bölüm 11 ve 12, sonlu genişlemelerin ötesine geçer: cebirsel kapanışlara ve aşkın sayılara, ve sayı teorisi üzerine sonraki kitapların incelediği sonsuz Galois gruplarına.

## Okuma yolları

Kitabı sırayla okuyabilirsiniz. Aşağıdaki yollar daha kısadır ve her biri sonraki kitaplardan bir gruba götürür.

- Her okur için çekirdek: Bölüm 1, 2, 4 ve 6.
- Klasik problemler: çekirdek, sonra Bölüm 3, 7, 8 ve 9.
- Sonlu cisimlere ve kodlamaya (D5) giden yol: Bölüm 1, 2, 4, 5, 6 ve 7.
- Sayı teorisine (T2 ve T4) giden yol: çekirdek, sonra Bölüm 5, 7, 10 ve 12.
- Değişmeli cebire ve model teorisine (A7 ve F8) giden yol: çekirdek, sonra Bölüm 5 ve 11. A7 için, sonlu bir cismin cebirsel kapanışı ve ters limitler üzerine olan Kısım 12.1 ve 12.2'yi de okuyun.
- Bir dönemlik ders: Bölüm 1-4 ve 6-9.

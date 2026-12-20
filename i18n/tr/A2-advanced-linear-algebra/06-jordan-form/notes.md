---
title: Notlar
source: content/A2-advanced-linear-algebra/06-jordan-form/notes.md
source_hash: "a28a2bdd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Değişmezleri ilk bulan Karl Weierstrass'tır. 1868'de karmaşık sayılar üzerinde, $\det B \neq 0$ olan çift doğrusal formlardan oluşan $xB - A$ demetini inceledi [@weierstrass1868]. $xB - A$ matrisinin $j \times j$ minörlerinin en büyük ortak bölenini $D_j$ olarak aldı ve $D_j / D_{j-1}$ oranlarını doğrusal çarpanların kuvvetlerine ayırdı. Bu kuvvetler elemanter bölenlerdir. Böyle iki demetin ancak ve ancak elemanter bölenleri aynı ise denk olduğunu ispatladı. $B = I$ için elemanter bölenler her $J_k(\lambda)$ bloğuna karşılık gelen $(x - \lambda)^k$ polinomlarıdır. Ama Weierstrass bir normal biçim yazmadı.

Camille Jordan normal biçimi 1870'de, yerine koyma grupları üzerine yazdığı incelemede yazdı [@jordan1870]. Değişkenlerin bir $p$ asalı modülünde, yani $\mathbb{F}_p$ üzerinde, doğrusal yerine koymalarıyla çalıştı ve gereken yerde $\mathbb{F}_p$ cismine polinomların köklerini ekledi. Değişkenleri gruplara ayırdı ve her grupta yerine koyma bir $J_k(\lambda)$ bloğunun biçimini aldı. Çalışması, Weierstrass'ın çalışmasından bağımsızdı.

1874'te bu iki çizgi, Jordan ile Leopold Kronecker arasındaki açık bir tartışmada buluştu [@brechenmacher2007]. Kronecker, bir kanonik biçimin ancak değişmezleri katsayılardan rasyonel işlemlerle hesaplanabiliyorsa yararlı olduğunu söyledi. Minörlerin en büyük ortak bölenleri böyle hesaplanabilir. Jordan'ın biçimi ise karakteristik polinomun köklerine ihtiyaç duyar. Jordan, kendi biçiminin daha basit olduğunu ve yapıyı bir bakışta gösterdiğini söyledi. İki görüş de bugün hâlâ kullanılıyor. Bölüm 7'deki değişmez çarpanlar ve rasyonel kanonik biçim her cisim üzerinde hesaplanır. Jordan biçimi ise karakteristik polinom parçalandığında yapıyı gösterir.

@sec:jor-nilpotent kısmındaki nokta diyagramı, bir bölüntünün Young diyagramıdır ve @cor:jor-nilpotent-classes sonucundaki sayım, Jordan biçimini bölüntüler teorisine bağlar. Gene Golub ve James Wilkinson 1976'da Jordan biçiminin neden kayan noktalı sayılarla hesaplanamayacağını ve bir sayısal programın bunun yerine neyi hesaplayabileceğini açıkladı [@golubwilkinson1976].

## Buradan nereye

Bölüm 7, $\chi_T$ polinomunun parçalandığı varsayımını bırakır. $V$ uzayını $F[x]$ üzerinde bir modül olarak okur ve Weierstrass'ın değişmez çarpanlarıyla her cisim üzerinde rasyonel kanonik biçimi bulur. Smith biçimi bunları @exr:jor-dispute alıştırmasındaki gibi minörlerin en büyük ortak bölenleriyle hesaplar. $\chi_T$ parçalandığında elemanter bölenler Jordan biçimini geri verir. Bölüm 9, bir programın kararlı biçimde hesaplayabileceği üçgen biçim olan Schur biçimini verir ve sayısal çalışmada Jordan biçiminin yerini alır. D1, Bölüm 6'da, $k$ katlı bir $\lambda$ kökü olan bir doğrusal indirgeme bağıntısının $j < k$ için $n^j \lambda^n$ çözümleri vardır. Bunlar, @prop:jor-power önermesindeki $J_k(\lambda)^n$ matrisinin $\binom{n}{j} \lambda^{n-j}$ elemanlarıyla aynı uzayı gerer. @thm:jor-exp-block teoremindeki $t^j e^{\lambda t}$ fonksiyonları, sabit katsayılı ve katlı köklü doğrusal diferansiyel denklemleri çözer.

## Başka kitaplar

[@axler2024, Bölüm 8], bu bölümün yaptığı gibi, Jordan biçimini determinant kullanmadan genelleştirilmiş özvektörlerden ve nilpotent operatörlerden ispatlar. [@hoffmankunze1971, Bölüm 7], Jordan biçimini rasyonel biçimden ve devirli ayrışımdan elde eder. [@hornjohnson2013, Bölüm 3], karmaşık matrisler için Jordan biçimini ispatlar, blokları kuvvetlerin rankları ile sayar ve gerçek Jordan biçimini Kısım 3.4'te verir. [@roman2008, Bölüm 8], Jordan biçimini modüller diliyle ele alır. [@golubwilkinson1976], sayısal problemin tam bir anlatımını verir.

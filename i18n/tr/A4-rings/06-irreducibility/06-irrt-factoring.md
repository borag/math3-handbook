---
title: Uygulamada çarpanlara ayırma
source: content/A4-rings/06-irreducibility/06-irrt-factoring.md
source_hash: "d97b4bb4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki testler tek bir soruyu yanıtlıyor: $f$ indirgenemez mi? Bir bilgisayar cebir sistemi, çarpanlar varsa onları da bulmalıdır. Bu kısım, sistemin bunu nasıl yaptığını önce $\mathbb{F}_p$ üzerinde, sonra $\mathbb{Z}$ üzerinde anlatıyor. Ana adımları ispatlıyoruz, geri kalanını kısaca özetliyoruz.

## Sonlu cisim üzerinde

En basit yöntem, @alg:irrt-finite-field algoritmasını genişletir. Derecesi $1, 2, \dots$ olan monik $g$ polinomlarını sırayla deneyin ve $f$'yi $g$'ye mümkün olduğu kadar çok kez bölün. Bu yolla bulunan bir çarpan indirgenemezdir, çünkü onun çarpanlarının derecesi daha küçüktür ve onlar daha önce bölünüp çıkarılmıştır. Arama, kalanın derecesi geçerli derecenin iki katından küçük olduğunda durur ve o zaman kalan indirgenemezdir. Paketin `FactorFp` fonksiyonu bu yolla çalışır. Testleri, $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerindeki çok sayıda rastgele polinom için çarpanların çarpımının yeniden $f$'yi verdiğini kontrol eder. Örneğin,
$$ x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1) \quad \text{şu cisim üzerinde: } \mathbb{F}_2 . $$

Maliyet $p^{n/2}$ gibi büyür. Bu, büyük $p$ ya da $n$ için çok yavaştır. @prop:irrt-frobenius-product sonucundan üç daha iyi adım çıkar.

1. *Tekrarlanan çarpanlar.* @lem:irrt-squarefree gereğince $f$'nin bir kare çarpanı $\gcd(f, Df)$'yi böler. Yani $Df = 0$ olmadıkça, sabit olmayan bir $\gcd(f, Df)$, $f$'nin öz çarpanıdır. $Df = 0$ durumunda $f$ içinde yalnızca $x^{pk}$ kuvvetleri bulunur ve Frobenius dönüşümü sayesinde bir $h$ için $f = h^p$ olur. Her iki durumda da problem, kareden arınmış bir polinoma indirgenir.
2. *Farklı dereceler.* Kareden arınmış bir $f$ için, $f$ ile $x^{p^d} - x$ polinomunun en büyük ortak böleni, $f$'nin derecesi $d$'yi bölen indirgenemez çarpanlarının çarpımıdır. $d = 1, 2, 3, \dots$ değerlerini sırayla alıp bulunan çarpanları bölerek çıkarmak, çarpanları dereceye göre ayırır. $x^{p^d}$ kuvveti, ardışık kare alma ile $f$ modülünde hesaplanır, bu yüzden katsayıları hiç büyümez.
3. *Eşit dereceler.* Aynı dereceden birkaç indirgenemez çarpanın çarpımı bir adım daha ister, örneğin aşağıdaki Berlekamp yöntemi.

İkinci adım, `fpoly` paketinin `IsIrreducible` fonksiyonunun kullandığı Ben-Or testini verir. $\mathbb{F}_p$ üzerinde $n$ dereceli bir $f$ polinomu, ancak ve ancak $d = 1, \dots, \lfloor n/2 \rfloor$ için $\gcd(f, x^{p^d} - x) = 1$ ise indirgenemezdir. Gerçekten de indirgenebilir bir $f$'nin, derecesi $d \leq n/2$ olan bir indirgenemez çarpanı vardır ve bu çarpan $x^{p^d} - x$ polinomunu böler. Tersine, $x^{p^d} - x$ polinomunun indirgenemez çarpanlarının derecesi en çok $d < n$ olur, bu yüzden $n$ dereceli indirgenemez bir $f$'yi bölmezler.

## Berlekamp yöntemi

Berlekamp 1967'de, doğrusal cebirin kareden arınmış bir polinomu ayırabileceğini buldu [@berlekamp1967]. $f$, $n$ dereceli, monik ve kareden arınmış olsun ve $g_1, \dots, g_r$ olmak üzere $r$ indirgenemez çarpanı bulunsun. $A = \mathbb{F}_p[x]/(f)$ olsun. Bu, $1, x, \dots, x^{n-1}$ tabanına sahip, $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. $A$'nın $\beta \mapsto \beta^p$ Frobenius dönüşümü toplamsaldır ve $\mathbb{F}_p$'nin elemanlarını sabit bırakır, bu yüzden bir doğrusal dönüşümdür; bu dönüşüme $Q$ diyelim. $B$, $Q - I$ dönüşümünün çekirdeği, yani $\beta^p = \beta$ olan $\beta$'ların kümesi olsun.

Bölüm 7'deki Çin kalan teoremi, $A$'nın $K_i = \mathbb{F}_p[x]/(g_i)$ cisimlerinin çarpımına izomorf olduğunu gösterir. Bir $K_i$ cisminde $\beta^p = \beta$ denkleminin çözümleri $x^p - x$ polinomunun kökleridir. Fermat'nın küçük teoremi gereğince bunlar $\mathbb{F}_p$'nin $p$ elemanıdır ve @thm:pring-roots gereğince başka çözüm yoktur. Böylece $B$, her $c_i$ değeri $\mathbb{F}_p$ içinde olan $(c_1, \dots, c_r)$ demetlerine karşılık gelir ve şu eşitlik çıkar:
$$ \dim B = r , $$
burada $r$, $f$'nin indirgenemez çarpanlarının sayısıdır. $Q - I$ matrisi üzerinde Gauss yok etmesi $B$'yi hesaplar. $\dim B = 1$ ise $f$ indirgenemezdir. Aksi hâlde $B$ içinden sabit olmayan bir $h$ alın. O zaman $g_i$ modülünde $h \equiv c_i$ olur ve $c_i$ sabitlerinin hepsi eşit değildir. Ayrıca şu eşitlik $f$'yi sabit olmayan en az iki çarpana ayırır:
$$ f = \prod_{c \in \mathbb{F}_p} \gcd(f, h - c) $$
çünkü $\gcd(f, h - c)$, $c_i = c$ olan $g_i$'lerin çarpımıdır.

::: example ex:irrt-berlekamp (Berlekamp yönteminin küçük bir örneği)
$\mathbb{F}_5$ üzerinde $f = x^3 + x + 2$ olsun. $f$ modülünde $x^5 \equiv 3x^2 + x + 2$ ve $x^{10} \equiv 4x^2 + 2$ hesaplarız. Böylece $Q$, $1, x, x^2$ elemanlarını $1$, $2 + x + 3x^2$ ve $2 + 4x^2$ elemanlarına götürür. $Q - I$ dönüşümünün çekirdeği, $a_1 + a_2 = 0$ olan $a_0 + a_1 x + a_2 x^2$ elemanlarından oluşur. Bu yüzden $\dim B = 2$ olur ve $f$'nin iki indirgenemez çarpanı vardır. $h = x - x^2$ alın. O zaman $\gcd(f, h - 3) = x + 1$ ve $\gcd(f, h - 2) = x^2 - x + 2$ olur, tıpkı @ex:irrt-cubics-f5 örneğindeki gibi.
:::

Berlekamp yönteminin maliyeti, $n$'nin bir kuvveti çarpı $p$ gibi büyür. Sonraki yöntemler, $B$'nin rastgele elemanlarını kullanarak $p$ çarpanını $\log p$'nin bir kuvvetiyle değiştirir. Ayrıntılar Knuth'ta [@knuth1997] ve Lidl ile Niederreiter'de [@lidl1997] bulunur.

## Tam sayılar üzerinde

$f$'nin $\mathbb{Z}$ üzerindeki bir çarpanının katsayıları sınırlıdır, bu yüzden yalnızca sonlu sayıda aday vardır. Sınır karmaşık köklerden gelir.

::: proposition prop:irrt-factor-bound (Bir çarpanın katsayıları için sınır)
$\mathbb{Z}[x]$ içinde $f = a_n x^n + \dots + a_0$ polinomunun derecesi $n \geq 1$ olsun ve $B$ şu sayı olsun:
$$ B = 1 + \max_{i < n} \frac{\lvert a_i \rvert}{\lvert a_n \rvert} . $$

1. $f$'nin her karmaşık $z$ kökü için $\lvert z \rvert < B$ olur.
2. $\mathbb{Z}[x]$ içinde $g = b_k x^k + \dots + b_0$ polinomu $f$'yi bölüyorsa, her $j$ için $\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{j} B^{k - j}$ ve $\lvert b_k \rvert \leq \lvert a_n \rvert$ olur.
:::

::: proof
1. $M = \max_{i < n} \lvert a_i \rvert$ olsun. $M = 0$ ise tek kök $0$'dır ve $B = 1$ olur. $M > 0$ ve $\lvert z \rvert \geq B$ olsun. O zaman $\lvert z \rvert > 1$ olur ve
$$ \Big\lvert \sum_{i < n} a_i z^i \Big\rvert \leq M \sum_{i < n} \lvert z \rvert^i = M \frac{\lvert z \rvert^n - 1}{\lvert z \rvert - 1} < \frac{M}{\lvert z \rvert - 1} \lvert z \rvert^n \leq \lvert a_n \rvert \lvert z \rvert^n , $$
çünkü $\lvert z \rvert - 1 \geq B - 1 = M / \lvert a_n \rvert$. Demek ki $a_n z^n$ diğer terimleri yok edemez ve $f(z) \neq 0$ olur.
2. Baş katsayı $b_k$, $a_n$'yi böler, bu yüzden $\lvert b_k \rvert \leq \lvert a_n \rvert$ olur. Cebirin temel teoremi gereğince $\mathbb{C}$ üzerinde $g = b_k (x - z_1) \cdots (x - z_k)$ yazılır ve her $z_i$, $f$'nin bir köküdür, yani $\lvert z_i \rvert < B$ olur. Çarpımı açınca $b_j = \pm b_k e_{k-j}$ elde edilir. Burada $e_m$, köklerden $m$ tanesinin çarpımlarının toplamıdır. Bu toplamın $\binom{k}{m}$ terimi vardır ve her terimin mutlak değeri $B^m$'den küçüktür. Böylece $\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{k-j} B^{k-j}$ olur ve $\binom{k}{k-j} = \binom{k}{j}$ eşitliği geçerlidir.
:::

$x^4 + 4$ için $B = 5$ bulunur ve monik bir ikinci dereceden çarpanın $\lvert b_1 \rvert \leq 2 \cdot 5 = 10$ ve $\lvert b_0 \rvert \leq 25$ koşullarını sağlaması gerekir. Gerçek çarpanlar olan $x^2 \pm 2x + 2$, bu sınırların çok içindedir. @fig:irrt-factor-bound içindeki resim daha büyük bir örnek gösteriyor. Sınır kabadır ve daha keskin sınırlar bilinir [@knuth1997], ama sonlu olan her sınır aramayı sonlu yapar.

::: figure fig:irrt-factor-bound {fig=a4-irrt-factor-bound width=0.9}
$f = x^6 + x^5 - 3x^4 + x^3 + x^2 - 9x + 3 = (x^3 - 3x + 1)(x^3 + x^2 + 3)$ için @prop:irrt-factor-bound sınırı, burada $B = 10$. Solda: $f$'nin düzlemdeki karmaşık kökleri, hepsi yarıçapı $B$ olan çemberin içinde. Yarıçapı 1.9 olan kesikli çemberin içinde yer alırlar. Sağda: 3. dereceden monik bir çarpan için $x^j$ katsayısının $\binom{3}{j} 10^{3-j}$ sınırı, logaritmik ölçekte uzun sütunlar olarak ve yanında $x^3 - 3x + 1$ çarpanının $1, 3, 0, 1$ katsayıları kısa sütunlar olarak gösteriliyor.
:::

Sınırın içindeki bütün tam sayı polinomlarını taramak hâlâ çok yavaştır. 1969'da Zassenhaus, sistemlerin bugün kullandığı planı verdi [@zassenhaus1969]:

1. $f$'yi ilkel ve kareden arınmış yapın;
2. baş katsayıyı bölmeyen ve $\overline{f}$'yi kareden arınmış yapan bir $p$ asalı seçin ve $\overline{f}$'yi $\mathbb{F}_p$ üzerinde çarpanlarına ayırın;
3. $p$ modülündeki çarpanları, $p^k$ sayısı @prop:irrt-factor-bound sınırının iki katından büyük olacak şekilde $p^k$ modülündeki çarpanlara yükseltin; bu adım Hensel lemmasıdır ve Newton yönteminin bir biçimidir;
4. yükseltilmiş çarpanların her kümesi için çarpanları çarpın, katsayıları $-p^k/2$ ile $p^k/2$ arasında olacak şekilde $p^k$ modülünde alın ve çarpımın $\mathbb{Z}$ üzerinde $f$'nin bir çarpanı olup olmadığını bölmeyle test edin.

3\. adımdaki $p^k > 2 \cdot \text{sınır}$ seçimi, 4. adımın çalışmasını sağlar. Monik bir $f$ için, $\mathbb{Z}$ üzerindeki monik bir çarpan $p^k$ modülünde yükseltilmiş çarpanların bir çarpımına denktir ve katsayıları, aralıktaki tek temsilcilerdir. $x^4 + 1$ polinomunun zaman aldığı yer 4. adımdır. Her asal modülünde en az iki çarpanı vardır ve algoritma, yalnızca tam çarpımın, yani $f$'nin kendisinin $f$'yi böldüğü sonucuna varmadan önce her alt kümeyi denemelidir. Her asal modülünde birçok parçaya ayrılan yüksek dereceli polinomlarda alt küme sayısı üstel olarak büyür. 1982'de bulunan kafes tabanlı bir yöntem bu büyümeyi ortadan kaldırır.

::: check chk:irrt-factoring
1. $\mathbb{F}_2$ üzerinde $f = x^3 + x^2 + x + 1$ için $\gcd(f, Df)$ değerini hesaplayın ve tekrarlanan çarpanı bulun.
2. $\mathbb{F}_3$ üzerinde $\gcd(x^4 + 1, x^9 - x)$ değerini hesaplayın. Bu değer $x^4 + 1$ polinomunun çarpanları hakkında ne söylüyor?
3. $f = 2x^3 - 5x + 3$ için $B$ değerini hesaplayın ve $x + b_0$ çarpanının katsayılarını sınırlayın.
4. Zassenhaus planının 4. adımı neden yalnızca sınırdan büyük bir $p^k$ değil, sınırın iki katından büyük bir $p^k$ ister?
:::

---
title: "Bu kitabın grupları"
source: content/A8-representations-of-finite-groups/00-front/03-a8-groups.md
source_hash: "1a43520e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kitap boyunca on bir küçük grup geri gelir. Her bölüm bir teorem ifade etmeden önce bu gruplarla karşılaşır ve her teorem bunların tabloları üzerinde kontrol edilir. Bu sayfa her grubu mertebesiyle, üreteçleri ve bağıntılarıyla, üzerinde etki ettiği şekille ya da kümeyle ve eşlenik sınıflarıyla verir. Grupların beşi, @fig:a8-shapes içindeki şekillerin simetri gruplarıdır. Bir eşlenik sınıfı, elemanlarının mertebesi ve büyüklüğüyle verilir. Örneğin “mertebe 2: 3”, mertebesi 2 olan 3 elemanlı bir sınıftır. `examples/A8/groups` Go paketi, her grubu iki ya da üç üreteçten bir permütasyon grubu olarak kurar ve bu sayfadaki mertebeyi ve sınıfları kontrol eder.

::: figure fig:a8-shapes {fig=a8-front-shapes width=0.95}
Beş şekil ve simetri grupları. Üçgen ve kare, bütün simetrileriyle $S_3$ ve $D_4$'ü verir. Dörtyüzlünün, küpün ve yirmiyüzlünün dönmeleri $A_4$, $S_4$ ve $A_5$'i verir. Üç cismin arkadaki ayrıtları kesiklidir.
:::

## $C_n$ devirli grupları

$C_n = \langle r \mid r^n = 1 \rangle$ grubunun mertebesi $n$'dir. Bu grup, $n$ kenarlı düzgün bir çokgenin dönmelerinin grubudur; aynı zamanda çarpma altında $n$. birim köklerinin grubudur. Değişmelidir, bu yüzden her eleman tek başına bir sınıftır. Örneğin $C_6$'nın büyüklüğü 1 olan 6 sınıfı vardır: mertebesi 1 olan bir, mertebesi 2 olan bir, mertebesi 3 olan iki ve mertebesi 6 olan iki sınıf. Devirli gruplar Bölüm 1, 2 ve 4'ün ilk örnekleridir; Bölüm 5 ise onlardan indükler.

## $S_3$ simetrik grubu

$S_3 = \langle r, s \mid r^3 = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$ grubunun mertebesi 6'dır. Bu grup, eşkenar bir üçgenin bütün simetrilerinin grubudur; aynı zamanda üçgenin üç köşesinin bütün permütasyonlarının grubudur. $2\pi/3$ açılı $r$ dönmesi $(1\ 2\ 3)$ 3-devridir, $s$ yansıması ise bir transpozisyondur. Sınıflar şunlardır: mertebe 1: 1, mertebe 2: 3 (yansımalar) ve mertebe 3: 2 (iki dönme). $S_3$, Bölüm 1 ve 3'ü açar; Bölüm 11 onu $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde inceler.

## $D_4$ dihedral grubu ve $Q_8$ kuaterniyon grubu

$D_4 = \langle r, s \mid r^4 = s^2 = 1,\ srs^{-1} = r^{-1} \rangle$ grubunun mertebesi 8'dir. Bu grup bir karenin bütün simetrilerinin grubudur; $r$, $\pi/2$ açılı dönmedir. Sınıflar şunlardır: mertebe 1: 1, mertebe 2: 1 ($\pi$ açılı $r^2$ dönmesi) ve mertebe 4: 2 ($\pm\pi/2$ açılı dönmeler). Öteki iki sınıf, mertebe 2: 2 (köşegenlere göre yansımalar) ve mertebe 2: 2'dir (karşılıklı kenarların orta noktalarından geçen doğrulara göre yansımalar).

$Q_8 = \langle i, j \mid i^4 = 1,\ i^2 = j^2,\ jij^{-1} = i^{-1} \rangle$ grubunun mertebesi 8'dir. Elemanları $\pm 1$, $\pm i$, $\pm j$ ve $\pm k$'dir; burada $k = ij$ olur ve elemanlar kuaterniyonlar gibi çarpılır. Bölüm 1 bunları $2 \times 2$ karmaşık matrisler olarak yazar. Sınıflar şunlardır: mertebe 1: 1, mertebe 2: 1 ($-1$ elemanı) ve mertebesi 4 olan, her biri 2 elemanlı üç sınıf: $\{\pm i\}$, $\{\pm j\}$ ve $\{\pm k\}$. $D_4$ ile $Q_8$ izomorf değildir, çünkü $D_4$'ün mertebesi 2 olan 5 elemanı, $Q_8$'in ise mertebesi 2 olan tek bir elemanı vardır. Bölüm 4 karakter tablolarının aynı olduğunu gösterir, Bölüm 10 ise bu iki grubu Frobenius-Schur göstergesiyle ayırt eder.

## $A_4$ alterne grubu

$A_4 = \langle a, b \mid a^2 = b^3 = (ab)^3 = 1 \rangle$ grubunun mertebesi 12'dir. Bu grup, dört noktanın çift permütasyonlarının grubudur; aynı zamanda düzgün bir dörtyüzlünün dönmelerinin grubudur; bu dönmeler dörtyüzlünün dört köşesini permüte eder. Sınıflar şunlardır: mertebe 1: 1, mertebe 2: 3, mertebe 3: 4 ve mertebe 3: 4. Mertebesi 2 olan 3 eleman, karşılıklı iki ayrıtın orta noktalarından geçen eksenler etrafındaki $\pi$ açılı dönmelerdir. Mertebesi 3 olan 8 eleman, bir köşeden ve karşısındaki yüzün merkezinden geçen eksenler etrafındaki $2\pi/3$ ve $4\pi/3$ açılı dönmelerdir. Bunlar 4'er elemanlı iki sınıf oluşturur: köşesinden bakıldığında her dönme ya bir yöne ya da öteki yöne döndürür. $A_4$'ün 4 sınıfı ve derecesi 1 olan 3 karakteri vardır; bu yüzden Bölüm 4 tablosunu çabucak bulur, Bölüm 5 ise tabloyu indüksiyonla yeniden bulur.

## $S_4$ simetrik grubu

$S_4 = \langle a, b \mid a^2 = b^3 = (ab)^4 = 1 \rangle$ grubunun mertebesi 24'tür. Bu grup, dört noktanın bütün permütasyonlarının grubudur; aynı zamanda düzgün bir dörtyüzlünün bütün simetrilerinin grubudur. Bir küpün dönmelerinin grubu da budur; bu dönmeler küpün dört uzun köşegenini permüte eder. Sınıflar devir tipleriyle verilir ve küpte şu dönmelerdir:

- mertebe 1: 1, birim eleman;
- mertebe 2: 3, iki ayrık transpozisyonun çarpımları, karşılıklı iki yüzün merkezlerinden geçen eksenler etrafındaki $\pi$ açılı dönmeler;
- mertebe 2: 6, transpozisyonlar, karşılıklı iki ayrıtın orta noktalarından geçen eksenler etrafındaki $\pi$ açılı dönmeler;
- mertebe 3: 8, 3-devirler, uzun köşegenler etrafındaki $\pm 2\pi/3$ açılı dönmeler;
- mertebe 4: 6, 4-devirler, karşılıklı iki yüzün merkezlerinden geçen eksenler etrafındaki $\pm\pi/2$ açılı dönmeler.

$S_4$ kitabın her bölümünde yer alır. Bölüm 4 onun tablosuyla açılır, Bölüm 11 ise onu $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde inceler.

## $A_5$ alterne grubu

$A_5 = \langle a, b \mid a^2 = b^3 = (ab)^5 = 1 \rangle$ grubunun mertebesi 60'tır. Bu grup, beş noktanın çift permütasyonlarının grubudur; aynı zamanda düzgün bir yirmiyüzlünün dönmelerinin grubudur. Sınıflar yirmiyüzlünün şu dönmeleridir:

- mertebe 1: 1, birim eleman;
- mertebe 2: 15, karşılıklı iki ayrıtın orta noktalarından geçen 15 eksen etrafındaki $\pi$ açılı dönmeler;
- mertebe 3: 20, karşılıklı iki yüzün merkezlerinden geçen 10 eksen etrafındaki $\pm 2\pi/3$ açılı dönmeler;
- mertebe 5: 12, karşılıklı iki köşeden geçen 6 eksen etrafındaki $\pm 2\pi/5$ açılı dönmeler;
- mertebe 5: 12, aynı eksenler etrafındaki $\pm 4\pi/5$ açılı dönmeler.

A3, Bölüm 6'ya göre $A_5$ basittir. Bölüm 4 tablosunu kurar, Bölüm 7 Burnside teoreminin lemmalarını test etmek için bu tabloyu kullanır, Bölüm 10 ise temsillerinden hangilerinin gerçek olduğuna karar verir.

## $S_5$ simetrik grubu

$S_5$, beş noktanın bütün permütasyonlarının grubudur ve mertebesi 120'dir. $(1\ 2)$ transpozisyonu ve $(1\ 2\ 3\ 4\ 5)$ 5-devri tarafından üretilir. Sınıfları devir tipleridir. Bunlar mertebe 1: 1, mertebe 2: 10 (transpozisyonlar), mertebe 2: 15 (iki ayrık transpozisyon), mertebe 3: 20 (3-devirler) ve mertebe 4: 30'dur (4-devirler). Son ikisi mertebe 5: 24 (5-devirler) ve mertebe 6: 20'dir (bir 3-devir ile ondan ayrık bir transpozisyonun çarpımı). Bölüm 4 tablosunu kurar, Bölüm 8 ve 9 ise tabloyu bölüntülerden ve Young tablolarından yeniden kurar.

## $F_{20}$ Frobenius grubu

$F_{20}$, $\mathbb{F}_5$ cisminin, $a \neq 0$ olan $x \mapsto ax + b$ dönüşümlerinin bileşke altındaki grubudur. Mertebesi 20'dir. $t : x \mapsto x + 1$ ve $m : x \mapsto 2x$ tarafından üretilir; $t^5 = m^4 = 1$ ve $mtm^{-1} = t^2$ olur. Demek ki bu grup, @sec:a8-are-you-ready testinin 8. sorusundaki $C_5 \rtimes C_4$ yarı direkt çarpımıdır. $\mathbb{F}_5$'in beş noktası üzerinde etki eder. Sınıflar şunlardır: mertebe 1: 1, mertebe 2: 5 ($x \mapsto -x + b$ dönüşümleri), mertebe 4: 5 ($x \mapsto 2x + b$ dönüşümleri), mertebe 4: 5 ($x \mapsto 3x + b$ dönüşümleri) ve mertebe 5: 4 ($b \neq 0$ olan $x \mapsto x + b$ ötelemeleri). Bölüm 5 tablosunu $C_5$'ten indüksiyonla, Bölüm 6 ise küçük gruplar yöntemiyle kurar; Bölüm 7 bu grubu bir Frobenius grubu örneği olarak kullanır.

## $\mathrm{SL}_2(\mathbb{F}_3)$ ve $\mathrm{GL}_2(\mathbb{F}_3)$ grupları

$\mathrm{GL}_2(\mathbb{F}_3)$, $\mathbb{F}_3$ cismi üzerindeki tersinir $2 \times 2$ matrislerin grubudur ve mertebesi $(9 - 1)(9 - 3) = 48$'dir. $\mathbb{F}_3^2$'nin sıfırdan farklı 8 vektörü üzerinde ve orijinden geçen 4 doğru üzerinde etki eder. Doğrular üzerindeki etkinin çekirdeği $\{\pm I\}$'dir ve bu etki, $\mathrm{GL}_2(\mathbb{F}_3)/\{\pm I\}$ bölüm grubundan $S_4$ üzerine bir izomorfizma verir. Grup şu matrislerle üretilir:
$$\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}.$$
8 sınıfı vardır: mertebe 1: 1, mertebe 2: 1 ($-I$ matrisi), mertebe 2: 12, mertebe 3: 8, mertebe 4: 6, mertebe 6: 8, mertebe 8: 6 ve mertebe 8: 6. A4, Kısım 10.8 bu sınıfları saydı; Bölüm 6 ise her sonlu cisim üzerinde $\mathrm{GL}_2$'nin karakterlerinin derecelerini bulur.

$\mathrm{SL}_2(\mathbb{F}_3)$, determinantı 1 olan matrislerin alt grubudur ve mertebesi 24'tür. Yukarıdaki ilk matris ve onun devriği tarafından üretilir. 7 sınıfı vardır: mertebe 1: 1, mertebe 2: 1, mertebe 3: 4, mertebe 3: 4, mertebe 4: 6, mertebe 6: 4 ve mertebe 6: 4. Mertebesi 4 olan 6 elemanı, $\pm I$ ile birlikte, $Q_8$'e izomorf bir normal alt grup oluşturur; bu alt grup şu matrislerle üretilir:
$$\begin{pmatrix} 0 & 2 \\ 1 & 0 \end{pmatrix} \quad \text{ve} \quad \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}.$$
$\mathrm{SL}_2(\mathbb{F}_3)$'ün $\{\pm I\}$'ye göre bölüm grubu $A_4$'e izomorftur, $S_4$ ise $A_4$'ü bir alt grup olarak içerir. İki grubun mertebesi aynıdır, ama $\mathrm{SL}_2(\mathbb{F}_3)$'ün 7, $S_4$'ün ise 5 eşlenik sınıfı vardır; bu yüzden gruplar da tabloları da farklıdır. Bölüm 4 iki tabloyu da Kısım 4.7'nin programıyla hesaplar.
